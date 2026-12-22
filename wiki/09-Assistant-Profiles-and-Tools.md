---
tags: [assistant, persona, voice, tools, settings, fallback, tokens]
created: 2026-10-14
updated: 2026-10-14
status: implemented
---

# 🧑‍💼 Assistant: Profiles, Tools, Settings & Model Fallback (v3.1)

> **Related:** [[00-Home-Dashboard]] | [[05-Gemini-Live-API-Protocol]] | [[06-Avatar-and-Thai-UI]] | [[08-Long-Term-Memory-GraphRAG]] | [[10-PC-Studio-App]]
> **Code:** `src/agent/Personas.*` · `src/agent/AgentTools.*` · `src/agent/Scheduler.*` · `src/agent/TaskList.*` · `src/agent/Consolidation.*` · `src/ai/ModelFallback.*` · `src/app/Settings.*` · `src/ui/SettingsScreens.*`

---

## 1. โปรไฟล์ผู้ช่วย (เสียง • นิสัย • เพศ • ชื่อ • สีตา)

ทุกอย่างปรับได้ 3 ทาง: **เมนูทัช** (⚙ มุมขวาบน หรือกด BOOT ค้าง 1.5 วิ) · **สั่งด้วยเสียง** (`configure_assistant`) · **Serial** (`set ...`)

| โปรไฟล์ | ชื่อ | เสียง (Gemini) | เพศ | นิสัย | สีตา |
|---|---|---|---|---|---|
| `khaimuk` | ไข่มุก | Aoede (สบายๆ) | หญิง | เพื่อนสนิทร่าเริง | ฟ้า |
| `phum` | ภูมิ | Puck (ร่าเริง) | ชาย | เพื่อนสนิทร่าเริง | เขียวมิ้นต์ |
| `lina` | ลีน่า | Kore (หนักแน่น) | หญิง | เลขาฯ มืออาชีพ | ขาว |
| `thanwa` | ธันวา | Charon (ชัดเจน) | ชาย | ปราชญ์สุขุม | อำพัน |
| `maprang` | มะปราง | Leda (อ่อนวัย) | หญิง | น้องน่ารัก | ชมพู |
| `om` | โอม | Fenrir (มีพลัง) | ชาย | สายฮา | ส้ม |
| `nam` | น้ำ | Sulafat (อบอุ่น) | หญิง | พี่เลี้ยงใจดี | ม่วง |
| `kru` | ครูเก่ง | Sadaltager (รอบรู้) | ชาย | ติวเตอร์ | น้ำเงิน |

- **เสียง:** ทั้ง 30 prebuilt voices ของ Gemini (Zephyr … Sulafat) ใช้ได้กับ Live native-audio ทุกตัว; "เพศ" ในตารางคือโทนเสียงที่รับรู้ (ไม่ใช่ field ของ API)
- **ล็อกโปรไฟล์เสียงและโทนเสียง (VOICE LOCK, T127):** บน `gemini-3.8-live` (native audio) โมเดลสร้างคลื่นเสียงโดยตรงจากบริบท จึงมีโอกาสเปลี่ยนเนื้อเสียง/โทนเสียงเองเมื่อชื่อผู้ช่วยไม่ตรงกับเพศของเสียง (เช่น ชื่อ "จาวิส" แต่เลือกเสียงหญิง `Aoede`) หรือเมื่อตั้งนิสัย "สายฮา"/"น้องน่ารัก" แล้วโมเดลดัดเสียงแสดงละคร หรือหลังเรียกใช้ tool — ระบบจึงล็อกทั้งชื่อเสียง API (`persona::findVoice` canonical name ใน `prebuiltVoiceConfig.voiceName`), ระบุ `VOICE LOCK` ใน system prompt (บังคับรักษาเนื้อเสียง Timbre/Pitch โทนเพศ และคำลงท้ายตามโปรไฟล์ที่ผู้ใช้ตั้งค่าไว้ ห้ามดัดเสียง/เปลี่ยนโทนเสียงตามอารมณ์เรื่องหรือหลังเรียก tool), และย้ำโปรไฟล์เสียงในข้อความตื่นด้วยคำปลุก/ข้อความกระตุ้นหลัง tool
- **เพศ/คำลงท้าย:** หญิง → "ค่ะ/คะ", ชาย → "ครับ", กลาง → สุภาพเป็นกลาง (ใส่ใน system prompt)
- **นิสัย 7 แบบ:** friendly, secretary, caring, funny, tutor, calm, cute
- **วิธีพูด + การทำงานแบบเอเจนต์ (T110, เทียบกับ Jarvis ในแอปมือถือ; T111 ตามที่ผู้ใช้กำหนด):** **เสียงคือช่องทางหลัก ผู้ใช้ไม่ต้องอ่านจอ** (จอแสดงประกอบ)
  จึงตอบละเอียด ถูกต้อง เข้าใจง่าย ชัดเจน — ตัวเลขตรงตามผล tool (ทศนิยมได้ 2 หลัก หน่วยเป็นคำไทย) · คุยเล่น/รับคำสั่ง 1–2 ประโยค ตอบข้อมูลให้ครบทุกส่วน + แปลว่าอะไร
  เรื่องรายละเอียดมาก (ข่าว ภาพรวมตลาด วิเคราะห์ น้ำหลายจุด) ตอบยาวได้ · note ในผล tool เปลี่ยนจาก "พูดสรุปสั้นๆ / 2-3 อย่าง" เป็น "เล่าให้ครบ" ·
  พูดแบบคนจริงมีอารมณ์ร่วม ใช้คำหลากหลาย · ลงมือเรียก tool ทันที ไม่สัญญาแล้วนิ่ง · งานหลายขั้นเรียกหลาย tool ต่อกันเอง
  (ราคาทอง → `calculate` กำไร, อากาศพรุ่งนี้ → `set_reminder` ถ้าฝนตก) · ถามหลายเรื่องตอบให้ครบ · tool พังลองทางอื่น · เสนอขั้นต่อไปสั้นๆ บางครั้ง ·
  "เรียกผู้ใช้ว่า …" (ชื่อผู้ใช้ในตั้งค่า) · บน 3.8 Live tool ดึงข้อมูลจากเน็ตทำงานเบื้องหลัง: พูด "ขอเช็คแป๊บนึง" แล้วเล่าผลเมื่อมาถึง ([[05-Gemini-Live-API-Protocol]])
- เปลี่ยนเสียง/นิสัย/ชื่อ → มีผล **หลังคำตอบปัจจุบันจบ** (เริ่ม session ใหม่ เพราะ voice อยู่ใน setup) ความจำระยะยาวยังอยู่ครบ
- ตัวอย่างสั่งด้วยเสียง: "เปลี่ยนเป็นมะปรางหน่อย", "ขอเสียงผู้ชายแบบสุขุม", "เรียกฉันว่าพี่โจนะ", "เปลี่ยนสีตาเป็นชมพู"

---

## 2. เมนูตั้งค่า (ทัช) + คีย์บอร์ดไทย/อังกฤษ

```
⚙ ตั้งค่า
├── โปรไฟล์ผู้ช่วย        (8 preset)
├── ชื่อผู้ช่วย / ชื่อของคุณ  (คีย์บอร์ดไทย-อังกฤษ)
├── เสียงพูด (30) • นิสัย (7) • เพศ/คำลงท้าย • สีดวงตา (8)
├── Wi-Fi               (สแกนเครือข่าย → รหัสผ่าน, หรือป้อนชื่อเอง · แถวบน "เชื่อมต่ออยู่: …" + ✓ = ตัวที่ต่อจริง · "จำไว้" แตะแล้วต่อเลย · Wi-Fi หลักที่ไม่ได้ต่อ แตะ = ต่อทันที, รหัสผิด = ใส่ใหม่ — T102)
│   └── Wi-Fi ที่จำไว้   (สูงสุด 6 · แตะ = ลืม, มียืนยัน — T099 · ย้ายไปตัวที่แรงกว่า ≥ 10 dB เอง — T103)
├── API Key             (คีย์บอร์ดอังกฤษ, ซ่อน/แสดง)
├── โมเดล AI            (3.8 Live / 3.8 Extended Thinking / 3.1 Flash Live) + ระดับการคิด
├── ภาษา UI / ภาษาที่ AI พูด (T279: 5 ภาษา ไทย/English/中文/Tiếng Việt/Bahasa Indonesia + Auto; เปลี่ยน UI ซิงก์ AI อัตโนมัติ, แยกตั้ง AI อิสระได้; `set uilanguage` / `set language`; Gemini Live ส่ง `speechConfig.languageCode` BCP-47 `th-TH/en-US/zh-CN/vi-VN/id-ID`)
├── ระดับเสียง • ความสว่างจอ • พักเมื่อเงียบ (1/3/5/10/30 นาที/ไม่พัก)
├── จัดความจำอัตโนมัติ (Flash-Lite) เปิด/ปิด
├── ค้นหาเว็บ (Google Search) เปิด/ปิด   (ค่าเริ่มต้นปิด — key free tier ใช้ไม่ได้ ดู T048/T049)
├── ความจำ → ล้างความจำระยะยาว / ล้างประวัติบทสนทนา (มียืนยัน)
├── ปรับการแตะหน้าจอ (calibrate) • หมุนจอ 180° • "พื้นจอเป็นสีขาว? แตะเพื่อสลับสี"
├── ทดสอบ API key       (ผลขึ้นบนหน้าตา)
├── เริ่มบทสนทนาใหม่ • ข้อมูลระบบ • รีสตาร์ทเครื่อง
```

ตั้งค่าทั้งหมดจาก PC ได้ด้วย [[10-PC-Studio-App]]

**คีย์บอร์ด** (320×240, ปุ่ม 32×40 px): `abc/ABC` · `123/#+=` · `ก-ฝ` · `พ-ฮ` · `สระ` (สระบน/ล่าง/วรรณยุกต์แสดงบน "อ" สีจาง) · เว้นวรรค · ตกลง
⌫ ลบทีละตัวอักษร (code point), กดค้าง ⌫ = ลบทั้งหมด · ตัวนับไบต์มุมขวาบน (ไทย 1 ตัว = 3 ไบต์)

การตั้งค่าเก็บใน **NVS** (namespace `cfg`) — `include/secrets.h` ใช้เป็นค่าเริ่มต้นตอนบูตครั้งแรกเท่านั้น

> [!WARNING] API key ใน NVS ไม่ได้เข้ารหัส (flash encryption ปิดอยู่) ใครเข้าถึงบอร์ดอ่านได้ — ใช้ key ที่จำกัดโควตา

### Touch calibration
ทัช FT6336G ของบอร์ดแต่ละรุ่นอาจสลับ/กลับแกน — ตอนบูตครั้งแรกจะขึ้นหน้า **"แตะกลางวงกลม (1/3)"** ให้แตะ 3 จุด
(ซ้ายบน → ขวาบน → ซ้ายล่าง) ระบบคำนวณแกน การกลับด้าน และสเกลเอง แล้วเก็บใน NVS
ถ้าแตะเฟืองไม่ติด: **กดปุ่ม BOOT ค้าง 1.5 วินาที** = เปิดเมนูตั้งค่าเสมอ

---

## 3. Tools ของผู้ช่วยส่วนตัว (44 ฟังก์ชัน + Google Search ถ้าเปิด)

> v3.1: +5 tools ข้อมูลสดพร้อมการ์ดกราฟิก — `get_weather`, `get_oil_price`, `get_market_quote`, `convert_currency`, `get_news` → [[11-Data-Tools-and-Cards]]
> T143: + `market_sentiment` ในชุดการเงิน · `market_chart` + `view` (smc / signals) · `price_alert` + `condition` / `timeframe` (wiki 11)

> T142: + `market_chart` ในชุดการเงิน (กราฟแท่งเทียน + แนวรับ/แนวต้าน + correlation — wiki 11)

> v3.2: +14 tools พอร์ตจาก PersonalAIBot — `calculate`, `convert_units`, `get_world_time`, `get_location`, `search_knowledge`, `notes` + finance pack (`market_overview`, `market_analysis`, `market_scan`, `economic_calendar`, `position_size`, `price_alert`) (MT5 `mt5_account`/`mt5_trade` เคยมีใน v3.2–v3.3 — ถอดออกใน v3.4) → [[11-Data-Tools-and-Cards#2) Tools ที่พอร์ตจาก PersonalAIBot (`composeApp`)]]

| กลุ่ม | Tools |
|---|---|
| ความจำ | `save_memory`, `save_relation`, `recall_memory`, `forget_memory`, `recall_conversation` |
| เวลา | `set_timer` (นาที/วินาที), `set_reminder` (`YYYY-MM-DD HH:MM` / `HH:MM` / `tomorrow HH:MM`, repeat none/daily/weekdays/weekly), `list_reminders`, `cancel_reminder` |
| งาน (to-do) | `add_task` (priority 1-3, due), `list_tasks`, `update_task` (done/undone/delete/rename) |
| ผู้ช่วย | `about_me` (ตัวตน + ความสามารถทั้งหมด สร้างตอนเรียกจาก tools ที่ประกาศจริง — T096), `get_device_status`, `set_expression` (14 อารมณ์ของดวงตา), `configure_assistant`, `list_assistant_options` |
| อุปกรณ์ | `set_volume` / `set_brightness` (`level` หรือ `change` +/- เช่น "ลดเสียงลงหน่อย" = -10), `configure_device` (ความไวไมค์ / mic_change, sleep_minutes, clock_minutes, dim_brightness), `rest_screen` ("พักหน้าจอ" = นาฬิกาหรี่แสงทันทีหลังตอบ), `play_radio` (สถานี หรือ `music` = เพลงจาก SD card, T122) / `stop_radio` (วิทยุออนไลน์ → [[12-Internet-Radio]]), `mute_microphone` (ปิดได้อย่างเดียว — เปิดต้องกดปุ่ม 🎤 บนจอ; สถานะปิดไมค์จำข้ามการรีบูต `cfg/muted`), `control_led`, `go_to_sleep` · ~~`vehicle`~~ (ถอดออกทุกบอร์ดใน T271 — เดิม: หน้าปัดรถ ประกาศทุก session (T079): status (ค่าสด + สุขภาพรถ + ทริป + รหัสปัญหา) / scan (อ่านรหัสจากรถ, ตอบทีหลังแบบ web tool) / explain + code (ความหมายรหัส ไม่ต้องมีรถ) / clear_codes / open / close / set_source — T112 → [[16-Vehicle-Dash]]) · `navigate` (Google Maps บนมือถือ — ประกาศเฉพาะเมื่อจับคู่แอปมือถือแล้ว: go / stop / status / where; ระหว่างนำทาง AI พูดเตือนก่อนเลี้ยวเอง → [[18-Phone-Link-Navigation-Plan]]) |
| ในตัว | **Google Search** — ปิดเป็นค่าเริ่มต้น (ต้องมี key ที่มีสิทธิ์ Search); ถ้าปิด เรื่องล่าสุดใช้ `get_news(topic)` |

- **`about_me` — รู้จักตัวเองแบบไม่ต้องแก้มือ (T096):** ถูกเรียกเมื่อผู้ใช้ถาม "เป็นใคร / ทำอะไรได้บ้าง / แนะนำ-รีวิวตัวเอง / ทำ X ได้ไหม"
  (กติกาใน system prompt) · ผลสร้าง**ตอนเรียก**: รัน `addDeclarations()` อีกรอบพร้อมตัวเก็บ (`group()` เปิดหมวด, `declare()` ใส่ tool
  + ประโยคแรกของคำอธิบาย) → tool ใหม่ที่ประกาศในหมวดไหนก็โผล่ในหมวดนั้นเอง, หมวดที่ไม่มี tool (ไม่มีอุปกรณ์/มือถือ) ตัดทิ้ง ·
  `assistant` (ชื่อ/เสียง/นิสัย), `device` (เวอร์ชันเฟิร์มแวร์ — แทน "อัปเดตล่าสุด" ที่ต้องแก้มือแบบ `self_review.md` ของแอปมือถือ, ฮาร์ดแวร์, คำปลุก),
  `connected` (Google Search ที่ setup เสนอจริง, ชุดการเงิน, มือถือ, หน้าปัด, อุปกรณ์ที่ต่อ), `how_to_present` (โหมดเล่า 2–3 นาที ครบทุกหมวด
  พร้อมตัวอย่าง — ข้อยกเว้นของการตอบสั้น, ไม่อ่านชื่อ tool; T098) · รายการชั่วคราวสร้างใน PSRAM (T098)
  · ผล ~5 KB (ส่งเฉพาะตอนเรียก) · คำประกาศ +~200 ไบต์/เทิร์น · **เพิ่ม tool ใหม่:** ประกาศใต้ `group(...)` ที่เหมาะสมใน `AgentTools::addDeclarations` แค่นั้น
- คำอธิบาย tools เป็นภาษาอังกฤษแบบสั้น (≈6 KB JSON ≈ 1.6k tokens) เพราะถูกนับทุก turn
- **กล่องเครื่องมือ `use_tool` (T209, ES3C28P + ESP32-P4):** tool ที่ใช้ไม่บ่อยไม่ถูกประกาศทีละตัว แต่เป็น 1 บรรทัดในคำอธิบายของ `use_tool`
  รูปแบบ `name(arg, opt?, num#, pick=a|b): description` สร้างจากตาราง `Param` ชุดเดียวกับ `declare()` → ย้าย tool เข้า/ออกกล่อง = เปลี่ยน
  `declare(` เป็น `box(` คำเดียว (handler / งานเว็บเดิมทำงานเหมือนเดิม) · AI เรียก `use_tool {"name": "...", "args": "<JSON>"}` → บอร์ดแกะออก
  (`AgentTools::unbox`) แล้วส่งต่อแบบเรียกตรง (ในบอร์ด หรือ task webTools) และตอบกลับในชื่อ `use_tool` (งานเว็บจำ id ไว้ใน `_boxedToolIds`)
  · `args` รับได้ทั้ง JSON string, object, อาร์กิวเมนต์วางข้าง `name`, `{'a': 1}` และ `key=value, key: value`
  · เรียกผิด (args ผิด / ค่าไม่ถูก) ได้ `usage` = บรรทัดเต็ม **พร้อมคำอธิบายพารามิเตอร์** (ในรายการปกติตัดออกเพื่อประหยัด)
  · เรียก tool ที่ประกาศปกติผ่าน `use_tool` = error "call it directly" (กันกรณีพิเศษอย่าง `vehicle scan` ที่ตอบทีหลัง)
  · 3.8 Live: `use_tool` = `NON_BLOCKING` + `WHEN_IDLE` (อยู่ในรายการ background — tool ในกล่องอาจเป็นงานดึงเน็ต)
  · console `tools` / แท็บ 🧰 ของ Studio / `background_task` (P4) ได้ทุก tool เป็นคำประกาศเต็ม (`addDeclarations(..., expandBox = true)`, ติด `"boxed": true` —
  P4 ลบ field นี้ก่อนส่งให้โมเดลข้อความ) · `tool use_tool {...}` ใน console ทำงานเหมือน AI เรียก
  · about_me ยังเห็น tool ในกล่องในหมวดเดิม (`box()` เรียก `addAbility`)
  · **ในกล่องตอนนี้ (8 ตัว S3 / 7 ตัว P4):** `configure_assistant` `list_assistant_options` `configure_device` `control_led` (S3) `convert_units`
  `get_world_time` `get_location` `position_size` · คำประกาศ S3 (host test, Search เปิด): **18,074 → 16,471 ไบต์** (−1,603) — บรรทัดในกล่อง ~140 ไบต์/ตัว
  เทียบกับประกาศเต็ม ~420 ไบต์/ตัว → tool ใหม่ใส่กล่องได้ ~1 ใน 3 ของราคา
  · **T211 / T212:** + `market_signals` `day_trade` (S3) + `live_translate` `meeting_notes` (ทั้งสองบอร์ด) → **12 ตัว S3 / 9 ตัว P4** ·
  คำประกาศ S3 17,741 ไบต์ (ยังต่ำกว่า 18,074 ก่อนมีกล่อง; ประกาศเต็มทุกตัว = 21,798) · P4 (3.8 Live) ตอบ "พร้อมเป็นล่ามแล้ว"
  โดยไม่เรียก tool จนกว่า prompt จะบอกชัดว่า "เรียก use_tool live_translate ทุกครั้ง … ห้ามตอบว่าพร้อมแล้วโดยไม่เรียก"
  · **T214:** + `language_lesson` (ทั้งสองบอร์ด) → **13 ตัว S3 / 10 ตัว P4** · คำประกาศ S3 18,032 ไบต์ (ยังต่ำกว่า 18,074) ·
  3.1 Flash เรียกผ่านกล่องโดย**ไม่ใส่ `action`** บ่อย → handler เดาจาก argument ที่ส่งมา (สอนภาษา: [[11-Data-Tools-and-Cards#สอนภาษา — `language_lesson` 🧰 (T214, S3 + P4)]])
  · **ทดสอบบนบอร์ดจริง (2026-11-16):** S3 (gemini-3.1-flash-live) 5/5 เรียกผ่านกล่องถูก (แปลงหน่วย, เวลาโตเกียว, ตำแหน่ง, position size, ตัวเลือกนิสัย) ·
  P4 (gemini-3.8-live) 3/3 — ครั้งแรกส่ง args ไม่ใช่ JSON ต้องถามซ้ำ 1 รอบ → เพิ่มตัวอ่าน `key=value` · ไม่พูดชื่อ tool ออกเสียง ·
  ผู้ใช้สั่งด้วยเสียงบน S3: 3 tool ในประโยคเดียว ตอบถูกทั้ง 3 อย่าง
- **behavior ตามโมเดล:** 3.8 Live = `BLOCKING` (ยกเว้น `set_expression` = `NON_BLOCKING` + `scheduling: SILENT` — field ของ FunctionResponse ข้าง `response`, ใส่ใน `response` แล้วโมเดลพูดซ้ำ 2 รอบ T071), 3.8 Extended Thinking = `NON_BLOCKING` ทั้งหมด (BLOCKING = hard error), 3.1 Flash Live = ไม่ใส่ field
- **การแจ้งเตือน:** ถึงเวลา → เสียงกริ๊ง 2 โน้ตทุก 2.5 วิ (สูงสุด 30 วิ หรือจนแตะจอ), ตาตกใจ, ข้อความบนจอ และส่ง `clientContent` "[แจ้งเตือนจากระบบ] ..." ให้ผู้ช่วยพูดบอก; ถ้ากำลังพักจะตื่นเอง
- ไฟล์: `agent/reminders.json`, `agent/tasks.json` (เขียนแบบ atomic ผ่าน `.tmp`)
- **หน้าการแจ้งเตือน (T141):** มี reminder / timer / แจ้งเตือนราคา อย่างน้อย 1 รายการ → **กระดิ่งสีทอง** ข้างไอคอน Wi-Fi บนหน้าดวงตา → แตะ = รายการทั้งหมด
  (เตือนความจำ: วัน + เวลา · ตัวจับเวลา: นับถอยหลัง · ราคา: "ขึ้นถึง/ลงถึง ...") → แตะรายการ = รายละเอียด: เตือนความจำแก้ **ข้อความ** (คีย์บอร์ด) / **วัน**
  (14 วันข้างหน้า) / **เวลา** (ชั่วโมง → นาทีทีละ 5) / **ทำซ้ำ** (ครั้งเดียว / ทุกวัน / วันทำงาน / ทุกสัปดาห์) · ราคา: แก้ **ราคาเป้าหมาย** (ทิศเดิม) · ทุกแบบ **ลบ** (ยืนยันก่อน)
  · เปิดจากเมนู ⚙ → ความจำ & ประวัติ → "การแจ้งเตือน" หรือ console `ui open alerts` ก็ได้
  · ทำงานยังไง: UI ไม่แตะ scheduler / `alerts.json` ตรงๆ — agent เผยแพร่สำเนา (`uiAlerts`, version) ทุก 1 วิเมื่อมีการเปลี่ยน และรับการแก้จากคิว
  (`uiAlertEdit` → `applyAlertEdits` ใน agent task) · `alerts.json` มี mutex (`AlertsLock`) เพราะ task เว็บ (tool + ตรวจราคาทุก 2 นาที) กับ agent ใช้ร่วมกัน —
  ไม่ถือ lock ระหว่างเรียก TradingView · `Scheduler::update()` (host tested) · ผล `set_reminder` บอกโมเดลว่าผู้ใช้ดู/แก้ได้ที่กระดิ่ง

---

## 4. โมเดลและงบโทเคน (65k TPM)

| โมเดล | ใช้ทำอะไร | ลิมิตของบัญชี |
|---|---|---|
| `gemini-4-live` (ค่าเริ่มต้นตั้งแต่ T272; ไม่ส่ง `thinkingConfig` = MINIMAL) · `gemini-4-live` + `thinkingLevel` low/medium/high (Thinking: tool NON_BLOCKING ทุกตัว ไม่มี scheduling) | สนทนาเสียง | ดูโควตาของ key ใน AI Studio |
| `gemini-3.8-live` (ค่าเริ่มต้นก่อน T272) | สนทนาเสียง / สำรองลำดับแรกของ 4 Live | ∞ RPM • 65k TPM • ∞ RPD |
| `gemini-3.8-live-extended-thinking` | คิดลึก / **สำรองลำดับสุดท้าย** (T144: เป็นสำรองแล้ว toolCall มาช้า 60+ วิหรือไม่มา — ปัญหาฝั่ง Google, T108) | เหมือนกัน |
| `gemini-3.1-flash-live-preview` | สำรองลำดับแรก (T144) | เหมือนกัน |
| `gemini-3.5-flash-lite` → `gemini-3.1-flash-lite` | จัดระเบียบความจำเบื้องหลัง | 15 RPM • 250k TPM • 500 RPD |

Live API **คิดโทเคนของบริบททั้งหมดซ้ำทุก turn** และ 3.8 มี proactive audio (นับตลอดเวลาที่ฟัง) จึงทำ:
1. **contextWindowCompression** `triggerTokens 13000` → `slidingWindow.targetTokens 10000` (T111: setup ~7.6k token หลัง T110 — target 8000 บีบเหลือ 7,910 แล้ว**ตัดคำถามล่าสุดทิ้ง** AI ตอบผลค่าเงินด้วย "สวัสดีค่ะบอส" · ต้องเหลือ ~2.4k ให้บทสนทนา · turn ที่ tool แบบ BLOCKING ตอบในตัวนับ context **2 เท่า**, tool เบื้องหลังเป็น 2 turn (รับคำ + คำตอบ)) · log `[Gemini] usage: context N + reply M tokens` ทุก turn (+ `(tool round trip: context counted twice)` เฉพาะ BLOCKING)
2. **Local VAD (hybrid)**: ส่งเสียงเฉพาะตอนพูดจริง (เกณฑ์ noise floor ×2.5, ขั้นต่ำ RMS 0.004, pre-roll 600 ms, hangover 1.5 s) + `audioStreamEnd` เมื่อหยุดพูด
   · ฟังต่อเนื่อง 6 วิหลัง AI พูดจบ · AGC ยกเสียงเบา (≤ ×6) · server VAD start HIGH / end LOW · log `[Mic]` ทุกประโยค ([[07-Troubleshooting-Log#T036 ไอคอนไมค์ขึ้นแต่ AI เงียบ - 3.8 Live ไม่ค่อยตอบ]])
3. **Auto-sleep** หลังเงียบ N นาที: ปิด session (ไม่เสียโทเคน) — ปลุกด้วยการ**พูด** (4 chunk ติดกัน) หรือแตะจอ; เสียงที่พูดตอนปลุก (≤2 s) ถูกส่งต่อหลังเชื่อมต่อใหม่
4. ส่วนบุคคลใน system prompt จำกัด (core memory ≤1.5 KB, บทสนทนาเก่า ≤6 turns/1.2 KB)
5. แสดง **โทเคน/นาที** (จาก `usageMetadata`) ในหน้าข้อมูลระบบ

---

## 5. Auto fallback ของโมเดล

`src/ai/ModelFallback.*` — ถ้าโมเดลที่ใช้อยู่มีปัญหา จะพักโมเดลนั้น (cool-down) แล้วสลับไปตัวถัดไปอัตโนมัติ และกลับมาใช้ตัวที่เลือกไว้เมื่อพ้น cool-down

| สาเหตุ (จาก close code/reason หรือ HTTP status) | Cool-down |
|---|---|
| Quota / RESOURCE_EXHAUSTED / 429 | 10 → 20 → 40 นาที ... สูงสุด 2 ชม. |
| Unavailable / overloaded / internal / 5xx / 1011 / 1007 | 5 นาที |
| Not found / not supported / 404 / 1008 | 24 ชม. |
| หลุดก่อน `setupComplete` ติดกัน 3 ครั้ง / ไม่ตอบ setup ใน 15 วิ | 2 นาที |
| **API key ผิด / permission** | **ไม่สลับ** — แจ้ง "API key ใช้ไม่ได้" |

ลำดับการตัดสินใจเมื่อเซสชัน Live ถูกปิด (v3.1):

```
close frame ──► classifyClose()
   Auth ─────────────► หยุด + "API key ใช้ไม่ได้" (แตะจอ = ลองใหม่)
   SessionExpired (1008 session not found/expired/already connected) ─► ทิ้ง resume handle แล้วเริ่ม session ใหม่ (โมเดลเดิม)   [T034, T111]
   Quota และ setup มี googleSearch ─► ลองโมเดลเดิมใหม่โดยไม่มี Search ทันที   [T028, T045, T048]
        session ไม่มี Search ใช้ได้ ─► Search เป็นต้นเหตุ ─► ปิด 6 → 12 → 24 → 48 ชม. (ล้มติดกัน)
                                     จำข้ามรีบูต (NVS "rt": srchoff, srchn) + "Google Search ใช้ไม่ได้ (โควตา)"
        ไม่มี Search ก็ quota ─► ไม่ใช่ Search (session ค้างจากรีบูต / โควตาโมเดล) ─► Search ยังเปิด
        session ที่มี Search ใช้ได้ ─► ล้างตัวนับ
   อื่นๆ ─► cool-down โมเดลนั้น ─► ยังมีโมเดลว่าง? ─ ใช่ ─► สลับ + "สลับไปใช้ …"
                                              └ ไม่ ─► หยุดพัก (hold) จนโมเดลแรกพ้น cool-down     [T027]
                                                       จอ: "โควตา API key หมดทุกโมเดล • ลองใหม่ HH:MM หรือแตะจอ"
```

- Live: เลือกโมเดลใหม่ตอนสร้าง setup ทุกครั้ง (handle ของ session resumption ผูกกับโมเดล จึงเริ่ม session ใหม่เมื่อสลับ) — จอแสดง "สลับไปใช้ …"
- cool-down **ไม่ถูกย่อ** ด้วยความผิดพลาดที่เบากว่า และ disconnect ที่ตามหลัง close frame ไม่ถูกนับซ้ำ
- Text: ถ้า 3.5 Flash-Lite ล้ม จะลอง 3.1 Flash-Lite ในรอบถัดไป (เว้น 30 วิ)
- เปลี่ยน API key = ล้าง cool-down ทั้งหมด
- ทดสอบใน `host_tests` (`model_fallback`, `model_fallback_key_wide_quota`)

### ทดสอบ API key บนเครื่อง (`apitest` / เมนู "ทดสอบ API key" / PC app)

ใช้ key ที่เก็บในบอร์ด เรียก REST: `GET models/{id}` ทั้ง 5 โมเดล + `generateContent` 1 โทเคน → รายงาน HTTP status,
ข้อความ error และ **QuotaFailure** (quotaId, limit, model) ซึ่ง close reason ของ WebSocket ถูกตัดไป (123 ไบต์)
ผลสรุปขึ้นจอ เช่น "API key ใช้ได้ • เห็นโมเดล 5/5 • เรียก Flash-Lite ได้"

---

## 6. จัดระเบียบความจำเบื้องหลัง (Flash-Lite)

หลังบทสนทนาเงียบ ≥45 วิ และมี ≥4 turn ใหม่ → ส่ง turn ล่าสุด + core memory ไปที่ Flash-Lite (structured output JSON `facts[]`, `relations[]`) → `MemoryStore` รวมข้อความซ้ำเอง
จำกัด 1 ครั้ง/5 นาที, ≤150 ครั้ง/วัน (ต่ำกว่า 500 RPD), ทำงานใน task `textModel` (HTTPS + TLS verified) ไม่บล็อกเสียง
ปิดได้ในเมนู "จัดความจำอัตโนมัติ"

---

## 7. Serial console (สำหรับทดสอบ)

```
set ssid <ชื่อ> | set pass <รหัส> | set key <API key> | set agent <ชื่อ> | set user <ชื่อ>
set profile maprang | set voice Puck | set personality cute | set gender male | set eye pink
set model 0-2 | set thinking 0-2 | set textmodel 0-1 | set volume 0-100 | set brightness 5-100
set sleep <นาที> | set rotation 1|3 | set invert 0|1 | set search 0|1 | set consolidate 0|1
tool set_timer {"seconds":30,"label":"ทดสอบ"} | tool list_tasks {}        → TOOL <name> <json>
ask <ข้อความ>   (พิมพ์คุยกับ AI)  | mute | retry | new | memclear facts|history
expr love | sleep | wake | time <unix-epoch> | reboot
ui open menu|wifi|apikey|agent|user|profile|voice|info|calibrate | ui tap x y | ui type ข้อความ | screenshot
PC app: config | options | tools | diag | wifiscan | apitest              → <TAG> <json> หนึ่งบรรทัด
วินิจฉัย: keymode query|header | setupmode full|nosearch|min|searchonly   (ไม่บันทึกถาวร; searchonly = โมเดล + Search เท่านั้น → log [Diag])
          trace [on|off]   (ทุกข้อความรับ/ส่งกับ Live API เป็นบรรทัด [Trace] — ก้อนเสียงแค่นับ; ไม่บันทึกถาวร)
```

`config` ไม่พิมพ์ API key / รหัส Wi-Fi — มีแค่ `keySet`, `keyLen`, `keyHint` (3 ตัวแรก…4 ตัวท้าย) ไว้ตรวจว่าใส่ key ถูกตัว
ดู PC app ที่ [[10-PC-Studio-App]]
