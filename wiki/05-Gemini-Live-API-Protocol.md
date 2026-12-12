---
tags: [gemini, websocket, protocol, api, audio, function-calling]
created: 2026-10-14
updated: 2026-10-14
status: implemented
---

# 🌐 Gemini Live API Protocol (as implemented in v2)

> **Related:** [[00-Home-Dashboard]] | [[04-System-Architecture]] | [[08-Long-Term-Memory-GraphRAG]] | [[07-Troubleshooting-Log]]
> **Code:** `src/ai/GeminiLiveClient.*` (transport + parsing) · `src/agent/AgentSession.cpp` (setup + events) · `src/agent/AgentTools.cpp` (tools)
> ตรวจสอบกับเอกสาร Gemini API ล่าสุด (ai.google.dev) เมื่อ 2026-10-14

---

## Key Specifications

| รายการ | ค่า |
|---|---|
| Model | เลือกในเมนูครบ 5 ตัวเลือก (T266): `gemini-4-live` (ใหม่ล่าสุด แนะนำ — **ค่าเริ่มต้นตั้งแต่ T272**), `gemini-4-live` + `thinkingConfig` (`Gemini 4 Live Thinking`), `gemini-3.8-live`, `gemini-3.8-live-extended-thinking`, `gemini-3.1-flash-live-preview` — **สลับอัตโนมัติเมื่อใช้ไม่ได้** (`Live4 → Live38 → FlashLive31 → Live4Thinking → Live38Thinking`, [[09-Assistant-Profiles-and-Tools#5. Auto fallback ของโมเดล]]) · โหมดแปลภาษาใช้ `gemini-4-live-translate` (fallback อัตโนมัติไป `gemini-3.5-live-translate-preview`) |
| Endpoint | `wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent` + header `x-goog-api-key: API_KEY` (ค่าเริ่มต้นตั้งแต่ v3.4; `keymode query` = แบบ `?key=` ในเอกสาร) |
| Transport | ESP-IDF `esp_transport_ws` (handshake + ส่ง) + SSL บน task `geminiIO` ตัวเดียว (v3.1 — เดิม `esp_websocket_client` มี race จนแครช: T039) · **อ่าน frame เอง** ตรงจาก TLS แบบวนจนครบทุกไบต์ (v3.3 — ตัวอ่านของ IDF 4.4 อ่าน header ขาดเมื่อ TLS record ตัดกลาง แล้วเหลื่อมไปอ่านเสียงเป็น close: T044) |
| TLS | ตรวจใบรับรองกับ GTS Root R1/R3/R4 + GlobalSign ECC R4 (`src/ai/GoogleRootCA.h`) |
| Input audio | PCM 16-bit mono **16 kHz** LE, Base64, chunk 40 ms (`audio/pcm;rate=16000`) |
| Output audio | PCM 16-bit mono **24 kHz** LE, Base64 ใน `inlineData` |
| Response modality | `AUDIO` เท่านั้น (ข้อความได้จาก `outputAudioTranscription`) |
| Session | context window compression `triggerTokens 13000 → targetTokens 10000` (T111: setup ~7.6k ต้องเหลือที่ให้บทสนทนา; งบ 65k TPM); session resumption เปิด |
| Input gating | Local VAD: ส่งเฉพาะช่วงที่พูด + `audioStreamEnd`; ปิด session เมื่อพัก |

> [!NOTE] ข้อแตกต่างของ gemini-3.8-live ที่กระทบโค้ด
> - Function calling เป็น **NON_BLOCKING โดย default** → เราประกาศ `behavior` เองทุก tool: `BLOCKING` (ความจำ ตั้งเวลา ควบคุมเครื่อง calculate notes — T019),
>   `set_expression` NON_BLOCKING + `scheduling: SILENT` ระดับ FunctionResponse (T071), **tool ดึงข้อมูลจากเน็ต NON_BLOCKING + `scheduling: WHEN_IDLE`** (T110:
>   `AgentTools::isBackgroundTool` — โมเดลพูดรับคำแล้วรอผล แทนเงียบ 2–10 วิ; ผลของ tool ที่เรียกพร้อมกันส่งใน toolResponse เดียว)
> - ห้ามส่ง `thinkingLevel` ใน setup · proactive audio เปิดถาวร (โมเดลอาจไม่ตอบเสียงที่ไม่เกี่ยว)
> - **ตรวจกับเอกสาร 2026-09 (T108):** Affective dialog **ถูกถอดออกจาก API** (ห้ามส่ง `enableAffectiveDialog`) · Proactive audio **เปิดถาวรทั้ง 3.8 Live และ Extended Thinking** —
>   ส่ง `proactivity.proactiveAudio: false` = error → บอร์ดไม่ส่งทั้งสองค่า (ถูกต้อง) · ไม่รับ language code (คุมภาษาใน system prompt)

> [!NOTE] gemini-3.8-live-extended-thinking (T108)
> - `thinkingLevel` low / medium / high (ไม่มี minimal) · tool **NON_BLOCKING เท่านั้น** (BLOCKING = 1007) ไม่มี scheduling
> - `turnComplete` **ไม่ได้แปลว่าจบ**: `serverContent.interactionStatus` (ส่งคู่กับ turnComplete เสมอ) = `IN_PROGRESS` → ยังคิดต่อ จะพูด/เรียก tool ตามมา, `IDLE` = รอผู้ใช้
>   → `GeminiLiveClient::interactionInProgress()` · agent ไม่นับเป็นจบ ไม่ส่งข้อความกระตุ้น (ข้อความ turnComplete=true **ตัด**การคิด) รอต่อสูงสุด 60 วิ · log `turn complete … - still reasoning`
> - **tool ใช้ไม่ได้ (ปัญหาฝั่ง Google, 2026-10):** โมเดลคิดเบื้องหลังแล้วพูด "ระบบขัดข้อง" — ไม่มี `toolCall` ส่งถึง client เลย ทดสอบ `setupmode onetool`
>   (tool `calculate` ตัวเดียว ใส่/ไม่ใส่ behavior) ก็เหมือนกัน · มีรายงานเดียวกันใน forum ของ Google และ GitHub (เป็นๆ หายๆ) → เมนูบอก "ตอนนี้ใช้ tool ไม่ได้ (Google)"
> - ข้อความเดียวอาจมีทั้ง audio + transcript + `turnComplete` → ต้องประมวลผลทุก field ไม่ return ก่อน

> [!NOTE] gemini-4-live — ตรวจความถูกต้องการเปลี่ยนโมเดลหลัก 3.8 → 4 (T272, 2026-12-05, เทียบเอกสาร `aistudio.google.com/docs/models/gemini-4-live.md` + `live-api/thinking.md` / `tools.md` / `capabilities.md`)
> - **Thinking:** `thinkingBudget` และระดับ `XHIGH` ใช้ไม่ได้แล้ว → ใช้ `generationConfig.thinkingConfig.thinkingLevel` เท่านั้น (MINIMAL / LOW / MEDIUM / HIGH) · ไม่ใส่ = MINIMAL (เร็วแบบ 3.8 Live)
>   → บอร์ด: `Gemini 4 Live` (index 3) **ไม่ส่ง** `thinkingConfig` · `Gemini 4 Live Thinking` (index 4) ส่ง `thinkingLevel` low / medium / high จากเมนู "ระดับการคิด" · ไม่มี `thinkingBudget` / `XHIGH` ในโค้ดทั้ง 4 เฟิร์มแวร์และแอป Android ✓
> - **Function calling ตอนคิด:** LOW / MEDIUM / HIGH รับเฉพาะ `behavior: NON_BLOCKING` และ **ห้ามมี `scheduling`** ใน FunctionResponse (error) · MINIMAL รับ BLOCKING ได้
>   → `behaviorFor()`: Live4 = Blocking (tool เงียบ/ดึงเน็ต NON_BLOCKING + SILENT / WHEN_IDLE), Live4Thinking = NonBlocking ทุกตัว และ `responseScheduling()` คืน nullptr ✓
>   · จบ turn ดูจาก `serverContent.interactionStatus` (`IN_PROGRESS` / `IDLE`, มากับ `turnComplete`) → `interactionInProgress()` ใช้กับทุกโมเดล ✓
> - **Proactive audio ปิดไม่ได้:** `proactivity.proactiveAudio: false` = error → บอร์ดไม่ส่ง `proactivity` เลย ✓ (prompt "การฟัง" ใส่ให้ทุกโมเดลยกเว้น 3.1)
> - **Affective dialog ถูกถอด:** ห้ามส่ง `enableAffectiveDialog` → บอร์ดไม่ส่ง ✓
> - **ทดสอบจริง (P4 `COM5`, v4.9.34):** `gemini-4-live` (MINIMAL) — `calculate` BLOCKING ตอบใน turn, `get_weather` NON_BLOCKING ผลมาทีหลังแล้วเล่าครบ ·
>   `gemini-4-live thinking=high` — setup ผ่าน, `turnComplete` มี `interactionStatus` (log `still reasoning` ระหว่างคิด), `get_weather` NON_BLOCKING ตอบครบ
> - **สิ่งที่แก้ใน T272:** ค่าเริ่มต้นของเครื่องใหม่ / ค่า NVS ผิด = `Gemini 4 Live` (เดิม 3.8 Live) · เมนูตั้งค่าหมวด AI (S3 / P4) เคยแสดง "3.1 Flash" เมื่อเลือกรุ่น 4
>   → แสดง "4 Live" / "4 Thinking" · log "AI ไม่ตอบ" บอกเรื่อง proactive audio ทุกรุ่น 3.8 / 4 (รวม Thinking) · คอมเมนต์ + `GEMINI_MODEL` เป็น `models/gemini-4-live`
> - **โหมดแปล `gemini-4-live-translate`:** drop-in จาก 3.5 (ชื่อโมเดลเท่านั้น) · รับ `systemInstruction` **ตอน setup เท่านั้น** → `livelang::translateInstruction()`
>   (คงชื่อแบรนด์/ticker/ศัพท์, สุภาพ, ไทยลงท้ายค่ะ/ครับ; สลับทิศ = เซสชันใหม่) · รับเสียงอย่างเดียว ไม่มี tool ไม่รับข้อความ → S3-mini / C3-mini เพิ่มการกัน
>   `deliverAnnouncements()` ระหว่างแปล (S3 / P4 มีตั้งแต่ T212)

---

## ทำไมเปลี่ยนจาก links2004/WebSockets

| ปัญหาที่พบ (v1) | ผล | v2 |
|---|---|---|
| `WEBSOCKETS_MAX_DATA_SIZE` = 15 KB และ **disconnect 1009** เมื่อ frame ใหญ่กว่า | ข้อความเสียงยาวจาก Gemini ทำให้หลุดการเชื่อมต่อ | ประกอบ frame/chunk ขนาดใดก็ได้ (สูงสุด 1 MB) ใน PSRAM |
| `beginSSL()` ไม่ใส่ CA → ไลบรารีเรียก `setInsecure()` | ถูกดัก API key ได้ (MITM) | `cert_pem` = Google roots |
| `WStype_BIN` แค่พิมพ์ log | ถ้า server ส่ง JSON เป็น binary frame จะไม่เคยเห็น `setupComplete` | text และ binary ใช้ parser เดียวกัน |

การประกอบข้อความ (task `geminiIO`, v3.3): `readOneFrame()` อ่าน header/ความยาว/payload ครบด้วย `readExact()` → ต่อเข้า buffer ใน PSRAM → เมื่อ frame มี **FIN** (และ `jsonframe::isCompleteObject()` ยืนยัน) → copy เข้า queue → agent task เรียก `poll()` แล้ว parse ด้วย ArduinoJson (allocator ใน PSRAM)

---

## ลำดับข้อความ

```mermaid
sequenceDiagram
    autonumber
    participant ESP as 📟 ESP32 (agent task)
    participant GEM as ☁️ gemini-3.8-live
    ESP->>GEM: WSS connect (TLS verified)
    ESP->>GEM: {"setup": {... systemInstruction(core memory) ... tools ... sessionResumption}}
    GEM-->>ESP: {"setupComplete": {}}
    loop ผู้ใช้พูด (mic gate เปิด)
        ESP->>GEM: {"realtimeInput":{"audio":{"mimeType":"audio/pcm;rate=16000","data":"..."}}}
    end
    GEM-->>ESP: {"serverContent":{"inputTranscription":{"text":"..."}}}
    GEM-->>ESP: {"toolCall":{"functionCalls":[{"id":"..","name":"recall_memory","args":{...}}]}}
    ESP->>GEM: {"toolResponse":{"functionResponses":[{"id":"..","name":"recall_memory","response":{"result":{...}}}]}}
    loop AI ตอบ (mic gate ปิด)
        GEM-->>ESP: {"serverContent":{"modelTurn":{"parts":[{"inlineData":{"data":"<pcm24k>"}}]},"outputTranscription":{"text":"..."}}}
    end
    ESP->>GEM: {"realtimeInput":{"audioStreamEnd":true}}  (ตอนปิด gate)
    GEM-->>ESP: {"serverContent":{"generationComplete":true}} / {"turnComplete":true}
    GEM-->>ESP: {"sessionResumptionUpdate":{"newHandle":"...","resumable":true}}
    GEM-->>ESP: {"goAway":{"timeLeft":"10s"}} → restart() พร้อม handle
```

---

## Setup Message (สร้างใน `AgentController::buildSetup`)

```json
{
  "setup": {
    "model": "models/gemini-3.8-live",
    "generationConfig": {
      "responseModalities": ["AUDIO"],
      "speechConfig": { "voiceConfig": { "prebuiltVoiceConfig": { "voiceName": "Aoede" } } }
    },
    "systemInstruction": { "parts": [{ "text": "คุณคือ \"<ชื่อผู้ช่วย>\" ... ผู้ใช้ชื่อ ... นิสัย: ... การพูด: ... ลงท้าย ค่ะ/ครับ ... ดวงตา ... ความจำ ... ## ตอนนี้ ... ## สิ่งสำคัญที่คุณจำได้ ... ## บทสนทนาล่าสุด ..." }] },
    "tools": [{ "googleSearch": {} }, { "functionDeclarations": [ /* 20 tools, ดู [[09-Assistant-Profiles-and-Tools]] */ ] }],
    "inputAudioTranscription": {},
    "outputAudioTranscription": {},
    "contextWindowCompression": { "triggerTokens": 13000, "slidingWindow": { "targetTokens": 10000 } },
    "sessionResumption": { "handle": "<ถ้ามี>" }
  }
}
```
- `voiceName` = เสียงจากการตั้งค่า (30 เสียง) · `generationConfig.thinkingConfig.thinkingLevel` ใส่เฉพาะ Extended Thinking
- ขนาดจริง ~10-14 KB (WebSocket buffer 32 KB = frame เดียว) · persona/ชื่อ/เสียง/โมเดล มาจาก NVS settings

### ตัวอย่าง function declaration
```json
{
  "name": "recall_memory",
  "description": "Search long-term memory (facts and knowledge graph) stored on this device. Call it BEFORE answering whenever ...",
  "behavior": "BLOCKING",
  "parameters": {
    "type": "OBJECT",
    "properties": {
      "query": { "type": "STRING", "description": "Short keywords ... retry with synonyms" },
      "limit": { "type": "INTEGER", "description": "Max results, 1-10. Default 5." }
    },
    "required": ["query"]
  }
}
```

### Tool response
ทุก call ได้คำตอบเสมอ (รวม tool ที่ไม่รู้จัก → `{"error":"unknown function"}`) ไม่งั้นโมเดลจะรอค้าง
```json
{"toolResponse":{"functionResponses":[{"id":"call-1","name":"save_memory","response":{"result":{"status":"saved","memory_id":7,"total_memories":42}}}]}}
```
tool ที่ประกาศ `NON_BLOCKING` (บน 3.8 Live: `set_expression` + tool ดึงข้อมูลจากเน็ต — T110) ต้องบอก `scheduling` เป็น **field ของ FunctionResponse ข้าง `response`** — ไม่ใช่ใน `response`
(ตัวอย่าง Python ในหน้า Live tools วางไว้ใน dict ของ response ซึ่งเซิร์ฟเวอร์อ่านเป็นข้อมูลธรรมดา):
```json
{"toolResponse":{"functionResponses":[{"id":"call_5707699","name":"set_expression","response":{"result":{"shown":"happy"}},"scheduling":"SILENT"}]}}
```
ไม่ใส่ = `WHEN_IDLE` (ค่าเริ่มต้น): พอโมเดลพูดจบจะถูกสั่งให้พูดอีกรอบ — `set_expression` ที่เรียกคู่กับ `get_weather` ทำให้ตอบอากาศซ้ำ 2 รอบ (T071) ·
`INTERRUPT` = ตัดที่พูดอยู่แล้วพูดเรื่องผลนั้น · BLOCKING ไม่สนใจ field นี้ · Extended Thinking ไม่รองรับ scheduling
· tool ดึงข้อมูลจากเน็ตใช้ `WHEN_IDLE` **ตั้งใจ** (T110): ให้พูด "ขอเช็คแป๊บนึง" จบก่อน แล้วโมเดลค่อยเล่าผล — ผลหลายตัวจากการเรียกพร้อมกัน
ต้องรวมส่งครั้งเดียว ไม่งั้นโมเดลตอบใหม่ทุกครั้งที่ผลมา (เคยพูดค่าเงินซ้ำ)

**ดูข้อความจริงบนบอร์ด:** serial `trace on` → `[Trace] rx <ms> serverContent{ out:"..." generationComplete }`, `toolCall[ name id=... ]`,
`[Trace] tx <ms> <bytes> B: {...}` (240 ไบต์แรก) · ก้อนเสียงนับเป็น `(+N audio)` · `trace off` ปิด (ไม่บันทึกค่า)

---

### แจ้งเตือนจากอุปกรณ์ (clientContent)
เมื่อ timer/reminder ครบกำหนด อุปกรณ์ส่งข้อความให้โมเดลพูดบอกผู้ใช้:
```json
{"clientContent":{"turns":[{"role":"user","parts":[{"text":"[แจ้งเตือนจากระบบ] ถึงเวลา: กินยา — บอกผู้ใช้สั้นๆ"}]}],"turnComplete":true}}
```

## Server Messages ที่จัดการ

| Field | การจัดการ |
|---|---|
| `setupComplete` | state = Ready, เปิด mic gate |
| `serverContent.modelTurn.parts[].inlineData.data` | Base64 → PCM → playback ring (ถ้าไม่ได้กดหยุดเอง) |
| `serverContent.inputTranscription.text` | สะสมเป็น turn ผู้ใช้ + ซับไตเติลสีฟ้า |
| `serverContent.outputTranscription.text` | สะสมเป็น turn AI + ซับไตเติลสีขาว |
| `serverContent.interrupted` | ล้างเสียงที่ค้าง, บันทึก turn AI ว่าถูกขัด |
| `serverContent.generationComplete` / `turnComplete` | เล่นเสียงที่เหลือให้จบ, บันทึก turn ลง episodic log |
| `toolCall.functionCalls[]` | `AgentTools::execute` → `toolResponse` |
| `toolCallCancellation.ids` | log |
| `sessionResumptionUpdate` | เก็บ `newHandle` ถ้า `resumable` |
| `goAway.timeLeft` | reconnect หลังเล่นเสียงจบ (resume ด้วย handle) |
| `usageMetadata.totalTokenCount` | สะสมเป็นโทเคน/นาที (หน้าข้อมูลระบบ) |
| close frame (code + reason) | จัดประเภท (quota/unavailable/not found/auth) → **auto fallback** หรือ ERROR ถ้า API key ผิด |

**Resume ล้มเหลว 2 ครั้งติด** → ทิ้ง handle แล้วเริ่ม session ใหม่ (ความจำระยะยาวยังอยู่)
**กดค้าง 1.5 s** → เริ่ม session ใหม่โดยตั้งใจ

### บทเรียนจากบอร์ดจริง (v3.1, 2026-10-14)

- **โควตา Google Search หมด = ทั้ง session ถูกปิด** ด้วย `1011 "You exceeded your current quota, please check your plan and billing details..."`
  เหมือนโควตาโมเดลหมดทุกประการ — ยืนยันด้วย `setupmode nosearch` (ต่อได้ทันที) → firmware ลองใหม่โดยไม่มี `googleSearch` เอง
  ([[07-Troubleshooting-Log#T028 "You exceeded your current quota" ทั้งที่ยังไม่ถึงลิมิต - โควตา Google Search]])
- close reason ถูกจำกัด 123 ไบต์ (ข้อกำหนด WebSocket) จึงไม่เห็น `QuotaFailure` → ใช้ `apitest` (REST + header `x-goog-api-key`) ดูรายละเอียด
- `?key=` (ตามเอกสาร) กับ header `x-goog-api-key` (แบบ SDK) ให้ผลเหมือนกันกับ auth key รูปแบบ `AQ.` — v3.4 ใช้ header เป็นค่าเริ่มต้น (key ไม่อยู่ใน URL/log ของ proxy) เลือกได้ด้วย `keymode` เพื่อวินิจฉัย (ไม่บันทึกถาวร)
- ถ้าเซิร์ฟเวอร์รับ socket แต่ไม่ส่ง `setupComplete` ภายใน **15 วิ** → reconnect (นับเป็น transient)
- **ปิด session ด้วย close handshake เสมอ** (ส่ง close frame 1000 แล้วรอ close ตอบ ≤1.5 วิ) — ตัดแค่ TCP ทำให้ session ค้างฝั่งเซิร์ฟเวอร์และกินโควตา (T035)
- **task เดียวถือการเชื่อมต่อ** (`geminiIO`): task อื่นแค่เข้าคิวข้อความ — ส่งเสียงไม่ทันบน Wi-Fi อ่อนจึงไม่ทำให้ TLS session ถูกปิดจากสอง task พร้อมกัน (T039)
- `1008 "BidiGenerateContent session not found or expired"` = resumption handle หมดอายุ → เริ่ม session ใหม่ ไม่ใช่โมเดลหาย (T034)
- `1008 "BidiGenerateContent session is already connected to an existing client"` = resume ทันทีหลังการเชื่อมต่อหลุด (เขียนไม่ออก) ขณะ server ยังถือตัวเก่า
  → เดิมลองซ้ำ handle เดิม 3 ครั้ง / 13 วิ · ตอนนี้จัดเป็น SessionExpired = session ใหม่ทันที (T111)
- setup ขั้นต่ำสำหรับทดสอบ: `{"setup":{"model":"models/gemini-3.8-live","generationConfig":{"responseModalities":["AUDIO"]}}}` (96 ไบต์) — `setupmode min`

---

## Data Format Quick Reference

| | Input (mic) | Output (speaker) |
|---|---|---|
| Rate | 16 kHz (resample จาก I2S 24 kHz) | 24 kHz |
| Chunk | 40 ms = 640 samples = 1,280 B → Base64 1,708 B | ตามที่ server ส่ง (อาจหลายสิบ KB) |
| Bandwidth | ~43 KB/s ขาขึ้น (ระหว่างผู้ใช้พูด) | ~64 KB/s Base64 ขาลง |

---

## ความปลอดภัยของ API key

- key อยู่ใน NVS (ค่าเริ่มต้นจาก `include/secrets.h` ซึ่งไม่ commit) และถูกส่งใน query string **ผ่าน TLS ที่ตรวจใบรับรองแล้ว**
- serial console / PC app ไม่เคยแสดง key — `config` มีแค่ `keyLen` + `keyHint` (3 ตัวแรก…4 ตัวท้าย)
- ใครเข้าถึงตัวบอร์ดสามารถอ่าน flash ได้ → ใช้ key ที่จำกัดสิทธิ์/โควตาสำหรับอุปกรณ์นี้
- ทางเลือกในอนาคต: ephemeral token จาก backend ของตัวเอง (Live API รองรับ แต่ต้องมี server กลาง)
