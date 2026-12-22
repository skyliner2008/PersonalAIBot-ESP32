---
tags: [troubleshooting, debug, issues, solutions]
created: 2026-10-14
status: active
---

# 🔧 Troubleshooting Log

> **Related:** [[00-Home-Dashboard]] | [[01-Hardware-ES3C28P-Pinout]] | [[02-Installation-and-Setup]]

This page documents common issues encountered during development and their solutions. Add new entries at the top with the date.

---

## Issue Index

| # | Issue | Category | Status |
|---|-------|----------|--------|
| T278 | [[#T278 แชร์ซอร์ส ESP32-S3 ที่ repo แยก — host tests อ่านไฟล์ของชิปอื่น]] | GitHub / host tests / เอกสาร | ✅ `tools/push_code_repo.py` (2026-12-13) |
| T276 | [[#T276 ESP32-S31 ไม่รับคำสั่งหลังสแกน (Flasher "บอร์ดไม่รับคำสั่ง") + แฟลชไม่ผ่าน]] | USB Serial/JTAG / ESP32-S31 / Arduino 4.0 / Flasher | ✅ แก้เฟิร์มแวร์ + ทดสอบบน COM11 · ผู้ใช้ยืนยันใน Flasher: เจอบอร์ดปกติ (2026-12-08) · แฟลชผ่าน `tools/esptool_s31_push.py` |
| T275 | [[#T275 ธีมหน้าหลัก ESP32-S31 ใหม่ 5 แบบ — วงแหวนรอบนอกเป็นนาฬิกา]] | UI / ESP32-S31 / ประสิทธิภาพ | ✅ แฟลช + จับภาพบนบอร์ดจริงครบ 5 ธีม (COM11) — รอผู้ใช้ดูด้วยตา |
| T273 | [[#T273 บอร์ด Guition JC3636F118C (ESP32-S31) — ซอร์สเดียวกันบน Arduino 4.0 / IDF 6.1]] | บอร์ดใหม่ / ESP32-S31 / Arduino 4.0 / IDF 6.1 / mbedTLS 4 / Bluetooth A2DP | 🔄 **รันบนบอร์ดจริงแล้ว** (DMA ของ LovyanGFX ค้างบน S31 → FIFO 80 MHz; หน้าหลัก HUD จอกลม 360×360 ~16 fps; Wi-Fi 6 อัปโหลดช้า → b/g/n; knob อ่านด้วย timer + debounce; หูฟัง BT A2DP: คิวใหม่ไม่ตัดเสียง + AVRCP volume — รอผู้ใช้ฟัง) · build ✓ (`firmware-s31/`, core แยก) — mbedTLS 4 → `CryptoCompat.h` (PSA), `i2s_port_t` หาย, esp-dsp `_ae32` มีแค่ Xtensa, ไม่มี ESP-SR (ไม่มีคำปลุก) · S3 ยัง build ผ่าน · แก้ Watcher อ่าน `srcOf` เลยตาราง · ยังไม่ได้ลองบนบอร์ดจริง |
| T272 | [[#T272 ตรวจความถูกต้องการเปลี่ยนโมเดลหลัก Gemini 3.8 Live → Gemini 4 Live]] | Live API / models | ✅ ตรงเอกสาร Gemini 4 Live ครบ 4 ข้อ (thinkingLevel ไม่มี thinkingBudget/XHIGH · Thinking = NON_BLOCKING ไม่มี scheduling + interactionStatus · ไม่ส่ง proactivity · ไม่ส่ง affective dialog) ทั้ง 4 เฟิร์มแวร์ + Android · ทดสอบจริงบน P4 `COM5` ทั้ง 4 Live และ 4 Live Thinking ผ่าน · แก้: ค่าเริ่มต้นเครื่องใหม่ = 4 Live, เมนู AI แสดง "3.1 Flash" ผิด (S3 + P4), log proactive audio, คอมเมนต์ · **โหมดแปล 4 Live Translate:** โมเดล/ไม่มี tool/ไม่แก้กลางเซสชันถูกต้อง, แก้ S3-mini + C3-mini ส่งแจ้งเตือนเป็นข้อความเข้าเซสชันแปล, เพิ่ม `systemInstruction` (คงชื่อแบรนด์/ศัพท์, สุภาพ, ค่ะ/ครับ) — setup ผ่านบน P4 ทั้งสองทิศ และแปลเสียงจริง th→ja ได้ · **พอร์ต T247 / T251 ลง P4** (คำสั่งหยุดเพิ่ม, "หยุดแป๊บ", เปิดแปลเมื่อผู้ช่วยพูดว่าเปิดแล้ว) ทดสอบผ่าน · env `esp32p4-r3-zigbee` เคยเกินช่อง 21 KB (ตั้งแต่ T270) → root CA เป็น `inline` ชุดเดียว: 6,549,328 B เหลือ 4,272 B (ลด 25,440 B) · host 4,545 ผ่าน + build `esp32s3` / `esp32p4-r3` / S3-mini / C3-mini ผ่าน |
| T271 | [[#T271 ถอด Smart Gauge (หน้าปัดรถ) ออกจากทุกบอร์ด + เก็บซอร์สไว้ใน branch `smart-gauge`]] | หน้าปัดรถ / ทุกบอร์ด / build config | ✅ ลบ `src/vehicle/`, `DashScreen`, tool `vehicle`, console `dash`/`obdlog`, env `esp32s3-ble`, `tools/obd_log.py` + host tests หน้าปัด (33 ไฟล์) · ซอร์สเดิม: branch `smart-gauge` (v4.9.35) · host tests 4,532 ✓ · ES3C28P −126 KB · แฟลช + ทดสอบบน ES3C28P (COM3) ✓ · release v4.9.36 |
| T269 | [[#T269 โหมดแปลภาษา (Gemini 4 Live Translate) แปลประโยคเก่าซ้ำ + เสียงเปลี่ยนชาย/หญิงไปมา]] | Live Translate / Gemini 4 / P4+S3+mini+Android | ✅ พบต้นเหตุทั้งสองอาการร่วมกัน: (1) `models/gemini-4-live-translate` เมื่อไม่ใส่ `speechConfig` จะใช้ instant voice replication ซึ่งเก็บคลิปเสียงก่อนหน้าเป็น reference แล้วหลอนนำประโยคเก่ามาแปลซ้ำเมื่อเจอเสียงรบกวน/ช่วงเงียบ และ `audioStreamEnd` ยิ่งกระตุ้นให้ซ้ำ/ค้าง (7/10 รอบ) · (2) `3.5-live-translate-preview` ไม่รองรับล็อกเสียง ทำให้เสียงเปลี่ยนชาย/หญิง/สำเนียงไปมาตามเสียงไมค์ → **แก้:** ใช้ `models/gemini-4-live-translate` พร้อมล็อกเสียงพรีเซ็ต (`speechConfig.voiceConfig.prebuiltVoiceConfig.voiceName` = เสียงผู้ช่วยที่ตั้งไว้ เช่น `Aoede`/`Charon` — ปิด voice replication) + ไม่ส่ง `audioStreamEnd` ให้รุ่น 4 (คง `audioStreamEnd` ไว้เฉพาะประชุม/ฝึกออกเสียง และ fallback 3.5 โดยต้องมีเสียงพูด `>= 3` ก้อน) → ทดสอบ A/B 8 รอบ: **หลอนซ้ำ 0/8, เสียงนิ่งตลอด (`Aoede 171–193 Hz`, `Charon 122–139 Hz`)** · ครบ 4 สายเฟิร์มแวร์ + แอป Android · host tests 4,902 + Android 709 + build 4 เฟิร์มแวร์ + แฟลชทดสอบจริงบน `COM5` ผ่าน |
| T268 | [[#T268 ESP32-P4 (rev v3.2 / ECO7) อัปเดตผ่าน ESP32-AI-Flasher ไม่ได้ — แจ้ง "ไม่พบตารางพาร์ติชัน"]] | Flasher / ESP32-P4 / ROM | ✅ แก้ครบทั้ง 3 ตัว (`.exe` 2.6.1, `.apk` 2.5.1 / แอปใหญ่ 2.2.10, `esp_flash.py`) เพิ่ม `PowerOnFlash()` ก่อน `SPI_ATTACH` / `ReadJedec` · tests C# 59 + Android `:esp32` + Python 16 ผ่าน · **ทดสอบจริงบน `COM5` (`ESP32-P4 rev v3.2`):** อ่าน `app0 = 6,553,600 B (0x640000)` และ `JEDEC 0x184068 (16 MB Boya)` ผ่านครบ |
| T267 | [[#T267 Xmini-C3 ส่ง setup ล้มเหลววนซ้ำ (`transport_poll_write(0)` / RAM 2 KB) + บอร์ดที่อัปเดตไม่รู้จัก tool SMC]] | Xmini-C3 / RAM / tools | ✅ แฟลช + ทดสอบจริงบน `COM6` (`Xmini-C3`) + `COM3` (`ES3C28P`) · host tests 4,902 ผ่าน · release v4.9.33 |
| T266 | [[#T266 เพิ่มโมเดล Gemini 4 Live และ Gemini 4 Live Translate ครบทุกเฟิร์มแวร์ (S3 + P4 + S3-mini + C3-mini)]] | Live API / models / translate | ✅ build ผ่านครบ 4 สายเฟิร์มแวร์ (`src/`, `firmware-p4/`, `firmware-s3-mini/`, `firmware-c3-mini/`) · host tests **4,902 checks, 0 failures** · แฟลช + ทดสอบจริงกับ Google API บน `COM6` (`Xmini-C3`) และ `COM9` (`WS154`): `APITEST` HTTP 200 ทั้ง `gemini-4-live` และ `gemini-4-live-translate`, `ask` + `calculate` ผ่าน (0 กระตุก), `gemini-4-live` Thinking ผ่าน, `models/gemini-4-live-translate` + `live swap` + `live stop` ผ่านทั้งสองบอร์ด · **Android Personal AI Bot (`tools/mobile_app/`):** อัปเกรดเป็น `gemini-4-live` + `gemini-4-live-translate` (tests `composeApp` 709 + `esp32` 116 ผ่านทั้งหมด, build `PersonalAIBot-Mobile.apk` ✓) |
| T265 | [[#T265 Spotpear 1.54 (sp154): แสดงไอคอนสถานะตลอดตอนตื่น + % แบตบนจอ 240×240 + แก้ OTA ล้มเหลวกลางคัน]] | UI / battery / OTA | ✅ แฟลช + วัดจริงบน COM10 (`sp154`): ภาพหน้าจอไอคอน 4 มุม + `%` แบตชัดทั้ง WaveOrb/Eyes, แบตชาร์จไต่ 4%→13% ปกติ, `ota check` ผ่าน 3/3 รอบแรกไม่ตัด 32 KB + `ota fetch` 4.93 MB ผ่านครบ 100% · host tests 4,893 ✓ |
| T264 | [[#T264 ประหยัดแบตเตอรี่ทุกเฟิร์มแวร์โดยไม่ขัดขวางแจ้งเตือน (Wi-Fi Modem Sleep + CPU Scaling + PA Auto-Off + ปิดจอ dimlevel 0)]] | power / battery | ✅ S3 + P4 + S3-mini + C3-mini build ผ่านครบ 13 env · host tests 4,893 ✓ · แฟลช + วัดจริง 4 บอร์ด: COM3 (ES3C28P), COM10 (Spotpear 1.54), COM9 (Waveshare 1.54), COM5 (ESP32-P4 Zigbee) ผ่านครบ |
| T263 | [[#T263 ES3C35P ลูกค้า: ทัชไม่ทำงาน + สแกนบอกว่าไม่ใช่ ES3C35P]] | touch / scan | 🔄 ตัวอ่านทัชตาม xiaozhi + คำสั่ง `touch` · สแกนปลดบัสค้าง (tests ผ่าน) · ยังไม่ได้ลองบนบอร์ดลูกค้า |
| T262 | [[#T262 Flasher: สำรอง flash (stub) — attach ตอน stub รันล้ม]] | apps / flash | ✅ บอร์ดจริง (Waveshare 1.54) 16 MB ตรงกับ esptool · ยังไม่ได้กดในแอปจริง |
| T261 | [[#T261 Flasher: รายงานสแกนไม่ขึ้นชื่อบอร์ด (Waveshare / Spotpear 1.54)]] | apps / scan | ✅ unit tests อ่านชื่อจากซอร์สเฟิร์มแวร์ทุกรุ่น · ยังไม่ได้สแกนบอร์ดจริงด้วยแอปใหม่ |
| T259 / T260 | [[#T259 / T260 บอร์ดกล้อง xiaozhi สองรุ่นของลูกค้า]] | boards / Flasher | 🔄 build 8 env + host 4,893 / .exe 53 / Android 112 / esp_flash 16 ผ่าน · ยังไม่ได้ลองบนบอร์ดจริง (บอร์ดของลูกค้า) |
| T258 | [[#T258 AI พูด "ล่าม" เป็น "ลาม" ทุกบอร์ด]] | Live / prompt / UI | ✅ ตัวสะกดถูกอยู่แล้ว (ล + ่ + า + ม) → สิ่งที่ AI อ่านใช้ "โหมดแปลภาษา" แทน · S3 + P4 · ✅ P4 + ws154 (`ask` จาก console): เปิด / ออก / ถามชื่อโหมด → "โหมดแปลภาษา" ทุกครั้ง แม้ขอด้วยคำว่า "ล่าม" · host tests 4,893 ✓ |
| T257 | [[#T257 ล่าม: กดสลับทิศหลายครั้งแล้วพูดผิดภาษา / ประโยคเดิมวนซ้ำ]] | Live / interpreter | ✅ ES3C28P console: กดรัว 5 ครั้ง = restart ครั้งเดียว ทิศถูก, ไมค์กลับมาหลังพร้อม · host tests 4,893 ✓ · ✅ ผู้ใช้ลองพูดจริง + กดสลับหลายครั้ง: ใช้ได้ (2026-12-01) · ✅ P4 บนบอร์ด (env zigbee, console): กดรัว 5 = restart 1 ครั้ง ทิ้ง 5 ข้อความของทิศเก่า · env zigbee เกิน 160 B → ตัดสำเนา root CA |
| T256 | [[#T256 Flasher: ทดสอบรหัสได้ต่อเมื่อบันทึกลงบอร์ดแล้ว + คำอธิบาย Smart Life รก]] | apps / UX / Tuya / Gemini | ✅ tests C# 52 + Kotlin 7 · cloud จริงด้วยรหัสปลอม ✓ · ⚠ ยังไม่ได้กดหน้าจอแอปจริง |
| T255 | [[#T255 sp154 ไม่มีเมนูอัปเดตเฟิร์มแวร์ + smart_home บน Xmini-C3 ต่อ Tuya ไม่ได้ตอน session เปิด]] | UI / OTA / tools / Tuya / RAM | ✅ sp154 ติดตั้ง v4.9.25 ผ่านรายการใหม่ ✓ · C3 รหัสปลอม: list ตอน session เปิด, AI เรียกเอง, รีบูต, clear ✓ · รหัสจริงยังไม่ได้ลอง |
| T254 | [[#T254 smart_home บน S3: บอร์ดรีเซ็ตตอนเรียก Tuya ครั้งแรก (อ่าน NVS จาก stack ใน PSRAM) + ช่อง app เหลือ 736 B]] | tools / Tuya / PSRAM / size | ✅ ES3C28P + ws154 รหัสปลอม: list / status / reboot / clear ✓ · รหัสจริงยังไม่ได้ลองบน S3 |
| T253 | [[#T253 smart_home (Tuya Cloud): env zigbee ล้นช่อง app + error ซ้ำ + error เก่าค้าง]] | build / size / tools / Tuya | ✅ บัญชีจริง (Singapore): list + เปิด/ปิดช่อง 2 ของสวิตช์จริง ทั้ง tool ตรงและผ่าน AI ✓ · host tests 4,893 (ลายเซ็นตรงตัวอย่าง Tuya) · บอร์ด: รหัสปลอม → ต่อ cloud / อ่าน error ได้, ประกาศ / ถอด tool ✓ · env zigbee เหลือ 160 B · ⚠ ยังไม่ได้ลองบัญชีจริง |
| T252 | [[#T252 tool zigbee: สอง task อ่านคิว event เดียวกัน + ชื่อไทยไม่พอใน C6 + เซนเซอร์ที่หลับอ่านไม่ได้]] | tools / Zigbee / threads | 🔄 host tests 4,873 · บอร์ด: AI pair / stop_pair / list / rename ชื่อไทย / read · พูดเองเมื่อมีอุปกรณ์ใหม่ (จำลอง) / หมดเวลา / น้ำรั่ว (จำลอง) · ⚠ ยังไม่ได้ลองอุปกรณ์จริง |
| T251 | [[#T251 AI บอกว่าเปิดโหมดแปลแล้ว แต่ไม่ได้เรียก live_translate]] | Live / tools | ✅ host tests 4,792 · บอร์ด `live said`: คำอ้าง → ล่ามเปิด, คำออก / 10 วิ หลังจบ → ไม่เปิด · ⚠ P4 ยังไม่ได้แก้ |
| T250 | [[#T250 Spotpear 1.54: กด BOOT 2 ครั้งที่หน้าหลัก = เปิดหน้าต่างตั้งค่า]] | keys / UI | ✅ console `keys press` บนบอร์ด: กด 2 → หน้าต่างตั้งค่า, กด 1 → ปลุก · host tests 4,773 · ✅ ผู้ใช้กดปุ่มจริงแล้ว ใช้ได้ |
| T249 | [[#T249 Zigbee บน C6 ไม่ต่อสาย: เฟิร์มแวร์ C6 ใหญ่เกินช่อง app ของบอร์ด]] | build / Zigbee / C6 / coex | 🔄 บอร์ด: ช่อง C6 1536 KB → ปิด BT · สร้างเครือข่ายได้ (HIGH เฉพาะ formation 1.4 วิ) · กลับเครือข่ายเดิมหลังรีบูต · AI 5/5 ขณะเปิดรับ (ค่าเริ่ม) · ⚠ ยังไม่ได้จับคู่อุปกรณ์จริง |
| T248 | [[#T248 AI ไม่รู้ว่าจออยู่หน้าไหน + หน้าต่างตั้งค่าปุ่มเดียว + AI แก้การตั้งค่าได้ทุกส่วน]] | tools / UI | ✅ console บนบอร์ด: screen status / open / close, settings get / set / ปฏิเสธ · host tests 4,773 · ✅ ผู้ใช้กดปุ่มในหน้าต่างตั้งค่าจริงแล้ว ใช้ได้ |
| T247 | [[#T247 Spotpear 1.54: ล่ามสั่ง "หยุดแปล" ไม่ได้ ปุ่ม BOOT ปิดแค่หน้าต่าง + วิทยุปลุก AI เอง]] | Live / keys / wake | ✅ `live heard` บนบอร์ด: "หยุดแป๊บ" / "ปิดโหมดแล้วไปภาษา" หยุดได้ · host tests 4,759 · ⚠ ปุ่ม 1 / 2 ครั้งยังไม่ได้กดจริง |
| T246 | [[#T246 Spotpear 1.54: ระดับเสียง 20 % แทบไม่ได้ยิน 70–100 % ดังเท่ากัน]] | audio / volume | ✅ วัด gain บนบอร์ด: 100 / 70 / 50 / 20 % = 0 / −4.0 / −7.8 / −18.1 dB · ⚠ เพดานลำโพงวัดด้วยไมค์บอร์ดไม่ได้ — รอผู้ใช้ฟัง 100 % |
| T245 | [[#T245 Spotpear 1.54: เปิดวิทยุแล้วผู้ช่วยไม่รับคำสั่ง คำปลุกไม่ทำงาน]] | audio / radio | ✅ วัดบนบอร์ด: ปลุกแล้ววิทยุเงียบ ไมค์ 0.93 → 0.014, ฟัง 10 วิ · รอผู้ใช้ลองพูดสั่งจริง · คำปลุกขณะวิทยุดัง = ฮาร์ดแวร์ไม่ไหว |
| T244 | [[#T244 เพิ่มบอร์ด Spotpear 1.54 muma: สแกนแล้ว Flasher ไม่รู้จัก]] | board / Flasher | 🔄 แฟลชบอร์ดจริงแล้ว: บูต, ES8311, ไมค์, แบต ถูก · **ผู้ใช้: จอขึ้น สีปกติ, ปุ่ม BOOT ตามที่ออกแบบ, ปุ่มเปิดเครื่อง = สวิตช์ไฟฮาร์ดแวร์** · ไม่มีทัช (ตรงกับ xiaozhi) · SD 0x107 · ลำโพงยังไม่ได้ลอง · Flasher .exe 2.3.1 (48 tests) / .apk 2.2.2 / Studio |
| T243 | [[#T243 Zigbee บน P4: build Zigbee stack 2.x เข้า Arduino (9 รอบ)]] | build / Zigbee | 🔄 ลงบอร์ดแล้ว: P4 Zigbee (6.8 MB, ช่อง app เดียว, ตรึง component เท่าสต็อก → Wi-Fi กลับมา) + C6 Wi-Fi + RCP (tool `wifi off` กัน P4 panic) · รอจัมเปอร์ JP1 ทดสอบ RCP |
| T242 | [[#T242 จอหรี่เองในหน้าโหมดล่าม จดประชุม และหน้าอื่นๆ]] | UI / power save | ✅ ES3C28P: หน้าหลักหรี่, หน้าจดประชุมไม่หรี่ (log มีเวลา) · P4 / s3-mini / c3-mini build |
| T241 | [[#T241 บันทึกประชุมซ้ำซ้อน ยาวติดกัน ดูบนจอไม่ได้ AI ลบไม่ได้ + ซับโหมดล่ามติดกัน]] | Live modes / UI | ✅ host tests 4,749 ผ่าน · ES3C28P: จด (`live heard`) → ไฟล์ 3 ย่อหน้าไม่ซ้ำ, หน้ารายการ / ข้อความ / ลบจากจอ, AI ลบ (ภาพหน้าจอ) · P4 build · ⚠ ยังไม่ได้ทดสอบด้วยเสียงพูดจริง |
| T240 | [[#T240 แอป Android สแกน / แฟลช S3 / C3 ไม่ได้ — คำตอบของชุดคำสั่งหายบน USB ของมือถือ]] | Flasher (Android) | ✅ .apk 2.2.1 / แอปใหญ่ 2.2.4 / .exe 2.3.0 · unit tests 103 + .exe 47 ผ่าน · สแกนทีละคำสั่งบน Xmini-C3 + ES3C28P จริง (bridge) · ⚠ ยังไม่ได้ลองบนมือถือจริง |
| T239 | [[#T239 แอป Android ไม่มีปุ่มสแกนบอร์ด — ทำให้เหมือน ESP32-AI-Flasher.exe]] | Flasher (Android) | ✅ .apk 2.2.0 / แอปใหญ่ 2.2.3 · unit tests 100 ผ่าน · สแกน + อัปเดตผ่านโค้ดของแอปบน ES3C28P จริง, สแกน P4 จริง (จาก PC ผ่าน TCP bridge) · ⚠ ยังไม่ได้ลองบนมือถือ / ชิป CH340 / CP210x จริง |
| T238 | [[#T238 โหมดล่าม เสียงคำแปลขาดๆ หายๆ พูดประโยคเก่าซ้ำ สั่งหยุดแปลไม่ได้ + หน้าจอโหมดภาษา]] | Live Translate / UI | ✅ S3 ทุกรุ่น + P4 (build + tests + ปุ่ม/console บน ES3C28P) · ทดสอบเสียงจากลำโพง PC แล้ว · ต้นเหตุกระตุกเป็นพักๆ = USB serial ค้าง 400 ms/บรรทัดเมื่อไม่มีใครอ่านพอร์ต (แก้ทุกบอร์ด) · ช้าบน hotspot = TCP window 5.7 KB → ทดลอง `firmware-s3-tcp/` · ผู้ใช้ลองแล้ว "แปลได้ราบรื่นขึ้น" · เปิดล่ามไม่สำเร็จเพราะนับ restart ที่สั่งเองเป็นความล้มเหลว (แก้แล้ว รอบ 7) · ใช้จริงบน hotspot "แปลได้ราบลื่น" + ปุ่มเริ่มไม่รอผู้ช่วย / ปุ่มชิดขอบกดถึงขอบ (รอบ 8) · หน้าจอยังไม่มีบน P4 |
| T237 | [[#T237 การ์ด SD 128 GB (exFAT) บอร์ดมองไม่เห็น + Flasher ตรวจการ์ด / ปุ่มฟอร์แมต]] | storage / Flasher | ✅ เฟิร์มแวร์ S3 + P4 + .exe 2.2.9 / .apk 2.1.8 (build + tests ผ่าน) · ⚠ ยังไม่ได้ลองกับการ์ด exFAT บนบอร์ดจริง |
| T235 | [[#T235 SenseCAP Watcher ของลูกค้า: สแกนแล้วไม่พบ I2C + console อยู่ผิดพอร์ต (CH342) + ขั้ว VBUS กลับ]] | board / Flasher | ✅ แก้ในโค้ด (build ผ่าน) — ยังไม่ได้ลองบนบอร์ดจริง (เป็นของลูกค้า) · Flasher .exe 2.2.8 |
| T234 | [[#T234 P4 ถอดการ์ด SD แล้วต่อ Wi-Fi / ใช้ API key ไม่ได้ ตั้งรหัสจากบอร์ดไม่ได้ หุ่น 3D หาย + Flasher ติดตั้งใหม่ทั้งหมดเหมือนค้าง]] | P4 / settings / UI / Flasher | ✅ แก้แล้ว — P4 แฟลช + ตรวจบนบอร์ดจริง (ดวงตา, factory install ด้วยโค้ด Flasher 175 วิ, เขียนทีละ 1 MB) · Flasher .exe 2.2.7 / .apk 2.1.7 / Studio เขียนทีละ 1 MB · เมนู Wi-Fi "ยังไม่มีรหัสผ่าน" ตรวจในโค้ดเท่านั้น |
| T233 | [[#T233 เพิ่มบอร์ด SenseCAP Watcher: ขาในโน้ตผู้ใช้ผิด ใช้ขาจาก xiaozhi]] | board / Flasher | ✅ เฟิร์มแวร์ + Flasher 2.2.6 / apk 2.1.6 (build + tests ผ่าน) · release v4.9.17 · ยังไม่ได้ลองบนบอร์ดจริง |
| T232 | [[#T232 รีวิวและปรับปรุงเฟิร์มแวร์ Waveshare 1.54 (Flash 98%→94%, ปลุกจอพักนาฬิกา, ISR IRAM, ปิดเครื่องสะอาด, ลด CPU audioIn)]] | board / performance / UI | ✅ แฟลชและวัดผลบนบอร์ดจริง COM9 แล้ว (Flash 94.0%, heap 65 KB, audioIn 11%, nebula 0.65 วิ, ปลุก 1 แตะผ่าน) |
| T230 | [[#T230 เฟิร์มแวร์สำหรับ Waveshare ESP32-S3-Touch-LCD-1.54: วงคลื่นเสียง 5 แบบแทนดวงตา + IMU]] | board / UI / audio | ✅ บนบอร์ดจริง: สี (BGR), ทัช, ปุ่ม + PWR ไมค์ (interrupt), ความสว่าง 0 % ผู้ใช้ตรวจแล้ว · 🔄 หมุนจอ IMU / เขย่า / แบตยังไม่ได้ลอง |
| T229 | [[#T229 สแกนบอร์ด: สาย I2C ที่ไม่มี pull-up บนบอร์ด + เวลาสแกนตามจำนวนขา]] | Flasher / board scan | ✅ ทำแล้ว — exe 2.2.4 (tests 34 ผ่าน, สแกนบอร์ดจริง 31 วิ) · release v4.9.16 |
| T228 | [[#T228 สแกนบอร์ดใน Flasher บอก "ไม่พบชิปบนสาย I2C" ทั้งที่บอร์ดมี codec / ไมค์ / ทัช / IMU]] | Flasher / board scan | ✅ แก้แล้ว — exe 2.2.3 (tests 32 ผ่าน, สแกนบอร์ดจริงบน COM9 สองรอบได้ผลตรงกัน) · release v4.9.16 |
| T227 | [[#T227 ESP32-AI-Flasher ค้าง / เชื่อมต่อขาดๆ หายๆ กับบอร์ดใหม่ (Waveshare ESP32-S3-Touch-LCD-1.54 ที่รัน XiaoZhi)]] | Flasher / USB console | ✅ แก้แล้ว — exe 2.2.2 (tests 29 ผ่าน, ทดสอบ `Link` กับบอร์ดจริงบน COM9) · release v4.9.16 |
| T226 | [[#T226 ฟังตัวเลขที่ AI พูดไม่ทัน อ่าน subtitle ไม่ทัน ต้องให้พูดใหม่]] | UI | ✅ เพิ่มแล้ว — แฟลช S3 + P4 แล้ว ลองกับ AI จริง (S3) · release v4.9.15 |
| T225 | [[#T225 คาดการณ์ล่วงหน้าบอกผลเป็น R อย่างเดียว ไม่รู้ว่าได้เสียกี่ดอลลาร์]] | anticipation / tools | ✅ เพิ่มแล้ว — แฟลช S3 + ทดสอบแล้ว (7 วัน +$154.30) · P4 ยังไม่ได้แฟลช |
| T224 | [[#T224 บทเรียนภาษา AI พูดอังกฤษมากกว่าไทย + จอโชว์คำศัพท์ช้าไปหนึ่งคำ]] | lessons / prompt | ✅ แก้แล้ว — ES3C28P + P4 แฟลช · P4 ทดสอบพิมพ์ (ไทยเป็นหลัก, show ก่อนพูด) · ยังไม่ได้ลองด้วยเสียงจริง |
| T223 | [[#T223 โหมดล่าม / โหมดสอนภาษา คุยไปสักพัก AI ออกจากโหมด กลับหน้าจอปกติ]] | Live API / lessons / audio | ✅ แก้แล้ว — ES3C28P (ล่าม 19 นาที เสียงจริง) + P4 (บทเรียน) แฟลช + ทดสอบ (ยังไม่ได้ลองบทเรียนยาวด้วยเสียงจริง) |
| T222 | [[#T222 จอบอร์ดของลูกค้าสีกลับด้าน (พื้นขาว) — ปุ่ม 🌓 สลับสีจอบอร์ด ใน Flasher]] | Flasher / display | ✅ ทำแล้ว — exe 2.2.1 + apk 2.1.4 (tests ผ่าน) · ยังไม่ได้กดกับบอร์ดจริง |
| T221 | [[#T221 เฟิร์มแวร์สำหรับ Guition JC3248W535 (จอ 3.5" AXS15231B, ไม่มีไมค์)]] | Board / display / audio | 🟡 build ผ่าน — ยังไม่ได้ลองบนบอร์ดจริง (wiki 26) |
| T220 | [[#T220 ลูกค้าใช้บอร์ด ESP32 รุ่นอื่น — Flasher สแกนบอร์ดเป็นรายงาน + กันแฟลชเกินขนาด flash]] | Flasher / boards | ✅ ทำแล้ว — exe 2.2.0 สแกน ES3C28P (+ ชิป I2C 0x18 / 0x38) + P4 จริง · วินิจฉัยเฟิร์มแวร์ผิดรุ่น + ไม่แฟลชเมื่อชิปของบอร์ดไม่ตอบ (เคส JC3248W535 จอจุดสี) · apk ยังไม่มี |
| T219 | [[#T219 ถาม AI "สรุปผลคาดการณ์" กิน RAM ภายใน 51 KB ครั้งเดียว]] | Anticipation / memory | ✅ แก้แล้ว — ES3C28P แฟลช + วัด RAM ก่อน/หลัง (เดิม 64 → 13 KB, ใหม่ไม่ลด) · P4 แฟลช + ผลสรุปตรงเดิม |
| T218 | [[#T218 หน้าประวัติคาดการณ์ค้าง จิ้มไม่ไป + esp-aes Failed to allocate memory]] | Anticipation / UI | ✅ แก้แล้ว — ES3C28P แฟลช + ทดสอบสลับช่วงเวลา/แท็บเทียบไฟล์จริง · P4 แฟลชแล้ว + ภาพหน้าจอ |
| T217 | [[#T217 AI คาดการณ์บนบอร์ดไม่เห็นกรอบรายวัน และไม่รู้ว่าตัวเองเพิ่งโดน SL]] | Anticipation | ✅ ทำแล้ว — ES3C28P แฟลช + ตรวจ prompt/บันทึก · P4 แฟลชแล้ว (บูตปกติ, `antic_track.json` เริ่มจาก 50 ไม้) · v4.9.12 · ผลต่อความแม่นยังต้องรอดูหลายวัน |
| T216 | [[#T216 คาดการณ์ทองบน S3 ชน SL เยอะ — ตรวจย้อนเหตุผลไม่ได้]] | Anticipation | ✅ วิเคราะห์แล้ว + บันทึกตรวจย้อนบน ES3C28P (ยังไม่มี NOTIFY ในไฟล์ใหม่) |
| T215 | [[#T215 ตัวหนังสือบนจอ 2.8" เล็กอ่านยาก + การ์ดสอนภาษาเป็นแค่ตัวหนังสือขาว]] | UI / fonts | ✅ ทำแล้ว — ภาพหน้าจอจาก ES3C28P ทุกการ์ดบทเรียน + เมนู/การ์ดข้อมูล |
| T214 | [[#T214 สอนภาษา — 3.1 Flash ไม่ใส่ action / ไม่เรียก review, ลืมภาษาหลังรีบูต]] | Tools / lessons | ✅ ทำแล้ว — console + `ask` + drill (`live heard`) บน ES3C28P + P4 (ยังไม่ได้ลองพูดจริง) |
| T213 | [[#T213 จอแสดงญี่ปุ่น / จีน / เกาหลีไม่ได้ — ฟอนต์เต็มชุดสามภาษาเหลือ flash 20 KB]] | UI / fonts | ✅ ทำแล้ว — ภาพหน้าจอจาก ES3C28P (ซับ + การ์ด) |
| T212 | [[#T212 ล่าม + จดประชุม — Gemini 3.5 Live Translate / Transcribe Live เรียก tool ไม่ได้]] | Live API / modes | ✅ ทำแล้ว — setup + AI เรียกเองผ่านบน ES3C28P + P4 (ยังไม่ได้ลองพูดจริง) |
| T211 | [[#T211 tool การเงินจากแอปมือถือ — งบหุ้นไทยเป็น USD, S3 ขาด tool ของ P4]] | Tools / finance | ✅ ทำแล้ว — ยิง tool + `ask` บน ES3C28P + P4 |
| T210 | [[#T210 หลาย tool ในคำสั่งเดียว — จอแสดงแต่ผลของคำสั่งสุดท้าย ไม่ตรงกับที่พูด]] | UI / cards | ✅ แก้แล้ว — ทดสอบ `ask` บน ES3C28P + P4 |
| T209 | [[#T209 เพิ่ม tool ไม่ได้อีกแล้ว — คำประกาศ tool กินงบโทเคนทุกเทิร์น → กล่องเครื่องมือ `use_tool`]] | Tools / token budget | ✅ ทำแล้ว — ทดสอบ `ask` บน ES3C28P + P4 |
| T208 | [[#T208 ไม่มีเสียงหลังแฟลชกลับจาก XiaoZhi — ES8311 ค้าง DAC mute]] | Audio / ES8311 | ✅ แก้แล้ว — ทดสอบบน ES3C28P |
| T207 | [[#T207 แอปแฟลชบนมือถือเชื่อมต่อ-หลุดวนไปกับบอร์ดที่รัน XiaoZhi]] | Apps / USB console | ✅ แก้แล้ว (Flasher 2.1.2, Studio) — ยังไม่ได้ลองบนมือถือ |
| T205 | [[#T205 เฟิร์มแวร์ ES3C28P (2.8") ใช้กับบอร์ด ES3C35P (3.5") ไม่ได้ — เพิ่ม build es3c35p]] | Hardware / new board | 🟡 build ผ่าน ยังไม่ได้ลองบนบอร์ด |
| T204 | [[#T204 งานดึงข้อมูล (web tool) ค้าง = ทั้งบอร์ดไม่ตอบ — ตัวกันค้าง ทุกบอร์ด]] | Tools / ทุกบอร์ด | ✅ กันอาการแล้ว (ทดสอบบน XH-S3E-AI) · สาเหตุต้นทางยังไม่รู้ |
| T203 | [[#T203 Xmini-C3 — tool ข้อมูลสด 8 คำสั่งล้มเพราะ RAM (ThaiWater, ปฏิทิน, TradingView หลายชุด) + console `tools` ว่าง]] | Xmini-C3 / tools | ✅ แก้แล้ว (ทดสอบบนบอร์ด 40 คำสั่ง) |
| T199 | [[#T199 ESP32-AI Flasher.exe (C#) — บอร์ดรีบูตทุกครั้งที่ต่อ + คอนโซลบอร์ดค้างหลังปิดแอป]] | PC app | ✅ แก้แล้ว ลองกับ ES3C28P จริง |
| T197 | [[#T197 Studio .exe แฟลชบอร์ดผ่าน USB — แฟลชเสร็จแต่บอร์ดค้างในโหมดแฟลช (usbser.sys ไม่ส่ง RTS)]] | PC app | ✅ แก้แล้ว ลองกับ ES3C28P จริง |
| T195 | [[#T195 หน้าแฟลชในแอปมือถือเห็นแต่ P4 เมื่อเสียบบอร์ด mini + แอป ESP32-AI Flasher เดิมใช้กับโปรเจกต์ปัจจุบันไม่ได้]] | Mobile app | ✅ แก้แล้ว — อัปเดต XH-S3E-AI ผ่านมือถือจริงสำเร็จ (Xmini-C3 / P4 ยังไม่ได้ลอง) |
| T194 | [[#T194 ESP32-AI Studio ใช้ไม่ได้บน PC ที่ไม่มี Python]] | PC app | ✅ แก้แล้ว (.exe เปิดได้บนเครื่องนี้โดยไม่มี Python ใน PATH; ยังไม่ได้ลองบน PC เครื่องอื่น) |
| T187 | [[#T187 tool คาดการณ์ล่วงหน้า (market_anticipation) บน S3 + P4 — และ P4 บูตไม่ขึ้นเพราะ image เกิน partition]] | Feature / Build | ✅ เพิ่มแล้ว ลองบนบอร์ดจริงทั้งคู่ (ยังไม่ได้ commit / ออก release) |
| T186 | [[#T186 Review เฟิร์มแวร์ทั้ง 4 บอร์ด — P4 ขาดแก้ T134 / T138, วิทยุ chunked ไม่เคยทำงาน, ชื่อไฟล์เพลง P4, OTA ของ Xmini-C3]] | Review | 🔶 แก้แล้ว (S3 + P4 ลองบนบอร์ด, บอร์ดจิ๋ว build อย่างเดียว) |
| T185 | [[#T185 ปรับความสว่างจอ OLED แล้วเหมือนเดิม + ฟอร์มตั้งค่าใน Studio เด้งกลับค่าเดิมเอง]] | UI / PC app | ✅ แก้แล้ว (รอผู้ใช้ดูจอจริง) |
| T183 | [[#T183 Xmini-C3 ดวงตาสองสี — ยกขึ้นไปโดนแถบสีเหลืองของ OLED ตอนมีซับไตเติล]] | UI | ✅ แก้แล้ว (ไม่มีซับไตเติลคำพูด, ตาอยู่ y 36, แถบสถานะเต็มแถบเหลือง + ข้อความแจ้งเตือนวิ่งในแถบ — C3 + XH-S3E) |
| T182 | [[#T182 แอปมือถือติดตั้งไม่ได้ — Play Protect "แอปถูกบล็อกเพื่อปกป้องอุปกรณ์ของคุณ" + คำปลุกแย่งไมค์จนแอปกล้องอัดวิดีโอไม่ได้]] | Mobile app | 🔶 แก้แล้ว ยังไม่ได้ลองบนมือถือ |
| T181 | [[#T181 Xmini-C3 บูตไม่ขึ้น — abort ใน AgentController begin แล้ว RAM ภายในเหลือ 18 KB]] | Memory | 🔶 บางส่วน (คุยเสียง + tool การลงทุนได้ โดยปิด session ระหว่างดึงข้อมูล; heap แตกเป็นชิ้นหลังใช้นาน) |
| T180 | [[#T180 XH-S3E-AI การ์ดผลของ tool ไม่พอดีจอ OLED 128×64 — วรรณยุกต์หาย, ข้อความทับ, ตัวเลขโดนตัด]] | Display | ✅ Fixed |
| T179 | [[#T179 XH-S3E-AI พูดเอง ตอบเอง — ไมค์ MEMS ส่งเสียงห้อง / เสียงลำโพงที่ยังก้องให้ AI]] | Audio | ✅ Fixed (ผู้ใช้ทดสอบแล้วปกติ) |
| T169 | [[#T169 บอร์ดจิ๋ว (XH-S3E-AI / Xmini-C3) จะอัปเดตผ่าน Wi-Fi ด้วยไฟล์ของ ES3C28P + ช่อง SSID ใน Studio เปลี่ยนเครือข่ายหลักโดยไม่ตั้งใจ]] | OTA/Release/PC Studio | ✅ แยกไฟล์ OTA ต่อบอร์ด + ช่อง SSID = เครือข่ายหลักเสมอ (ยังไม่ทดสอบบนบอร์ด) |
| T168 | [[#T168 ดึงข้อมูลฝน ThaiWater ทั้งประเทศแล้วบอร์ดค้างถาวร (`stage "water: parse stations" for 45..150 s`)]] | Tools/Network/Gzip/Agent | ✅ แก้ `tinfl` zero-pad loop + ตัดข้อมูลแหว่ง + ยกเลิกงานทันทีตอนพูดแทรก/หลับ (P4 & S3) |
| T167 | [[#T167 ESP32-P4: Wi-Fi ด้านหน้าจอรับสัญญาณอ่อนกว่า S3 (-70 vs -45 dBm) + review เชิงลึกแก้ 6 จุด (High–Medium)]] | P4/RF/Agent/UI/Camera/I2C | ✅ เสาเซรามิกถูกแผ่นเหล็กหลังจอบัง · แก้โค้ดครบ 6 จุด |
| T165 | [[#T165 ESP32-P4: เส้น EMA บนการ์ดแท่งเทียนล้นขอบล่างทับวันที่]] | P4/UI | ✅ ตัดเส้นเอง |
| T164 | [[#T164 ESP32-P4: review — งานเบื้องหลังค้างถาวร / แย่งคิว / หมดเวลา, สัญญาณบันทึกซ้ำ และอีก 7 จุด]] | P4/Agent/Finance/UI | ✅ แก้ทั้ง 10 + timeout |
| T163 | [[#T163 ESP32-P4: get_weather ต่างประเทศใช้เวลาไทย / หลังพระอาทิตย์ตกแสดงเวลาขึ้นของเช้าวันนี้]] | P4/Weather | ✅ timezone=auto, next sunrise |
| T162 | [[#T162 ESP32-P4: stack ของ task webTools ไม่พอสำหรับ tool การเงินชุดใหม่]] | P4/Memory | ✅ 16 KB |
| T161 | [[#T161 ESP32-P4: หน้าโหลดตอนบูตทำบอร์ดรีเซ็ตวน (task watchdog) / อ่าน robot.pak ช้า]] | P4/UI/Boot | ✅ splash core 0 priority 0 |
| T160 | [[#T160 ESP32-P4: `BTCUSDT` หาไม่เจอ + Wi-Fi สลับไป hotspot ที่ต่อไม่ได้ระหว่างทดสอบ]] | P4/Finance/Network | ✅ ชื่อคริปโต · ⚠️ Wi-Fi ยังไม่แก้ |
| T157 | [[#T157 ESP32-P4: นาฬิกาพักหน้าจอแสดงเวลา UTC หลังรีสตาร์ต]] | P4/UI/Time | ✅ ตั้ง TZ ตอนบูต |
| T155 | [[#T155 Studio + แอปมือถือ ใช้กับ ESP32-P4 ไม่ได้ (จอ, build, แฟลช, OTA)]] | PC/Mobile/P4/OTA | ✅ ทั้งสองบอร์ด (แฟลช P4 จากมือถือจริงยังไม่ได้ลอง) |
| T154 | [[#T154 ESP32-P4: เรียก "Hi ESP" แล้วรอ 3 วิ AI ขานรับ / ปลุกพลาดแล้ว AI พูดเอง]] | P4/Audio/Wake | ✅ เสียงตื่นทันที, AI ไม่ขานรับ |
| T153 | [[#T153 ESP32-P4: AI "ได้ยินเสียงสะท้อน มักพูดเอง"]] | P4/Audio/Wake | ✅ ทีวีเบา 3/3 ไม่ส่ง, คำถามปกติตอบ |
| T151 | [[#T151 ESP32-P4: หัวข้อการ์ดภาษาไทยขาดตัวสุดท้าย ("ทะลุกรอบขึ้นแล้" / "เอียงไปทางจุดตั")]] | P4/UI | ✅ `big` 96 ไบต์ |
| T150 | [[#T150 ESP32-P4: รีวิวโค้ด T149 — ปรับการแตะไม่มีผล, `robot load` ไม่โหลดแพ็กใหม่, แพ็กเสียทำบอร์ดล้ม, ฝนกะพริบบนหุ่น]] | P4/UI | ✅ แก้ 10 ข้อ (ปรับการแตะใหม่ 1 ครั้ง) |
| T149 | [[#T149 ESP32-P4: ไฟล์ใหญ่เขียนลง SD ไม่ได้ (ค้าง 5 วิ, CRC 0x109 / timeout 0x107) + ช่วงสีของ JPEG ฮาร์ดแวร์]] | P4/Storage/UI | ✅ SD 10 MHz · บีบช่วงสี 16–235 |
| T148 | [[#T148 ESP32-P4: ความดังเกิน 70 % เสียงแตก + บอร์ดดับ — 100 % เดิมเร่ง DAC ถึง +32 dB]] | P4/Audio | ✅ 100 % = 70 % เดิม, ตัด COOL 93, วิทยุ/AI แยกกันจริง · `sdformat` |
| T147 | [[#T147 บอร์ด ESP32-P4 ตัวจริง: ชิป v3.2, Wi-Fi ใช้ไม่ได้ (C6 เฟิร์มแวร์เก่า), เสียงดังแล้วบอร์ดดับ]] | P4/Bring-up | 🔄 Wi-Fi ✅ (อัปเดต C6); เสียงดังรีเซ็ต รอข้อมูลไฟเลี้ยง |
| T146 | [[#T146 คำปลุกปลุกติดบ้างไม่ติดบ้าง (ระยะเดียวกัน เสียงเดียวกัน) — log ทุกเสียงที่ไม่ใช่คำปลุก]] | Audio/WakeWord | 🔄 เพิ่ม log; รอผลทดสอบของผู้ใช้ |
| T145 | [[#T145 เลือกคำปลุกได้ 1 จาก 9 คำ สลับทันที + ความไวคำปลุก ("Jarvis" ตื่นเองจากเสียงรอบข้าง)]] | Audio/WakeWord | ✅ บนบอร์ด (ลำโพง PC); รอเสียงคนจริง |
| T128 | [[#T128 สั่งรีวิวตัวเอง (about_me) แล้วพูดไม่จบ ข้ามช่วงกลางไปพูดท่อนจบ]] | Audio/Network | ✅ ขยายบัฟเฟอร์เล่นเสียงใน PSRAM 1 → 3.5 MB + TCP flow-control backpressure + เปิดไมค์ฟังต่อหลังลำโพงพูดจบจริง |
| T085 | [[#T085 ปัญหาสิทธิ์ "แอปถูกปฏิเสธไม่ให้เข้าถึง" (Restricted Settings) บน Android 13+]] | Android/Permissions | ✅ แก้ UI ให้คำแนะนำ + ปุ่มข้อมูลแอปเด่นชัด ไม่หลุดขอบจอ (v4.3.2) |
| T084 | [[#T084 ออก release แล้วขึ้นเตือนเรื่องกุญแจ — ไม่มีแอปมือถือใน v4.3.0, "-app.bin is NOT signed"]] | Release/Build | ✅ แก้ให้ใช้ debug key เมื่อไม่มี keystore (v4.3.1) |
| T083 | [[#T083 เชื่อมมือถือ ↔ บอร์ด — GPS + นำทาง Google Maps + AI พูดเตือนก่อนเลี้ยว]] | Phone/Nav/Vehicle | 🔄 host tests + unit tests + ข้อความข้ามสองฝั่ง + build ผ่าน; ยังไม่ได้ลองกับบอร์ด/มือถือ/รถจริง |
| T082 | [[#T082 แอปมือถือล้นจอบน Android 15 — แถบแท็บอยู่ใต้ปุ่มนำทาง กดไม่ได้]] | Android/UI | ✅ ผู้ใช้ยืนยันบนมือถือจริง: แถบแท็บกดได้, log สดใช้งานได้ |
| T081 | [[#T081 แอปมือถือ — สถานะ, log, ตั้งค่า, แชท แบบ ESP32-AI Studio]] | Android/Console | ✅ ผู้ใช้ทดสอบกับบอร์ดจริง: เชื่อมต่อได้ พิมพ์คุยได้ (2026-10-20) |
| T080 | [[#T080 แอปมือถือ Android แฟลชเฟิร์มแวร์ผ่านสาย USB (OTG)]] | Tools/Flash/Android | ✅ แฟลช "อัปเดต" สำเร็จบนบอร์ดจริงจากมือถือ Android (MD5 ตรง); โหมด factory ยังไม่ได้ลอง |
| T079 | [[#T079 เปิดหน้าปัดรถไม่เป็น — ไม่มีปุ่ม และสั่ง AI แล้วตอบว่า "ไม่รู้จัก"]] | Vehicle/UI/Tools | ✅ Fixed — ปุ่มลัด + tool ทุก session, ผู้ใช้ลองแตะ/พูดแล้ว |
| T078 | [[#T078 หน้าปัดรถทำให้ Gemini ต่อไม่ได้ — "esp-aes: Failed to allocate memory" เพราะโค้ด BLE กิน IRAM 22 KB]] | Vehicle/Memory/TLS | ✅ Fixed — BLE เป็น build flag, ทดสอบบนบอร์ด |
| T077 | [[#T077 หน้าปัดรถ 3 รูปแบบ — วงกลมดิจิทัล สปอร์ต, เข็มวงกลม คลาสสิก, รถแข่ง]] | Vehicle/UI | ✅ host tests + build + ภาพ preview ทุกแบบ — รอดูบนบอร์ด |
| T076 | [[#T076 หน้าปัดรถ — ฟีเจอร์ใหม่ เขียนเองทั้งหมด (MIT) จากแนวคิดของ redline-gauge]] | Vehicle/UI/BLE | 🔄 host tests + build + ภาพ preview ผ่าน — **รอทดสอบบนบอร์ด/กับรถจริง** |
| T075 | [[#T075 สร้างกุญแจเซ็นอัปเดตจาก ESP32-AI Studio ด้วยปุ่มเดียว]] | Studio/OTA | ✅ Done — ทดสอบทุกปุ่มบน Xvfb (Linux); รอลองบน Windows |
| T074 | [[#T074 ปิดงานค้างจากรีวิว — ลายเซ็น OTA (ECDSA P-256), ย้าย I2S ไป i2s_std, redirect แบบ relative ของวิทยุ]] | OTA/Audio/Radio | 🔄 build + host tests ผ่าน — **รอทดสอบบนบอร์ด** (เสียง/ไมค์/AEC หลังย้าย I2S) |
| T073 | [[#T073 รีวิวรอบ 4 — icy-metaint ติดลบจากสถานีวิทยุเขียนเกิน buffer, ลบโน้ตด้วยคำค้นลบหลายอัน, ไฟล์โน้ตเสียถูกเขียนทับ]] | Radio/Tools/Storage | ✅ Fixed — host tests; รอทดสอบบนบอร์ด · งานค้างทำต่อใน T074 |
| T072 | [[#T072 get_weather ช้า 8–40 วิ — TLS ถูกแย่ง CPU (priority 2), จับมือซ้ำ, geocode ชื่อไทยพลาด]] | Tools/Network | ✅ Fixed — จังหวัด 2.8 วิ (เดิม 8–23 วิ) |
| T071 | [[#T071 ถามอากาศแล้ว AI ตอบข้อความเดิม 2 รอบ (3.8 Live) — scheduling SILENT อยู่ผิดที่ใน functionResponse]] | AI/Tools | ✅ Fixed — ทดสอบบนบอร์ด: ตอบครั้งเดียว 3/3 รอบ |
| T070 | [[#T070 สถานี AAC ทำให้บอร์ดรีบูต (task watchdog) — Helix AAC วนไม่รู้จบใน DecodeSectionData + ตรวจ/เพิ่มสถานีจาก Thailand.json]] | Radio | ✅ Fixed — ทดสอบบนบอร์ด: สถานีเดิมเล่นต่อเนื่อง ไม่รีบูต |
| T069 | [[#T069 รีวิวรอบ 3 — โหมดคำปลุกทำให้ไม่ฟังต่อหลัง AI ตอบ + "AI ไม่ตอบ" หลอก, frame สงวนล้น stack, อุปกรณ์ชื่อกำกวม]] | Audio/Wake/Devices | ✅ Fixed — ทดสอบบนบอร์ด: ฟังต่อ + แคชอากาศผ่าน (AI ตอบซ้ำหลัง web tool → แก้ใน T071) |
| T068 | [[#T068 แยกความดังเสียง AI กับวิทยุ — AI ล็อก 80%, ปรับเสียง = วิทยุอย่างเดียว]] | Audio | ✅ Done |
| T067 | [[#T067 เฟส 3A — พูดแทรก AI ด้วยคำปลุก (และกัน AI ขัดจังหวะตัวเอง)]] | Wake/Audio | ✅ ผู้ใช้ทดสอบพูดแทรกได้, AI ไม่ขัดตัวเอง |
| T066 | [[#T066 ใช้ 2 คำพร้อมกัน + เรียกคำปลุกแล้ว AI "พักหน้าจอ" ซ้ำทุกครั้ง]] | Wake/AI | ✅ Fixed (ตื่น = session ใหม่, agent priority 5, ปิดวิทยุปิดหน้าจอ) + ตัวเลือก 2 คำ |
| T065 | [[#T065 ปลุกด้วย "Hi ESP" ได้ แต่ลูปค้าง 10 วิ และ 45 วิ หลังตื่น]] | Serial/Tasks | ✅ Fixed (TX timeout 20 ms + wake tasks priority 3) — ผู้ใช้ยืนยัน |
| T064 | [[#T064 คำปลุกไม่ติดกับเสียงจริง — "Jarvis" เป็นโมเดล TTS, ค่าความไว, AEC ของ AFE ช้าหลังเปิดวิทยุ]] | Wake | ✅ "Hi ESP" + 0.5 + AEC ของเรา — วิทยุนานๆ ไม่ตื่นเอง |
| T063 | [[#T063 โหมด "คำปลุก" เรียก "จาวิส" (ใกล้มาก) ไม่มีอะไรเกิดขึ้น]] | Wake | 🔄 แก้ไมค์โหมดนาฬิกา + self-test ผ่าน — รอผู้ใช้ทดสอบเสียงจริง |
| T062 | [[#T062 เรียก "จาวิส" แล้ว AI มั่ว — ค้นหาคำว่า "jawit" / เปิดวิทยุเอง + ลูปค้าง 1.3 วิ]] | Wake/AI | ✅ Fixed (prompt + feed ไม่บล็อก) |
| T061 | [[#T061 แฟลชเฟิร์มแวร์คำปลุกแล้วจอดับ ไฟเขียวติด — RAM ภายในหมด]] | Memory/Build | ✅ Fixed |
| T060 | [[#T060 ย้ายแกนไป Arduino 3.3.12 / IDF 5.5 (เฟส 1) — RAM ภายในหาย 35 KB, หยุดวิทยุแล้วตื่นเอง, สตรีมค้างตอนเริ่ม]] | Framework | ✅ Fixed (branch `feature/esp-sr`) |
| T027 | [[#T027 สลับโมเดลวนไปมาไม่หยุด - ทุกโมเดลติด quota]] | AI | ✅ Fixed (หยุดพัก + ไม่นับซ้ำ) |
| T028 | [[#T028 "You exceeded your current quota" ทั้งที่ยังไม่ถึงลิมิต - โควตา Google Search]] | AI | ✅ Fixed (ปิด Search อัตโนมัติ) — verified |
| T044 | [[#T044 เสียง AI ตอบกลับกระตุก - jitter buffer เล็ก + WebSocket อ่าน header ผิดจังหวะ]] | Audio/Network | 🔄 บรรเทาแล้ว (บัฟเฟอร์ตามความเร็วเน็ตที่วัดได้ + ตัวอ่าน frame เอง) — ต้นเหตุ TCP window 5.7 KB ของ framework ยังอยู่ |
| T043 | [[#T043 บอร์ดรีบูต task_wdt IDLE0 ขณะเปิดวิทยุ + เรียก tool ออนไลน์]] | Tasks/CPU | ✅ Fixed (webTools/textModel → core 1) |
| T042 | [[#T042 รหัส Wi-Fi และ API key เก็บเป็นข้อความธรรมดาในแฟลช]] | Security | ✅ Fixed (AES-256-GCM ผูกกับชิป + ล้างสำเนาเก่า) |
| T041 | [[#T041 TLS ล้มเหลว -0x7F00 เมื่อเปิดหลายการเชื่อมต่อ - RAM ภายในไม่พอ]] | Network/Memory | ✅ Fixed (buffer TLS ไป PSRAM) |
| T040 | [[#T040 พอร์ต tools จาก PersonalAIBot - field TradingView และข้อมูลที่ผ่านไปแล้ว]] | Tools | ✅ Fixed |
| T039 | [[#T039 บอร์ดรีบูตเอง CORRUPT HEAP หลัง error เครือข่าย - race ใน esp_websocket_client]] | Network | ✅ Fixed (I/O task เดียวถือการเชื่อมต่อ) |
| T036 | [[#T036 ไอคอนไมค์ขึ้นแต่ AI เงียบ - 3.8 Live ไม่ค่อยตอบ]] | Audio/AI | 🔄 ปรับ VAD + AGC + log `[Mic]` + เครื่องมืออัดเสียง — รอทดสอบพูดจริง |
| T037 | [[#T037 ภาพจับหน้าจอใน app "เขินอาย" แต่บอร์ดปกติ]] | Tooling | ✅ Explained + จับภาพซ้ำหลังท่าจบ |
| T038 | [[#T038 "failed to send setup" หลังบันทึกค่าหลายค่าจาก PC app]] | Agent | ✅ Fixed (debounce 1.5 วิ) |
| T035 | [[#T035 quota ทุกโมเดลแม้ปิด Search - session ค้างบนเซิร์ฟเวอร์]] | AI | ✅ Fixed (ปิดแบบ close handshake) |
| T034 | [[#T034 "session not found or expired" ถูกตีความเป็นโมเดลหาย - 2 โมเดลโดนพัก 24 ชม.]] | AI | ✅ Fixed |
| T029 | [[#T029 จอพื้นขาว ตัวอักษรดำ - จอ IPS ต้องเปิด color inversion]] | Display | ✅ ยืนยันแล้ว: แผงนี้ต้อง `invert = 1` |
| T030 | [[#T030 เครื่องหลับทันทีหลังแตะจอหรือพิมพ์ - unsigned underflow]] | Agent | ✅ Fixed — verified |
| T031 | [[#T031 เซิร์ฟเวอร์รับ socket แต่ไม่ตอบ setup]] | Network | ✅ Fixed (timeout 15 วิ) |
| T032 | [[#T032 Wi-Fi ต่อไม่ได้ reason 2 / 39 - เราเตอร์ปฏิเสธ]] | Network | ⚠️ ฝั่งเราเตอร์ — เพิ่ม back-off + แสดงเหตุผล |
| T033 | [[#T033 แตะหน้าจอแล้วไมค์ปิดเอง]] | UI | ✅ Fixed (ปุ่มไมค์แยก) |
| T022 | [[#T022 แตะเฟืองไม่ได้ - แกนทัชไม่ตรงกับจอแนวนอน]] | Touch | ✅ Fixed (calibration 3 จุด) |
| T023 | [[#T023 Build error - macro _max ของ Arduino]] | Build | ✅ Fixed |
| T024 | [[#T024 ข้อความค้างจอไม่แสดง - UINT32_MAX กับการเทียบเวลาแบบ signed]] | UI | ✅ Fixed |
| T025 | [[#T025 Screenshot มีรอยฉีก]] | Tooling | ✅ Fixed |
| T026 | [[#T026 Gemini 3.8 Extended Thinking ปฏิเสธ BLOCKING tools]] | AI | ✅ Handled per model |
| T013 | [[#T013 I2S DIN/DOUT สลับกัน - ไมค์อ่านได้ 0 ตลอด]] | Audio | ✅ Fixed & verified on board |
| T014 | [[#T014 ES8311 ไม่ทำงาน - ลำดับ init ไม่ครบ]] | Audio | ✅ Fixed & verified on board |
| T015 | [[#T015 WebSocket หลุด code 1009 เมื่อข้อความใหญ่กว่า 15 KB]] | Network | ✅ Fixed (esp_websocket_client) |
| T016 | [[#T016 เสียง AI ช้าและทุ้ม - sample rate ไม่ตรง]] | Audio | ✅ Fixed (I2S 24 kHz + resampler) |
| T017 | [[#T017 AI ขัดจังหวะตัวเอง - เสียงลำโพงย้อนเข้าไมค์]] | Audio | ✅ Mitigated (half-duplex gate) |
| T018 | [[#T018 ฟอนต์ไทยบรรทัดสูงเกิน - ซับไตเติลล้น]] | Display | ✅ Fixed & verified on board |
| T019 | [[#T019 Gemini ไม่เรียก tool / ตอบก่อนได้ผลความจำ]] | AI | ✅ Fixed |
| T020 | [[#T020 Serial console ข้อมูลหาย]] | Tooling | ✅ Fixed |
| T021 | [[#T021 ปากยิ้มกลับหัว]] | Display | ✅ Fixed (เห็นจาก screenshot) |
| T011 | [[#T011 GeminiLiveClient ตัวแปร Config ไม่ครบและ Deprecated Warning]] | Build | ✅ Solved (v1) |
| T012 | [[#T012 LVGL Build Error - Dropdown Dependency ใน Calendar Widget]] | Build | ⚪ Obsolete — LVGL ถูกถอดออกใน v2 |
| T001 | [[#T001 PSRAM ไม่ทำงาน / ตรวจไม่พบ]] | Hardware | 📘 Reference (บอร์ดจริงพบ PSRAM 8 MB ✓) |
| T002 | [[#T002 จอมืด - ไม่มีภาพแสดงบนหน้าจอ]] | Display | 📘 Reference |
| T003 | [[#T003 เสียงไม่ออกลำโพง]] | Audio | 📘 Reference (ดู T013, T014 ด้วย) |
| T004 | [[#T004 ทัชสกรีนไม่ตอบสนอง]] | Touch | 📘 Reference (บอร์ดจริงพบ 0x38 ✓) |
| T005 | [[#T005 WebSocket SSL หลุดบ่อย]] | Network | 📘 Reference (ดู T015) |
| T006 | [[#T006 I2C Bus Conflict - ทัชกับ Audio ค้าง]] | Hardware | ✅ Implemented (`I2cBus`) |
| T007 | [[#T007 Build Error - PSRAM Related]] | Build | 📘 Reference |
| T008 | [[#T008 Audio เสียงแตก / Crackling]] | Audio | 📘 Reference (ดู T016) |
| T009 | [[#T009 Guru Meditation Error (Panic)]] | System | 📘 Reference |
| T010 | [[#T010 Wi-Fi เชื่อมต่อไม่ได้]] | Network | 📘 Reference |

> 📘 Reference = แนวทางทั่วไปที่เขียนไว้ก่อนทดสอบบนบอร์ดจริง ไม่ใช่ปัญหาที่เกิดขึ้นแล้ว

---

## T278 แชร์ซอร์ส ESP32-S3 ที่ repo แยก — host tests อ่านไฟล์ของชิปอื่น

**งาน (2026-12-13, ผู้ใช้สั่ง):** อัปซอร์ส ESP32-S3 + wiki + md ขึ้น github.com/skyliner2008/PersonalAIBot-ESP32-Code ให้คนอื่น clone
ไปพัฒนาต่อกับ Claude / AI อื่นได้ทันที — ไม่รวมแอปมือถือ (repo เอกสารเดิมยังไม่มีโค้ดตาม T178)

**ปัญหาที่เจอ:** สำเนาที่มีแค่โฟลเดอร์ของ S3 build host tests ไม่ผ่าน — test 8 ไฟล์ include header ของ `firmware-p4/src/util/`
และ `run_tests.*` คอมไพล์ `firmware-c6-zigbee/p4-lib/ZigbeeC6/ZigbeeView.cpp` · ส่วน `make_release.py` ค่าปกติ (ทุกบอร์ด) ล้มเพราะหาโฟลเดอร์ P4 / S31 / C3 ไม่เจอ
· README หลักบอกว่า "ไม่เผยแพร่ซอร์สโค้ด" ซึ่งขัดกับ repo โค้ด

**แก้:** `tools/push_code_repo.py` ปรับเฉพาะในสำเนา (ซอร์สในเครื่องไม่เปลี่ยน): include ของ P4 ที่ `src/util/` มีไฟล์เดียวกัน
(DayTradeMath, NewsTone, PatternMath, SignalJournal, TuyaSign — ตรวจแล้วเหมือนกันทุกไบต์) → `util/X.h` · ตัด `test_echotext` / `test_skymath` /
`test_zigbee` และ `TEST(modbus_rtu_frames)` (โค้ดมีแค่ใน P4 / C6) + บรรทัดใน `run_tests.*` · สคริปต์หยุดถ้ายังมี include `../firmware-` เหลือ
(test ใหม่ที่อ่านไฟล์ชิปอื่น → เพิ่มใน `DROPPED_TESTS` / `DROPPED_TEST_BLOCKS`) · README หลักไปเป็น `PROJECT_README*.md` + หมายเหตุด้านบน,
README / AGENTS.md / CLAUDE.md / GEMINI.md ของ repo โค้ดเขียนใหม่ใน `tools/code_repo/` · `make_release.py` ค่าปกติข้ามบอร์ดที่ไม่มี `platformio.ini`
· สแกนก่อน push: key (AIza / AQ. / ghp_ / github_pat_ / sk-ant- / private key), `secrets.h`, ค่าใน `secrets.example.h` ต้องเป็นตัวอย่าง,
path โฟลเดอร์ home ของเครื่อง, ไฟล์ > 50 MB

**ผล:** สำเนา 442 ไฟล์ (v4.9.37) build เหมือน clone ใหม่: `pio run -e esp32s3` ผ่าน (4 นาที 34 วิ, `firmware.bin` 4,895,488 B — ไม่มี path
ของเครื่องใน image) · host tests ในสำเนา 4,392 checks 0 failures · สแกนไม่พบ key / ข้อมูลส่วนตัว · ลิงก์ใน README ทุกอันชี้ไฟล์ที่มีในสำเนา
(ยกเว้น `.github/workflows/firmware.yml` ที่ไม่แชร์) · ครั้งถัดไป: commit ใน main แล้ว `python tools/push_code_repo.py` (เพิ่ม `--build` เมื่อแก้ host tests / build)

---

## T276 ESP32-S31 ไม่รับคำสั่งหลังสแกน (Flasher "บอร์ดไม่รับคำสั่ง") + แฟลชไม่ผ่าน

**อาการ (2026-12-07/08, ผู้ใช้):** ESP32-AI-Flasher เชื่อมต่อ COM11 ได้ สแกนบอร์ดได้ log ไหล แต่ขึ้น
"บอร์ดไม่รับคำสั่ง — น่าจะเป็นเฟิร์มแวร์อื่น (เช่น XiaoZhi)" — เหมือนไม่รู้จักบอร์ด · เคยเจอแบบเดียวกันตอนทำปุ่มหมุน (2026-12-06, T273) หายเมื่อรีเซ็ต

**ตรวจ:** สคริปต์เปิด COM11 แบบเดียวกับ Flasher (และแบบ dtr/rts ปิด) — เขียนทุกบรรทัด timeout 2 วิ ทั้งที่ `loop()` ยังทำงาน (`[Health]` มาตามเวลา)
= ฝั่งรับของ USB บนบอร์ดค้าง (Flasher ตั้ง `NotReading` เมื่อเขียนไม่ออก 2 วิ — ข้อความ "เฟิร์มแวร์อื่น" มีไว้สำหรับ XiaoZhi จึงทำให้เข้าใจผิด)
· ยิงบรรทัดเล็ก 16,000 ครั้ง / สลับ CPU 80↔320 MHz 50 รอบระหว่างส่ง — ไม่ค้าง · **ทำซ้ำได้ 100 %:** รีเซ็ตแบบ `Loader.HardReset` ของ Flasher
(DTR 0 / RTS 1 200 ms) แล้วส่ง `config` **ระหว่างบอร์ดบูต** หนึ่งบรรทัด → บูตเสร็จแล้วก็ไม่รับคำสั่งอีกเลย (รีเซ็ตแล้วรอบูตเสร็จก่อนส่ง = ปกติ)

**สาเหตุ:** `HWCDC::begin()` ของ Arduino 4.0 (core ของ S31) `disable` + **`clr_intsts`** interrupt ของ USB Serial/JTAG ทุกตัว รวม
`SERIAL_OUT_RECV_PKT` — packet ที่ PC ส่งมาระหว่างบูต (การเชื่อม USB ไม่ถูกรีเซ็ตด้วย RTS: พอร์ตยังเปิดอยู่ตลอด) อยู่ใน OUT endpoint แต่ flag ถูกล้าง
ไม่มี interrupt มาอ่าน → endpoint เต็ม → host NAK ทุก packet ต่อจากนั้น · TX (log) ไม่โดนเพราะ `write()` เติม FIFO จาก task เองได้
· Arduino 3.3.12 (บอร์ด S3) ไม่ล้าง flag ใน `begin()` → interrupt ที่ค้างทำงานทันทีที่ติดตั้ง ISR = ไม่เป็น

**แก้ (`firmware-s31/src/main.cpp` เท่านั้น):** `usbRxLost()` — มีข้อมูลใน FIFO (`serial_out_ep_data_avail`) แต่ `int_raw` ไม่มี OUT_RECV_PKT และคิว
ว่าง = หาย → อ่านออกใน critical section (ISR ติดตั้งบน core ของ `setup()`/`loop()` — ปิด interrupt ของ core นี้แล้ว ISR อยู่กลางทางไม่ได้)
· เรียกทันทีหลัง `Serial.begin()` (เก็บไว้ให้ `pollConsole()` แรกรันก่อนสิ่งที่เข้าคิวทีหลัง — log `[USB] read N byte(s) ... while the board was booting`)
และตรวจทุกรอบ `pollConsole()` (ต้องเจอ 2 รอบติด, log `[USB] N byte(s) from the PC waited with no USB interrupt`) · `pollConsole` แยกส่วนตัดบรรทัดเป็น `consoleFeed()`

**ผล:** รีเซ็ต + ส่ง `config` ระหว่างบูต 6 ครั้ง × 4 รอบ: ไม่มี timeout (บรรทัดที่ 2 รอ ~260 ms จน `Serial.begin()`), ตอบ CONFIG ครบ 7 ครั้ง · ยิง 6,000+ บรรทัด
ไม่มี `[USB]` ผิดจังหวะ

**ปัญหาที่ 2 — แฟลชไม่ผ่าน:** `pio run -t upload` / esptool ขึ้น `No more data to read from the serial port` ทุกครั้ง (ถอดเสียบสายแล้วก็ยัง)
· trace: SYNC ตอบ แต่ `GET_SECURITY_INFO` ไม่ตอบใน 3 วิ · SLIP ตรง (`rom_lag`): ROM ตอบแต่ละคำสั่ง**เมื่อ packet ถัดไปมาถึง** (ส่ง `0xC0` เปล่าตามหลัง
แล้วคำตอบมา) = ROM ก็เจอ flag มาก่อนข้อมูลอ่านได้ · ช่วง T275 (2026-12-07) แฟลชผ่านปกติ — ยังไม่รู้ว่าอะไรเปลี่ยน
· ทางออก: `tools/esptool_s31_push.py` = esptool ตัวเดิม + ส่ง `0xC0` เปล่าเป็น packet แยกหลังทุกคำสั่ง, ใช้ **`--no-stub`** (กับ stub: stub เริ่มแล้ว
`READ_REG` ไม่ตอบ — `0xC0` ที่ค้างทำให้ SLIP ของ stub เพี้ยน) · แฟลช 4.5 MB ~70 วิ, hash ผ่าน · ESP32-AI-Flasher / Studio / แอปมือถือยังไม่มีทางนี้

---

## T275 ธีมหน้าหลัก ESP32-S31 ใหม่ 5 แบบ — วงแหวนรอบนอกเป็นนาฬิกา

**ความต้องการ (2026-12-07, ผู้ใช้):** 5 ธีมหน้าหลัก (T274) ไม่สวย ไม่ล้ำสมัย · คอนเซ็ปต์เดียว: วงแหวนรอบนอกสื่อถึงนาฬิกา · ปรับธีม สไตล์ การแสดงผลได้หมด

**สาเหตุที่ดูไม่ดี (ดูจากภาพจับจอ 5 ธีม):** วงเวลา 3 ชั้นหนา ๆ หลายสีเหมือนแถบโหลด · ของประดับแย่งกันทุกชั้น ไม่มีลำดับสำคัญ ·
ตัวเลขเวลา Orbitron 32 px เป็น bitmap 1 บิต (ขอบแตก ไม่ anti-alias) และเล็ก · วาดใหม่ทุกวงทุกเฟรม ~80 ms (`uistat`: นาที 18 ms, ชั่วโมง 14, glow 13 …)

**แก้:** เขียนใหม่เป็น `firmware-s31/src/ui/HudArt.*` (C++ ล้วน) — 5 ธีม ฮาโล / เตาพลังงาน / เรดาร์ / นีออน / โครโนกราฟ แต่ละธีมแสดงชั่วโมง-นาที-วินาทีบนวงนอกต่างกัน,
ฟอนต์ตัวเลขเวกเตอร์ของเราเอง, วาด 3 ชั้น (base ต่อธีม / overlay เมื่อเปลี่ยน / live ต่อเฟรมผ่านตารางพิกเซลเรียงตามมุม) — รายละเอียดใน [[31-Guition-JC3636F118C-ESP32-S31]]
· พรีวิวบน PC ด้วยโค้ดเดียวกัน: `tools\hud_preview\build.bat` (ทำ 20 ภาพ + sheet ในไม่กี่วินาที แทนการแฟลช ~4 นาทีต่อรอบ)

**ปัญหาระหว่างทำ:**
1. **บูตวน Guru Meditation "Breakpoint" (Core 1)** — addr2line: `ink()` ← `drawText()` = stack ของ task `ui` (6 KB) ล้น: Pen (รูปทรง 44 ชิ้น ~1.9 KB) หลายอันใน
   `renderOverlay` (switch ของแต่ละธีม + lambda ที่ inline รวมกันเป็น frame เดียว) → Pen เหลือ 20 ชิ้น, ใช้ Pen เดียวซ้ำใน `drawPod`, ส่วนของแต่ละธีมเป็น lambda
   `HUD_NOINLINE`, `ink` / `drawText` / `drawPod` / `ripple` ไม่ inline, task `ui` 10 KB · `uistat` บอก stack ที่ไม่เคยใช้ (วัดได้ ~4.9 KB)
2. **เปลี่ยนธีมค้าง 3.5 วิ** (80 MHz ตอนบอร์ดหลับ) — libm ของ S31 ช้า: `atan2f` / `expf` / `cosf` / `fmodf` ต่อพิกเซล 130,000 จุด → `angleOf()` polynomial
   (คลาด ~0.001°), ตาราง `exp(-x)`, แสงทิศทางคิดจาก dx/dy (cos(a−θ) = (dx sinθ − dy cosθ)/r), `wrap360` แทน fmodf, bbox ต่อรูปทรงใน Pen (ข้ามรูปที่ไกลกว่าที่เจอแล้ว)
   → base 0.5 s ที่ 320 MHz (ตอนผู้ใช้กดเมนู CPU วิ่ง 320) / 0.9–1.3 s ที่ 160 / 2.5 s ที่ 80
3. **เปลี่ยนสถานะ AI (ฟัง → คิด → พูด) จะวาด overlay ใหม่ทั้งหมด (~0.28 s ที่ 160 MHz)** — ทำให้วงเสียงสะดุดตอนเริ่มพูด → key แยก 3 ชุด: overlay ทั้งหมด (นาที / ไมค์ / Wi-Fi /
   แบต), บรรทัดสถานะ (`renderState`: คืนแถบจาก base แล้วเขียนใหม่), บรรทัดวันที่/อากาศ (`renderLine`) · ปุ่มที่กำลังใช้เรืองเป็นชั้น live แทน · Wi-Fi bars hysteresis 3 dB

**ผล (วัดบนบอร์ด COM11, 160 MHz):** ต่อเฟรม copy 7.6–8.2 + motion 11–15 ms (เดิม ~80) · จับภาพ 5 ธีมทั้งตอนว่างและตอนพูดตรงกับพรีวิว PC · คืนค่าบอร์ดเป็นธีม 0 ตามเดิม

---

## T218: หน้าประวัติคาดการณ์ค้าง จิ้มไม่ไป + esp-aes Failed to allocate memory

**อาการ (ผู้ใช้, 2026-11-18, S3):** เปิดประวัติคาดการณ์ล่วงหน้า (🔔 → คาดการณ์) แล้วจอหน่วง จิ้มไม่ค่อยไป และ log มี
`E esp-aes: Failed to allocate memory` → `ssl_client ... data_to_read(): Generic error` → `Closing connection on failed available check`
· ทำซ้ำได้บน ES3C28P: เปิดหน้า 11 วิ error ขึ้น + สตรีมราคา TradingView หลุด, RAM ภายในว่าง 82 → 58 KB

**สาเหตุ:**
- การ์ดแรก (แดชบอร์ดสถิติ) เรียก `fetchAnticViews()` **ทุกเฟรมที่วาด** → `listAnticipationViews` อ่าน `antic_views.json` (240 ครั้ง ~95 KB) จาก SD + parse JSON ใหม่ทุกเฟรม → UI task ช้า จอหน่วง
- แต่ละรอบสร้าง `wake::View` ครบ 240 ตัวพร้อมเหตุผล (`std::string` ~300 ไบต์) — malloc ≤ 4 KB อยู่ RAM ภายในเสมอ (`SPIRAM_MALLOC_ALWAYSINTERNAL=4096`)
  → ~70 KB ชั่วคราวทุกเฟรม · mbedTLS ใช้ RAM ภายใน (AES DMA) → จองไม่ได้ → TLS ของสตรีม/Live หลุด
- `previousViews` (T217) เก็บมุมมองที่ปิดแล้วใน 24 ชม. พร้อมเหตุผลทุกครั้งที่ปลุก AI (~100 ตัว ≈ 30 KB ภายใน) ซ้ำเติมตอนปลุกพอดี

**แก้ (S3 + P4):**
- `gViewsRev` นับทุกครั้งที่บันทึก `antic_views.json` (`saveViews`) → `uiAnticViewsRev()` · จออ่านไฟล์ใหม่เฉพาะเมื่อเลขเปลี่ยน (`refreshAnticViews`):
  เปิดหน้า / กลับเข้าหน้า / ทุก 1 วิเช็กเลข (การ์ดที่ดูอยู่ไม่กระโดดเมื่อมีมุมมองใหม่ขึ้นบนสุด) · การ์ดแดชบอร์ดคำนวณจากข้อมูลที่อ่านไว้แล้ว
- `listAnticipationViews` แปลงทีละตัว (เหตุผลคืนหน่วยความจำก่อนตัวถัดไป), vector ใหญ่ไป PSRAM, สร้างใน vector ตรงๆ (ไม่กอง struct ~500 ไบต์บน stack ของ UI task)
- `previousViews` / ตอนเริ่ม `antic_track.json`: ทิ้งเหตุผลก่อนเก็บมุมมองที่ปิดแล้ว (สถิติไม่ใช้)
- `UiAnticView::reason` 180 → 304 ไบต์ (เท่าที่เก็บ — เดิมเหตุผลบนการ์ดถูกตัดหลัง ~60 ตัวอักษร "…ของส")
- S3 layout (จอ 320 กับฟอนต์ 24 px ของ T215): "ชนะ (TP)45" ติดกัน → "ชนะ"/"แพ้", ป้าย NOTIFY ล้นกรอบ → ป้ายกว้างตามข้อความ ("แจ้งเตือน"),
  แถว เข้า/SL/TP วางตามความกว้างจริง (เดิมตำแหน่งตายตัวทับกัน "SL3,878.07TP…" และ "1:1.0" ตกขอบ) → RR ย้ายไปบรรทัดบนข้างป้าย · P4: "สรุปผลปิดแล้ว 50 ไ" บัฟเฟอร์ 48 → 96 ไบต์

**ทดสอบ:** ES3C28P เปิดหน้าค้าง 70 วิ + ปัดการ์ด + มีการปลุก AI ระหว่างนั้น — ไม่มี esp-aes, สตรีมไม่หลุด, RAM ภายในต่ำสุด 63 KB ตลอด (เดิมลงถึง 0) ·
สลับ วันนี้/7 วัน/30 วัน/ทั้งหมด + แท็บ ทั้งหมด/แจ้ง/ข้าม เทียบตัวเลขที่คำนวณจาก `antic_views.json` ที่ดึงจาก SD: ตรงทุกช่อง
(วันนี้ ชนะ 2 แพ้ 0 +2.22R แจ้ง 2 ข้าม 72 · ทั้งหมด ชนะ 45 (45%) แพ้ 55 +5.31R แจ้ง 100 ข้าม 140 · การ์ด 240/100/140) — จอตอบภายใน ~0.1–0.2 วิทุกครั้ง ·
P4 แฟลช + ภาพหน้าจอ (แจ้ง 51 + ข้าม 189 = 240) · host tests 4,579 ผ่าน

**บทเรียน:** อย่าอ่านไฟล์ / ทำงานหนักใน `draw()` — `UiManager::frame` วาดทุกเฟรม · บน S3 ก้อนหน่วยความจำเล็กๆ จำนวนมาก (`std::string`) กิน RAM ภายในที่ TLS ต้องใช้
ถึงข้อมูลจะอยู่ใน PSRAM ก็ตาม · ยังเหลือ: tool `market_anticipation` action `summary` ยังสร้าง 240 มุมมองพร้อมเหตุผลครั้งเดียวตอนผู้ใช้ถาม (ใช้เหตุผลนับหมวด "ทำไมไม่แจ้ง") → แก้ใน T219

---

## T273 บอร์ด Guition JC3636F118C (ESP32-S31) — ซอร์สเดียวกันบน Arduino 4.0 / IDF 6.1

**ความต้องการ (2026-12-05, ผู้ใช้):** มีบอร์ดใหม่ Guition JC3636F118C (ESP32-S31NRV16, จอกลม 1.8" knob) → ทำเฟิร์มแวร์ให้ (ผู้ใช้ติดตั้ง platform
pioarduino 61.04.00 เอง — คำสั่งติดตั้งของ Claude ถูกระบบสิทธิ์ปฏิเสธ)

**ข้อจำกัด:** ESP32-S31 มีใน Arduino-ESP32 **4.0.0 / ESP-IDF 6.1.1** เท่านั้น (pioarduino 61.04.00, 2026-11-19) — บอร์ดอื่นอยู่บน 55.03.312
(Arduino 3.3.12 / IDF 5.5.5) → `firmware-s31/` มี `core_dir = .pio-core` ของตัวเอง (`src_dir = ../src`): framework 4.0 + libs (~2 GB) + GCC 15 ไม่ทับ `~/.platformio`
· ขาจาก Guition GitHub (`components/board/guition_boards/jc3636f118/board_pins.h` + yaml) — หน้าเว็บของร้านไม่มีตารางขา

**สิ่งที่ IDF 6.1 ทำให้ซอร์สเดิม build ไม่ผ่าน (แก้ให้ build ได้ทั้งสอง core):**
1. `fatal error: mbedtls/gcm.h` — IDF 6.1 ใช้ **mbedTLS 4.1.1** (TF-PSA-Crypto): gcm / sha256 ย้ายไป `mbedtls/private/`, `mbedtls_pk_get_type()` ถูกถอด
   → `src/util/CryptoCompat.h`: `Sha256`, `gcmEncrypt/Decrypt`, `isEcP256`, `init()` — mbedTLS 3 เรียกฟังก์ชันเดิมทุกตัว (ไบต์เข้า/ออกเหมือนเดิม: ความลับที่ seal ไว้ใน NVS
   ยังเปิดได้), mbedTLS 4 ใช้ PSA (`psa_hash_*`, `psa_aead_encrypt/decrypt` ที่เขียน ciphertext || tag ต่อกัน → แยก tag เองให้ layout ของ SecretBox เหมือนเดิม,
   `mbedtls_pk_can_do_psa(ECDSA SHA-256)`)
2. `'i2s_port_t' does not name a type` — IDF 6 ถอด enum (`I2S_NUM_0` = `#define 0`) → `constexpr auto kPort = I2S_NUM_0`
3. link: `undefined reference to dsps_dotprod_f32_ae32` — esp-dsp ตัว `_ae32` เป็น assembly ของ Xtensa, S31 เป็น RISC-V → `EchoCanceller.h` ใช้เฉพาะ `__XTENSA__`
4. ไม่มี ESP-SR สำหรับ esp32s31 ใน libs (มี esp32s3 / esp32p4) → `WakeWord.cpp` เป็น stub เมื่อไม่มี `esp_afe_sr_iface.h` (ไม่มีคำปลุก: แตะจอ / เสียงดัง) ·
   `pio_sr_model.py` / `make_release.py` ข้าม `srmodels.bin` เมื่อ SDK ของชิปไม่มี `espressif__esp-sr`

**บั๊กที่เจอระหว่างทาง (Watcher, T233):** `UiManager::present()` ของจอกลมวาดแถบละ 8 แถว แต่ 324 / 8 = 40.5 → แถบสุดท้ายอ่าน `srcOf[324..327]` เลยตาราง
(ค่าขยะ → แถวของ canvas เกิน 240) และเขียน 4 แถวใต้แถบ → แถบสุดท้ายสั้นตามจริงแล้ว

**ผล:** `cd firmware-s31 && pio run` ผ่าน — `firmware.bin` 3,687,264 B (69.3 %), RAM 91.7 KB · `make_release.py --board jc3636f118` ได้ factory (bootloader 0x2000)
+ app · build `esp32s3` / `watcher` / `jc3248w535` ผ่าน · host tests 4,543 ผ่าน (HEAD เดิมก็ 4,543) · **ยังไม่ได้ลองบนบอร์ดจริง** — สิ่งที่ต้องตรวจ: [[31-Guition-JC3636F118C-ESP32-S31]]
· เคล็ด: `$env:SCONSFLAGS="-k"` ก่อน `pio run` = เห็น error ทุกไฟล์ในรอบเดียว (ค่าปกติหยุดที่ไฟล์แรก)

**บนบอร์ดจริงของผู้ใช้ (COM11, ESP32-S31 rev v0.0 — สำรอง flash 16 MB โรงงานไว้ที่ `_backup/` ก่อนแฟลช):**
5. **บูตค้างหลัง `[UI] 240x240 square …`** (ไม่มี log ต่อ, ไม่รีบูต) — เฟรมแรกส่งด้วย DMA ของ LovyanGFX (`writePixelsDMA`) ไม่จบ: LovyanGFX 1.3.1 เขียน register
   ของ GDMA เองและไม่มี layout ของ S31 (`fillScreen` ที่ใช้ CPU เติม FIFO ก่อนหน้านั้นผ่าน) → `LGFX_JC3636F118.hpp`: `cfg.dma_channel = 0` (ทุกอย่างผ่าน FIFO) +
   SPI 80 MHz (Guition ใช้) → บูตครบ, push 360×360 = 22.5 ms (40 MHz = 35 ms)
6. `analogReadResolution() is not supported on ESP32-S31` ทุกบูต → `#if !defined(CONFIG_IDF_TARGET_ESP32S31)`
7. อ่าน console ไม่ได้เลยหลังแฟลช — log บูตออกก่อนเปิดพอร์ต และการกด RTS เองไม่รีเซ็ตชิป → `esptool --after hard-reset chip-id` แล้วเปิดพอร์ตทันที
   (dtr/rts ปิด) ได้ log ครบ · สคริปต์ Python ที่รันด้วย `-I` ไม่สน `PYTHONUTF8` → `sys.stdout.reconfigure(encoding="utf-8")` (log มีภาษาไทย)
8. **หน้าหลักใหม่ (ผู้ใช้ขอ "ล้ำสมัย เหมาะกับจอวงกลม"):** `RoundHud` วาด 360×360 เต็มจอ — รุ่นแรกคิด float / `fmodf` / `expf` ต่อพิกเซล = **90 ms/เฟรม** (~8 fps) →
   ตารางพิกเซลเชิงขั้วคำนวณครั้งเดียว (มุม 15 บิต + น้ำหนักนิ่ง + เลข segment/แท่ง) ต่อเฟรมเหลือ integer, ปุ่ม/ชื่อเกจวาดลงพื้นหลังเฉพาะตอนเปลี่ยน → **~17 ms**
9. heredoc ของ bash แปลง backslash-0 ในสตริง C++ เป็นไบต์ NUL จริง และ backslash-n เป็นขึ้นบรรทัดจริงในไฟล์ .cpp (ตามที่ CLAUDE.md เตือน) — แก้ด้วย Edit tool / ไฟล์ชิ้นส่วนแทน
10. ลำโพง/ไมค์: tone 1 kHz ส่งถึง DAC (echo ref 0.12) แต่ไมค์ไม่ขยับ · ไมค์ PDM ทั้งสองช่องได้ค่าเดียวกัน → รอผู้ใช้ยืนยันว่าลำโพงมีเสียงไหม
11. **AI หลุดบ่อย ("No reply to setup in 15 s", 1008 session already connected):** ws_write 1 KB ค้าง 3.6 วิ, setup 44 KB ใช้ 28 วิ — `nettest`:
    Wi-Fi 6 อัปโหลด **3.4 KB/s** เทียบ b/g/n จุดเดียวกัน **46.9 KB/s** → `WIFI_NO_11AX` ใน pins_config → `AgentSession` ตั้ง `esp_wifi_set_protocol(b|g|n)`
    (console `wifiproto ax|n` เทียบได้)
12. **หมุน knob ไม่มีอะไรเกิด:** interrupt นับได้ 0 บน S31 → อ่านด้วย `esp_timer` 1 kHz · ขา A เด้ง (bounce) มากกว่า B ~15 เท่า → debounce 3 ms ต่อขา
13. **หูฟังมีไมค์ (TRRS 4 ขีด) ในแจ็ค 3 ขีด เงียบ:** กราวด์หูฟังไม่แตะ → ได้ยินแค่ ซ้าย−ขวา ซึ่งเป็น 0 (ส่งเสียงเดียวกันสองข้าง) → `spkmode anti`
    (ช่องขวากลับเฟส, เก็บใน NVS) · ยังไม่ได้ยืนยันว่ารูกลมข้างสวิตช์คือแจ็ค 3.5 มม.
14. **หูฟัง Bluetooth (A2DP) — hybrid build:** libs ของ S31 เป็น BLE อย่างเดียว → `custom_sdkconfig` Bluedroid + Classic + A2DP; ปัญหาระหว่างทาง 6 ข้อ
    (core ในโปรเจค, PSRAM ถูกเปลี่ยนเป็น quad, `USB_CDC_ON_BOOT` ซ้อน, LE Audio ค้าง, sdkconfig เก่าทับ, header/lib ของ Bluedroid + controller BR/EDR) —
    รายละเอียดใน [[31-Guition-JC3636F118C-ESP32-S31]] · ลด bitpool ด้วย `esp_a2d_source_set_pref_mcc` → Earbuds X7e ปฏิเสธ START (stream ถูก reconfigure ระหว่าง START) → เอาออก
15. **เสียงหูฟัง BT "ขาดๆหายๆ กระตุก และเสียงเบา" (Earbuds X7e, 2026-12-06):** วัดระหว่างเล่นเพลงจาก SD: คิว 88 → 139 → 328 → 88 ms —
    Bluedroid หยุดดึง PCM เมื่อคิวส่งเต็ม (วิทยุเป็นของ Wi-Fi ชั่วขณะ: L2CAP congestion) แล้วดึงชดเชยได้ถึง 2 เท่า (`btc_a2dp_source.c` เก็บหนี้ไว้)
    แต่เพดาน 200 ms ของเราตัดเสียงที่ค้างทิ้ง = ข้ามเป็นช่วง ๆ · และหูฟัง **START สตรีมช้า 1–2 วิ** หลังพัก 3 วิ → ต้นคำตอบ AI 1–2 วิหาย (ring 0.5 วิเต็มแล้วทิ้ง)
    → `BtSpeaker.cpp` ใหม่: ring **4 วิ**, ตัดคิวเฉพาะเกิน 3 วิ, เริ่มเล่นเมื่อมี 150 ms (กันช่วงสะดุดของวิทยุ), clock drift แก้ด้วย resampler (≤0.4 %),
    ความหน่วงจาก START ช้าเรียกคืนด้วย**การย่อช่วงเงียบระหว่างคำ** (chunk 20 ms ที่ peak < 200 ต่อจากอีก chunk เงียบ ขณะคิว > 250 ms) — ไม่ตัดเสียงจริง ·
    **เสียงเบา:** (1) Claude ลด `aivolume` / `volume` เป็น 30 ตอนทดสอบหูฟังสาย (กราฟเสียงยกกำลังสอง = 9 %) → คืน 95 / 70 · (2) เพิ่ม **AVRCP absolute volume**
    แบบมือถือ (หูฟังรองรับ: ตั้ง 86 % ตอนต่อ, ปุ่มบนหูฟังแจ้งกลับมาแล้วจำไว้ NVS `btvol`; console `bt volume <0-100>`)
    · ผล: เพลง SD คิวนิ่ง 166–194 ms, pull gap ≤ 29 ms, underrun 0 · คำตอบ AI (นับ 1–6) START ~1 วิ → ย่อช่วงเงียบ 940 ms → คิว 956 → 150 ms ใน 3 วิ,
    ไม่มีตัด / underrun · บางช่วงลิงก์ส่งได้ช้ากว่าเวลาจริง 3–8 % (คิวโตทั้งที่ไม่มี stall) แม้ปิด session AI — ไม่ใช่ไมค์อัปโหลด และ `wifips none|min` ไม่ต่างกัน
    → สภาพคลื่น 2.4 GHz / หูฟังต่อมือถือพร้อมกัน; ถ้ายังสะดุด ขั้นต่อไปคือลด bitrate SBC (ต้องรอ reconfigure เสร็จก่อน START)
    · console ใหม่: `bt` แสดง buffered (max) / underruns / cut / pauses shortened / pull gap max / drift / headphone volume, `bt log on|off`, `wifips none|min|max`
16. **ยังกระตุก (AI น้อยลง, เพลง mp3 เยอะ):** (1) ลด bitpool แบบรอ reconfigure เสร็จก่อน START → หูฟังตัดการเชื่อมต่อทันทีที่ขอ reconfigure;
    Bluedroid ล้าง codec ที่เลือกไว้ทุกการเชื่อมต่อ → เลิกขอ (หลุดตอนขอ = ไม่ขออีก) · (2) เพลง SD ปกติ / BT ได้สิทธิ์ก่อน / ปิด Wi-Fi: บอร์ดป้อนทันเวลาทุกแบบ
    → เสียงหายในอากาศ · (3) กำลังส่ง ACL เดิมเพดาน **+4 dBm** → 0..12 dBm (ชิป −18..+18) + SBC **200 kbps** (จาก 328) ด้วยแพตช์
    `tools/pio_s31_bt_patch.py` (global `esp32ai_sbc_bitrate` ใน `btc_a2dp_source.c`; bitpool อยู่ในหัวเฟรม จึงไม่ต้อง reconfigure) — libs build ใหม่ 24 นาที ·
    รอผู้ใช้ฟัง (console `bt kbps <n>` / `bt power <dBm>` ปรับได้โดยไม่ต้อง build)
17. **วิทยุ / MP3 แทบไม่กระตุกแล้ว แต่ AI ยัง "ขาด ๆ หาย ๆ เป็นช่วง ๆ":** `bt` หลังทดสอบ: underrun 0, คิวสูงสุด 2.4 วิ, ย่อช่วงเงียบ 1,520 ms,
    pull gap สูงสุด 359 ms · ต่างจากเพลง: ระหว่างคำตอบ Wi-Fi รับเสียง Gemini (~64 KB/s) พร้อม A2DP และสตรีมเริ่มใหม่ทุกคำตอบ (START ช้า ~2 วิ → คิวค้าง) ·
    คิวที่ค้างคือเบาะกันเสียงเน็ตมาช้า แต่การย่อช่วงเงียบเดิม (ทุกช่วง > 20 ms จนคิวเหลือ 250 ms) ใช้เบาะหมด → ย่อเฉพาะตอนคิว > 1 วิ และเก็บ 120 ms
    แรกของทุกช่วงเงียบ · เพิ่ม log `[BT] sound …` ทุกครั้งที่สตรีมพัก (หูฟังเริ่มช้ากี่ ms, อากาศค้าง ≥ 100 ms กี่ครั้ง, คิวสูงสุด, บอร์ดป้อนไม่ทัน)
    ใช้คู่กับ `[Audio] จบคำตอบ` (เน็ตส่งเสียงทัน %) · `bt kbps` มีผลที่ START ถัดไป (Bluedroid คำนวณ bitpool ทุกครั้งที่สตรีมเริ่ม) · รอผู้ใช้ฟัง
    (Wi-Fi หลังแฟลช: hotspot HONOR X9d ไม่อยู่ในระยะ, katebooncho_2.4G auth หมดเวลา reason 2 — ต้องเปิด hotspot ก่อนทดสอบ)
18. **แจ็ค 3.5 มม. ไม่มีเสียงเลย (ลำโพง ปลั๊ก 3 ขีดและ 4 ขีด):** `spkmode anti` ค้างจากการทดสอบหูฟัง TRRS → ลำโพงที่รวมซ้าย + ขวาเป็นโมโนได้ 0 ·
    ตั้ง `spkmode left` (ได้ยินทุกการต่อสาย) · ถ้ายังเงียบ: เทียบกับเฟิร์มแวร์โรงงาน (เล่นออก PCM510x ตัวเดียวกัน) · รอผู้ใช้ฟัง
19. **รีบูตเองทุก ~15 นาที (`Reset reason: 5`, `Interrupt wdt timeout on CPU0`) — เจอใน log 30 นาทีขณะบอร์ดว่าง (4 ครั้ง):** ถอด stack สองคอร์ด้วย
    addr2line: core 0 = วิทยุ (`phy_track_pll_timer_callback` ใน esp_timer / `scan_next_channel` → `phy_change_channel` ใน Wi-Fi task) ถือ lock บัส I2C ภายใน
    (`regi2c_ctrl.c` `mux`) แล้วขอ `rtc_spinlock` ใน `temp_sensor_get_raw_value()` · core 1 = อ่านแบต (`uiTask` → `analogReadMilliVolts` →
    `adc_oneshot_read`) ถือ `rtc_spinlock` แล้วขอ lock บัส I2C = ABBA deadlock ใน IDF 6.1 (port S31) · อ่านใต้ `phy_get_lock()` ไม่พอ (เปลี่ยนช่องไม่ใช้ lock นั้น) ·
    แก้: task วิทยุทุกตัวผูก core 0 → อ่าน ADC ทุกครั้งใน task `adc_core0` ที่ผูก core 0 (`src/util/AdcRead.*`) · ทดสอบ `adcstress 60 raw` (แบบเดิม)
    ค้างภายใน 1 นาที (สองครั้ง) · `adcstress 540` (core 0): **อ่าน 1,715,056 ครั้งใน 9 นาที ไม่ค้าง**
20. **AI เล่านิทานผ่านหูฟัง BT บน hotspot "ขาดหาย 4 ครั้ง":** `[BT] sound …` ทุกช่วง: air stalls 0, ran dry 0 (BT สะอาด) แต่ `[Audio] จบคำตอบ` =
    เน็ตส่งเสียงทัน 66–70 % (กระตุก 2–3 ครั้ง นานสุด 2.6 วิ แม้บัฟเฟอร์ 3 วิ) · `ask` เดียวกันตอนปิด BT = 122 % ไม่กระตุก → TCP window 5,760 B / round trip
    ที่ยาวขึ้นเมื่อ Wi-Fi แบ่งวิทยุกับ A2DP (เดียวกับ T238) → `firmware-s31` `custom_sdkconfig`: TCP window 28,720 / send buffer 22,976 / recvmbox 22 ·
    ✅ ผู้ใช้ลองแล้ว: "AI ผ่านหูฟังไม่ขาดแล้ว"
21. **ผู้ใช้: แยกเฟิร์มแวร์ S31 ออกจาก S3 (กันบอร์ดอื่นพัง):** `firmware-s31/src` + `include` + `partitions_sr.csv` = สำเนาของตัวเอง (แบบ `firmware-p4/`),
    `platformio.ini` ชี้โฟลเดอร์ตัวเอง (`-I include` ด้วย — เดิม `-I ../include` จะดึง `pins_config.h` ของ S3), `make_release.py` อ่านเวอร์ชัน / secrets จาก
    `firmware-s31/` · `src/` / `include/` ของ S3 คืนเป็น HEAD (ก่อน T273) เว้นแก้บั๊ก Watcher `srcOf` · สำรองไว้ก่อนคืน: patch + ไฟล์ใหม่ 8 ไฟล์ ·
    S31 build ได้ image เท่าเดิม, S3 ทุก env build ผ่าน, host tests ผ่าน · path `src/…` ของงาน T273 ในข้อ 1–20 = `firmware-s31/src/…` แล้ว
22. **แจ็ค 3.5 มม. เงียบแม้ `spkmode left`:** แฟลชเฟิร์มแวร์โรงงานชั่วคราว (สำรอง 16 MB ของเราก่อน) → ผู้ใช้ได้ยินเสียงที่แจ็ค = ฮาร์ดแวร์ปกติ · แกะ image
    โรงงาน: `i2s_std_config_t` ขาเหมือนเรา (ไม่มี MCLK) แต่ `clk_src` = APLL (19) และมีแม่แบบ slot 16-bit ใน slot 32-bit (BCK 64 fs) · ของเรา XTAL 40 MHz →
    12.288 MHz ด้วยตัวหารเศษ = BCK สั่น ให้ PCM5100A (PLL จาก BCK) ไม่ล็อก → `firmware-s31`: APLL + slot 32-bit (`SPK_I2S_APLL_64FS`) · เขียน flash คืน
    + แฟลชใหม่ บูตปกติ ค่าตั้งครบ · ผู้ใช้: ยังเงียบ → แกะต่อ: DAC init ของโรงงานเริ่มด้วย pinMode(50, OUTPUT) + digitalWrite(50, !mute) — ใช้ GPIO 50
    ที่เดียวใน image = **XSMT (soft mute) ของ PCM5100A** ที่ไฟล์ Guition ไม่บอก → `DAC_XSMT_PIN 50` ขับ HIGH หลัง I2S เริ่ม · ปลั๊กผู้ใช้ TRRS (ขีดดำ 3 ขีด)
    → `spkmode anti` · ✅ ผู้ใช้: "หูฟังมีเสียงแล้ว" และลำโพงปลั๊ก 3 ขั้ว (ไม่มีไมค์) "เสียงออกปกติ" — ออกทั้งสองแบบ
23. **knob ใช้ไม่ได้ + ระดับเสียงสองที่ "ไม่ประสานกัน":** `knob` หลังหมุน: A 68 / B 84 changes แต่ 0 step (debounce 3 ms + Gray code ทิ้งการกระโดด 2 บิต)
    → อัลกอริทึม `iot_knob` (3 ms, debounce 2 tick, ขาที่เปลี่ยนก่อนบอกทิศ) แบบเฟิร์มแวร์โรงงาน · knob ปรับแค่เสียง AI → ปรับเพลง / วิทยุเมื่อกำลังเล่น
    (แบบปุ่ม VOL บอร์ดอื่น) · หน้าเล่นเพลงกับตั้งค่า "ความดังวิทยุ / เพลง" เป็นค่าเดียวกัน (ทดสอบ `set volume 50` → หน้าเล่นเพลง 50 %)
    · ผู้ใช้: "ขยับแค่ครั้งเดียวแล้วนิ่ง" (`knob`: A 126 / B 76 changes, net 0 — ขา A เด้งทำให้การจับคู่ "ขาไหนก่อน" เลื่อนครึ่งรอบ ทิศกลับสลับกัน)
    → ตารางสถานะเต็มรอบแบบ Ben Buxton (0 step) → พอร์ต iot_knob ทีละบรรทัด (0 step) → `knob log` (สัญญาณจริง 2 kHz): **ไม่ใช่ quadrature — แต่ละคลิก
    ดึงขาเดียวลง ~60–110 ms: A = ตามเข็ม, B = ทวนเข็ม** → นับ 1 step ต่อจังหวะ (ต่ำค้าง 2 ms หลังสูงค้าง 2 ms), จำลองกับ log: +3 / −3 · ✅ ผู้ใช้: "ขยับได้แล้ว"
25. **ระดับเสียงไม่เป็นมาตรฐานเดียว + "เพลง 1 → 5 → 0":** toast "เสียงเพลง / วิทยุ 95%" กว้างเกิน ~216 px → `drawFitted` ตัดท้ายเหลือ "…วิทยุ 9…" (เห็นหลักแรก)
    → toast สั้น "เสียงเพลง N%" / "เสียง AI N%", knob 1 % ต่อคลิก 0–100 ทั้งคู่ (AI floor 10 ออก, `Settings.cpp` ไม่รีเซ็ตค่าต่ำกว่า 10 เป็น 80 แล้ว), picker ระดับเสียง
    แสดงค่าจริง, บันทึก NVS แบบรวมคลิก (150 / 300 ms) · ทดสอบด้วย `knob step` + ภาพหน้าจอ: 20 → 17 "เสียง AI 17%", 35 → 31 "เสียงเพลง 31%"
26. **หมุนจอ 180° ไม่มีผล (แอป Flasher / ตั้งค่า):** `setRotation(3)` ตั้ง `_turn = 2` — เมนู (canvas) หมุน แต่หน้าหลัก HUD (native 360×360) push ตรงไม่สน `_turn`
    ทั้งภาพและการแตะ → `UiManager::frame()` กลับลำดับพิกเซลเมื่อ `_turn == 2` + `mapTouch()` native กลับ x / y · ภาพหน้าจอยืนยัน (บอร์ดผู้ใช้ตั้ง rotation 3 ไว้แล้ว)
27. **JBL Clip 3 ต่อไม่ได้ / เปิด Earbuds แล้วขึ้นชื่อ JBL:** incoming connection ของ Earbuds บันทึกด้วยชื่อที่ค้าง + disconnect ของความพยายามที่แพ้ทับสถานะ
    → ติดตามอุปกรณ์ของลิงก์จริง (`gLink`), อ่านชื่อจากอุปกรณ์ทุกครั้ง · JBL: `ACL link failed (0x11e)` = **Invalid LMP Parameters** ภายใน 0.2 วิ ทุกครั้ง แม้ปิด Wi-Fi
    (ไม่ใช่ coexistence) · หน้า Bluetooth บอกเหตุที่ต่อไม่สำเร็จ · รอบ 2: กำลังส่ง stock ก็ 0x11e, ไม่มีกุญแจเก่าของ JBL, แม้ลิงก์ ACL เปล่า
    (`bt name`) ก็ถูกปฏิเสธใน 0.2 วิ (ที่อยู่ปลอม = page timeout 5 วิ) → ความเข้ากันระดับ LMP ระหว่าง controller ของ S31 (IDF 6.1.1) กับ JBL
    · เทียบเฟิร์มแวร์โรงงาน (IDF 6.1-dev): ต่อ JBL ไม่ได้เหมือนกัน (page timeout แล้ว `Conn Exists 0x0b` ค้าง) แต่ต่อ Earbuds ได้ → **ข้อจำกัดของ S31 กับ JBL ตัวนี้,
    ไม่ใช่เฟิร์มแวร์เรา** · ปิดเรื่อง · เขียน flash คืนครั้งแรกไม่ติด (ตรวจด้วย `verify-flash` แล้วเขียนซ้ำ)
24. **"ต้องเปิดทั้งสองที่ 100 % จึงดัง — ตรวจระดับขยายเสียง":** มิเตอร์ใหม่ใน `audio`: ที่ 85–95 % เสียงพูด peak −1.5 dBFS, เพลง −5.7 dBFS (ถึง DAC เกือบเต็ม)
    แต่ RMS เสียงพูด ~−21 dBFS · บอร์ด ES8311 ขยาย +12.5..+25.5 dB ใน codec ส่วนบอร์ดนี้เพดาน 0 dB → `SPK_MAKEUP_GAIN` +6 dB + limiter −1 dBFS
    → เพลง RMS −22.0 → −16.4, AI −20.8 → −14.0 dBFS, ไม่ clip · รอผู้ใช้ฟัง

## T272 ตรวจความถูกต้องการเปลี่ยนโมเดลหลัก Gemini 3.8 Live → Gemini 4 Live

**ความต้องการ (2026-12-05, ผู้ใช้):** ตรวจว่าการเปลี่ยนโมเดลหลักจาก Live 3.8 เป็น Live 4.0 ถูกต้องตามข้อเปลี่ยนแปลงของ 4.0:
(1) เลิก `thinking_budget` / ระดับ `XHIGH` → ใช้ `thinking_level` (ไม่ระบุ / MINIMAL = เร็วแบบ 3.8) · (2) `thinking_level` LOW / MEDIUM / HIGH รับเฉพาะ
function แบบ `NON_BLOCKING` และเช็กสถานะด้วย `server_content.interaction_status` · (3) proactive audio ปิดไม่ได้ (`proactive_audio: false` = error) ·
(4) ถอด affective dialog (ต้องไม่ส่ง config นี้)

**เทียบเอกสาร Google (`aistudio.google.com/docs/models/gemini-4-live.md`, `live-api/thinking.md`, `tools.md`, `capabilities.md`, `api-reference/live.md`):**
`setup.generationConfig.thinkingConfig.thinkingLevel` (MINIMAL / LOW / MEDIUM / HIGH) · `thinkingBudget` / `XHIGH` ไม่รองรับ · default ของ 4 Live = NON_BLOCKING,
ที่ LOW+ ต้อง NON_BLOCKING และห้ามมี `scheduling` ใน FunctionResponse · `serverContent.interactionStatus` (`IN_PROGRESS` / `IDLE`) มากับ `turnComplete` ·
`proactivity.proactiveAudio: false` = error · `enableAffectiveDialog` ถูกถอดจาก schema

**ผลตรวจโค้ด (ครบ 4 เฟิร์มแวร์ `src/`, `firmware-p4/`, `firmware-s3-mini/`, `firmware-c3-mini/` + แอป Android `tools/mobile_app/`):**
1. Thinking ✓ — `Gemini 4 Live` (index 3) ไม่ส่ง `thinkingConfig` (= MINIMAL) · `Gemini 4 Live Thinking` (index 4) ส่ง `thinkingLevel` low/medium/high ·
   ไม่มี `thinkingBudget` / `XHIGH` ที่ไหนเลย · Android: `LiveGeminiService` ส่ง thinking เฉพาะรุ่น `gemini-3*`, `LiveWorker` เฉพาะ 3.8 Extended Thinking,
   `LiveVoiceAlertEngine` เฉพาะ 3.1 → `gemini-4-live` บนมือถือ = MINIMAL เสมอ
2. Function calling ✓ — `behaviorFor()`: Live4 = Blocking (tool เงียบ / ดึงเน็ต NON_BLOCKING + `SILENT` / `WHEN_IDLE` — ใช้ได้ที่ MINIMAL), Live4Thinking =
   NonBlocking ทุกตัว + `responseScheduling()` คืน nullptr (C3 ใส่ `SILENT` เฉพาะ Blocking) · `GeminiLiveClient` อ่าน `serverContent.interactionStatus` ทุกโมเดล
3. Proactive audio ✓ — ไม่มีการส่ง `proactivity` เลย (ทั้งบอร์ดและแอป)
4. Affective dialog ✓ — ไม่มีการส่ง `enableAffectiveDialog` เลย

**ทดสอบจริงกับ Google (P4 `COM5`, v4.9.34, `trace on`, ตั้งค่าเดิม model 3 / thinking 2 — คืนค่าแล้ว):**
- `gemini-4-live` (MINIMAL): `ask 25 คูณ 17` → `toolCall calculate` → toolResponse (BLOCKING) → "425 ค่ะ" · `ask อากาศกรุงเทพ` → `get_weather`
  (NON_BLOCKING, turnComplete ก่อน) → ผลมาใน 2.3 วิ → เล่าอากาศครบ
- `set model 4` (`gemini-4-live thinking=high`): `Setup complete` · `turnComplete` มี `interactionStatus` → log `turn complete … - still reasoning` ระหว่างคิด ·
  `get_weather` NON_BLOCKING → ตอบครบ · ไม่มี error / close ทั้งสองโหมด

**ที่ไม่ตรง (แก้ใน T272 ครบ 4 เฟิร์มแวร์):**
1. **ค่าเริ่มต้นยังเป็น 3.8 Live** — `SettingsData::model = 0` และค่า NVS ผิดถูกตั้งเป็น 0 → เครื่องใหม่ / ล้างค่าใช้ 3.8 ทั้งที่โมเดลหลักคือ 4 Live
   → ค่าเริ่มต้น = `LiveModel::Live4` (เครื่องที่เลือกโมเดลไว้แล้วไม่เปลี่ยน — บอร์ดที่ตรวจทั้ง P4 `COM5` และ WS154 `COM9` ตั้ง 3 ไว้แล้ว)
2. **เมนูตั้งค่าหมวด AI แสดง "3.1 Flash" เมื่อเลือก Gemini 4 Live / 4 Live Thinking** (S3 ทุกรุ่น + P4: `s.model == 0 ? … : (s.model == 1 ? … : "3.1 Flash")`)
   → ตารางชื่อย่อ `3.8 Live / 3.8 Thinking / 3.1 Flash / 4 Live / 4 Thinking` + `static_assert` ขนาดเท่า `LiveModel::Count`
3. log "AI ไม่ตอบ" บอกสาเหตุ proactive audio เฉพาะ 3.8 / 4 Live → ทุกรุ่นยกเว้น 3.1 (รุ่น Thinking ก็ปิด proactive audio ไม่ได้)
4. คอมเมนต์ / ค่า define เก่า: `AgentTools.h` (ตาราง behavior), `ModelFallback.h` (ลำดับ fallback), `GEMINI_MODEL` ใน `GeminiLiveClient.h` + `secrets.example.h`
   (ไม่ได้ใช้งานจริง) → `models/gemini-4-live`

**โหมดแปลภาษา — Gemini 4 Live Translate (ผู้ใช้ถามต่อ 2026-12-05):** 4 Live Translate เป็น drop-in upgrade (แค่เปลี่ยนชื่อโมเดล), รับ `system_instruction`
ตอนเริ่มเซสชัน (คงชื่อแบรนด์ / ศัพท์เฉพาะ / ระดับความสุภาพ), รับเสียงอย่างเดียว (PCM 16 kHz) ไม่รับข้อความ / tool และเปลี่ยน system instruction กลางเซสชันไม่ได้
- **ตรวจ:** ทั้ง 4 เฟิร์มแวร์ + Android ใช้ `models/gemini-4-live-translate` เป็นหลัก (fallback 3.5) ✓ · ไม่ประกาศ tool ✓ · สลับทิศ (`live swap` / แตะจอ) = ปิดแล้วเปิดเซสชันใหม่ ไม่ได้แก้กลางเซสชัน ✓ ·
  ผลเว็บของเซสชันเก่าถูกทิ้งด้วย `_sessionGen` ✓ · S3 / P4 กันข้อความ (แจ้งเตือน, เตือนความจำ, nudge) ระหว่างแปลตั้งแต่ T212 ✓
- **บั๊กที่เจอ — S3-mini / C3-mini:** `deliverAnnouncements()` ไม่มีเงื่อนไขโหมดแปล → เตือนความจำ / แจ้งเตือนราคาที่ดังระหว่างแปลจะถูกส่งเป็น `clientContent` ข้อความ
  เข้าเซสชันแปล (รับเสียงอย่างเดียว) → **แก้:** `if (_liveTranslate || _liveTranslatePending) return;` (รอจนกลับมาคุยกับผู้ช่วย เหมือน S3 / P4)
- **เพิ่ม system instruction (เฉพาะรุ่น 4):** `livelang::translateInstruction()` ใน `util/LiveLang.h` (host test `livelang_translate_instruction`) — แปลอย่างเดียว ไม่ตอบ/ไม่เติมคำเอง,
  คงชื่อแบรนด์ สินค้า บริษัท คน ticker และศัพท์เทคนิคเป็นต้นฉบับ (iPhone, Google, XAUUSD, RSI), ภาษาสุภาพเป็นธรรมชาติ, แปลเป็นไทยลงท้าย "ค่ะ" (เพศหญิง) / "ครับ"
  (เพศชาย) ตามเสียงผู้ช่วยที่ล็อกไว้ (เพศกลาง = ไม่กำหนด) · รุ่น 3.5 fallback ไม่ส่ง (เหมือนเดิม)
- **ทดสอบบน P4 `COM5` (แฟลช v4.9.36 + T272):** `tool live_translate {"target":"en","from":"th"}` → setup 652 B (มี instruction) → `translate session ready` ·
  `live swap` → `-> th` setup 741 B (เพิ่มคำลงท้าย "ค่ะ") → ready · เซสชันทำงาน ~2 นาทีไม่มี error · `live stop` → กลับ `gemini-4-live, resumed session` แล้วจึงส่งข้อความ
  "ออกจากโหมดแปลภาษาแล้ว" (ข้อความรอจนจบโหมดจริง) · **ยังไม่ได้ฟังคำแปลจริงกับ instruction:** เสียง TTS จาก PC ไม่ถึงไมค์บอร์ด (เสียงไทย
  `Microsoft Pattara` ใช้ผ่าน System.Speech ไม่ได้, เสียงอังกฤษไม่มี transcript) → ต้องลองพูดจริง เช่น "อยากซื้อ iPhone ที่ Apple Store" แล้วดูว่าคำแปลคง "iPhone" / "Apple Store"
- Wi-Fi ช่วงทดสอบอ่อน (`rssi -74`): uplink ช้าจนบอร์ดลดไมค์เป็น 8 kHz เอง (กลไกเดิม) — ไม่เกี่ยวกับการแก้นี้

**P4 ไม่มีการแก้โหมดแปลของ T247 / T251 (พบระหว่างตรวจ, ผู้ใช้สั่งใส่ให้ P4):** `firmware-p4/src/util/LiveLang.h` เป็นรุ่นเก่า → บน P4 "ปิดโหมดภาษา",
"ปิดโหมดการแปล", "ปิดโหมดแล้วไปภาษา", "Turn off the mode" ไม่หยุดการแปล, "หยุดแปล" ที่ได้ยินเป็น "หยุดแป๊บ" ไม่หยุด และผู้ช่วยพูด "เปิดโหมดแปลให้แล้ว"
โดยไม่เรียก tool ก็ไม่มีอะไรเกิดขึ้น
- **พอร์ต:** `LiveLang.h` = ฉบับ S3 (`stopWord` คำเพิ่ม, `stopWordAlone`, `claimsInterpreterOn`) · `AgentLiveModes.cpp`: `checkInterpreterClaim()`, `_liveLeftAt`, `stopWordAlone`
  ใน `liveOnInput`, ข้อความออกจากโหมด "ขอแปลอีก = เรียก use_tool live_translate ใหม่" · `AgentSession.cpp` เรียก `checkInterpreterClaim()` ตอนจบ turn ·
  console `live said <text>` (`CMD_LIVE_SAID`) · ส่วนปุ่ม BOOT (บอร์ดไม่มีทัช) ไม่ได้พอร์ต — P4 มีทัช
- **ทดสอบบน P4 `COM5`:** `live said ฉันเปิดโหมดแปลภาษาไทยเป็นภาษาอังกฤษให้แล้วนะคะ` → เปิดแปล th→en เอง · `live said เปิดโหมดล่ามภาษาญี่ปุ่นให้แล้วค่ะ` → th→ja
  และแปลเสียงพูดจริงในห้องเป็นญี่ปุ่นถูกต้อง (มี system instruction ของ T272) · `live heard ช่วยปิดโหมดภาษาด้วยนะ` → หยุด · `live heard เดี๋ยวหยุดแป๊บนึงนะ` → ไม่หยุด (ถูก)
  · `live heard หยุดแป๊บ` → หยุด · `live said ตอนนี้ยังเปิดโหมดแปลไม่ได้ค่ะ` / `…เปิดโหมดแปลไหมคะ แล้ว…` → ไม่เปิด (ถูก) · ค่าบอร์ดไม่เปลี่ยน (model 3 / thinking 2)
- **ขนาด image P4:** `esp32p4-r3` 6,533,328 B (เดิม v4.9.36 6,528,880 — T272 เพิ่ม ~4.4 KB) ยังอยู่ในช่อง 6,553,600 ·
  **env `esp32p4-r3-zigbee` (ทดลอง ไม่อยู่ใน release) = 6,574,768 B เกินช่อง 21,168 B** — เกินมาตั้งแต่ v4.9.35 แล้ว (T270 Smart Life ไฟ / IR เพิ่ม image ปกติ
  22,720 B ขณะที่ env นี้เหลือ ~17 KB)
- **แก้ขนาด env zigbee (ผู้ใช้สั่งต่อ):** `riscv32-esp-elf-nm -S firmware.elf | grep ROOT_CA` เจอ `WEB_ROOT_CA_PEM` 3 ชุด (8,567 B) + `GOOGLE_ROOT_CA_PEM` 3 ชุด
  (4,146 B) — `static const char X[]` ใน header ถูกคัดลอกลงทุก .cpp ที่ใช้ (`WebTools.cpp`, `WebToolsCommon.h`, `GzipHttpStream.h`, `GeminiLiveClient.cpp`,
  `TextModelClient.cpp`, `MarketAnticipation.cpp`) → เปลี่ยนเป็น `inline const char X[]` (C++17: ลิงก์เกอร์รวมเหลือชุดเดียว) ใน `GoogleRootCA.h` ทั้ง 4 เฟิร์มแวร์
  + `tools/gen_root_ca.py` (สร้างใหม่ได้ไฟล์เดียวกันทุกไบต์ ใบรับรองเหมือนเดิม) → **zigbee 6,549,328 B (เหลือ 4,272 B)**, `esp32p4-r3` 6,507,888 B — ลด 25,440 B ·
  แฟลช `esp32p4-r3` บน `COM5`: Gemini (Google roots) + `get_weather` (open-meteo) + `get_market_quote` (TradingView) ผ่าน TLS ครบ

**แอป Android PersonalAIBot-Mobile (ผู้ใช้สั่งตรวจต่อ, แอป 2.2.11 → 2.2.12):**
- **ตรวจ (ถูกต้องอยู่แล้ว):** `ModelConfig.DEFAULT_LIVE_MODEL` / `SEED_LIVE_MODELS` นำด้วย `gemini-4-live` (จัดลำดับตามเวอร์ชัน 4.0 > 3.8, รุ่น Thinking ท้าย) ·
  `LiveGeminiService.supportsThinkingLevel()` ส่ง `thinking_config` เฉพาะ `gemini-3*` → รุ่น 4 = MINIMAL · `LiveWorker` ส่ง thinking เฉพาะ 3.8 Extended Thinking,
  `LiveVoiceAlertEngine` เฉพาะ 3.1 · ไม่มี `thinking_budget` / `XHIGH` / `proactivity` / `enable_affective_dialog` ที่ไหนเลย · tool ไม่ระบุ `behavior`
  (= NON_BLOCKING ค่าปกติ) และไม่ส่ง `scheduling` · `esp32/CloudCheck` ทดสอบ key ด้วย `gemini-4-live` · โหมดแปลใช้ `gemini-4-live-translate` + fallback 3.5
  + ล็อกเสียง (T269) + ไม่ส่ง tool / ข้อความ
- **ที่แก้ (`LiveSpecialistService.kt`):** (1) **กด "พัก" ระหว่างแปลยังส่ง `audioStreamEnd` ให้รุ่น 4** — T269 เลิกส่งเฉพาะบนบอร์ด (บนบอร์ดเคยทำให้หลอนแปลประโยคเก่าซ้ำ)
  → `sendsAudioStreamEnd(mode, model)` ข้ามเฉพาะ 4 Live Translate (โหมดประชุม / fallback 3.5 ยังส่ง) โดยจำ `currentModel` ของเซสชัน
  (2) `system_instruction` ตอน setup ให้รุ่น 4 (`translateInstruction()`, ข้อความเดียวกับบอร์ด; ค่ะ/ครับ ตามเพศของเสียงที่ล็อกใน `GeminiVoiceProfiles`; รุ่น 3.5 ไม่ส่ง)
- **ทดสอบ:** `:composeApp:testDebugUnitTest` **712 tests, 0 failures** (เพิ่ม 3: instruction ตามภาษา/เพศเสียง, fallback ไม่มี instruction, ไม่ส่ง audioStreamEnd ให้รุ่น 4)
  · build `dist/PersonalAIBot-Mobile.apk` 2.2.12 · ยังไม่ได้ลองบนมือถือจริง

**บทเรียน:** เพิ่มค่าใน enum ที่มีตารางคู่ ให้หา `== 0 ? … :` แบบ ternary ที่เดาว่าค่าที่เหลือคือตัวสุดท้ายด้วย (static_assert จับได้เฉพาะตาราง)

---

## T271 ถอด Smart Gauge (หน้าปัดรถ) ออกจากทุกบอร์ด + เก็บซอร์สไว้ใน branch `smart-gauge`

**ผู้ใช้ (2026-12-04 → 05):** 1) "แก้เฟิร์มแวร์ ตัว ESP32-S3 รุ่น จอ 2.8 เอา ฟีเจอร์ Smart Gauge ออกทั้งหมด" → ทำเฉพาะ ES3C28P ด้วย `VEHICLE_DASH=0`
แล้วแฟลชลงบอร์ด (COM3) · 2) "แบบนี้ดีกว่า เก็บซอร์สเวอร์ชั่นที่มี Smart Gauge ไว้ แยกไว้ต่างหาก เผื่อไว้ใช้ในอนาคต แล้วเอาตัว Smart Gauge ออกจากทุกบอร์ด"

**เก็บซอร์ส:** git branch **`smart-gauge`** = `c3c7b24` (v4.9.35 / T270 — เวอร์ชันสุดท้ายที่ ES3C28P, ES3C35P, JC3248W535, Zhengchen, CHD box มีหน้าปัด)
· ในเครื่องเท่านั้น (โค้ดไม่ขึ้น GitHub, T178 — hook `pre-push` ปฏิเสธ) · วิธี build / นำกลับ: หัวหน้า [[16-Vehicle-Dash]]

**ถอดออก (ลบโค้ดจริง ไม่ใช่แค่ปิดแฟล็ก):**
- `src/vehicle/` ทั้งโฟลเดอร์ (21 ไฟล์), `src/ui/DashScreen.*`, `tools/obd_log.py`, `tools/dash_preview/`, `host_tests/test_vehicle.cpp` / `test_obd.cpp` (รวม 33 ไฟล์)
- `main.cpp`: เปิด/ปิดหน้าปัด, console `dash` / `obdlog` (+ help), `gVehicle.begin`, TLS ใน PSRAM ตอน BLE OBD · `SettingsScreens.cpp`: เมนูหน้าปัดรถ,
  หมวด "วิทยุ & รถ" / "วิทยุ / MP3 & หน้าปัด" → "วิทยุ / เพลง" / "วิทยุ / MP3" (`openCatMediaDash` → `openCatMedia`)
- tool `vehicle` + `vehicleEnabled` / `vehicleAction` / `deferVehicleCall` / `handleVehicle` (คำเตือนเครื่องร้อน/ไม่ชาร์จ) / `VehicleJob` /
  `connected.vehicle_dash` ใน `src/`, `firmware-s3-mini/`, `firmware-c3-mini/` (สองตัวหลังมีแต่ฟังก์ชันว่าง + ข้อความประกาศ tool) · P4 ไม่มีโค้ดนี้แล้วตั้งแต่ T149
- หน้าหลัก 320x240 (`FaceScreen`): ไม่มีปุ่มหน้าปัด / `openDash` · ปุ่ม ♫ ไปอยู่ที่ x 297 (ที่เดิมของหน้าปัด) แตะได้ถึงขอบจอ, ปุ่มภาษาไป x 256
- `platformio.ini`: ลบ env `esp32s3-ble` และ `-DVEHICLE_DASH=0` + `build_src_filter` ของ ws154 / sp154 / watcher · `pins_config.h`: ลบ `VEHICLE_DASH` ทั้ง 4 ที่
  (รอบแรกที่ทำ `[s3_base]` ให้ ES3C28P แยกจากบอร์ดอื่นถูกยกเลิก — ไม่จำเป็นแล้ว) · `firmware-s3-tcp` กลับเป็นเหมือนเดิม
- คงไว้: การนำทางจากมือถือ (wiki 18), `.gitignore` `logs/` (log OBD เก่าในเครื่องมี VIN) · ค่าตั้งหน้าปัดใน NVS ของบอร์ดที่เคยใช้ค้างไว้เฉยๆ ไม่มีผล

**ผล:** build ผ่าน — `firmware.bin` เทียบ v4.9.35: ES3C28P 5,057,856 → **4,928,832 B** (−126 KB), ES3C35P 5,059,872 → 4,930,800, JC3248W535 5,056,400 → 4,927,312, XH-S3E-AI 3,644,816 → 3,644,048, Xmini-C3 2,446,464 → 2,445,408 · ws154 / sp154 / watcher / zhengchen / chdbox / P4 build ใน release · host tests **4,532 checks ผ่าน** (เดิม 4,950: ลบชุดทดสอบหน้าปัด/OBD 418 checks) · ออกใน **release v4.9.36**

**ทดสอบบนบอร์ดจริง (2026-12-05, ES3C28P บน COM3, `config` = `"board":"ES3C28P (ESP32-S3)"`):** แฟลช v4.9.36 → `help` ไม่มีคำสั่งหน้าปัด, `dash` = "unknown command", `tools` 54 ตัว ไม่มี `vehicle`, หน้าหลักไม่มีปุ่มหน้าปัด (♫ มุมขวาล่าง + ปุ่มภาษาข้างๆ), `ui tap 310 225` (ที่เดิมของปุ่มหน้าปัด) เปิดเครื่องเล่นวิทยุ, เมนูตั้งค่าหน้า 2 หมวด "วิทยุ / เพลง" · ไม่ได้เปลี่ยนค่าตั้งใดๆ

**บทเรียน:** การเปิด/ปิดฟีเจอร์ต่อบอร์ดใน `platformio.ini` — env ที่ `extends` จะได้ `build_src_filter` ของ env แม่ไปด้วย และ `-D` ซ้ำค่าต่างกันจะเตือน
redefined ทุกไฟล์ → ถ้าต้องแยกบอร์ดเดียวออกจากกลุ่ม ให้ย้ายค่าร่วมไป section กลาง (เช่น `[s3_base]`) · ก่อนลบฟีเจอร์ใหญ่ เก็บไว้เป็น branch ในเครื่อง (ไม่ต้องก๊อปโฟลเดอร์ซ้ำใน repo)

---

## T269 โหมดแปลภาษา (Gemini 4 Live Translate) แปลประโยคเก่าซ้ำ + เสียงเปลี่ยนชาย/หญิงไปมา

**วันที่:** 2026-12-04  
**อาการ (รายงานจากผู้ใช้ + log จริงจาก `COM5` `JC4880P443C` `ESP32-P4`):**
1. หลังอัปเดต `COM5` เป็น `v4.9.34` (`models/gemini-4-live-translate`, ไม่ส่ง `speechConfig`, ส่ง `audioStreamEnd`) ในทิศ `en → th` หลังพูด `"How are you today?"` เมื่อผู้ใช้พูดประโยคใหม่ 3 ครั้ง (`14:58:15`, `14:58:23`, `14:58:44` แม้คั่นด้วย `"I'm fine. Thank you. And you?"` แล้ว) โมเดลกลับหลอนถอดเป็น `"How are you today?"` และแปลซ้ำประโยคเดิมทั้ง 3 ครั้ง (ฝั่งบอร์ดปกติทุกอย่าง: `up ~44.5 KB/s`, `down ~47.9 KB/s`, `dropped 0`, `speaker ref 0.0000`)
2. เมื่อลองถอยกลับไป `models/gemini-3.5-live-translate-preview` อาการแปลซ้ำหาย แต่ผู้ใช้พบว่า **เสียง AI ตอนแปลเปลี่ยนไปมา ชายบ้าง หญิงบ้าง สำเนียงเปลี่ยนบ้าง**

**สาเหตุที่แท้จริง (ทดสอบ A/B ผ่าน Python WebSocket ตรงกับ Google Live API โดยไม่ผ่าน ESP32):**
1. **ทำไมเสียงเปลี่ยนชาย/หญิง/สำเนียง:** ทั้ง `3.5-live-translate-preview` และ `4-live-translate` (เมื่อไม่ส่ง `speechConfig`) ใช้ **instant voice replication** เลียนเสียงจากคลิปไมค์สด ซึ่งเสียงจากไมค์บอร์ด + เสียงห้องทำให้โมเดลเดาเพศ/สำเนียงคลาดเคลื่อนหลังช่วงเงียบ · รุ่น **3.5 ไม่รองรับล็อกเสียง** (วัด pitch จริงเมื่อส่ง `Aoede` vs `Charon` ได้ `109 Hz` vs `104 Hz` เสียงชายเท่าเดิม เปลี่ยนแค่คำลงท้าย `ค่ะ/ครับ`) แต่รุ่น **4 รองรับ `speechConfig.voiceConfig.prebuiltVoiceConfig.voiceName`** (วัด pitch จริง: `Aoede = 171–193 Hz` หญิงนิ่งตลอด, `Charon = 122–139 Hz` ชายนิ่งตลอด)
2. **ทำไมรุ่น 4 หลอนแปลประโยคเก่าซ้ำ (`"How are you today?"`):**
   - เมื่อ **ไม่ล็อกเสียง** (เปิด instant voice replication) รุ่น 4 เก็บคลิปเสียงก่อนหน้าเป็น reference ของ voice cloner แล้วหลอนเอาเนื้อความเก่ามาปน/แปลทับประโยคใหม่ (`"I am fine, thank you, and you?"` → `"How are you today?"`) หรือค้างเงียบ **ล้มเหลว 7/10 รอบ**
   - เมื่อส่ง **`audioStreamEnd: true`** ให้รุ่น 4 (ทั้งที่รุ่น 4 เป็น continuous streaming และเอกสารทางการไม่ได้ให้ส่ง) แม้จะล็อกเสียง `Aoede` แล้วก็ยังหลอนซ้ำประโยคเก่าได้
   - เมื่อ **ล็อกเสียงด้วย `prebuiltVoiceConfig` (ปิด voice replication) + ไม่ส่ง `audioStreamEnd`** ให้ `models/gemini-4-live-translate`: ทดสอบซ้ำ **8 รอบ** (ทั้งชุด noise burst / bandpass / clipped และชุด soft+noise) → **หลอนแปลประโยคเก่าซ้ำ 0/8 รอบ** และเสียงคงที่ 100%

**การแก้ไข (ครบทั้ง 4 สายเฟิร์มแวร์ + แอป Android):**
1. **ใช้ `models/gemini-4-live-translate` เป็นหลักพร้อมล็อกเสียงพรีเซ็ตตามเสียงผู้ช่วย (`_cfg.voice` / `settings.voiceName`)** ผ่าน `generationConfig.speechConfig.voiceConfig.prebuiltVoiceConfig.voiceName` (คง fallback อัตโนมัติไป `models/gemini-3.5-live-translate-preview` โดยไม่ส่ง `speechConfig` ตอน fallback):
   - P4: `firmware-p4/src/agent/AgentLiveModes.cpp`, `AgentSession.cpp`, `AgentController.h`
   - S3: `src/agent/AgentLiveModes.cpp`, `AgentSession.cpp`, `AgentController.h`
   - S3-mini & C3-mini: `firmware-s3-mini/src/agent/AgentLiveTranslate.cpp`, `firmware-c3-mini/src/agent/AgentLiveTranslate.cpp` + `AgentSession.cpp`
   - Android: `tools/mobile_app/composeApp/.../ModelConfig.kt`, `LiveSpecialistService.kt`, `SpecialistSessionController.kt`, `JarvisViewModel.kt`, `TranslateScreen.kt` + unit tests
2. **ไม่ส่ง `audioStreamEnd: true` เมื่อใช้ `models/gemini-4-live-translate`:**
   - P4 & S3 (`AgentMic.cpp`): ส่ง `audioStreamEnd` เฉพาะโหมดประชุม/ฝึกออกเสียง (`transcribe-live`) และตอน fallback ไป `3.5-live-translate-preview` เท่านั้น พร้อมกันเสียงรบกวนสั้นๆ (`_liveVoiced >= 3`, `>= 120 ms`)
   - S3-mini & C3-mini (`AgentMic.cpp`): ข้าม `sendAudioStreamEnd()` ใน `endUtterance()` เมื่อรัน `gemini-4-live-translate` (มี 1.5 s VAD hangover ปิดท้ายประโยคอยู่แล้ว)

**ผลทดสอบ (2026-12-04):**
- **Host unit tests:** `4,902 checks, 0 failures` (tool declarations `18,383 B < 18.5 KB`)
- **Android unit tests (`:composeApp:testDebugUnitTest`):** `709 tests, 0 failures, 0 errors`
- **Build ครบ 4 สายเฟิร์มแวร์:** `firmware-p4` (`esp32p4-r3`), `src` (`esp32s3`), `firmware-s3-mini` (`xh-s3e-ai`), `firmware-c3-mini` (`xmini-c3`) ผ่านทั้งหมด
- **แฟลช + ทดสอบจริงบน `COM5` (`JC4880P443C`, `ESP32-P4 rev v3.2`):**
  - `tool use_tool live_translate` (`th → en`) → `[Live] setup: models/gemini-4-live-translate -> en, voice Aoede` → `translate session ready` ✓
  - `live swap` (`en → th`) → `[Live] setup: models/gemini-4-live-translate -> th, voice Aoede` → `translate session ready` ✓
  - `live stop` → กลับมา `gemini-4-live, resumed session` → `sleep` ✓

---

## T268 ESP32-P4 (rev v3.2 / ECO7) อัปเดตผ่าน ESP32-AI-Flasher ไม่ได้ — แจ้ง "ไม่พบตารางพาร์ติชัน"

**วันที่:** 2026-12-04  
**อาการ (รายงานจากผู้ใช้ + จำลองซ้ำบนบอร์ดจริง `COM5`):**
- บอร์ด `JC4880P443C` (`ESP32-P4` ต่ออยู่ `COM5`, รันเฟิร์มแวร์ `v4.9.29`) สั่ง **อัปเดต** ผ่านแอป `ESP32-AI-Flasher` ไม่ได้ ขึ้นแจ้งเตือน `"ไม่พบตารางพาร์ติชันของ PersonalAIBot ในบอร์ด (บอร์ดใหม่ / เฟิร์มแวร์อื่น) — ใช้ \"ติดตั้งใหม่ทั้งหมด\""` ทั้งที่บอร์ดมีตารางพาร์ติชันครบปกติ (`app0 @ 0x10000, size = 0x640000 / 6.25 MB`)

**สาเหตุที่แท้จริง (ตรวจจากซิลิคอนจริง + `esptool/targets/esp32p4.py`):**
- ชิปบน `COM5` เป็น **`ESP32-P4 (revision v3.2)`** (ECO7, `EFUSE_BLOCK1` word 2 `0x5012D04C = 0x47054a32`, `rev = 302`, `EFUSE_RD_REPEAT_DATA1_REG 0x5012D034 = 0x0`)
- ตั้งแต่ซิลิคอน **ECO6 (`v3.1`, rev `301`) และ ECO7 (`v3.2`, rev `302`)** เป็นต้นไป Espressif เปลี่ยนค่าเริ่มต้นในโหมด ROM download ให้**ปิดไฟเลี้ยง flash และ pad group ไว้ก่อน** (หลังเปลี่ยนค่าเริ่มต้น 1.8 V → 3.3 V)
- ตัวแฟลชของเราทั้ง 3 ตัว (`tools/pc_flasher`, `tools/mobile_app/esp32`, `tools/pc_app/esp_flash.py`) สั่ง `SPI_ATTACH` และ `SPI_FLASH_MD5` / `ReadJedec` โดยไม่ได้เปิดไฟเลี้ยง flash ก่อน ทำให้ ROM อ่านได้ค่า 0 ล้วน (`md5(0x00 * 32) = 70bc8f4b...`) แทน MD5 จริงของ entry `app0` (`4b0b82fc...`) → `App0Size()` คืน `null` → ขึ้น `"ไม่พบตารางพาร์ติชัน"` และมีผลกับ **สแกนบอร์ด (JEDEC)** / **สำรอง flash** / **ติดตั้งใหม่ทั้งหมด** บน P4 ECO6/ECO7 ด้วย

**การแก้ไข (เพิ่มลำดับ `PowerOnFlash()` ตามฮาร์ดแวร์ ESP32-P4 ECO6/ECO7 ครบทั้ง 3 ตัว):**
1. **`tools/pc_flasher/Shared/EspFlash.cs` + `BoardScan.cs` (`ESP32-AI-Flasher.exe` `2.6.0 → 2.6.1`):**
   - เพิ่ม `Loader.PowerOnFlash(int? chip)`: เช็กซิลิคอนจาก `0x5012D04C`; เฉพาะ `ESP32-P4` rev `301`/`302`:
     - ถ้า `rev == 302` และ eFuse `DOWNLOAD_MODE_XPD_ON` (`0x5012D034` bit 16) ถูกเผาไว้ → เคลียร์เฉพาะบิต `PMU_DATE_FLASH_FORCE_ON` (`0x3`) ใน `0x501153FC` (แก้บั๊ก ROM ECO7 ตอนเข้า download รอบสอง)
     - นอกนั้น → เปิด `LP_SYSTEM_REG_ANA_XPD_PAD_GROUP_REG` (`0x5011010C = 1`, รอ 10 ms) + ลำดับเปิด LDO flash (`0x501151BC` / `0x501151B8` / `0x501153FC`, รอ 1 ms / 2 ms)
   - เรียก `PowerOnFlash()` ก่อน `AttachFlash()` / `ReadJedec()` ทั้ง 3 เส้นทาง: **Flash (อัปเดต + ติดตั้งใหม่ทั้งหมด)**, **Backup (สำรอง flash)** (จัดลำดับให้ `AttachFlash()` ก่อน `ReadJedec()` ด้วย), และ **BoardScan (สแกนบอร์ด)**
2. **`tools/mobile_app/esp32/` (`EspLoader.kt`, `FlashJob.kt`, `BoardScan.kt`) (`ESP32-AI-Flasher.apk` `2.5.0 → 2.5.1`, แอปใหญ่ `2.2.9 → 2.2.10`):** พอร์ต `powerOnFlash()` + เรียกครบทั้ง 3 เส้นทางเหมือนกัน
3. **`tools/pc_app/esp_flash.py`:** เพิ่ม `Loader.power_on_flash()` ก่อน `attach_flash()`

**ผลทดสอบ (2026-12-04):**
- **Unit tests (จำลอง `FlashNeedsPower` บน P4 ECO7 v3.2 + เคส `DOWNLOAD_MODE_XPD_ON` + P4 v1.3):** C# **59/59** ผ่าน · Android `:esp32` ผ่านครบ · Python **16/16** ผ่าน
- **Build binaries:** `dist/ESP32-AI-Flasher.exe` (`2.6.1`, 326 KB) + `dist/ESP32-AI-Flasher.apk` (`2.5.1`, 921 KB) ผ่าน 0 errors
- **ทดสอบจริงบน `COM5` (`ESP32-P4 rev v3.2`, อ่านอย่างเดียว + hard reset กลับเฟิร์มแวร์เดิม):**
  - C# Flasher: `connect=True, chip=18 (ESP32-P4), app0=6553600 (0x640000), jedec=0x184068 (16 MB, Boya)` ✔
  - Python `esp_flash.py`: `connect=True, chip_id=18 (ESP32-P4), app0_size=6553600 (0x640000)` ✔

---

## T267 Xmini-C3 ส่ง setup ล้มเหลววนซ้ำ (`transport_poll_write(0)` / RAM 2 KB) + บอร์ดที่อัปเดตไม่รู้จัก tool SMC

**วันที่:** 2026-12-04  
**อาการ (รายงานจากผู้ใช้ + จำลองซ้ำบนบอร์ดจริง `COM6` / `COM3`):**
1. **`Xmini-C3` (`COM6`, No PSRAM):** หลังคุยและเรียก tool แล้วหลับ/ตื่นใหม่ ส่ง setup ~38 KB ล้มเหลวซ้ำทุกรอบ `E transport_ws: Error transport_poll_write(0)` → `Send failed (2048 bytes)` → `Setup send failed after 35750/38528 bytes` พร้อม `[Health] LOW internal RAM: min 2 KB (largest 1 KB)` · ระหว่าง AI พูดมี `JSON parse error: NoMemory` + เสียงหาย (`gemini_dropped: 49113`) และ `market_chart` ล้ม `reply of 8027 B does not fit the heap (largest 7668 B)`
2. **บอร์ดที่อัปเดตแล้วไม่รู้จัก tool บางตัว เช่น SMC (`COM3` `ES3C28P` `v4.9.32`):**
   - ตรวจ `CONFIG` บน `COM3` พบ `"finance": false` ทำให้ชุดเครื่องมือการเงินทั้ง 11 ตัว (`market_chart` รวม `view="smc"` / `signals` / `patterns`, `market_analysis`, `market_overview`, `price_alert`, `market_anticipation` ฯลฯ) ไม่ถูกประกาศให้โมเดล
   - แม้เปิด `finance: true` แล้ว, คำอธิบายหลักของ `market_chart` ใน `AgentTools.cpp` ไม่ได้ระบุคำว่า `SMC`, `signals`, `patterns` (อยู่เฉพาะในคำอธิบายพารามิเตอร์ `view`) ทำให้ `about_me` ไม่รายงานความสามารถ SMC และใน prompt เขียนย่อ `= view signals` / `= view patterns` (ไม่ซ้ำชื่อ `market_chart`) จน `gemini-4-live` บางครั้งรับคำแล้วไม่เรียก tool

**สาเหตุที่แท้จริง (วัดจริงจาก `MEM` + `DIAG` บน `COM6`):**
- `EpisodicLog::Options` บน C3 ใช้ค่าเริ่มต้น `workingTurns = 24, maxTurnBytes = 1500` (โตได้ถึง 36 KB ใน SRAM ภายใน) แม้ prompt ใช้แค่ 6 เทิร์น / 1,200 B → หลังคุยและรับผล `market_chart` ฮีปแตกจาก `largest 30 KB → 16 KB` ถาวร พอเปิด TLS (~35 KB) เหลือ RAM 10–12 KB (ก้อนใหญ่สุด 1–5 KB) ทำให้ LwIP จอง TCP TX pbuf ไม่ได้และค้าง `transport_poll_write(0)` ครบ 10 วิทุกครั้ง
- ระหว่าง `sendSetup()` คิว `_outbox` สะสมได้ 2 เฟรม × 2 KB + เฟรมที่กำลังส่ง + เฟรมใน `FragWriter` = 8 KB พร้อมกัน, `kReadBuf` กิน 4 KB ตลอดเวลา, `kInboxDepth = 6` (12 KB), `AgentMic` มีบัฟเฟอร์ซ้ำ 4 ตัว (รวม `refChunk` ที่ไม่ได้ใช้เพราะ `AUDIO_ECHO_REF=0`), stack หลาย task เหลือเกินจำเป็น, `PhoneLink` ยิง TCP probe ชนกับช่วงส่ง setup และ `OtaUpdater::dailyCheck()` พยายามเปิด TLS ซ้อนขณะ Live เปิดอยู่

**การแก้ไข:**
1. **`firmware-c3-mini/` (คืน SRAM ถาวร ~11 KB + กันฮีปแตกสูงสุด 25+ KB + ลดพีคตอนส่ง setup 6 KB):**
   - `AgentInternal.h`: จำกัด `episodeOptions()` เป็น `workingTurns = 8, maxTurnBytes = 600`
   - `GeminiLiveClient.h/.cpp`: ลด `kFragBytes 2048 → 1024` (พอดี 1 TCP MSS) + pace `enqueueFrag` ให้รอใน `_outbox` ไม่เกิน 1 ชิ้น (`<= 2 KB`), ลด `kReadBuf 4096 → 2048`, `kInboxDepth 6 → 4`, `kIoStack 6144 → 4864`, คืน `_tx`/`_pcm` ทุกครั้งเมื่อ `Disconnected`
   - `AgentMic.cpp`: แชร์บัฟเฟอร์ `gSharedMicChunk` ระหว่าง `drainPreroll` กับ `handleAudioInput` และตัด `refChunk` เมื่อ `AUDIO_ECHO_REF == 0` (−2,560 B `.bss`) พร้อมกัน `nullptr` ใน `recordPairs`
   - ปรับ stack ตามค่า high-water mark ที่วัดจริง: `audioOut`/`audioIn` `3072 → 2048`, `agent` `6144 → 5120`, `memWriter` `3072 → 2560`, `phone` `6144 → 5120`, `AUDIO_RADIO_BUFFER` `512 → 64`
   - `PhoneLink.cpp` + `OtaUpdater.cpp`: หยุด TCP probe ของมือถือและเลื่อน `dailyCheck()` อัตโนมัติขณะที่ `nethold::sessionWanted()` / `linkUp()` / `active()` ทำงานอยู่
2. **ทุกสายเฟิร์มแวร์ (`src/`, `firmware-p4/`, `firmware-s3-mini/`, `firmware-c3-mini/`):**
   - `AgentTools.cpp`: ปรับคำอธิบาย `market_chart` ให้ระบุ `SMC (order blocks/FVG/liquidity/BOS/CHoCH), 5-strategy signals & patterns` ชัดเจน เพื่อให้ทั้ง declaration และ `about_me` แสดงความสามารถ SMC ครบถ้วน (ขนาด base declaration `18,383 B < 18.5 KB`)
   - `AgentSession.cpp`: ระบุชื่อเต็ม `market_chart view signals` / `market_chart view patterns` ใน system prompt

**ผลทดสอบบนบอร์ดจริง (2026-12-04):**
- **Host unit tests:** **4,902 checks, 0 failures** (`tool declarations: 18,383 B`) · build ผ่านครบทั้ง 4 สายเฟิร์มแวร์ (`xmini-c3`, `esp32s3`, `xh-s3e-ai`, `esp32p4-r3`)
- **`COM6` (`Xmini-C3`, `gemini-4-live`):**
  - RAM ว่างตอนบูต `51–55 KB (largest 26–30 KB)` → **`62–69 KB (largest 39–41 KB)`**
  - RAM ระหว่างส่ง setup 39.5 KB: `10–18 KB (largest 1–7 KB)` → **`36–39 KB (largest 19–25 KB)`**
  - หลังทดสอบ 4 setup ต่อเนื่อง + 2× sleep/wake + `market_chart` 4 กรอบเวลา (`view="signals"` ผ่านใน 4.5 วิ): `ws_write_max_ms` **`34 ms`** (เดิม `10,003 ms` / `transport_poll_write(0)`), `heap_min_kb` **`10 KB`** (เดิม `2 KB`), `gemini_dropped` **`0`** (เดิม `49,113`), `JSON parse error: NoMemory` **`0`**
- **`COM3` (`ES3C28P`, `gemini-4-live`, เปิด `set finance 1`):**
  - `tool about_me {}` แสดง `SMC (order blocks/FVG/liquidity/BOS/CHoCH), 5-strategy signals & patterns` ครบ
  - `ask ดูสัญญาณกลยุทธ์ทองคำหน่อย` → เรียก `market_chart {"view":"signals","symbol":"OANDA:XAUUSD"}` สำเร็จใน 4.4 วิ · `ask ดู SMC บิทคอยน์หน่อย` → เรียก `market_chart {"view":"smc","symbol":"BINANCE:BTCUSDT"}` สำเร็จใน 1.9 วิ (กระตุก 0 ครั้ง)

---

## T266 เพิ่มโมเดล Gemini 4 Live และ Gemini 4 Live Translate ครบทุกเฟิร์มแวร์ (S3 + P4 + S3-mini + C3-mini)

**ความต้องการ (2026-12-03, ผู้ใช้):** เพิ่มโมเดล **Gemini 4 Live** และ **Gemini 4 Live Translate** ให้ใช้งานได้บนบอร์ด ESP32 ทุกเฟิร์มแวร์

**ข้อมูลสเปกทางการจาก Google AI Studio (`aistudio.google.com/docs/models/gemini-4-live.md`, `gemini-4-live-translate.md`):**
- **`models/gemini-4-live`** (v1beta `BidiGenerateContent` เดิม, 131K in / 65K out, 16 kHz in / 24 kHz out):
  - **โหมดปกติ (เร็ว >3× Time-to-First-Audio, ไม่ส่ง `thinkingConfig`):** รองรับทั้ง `BLOCKING` + `NON_BLOCKING` function calling และ `scheduling` (`SILENT`/`WHEN_IDLE`) — โปรโตคอลเดียวกับ `gemini-3.8-live`
  - **โหมด Thinking (ส่ง `generationConfig.thinkingConfig.thinkingLevel` = `low`/`medium`/`high`):** ใช้ `NON_BLOCKING` เท่านั้น + `interactionStatus: IN_PROGRESS` — โปรโตคอลเดียวกับ `gemini-3.8-live-extended-thinking`
- **`models/gemini-4-live-translate`** (ไม่มี `-preview` ต่อท้าย): ใช้ `generationConfig.translationConfig` (`targetLanguageCode`, `echoTargetLanguage: false`) + `inputAudioTranscription`/`outputAudioTranscription` ลดเวลาเริ่มแปลเกือบครึ่ง

**การเปลี่ยนแปลงครบทั้ง 4 สายเฟิร์มแวร์ (`src/`, `firmware-p4/`, `firmware-s3-mini/`, `firmware-c3-mini/`):**
1. **`LiveModel` enum (คง index เดิม `0, 1, 2` เพื่อไม่กระทบค่า NVS เดิมของผู้ใช้):** เพิ่ม `Live4 = 3` (`"gemini-4-live"`, `"Gemini 4 Live"`) และ `Live4Thinking = 4` (`"gemini-4-live"`, `"Gemini 4 Live Thinking"`) พร้อม helper `isThinkingLiveModel()` และ `static_assert` ตรวจขนาดตาราง
2. **`ModelSelector::kMax` เพิ่ม `4 → 8`** (รวมพอร์ต `setOrder()` ให้ `firmware-p4` ด้วย) และจัดลำดับ fallback เป็น `Live4 → Live38 → FlashLive31 → Live4Thinking → Live38Thinking` (เก็บโมเดล Thinking ไว้ท้ายสุดตาม T144) · **`TextModelClient::kProbeMax` เพิ่ม `6 → 8`** และเพิ่ม `"gemini-4-live"` + `"gemini-4-live-translate"` ใน `apitest`
3. **`AgentInternal.h` / `AgentSession.cpp` / `SettingsScreens.cpp` / `MarketAnticipation.cpp`:** `Live4` ใช้ `ToolBehavior::Blocking`, `Live4Thinking` ใช้ `ToolBehavior::NonBlocking` + ส่ง `thinkingConfig.thinkingLevel` · เมนูบนจอ (รวมหน้าต่างปุ่มเดียว `setupKeySettings()` บน `sp154`/`zhengchen`) เลือกได้ครบทั้ง 5 โมเดล และเปิดเมนู "ระดับการคิด" ให้ทั้ง `Live38Thinking` และ `Live4Thinking` (แอป Studio / Flasher .exe / .apk อ่าน `OPTIONS.liveModels` แบบไดนามิกจึงรองรับทันที)
4. **`Gemini 4 Live Translate` ครบทั้ง 4 เฟิร์มแวร์:**
   - `src/agent/AgentLiveModes.cpp` + `firmware-p4/src/agent/AgentLiveModes.cpp`: อัปเกรดเป็น `models/gemini-4-live-translate` พร้อม fallback อัตโนมัติกลับไป `models/gemini-3.5-live-translate-preview` หากเชื่อมต่อไม่ได้
   - `firmware-s3-mini/` + `firmware-c3-mini/`: เพิ่ม `util/LiveLang.h` + `agent/AgentLiveTranslate.cpp` + tool `live_translate` + คำสั่ง console `live stop` / `live swap` (ส่ง setup JSON ~238 B และบน C3 ข้าม `streamSetup()` เมื่ออยู่ในโหมดแปล จึงทำงานได้สบายแม้ไม่มี PSRAM)
   - **บั๊กที่จับได้จากการทดสอบบอร์ดจริง:** ตอนเรียก `_gemini.restart()` เพื่อเข้าหรือสลับทิศ (`live swap`) โหมดแปล, `onDisconnected` ของเซสชันเก่าทำงานก่อนที่เซสชันใหม่จะส่ง `models/gemini-4-live-translate` ทำให้ fallback ไป 3.5 ก่อนเวลาอันควร → แก้ด้วยธง `_liveTranslateTried` (ตั้ง `true` เฉพาะตอนส่ง setup ของรุ่น 4 และรีเซ็ตเป็น `false` ใน `onSetupComplete()`)

**ผลทดสอบ (2026-12-03):**
- **Host unit tests:** เพิ่มเทสต์ 5-model fallback chain (`Live4`) → **4,902 checks, 0 failures** (ขนาด base tool declarations คงเดิม `18,356 B < 18.5 KB`)
- **Build ครบ 4 สายเฟิร์มแวร์:** `src/` (`esp32s3`, `ws154`), `firmware-p4` (`esp32p4-r3`), `firmware-s3-mini` (`xh-s3e-ai`), `firmware-c3-mini` (`xmini-c3`, RAM 19.8%, Flash 43.0%) ผ่านทั้งหมด
- **ทดสอบจริงบน `COM6` (`Xmini-C3`, No PSRAM):**
  - `set model 3` (`gemini-4-live`) → `Setup complete - session ready` · `ask 25 คูณ 17` → เรียก `calculate` → ตอบ `"สองตัวนี้คูณกันได้สี่ร้อยยี่สิบห้าค่ะ"` (กระตุก 0 ครั้ง, 108% real-time)
  - `set model 4` (`gemini-4-live thinking=high`) → `Setup complete - session ready`
  - `tool live_translate {"to":"en","from":"th"}` → `models/gemini-4-live-translate -> en` → `translate session ready` · `live swap` → `models/gemini-4-live-translate -> th` → `translate session ready` (ไม่หล่นไป 3.5)
- **ทดสอบจริงบน `COM9` (`WS154`, `src/`):**
  - `APITEST` ได้ **HTTP 200 ครบทั้ง 7 โมเดล** รวม `gemini-4-live` และ `gemini-4-live-translate`
  - `gemini-4-live` + `ask 12 บวก 34` → เรียก `calculate` + แสดงการ์ดเครื่องคิดเลข + ตอบเสียง (0 กระตุก, 157% real-time)
  - `live_translate` (`th → en`) + `live swap` (`en → th`) บน `models/gemini-4-live-translate` ผ่านครบ และ `live stop` กลับมา `resumed session` ของ `gemini-4-live` ได้สมบูรณ์
- **แอป Android Personal AI Bot (`tools/mobile_app/`):**
  - อัปเกรด `ModelConfig.DEFAULT_LIVE_MODEL` = `gemini-4-live`, `SEED_LIVE_MODELS` นำด้วย `gemini-4-live`, `TRANSLATE_LIVE_MODEL` = `gemini-4-live-translate` (พร้อม `TRANSLATE_LIVE_FALLBACK_MODEL` = `gemini-3.5-live-translate-preview`)
  - เพิ่ม one-time upgrade (`live_model_upgraded_2026_12_03`) ใน `SettingsController.kt` ให้เครื่องเดิมอัปเกรดเป็น `gemini-4-live` อัตโนมัติครั้งแรก, `LiveGeminiService.kt` ไม่ส่ง `thinkingConfig` สำหรับ `gemini-4-live` (ใช้โหมดเร็ว >3× ที่รองรับ tool call ปกติ) และกัน rejection ของ `inputAudioTranscription.languageCodes`, `LiveSpecialistService.kt` fallback อัตโนมัติจาก `gemini-4-live-translate → gemini-3.5-live-translate-preview`, `LiveWorker.kt` + `LiveVoiceAlertEngine.kt` + `esp32/CloudCheck.kt` ใช้ `gemini-4-live`
  - Unit tests: `:composeApp:testDebugUnitTest` **709 tests, 0 failures** · `:esp32:testDebugUnitTest` **116 tests, 0 failures** · build `dist/PersonalAIBot-Mobile.apk` ผ่าน

---

## T265 Spotpear 1.54 (sp154): แสดงไอคอนสถานะตลอดตอนตื่น + % แบตบนจอ 240×240 + แก้ OTA ล้มเหลวกลางคัน

**อาการ (2026-12-03, ผู้ใช้, COM10 `sp154`):**
1. จอ `sp154` รุ่นไม่มีทัชไม่แสดงไอคอนสถานะ (Wi-Fi, แบต, กระดิ่งแจ้งเตือน, เฟือง) เพราะ UI 240×240 ซ่อนไว้จนกว่าจะแตะจอ → ขอให้แสดงตลอดเวลาขณะที่ AI ตื่น
2. ตรวจสอบการแสดงแบตเตอรี่และการชาร์จ 0–100% และให้แสดง **ตัวเลข `%` แบต** ด้วย
3. กดอัปเดตเฟิร์มแวร์ผ่าน Wi-Fi (OTA) ล้มเหลว 2 ครั้งติดทั้งที่เน็ตปกติ

**สาเหตุที่พบบนบอร์ดจริง (`COM10`):**
1. **ไอคอนสถานะและ `%` แบต:** `FaceScreen::cornersVisible()` รอ `_cornersUntil` จากการแตะจอ (ไม่มีทัช = ไม่เคยขึ้น) และใน `drawStatus()` มี `#if !defined(LCD_SQUARE_PANEL)` ข้ามการวาดตัวเลข `%` แบตไปเลย
2. **แบตและการชาร์จ 0–100%:** ตรวจเทียบวงจรและ `xiaozhi-esp32` (`sp-esp32-s3-1.54-muma/power_manager.h`): ขา `ADC1_CH0` (GPIO 1, หาร 2) และขาชาร์จ `GPIO 41` (`INPUT_PULLUP`, `HIGH` = กำลังชาร์จ) ตรงกัน · ค่าจริงบน `COM10` ไต่ขึ้นตามการชาร์จ LiPo จริง (`3541 → 3556 → 3600 → 3638 mV`, `4% → 8% → 12%`, `charging = 1`, เต็ม 100% ที่ `≥ 4170 mV` หรือค้างนิ่ง `≥ 4100 mV`)
3. **OTA ล้มเหลว 3 สาเหตุซ้อนกัน (จับได้สดบน `COM10` ที่ 37% — `"การเชื่อมต่อขาดระหว่างดาวน์โหลด"`):**
   - **Wi-Fi roaming scan ระหว่างดาวน์โหลด:** `gOta.onPrepare` สั่ง `_sleeping = true` แต่ `AgentSession.cpp` ไม่เช็ก `!gOta.busy()` → ระหว่างโหลด 4.9 MB (~90 วิ) ตัวสแกนหา Wi-Fi แรงกว่าทำงานแล้วสลับ AP (`katebooncho_2.4G` → `Katebooncho 2`) ตัดการเชื่อมต่อ OTA ทันที!
   - **RAM ภายในร่วงเหลือ 7 KB ระหว่าง OTA:** `TvStream` (`OANDA:XAUUSD` WebSocket TLS) และ `WebTools` (`[Antic]`/`clock_weather`) ยังรันอยู่ระหว่างดาวน์โหลด OTA
   - **`tls.setTimeout(15)` บน Arduino-ESP32 3.x = 15 มิลลิวินาที (ไม่ใช่ 15 วินาที!)** + `http.getString()` ใช้ RAM ภายใน → เป็นต้นเหตุที่ T255 ตัด JSON ~105 KB จาก GitHub ที่ 32,768 B เสมอ และ `ota` task priority 1 ถูก `ui` (prio 3) แย่ง CPU ระหว่างอ่าน body

**แก้:**
- **UI สถานะ & `%` แบต (`FaceScreen.{h,cpp}`, `main.cpp`):** เพิ่ม `FaceScreen::setAlwaysShowStatus(!gSpTouch)` ให้บอร์ด 240×240 ไม่มีทัชแสดงไอคอน 4 มุมตลอดเมื่อ AI ตื่น (`_state != AVATAR_SLEEP && !_powerSave`, ซ่อนเมื่อหลับ/นาฬิกา) และวาดตัวเลข `%` แบต (`ClockText20`, สีเขียวเมื่อชาร์จ/USB, แดงเมื่อ ≤ 20%) ใต้ไอคอนแบตในแถบมุมซ้ายล่าง (ทั้ง `sp154` และ `ws154`)
- **OTA เสถียรครบทุกจุด (`OtaUpdater.{h,cpp}`, `TvStream.{h,cpp}`, `WebTools.cpp`, `AgentSession.cpp` ทุกเฟิร์มแวร์, `main.cpp`):**
  - กัน Wi-Fi roaming scan ด้วย `!gOta.busy()` (ครบทั้ง 4 สายเฟิร์มแวร์ S3/P4/S3-mini/C3-mini) + ยกเลิก scan ที่ค้างอยู่เมื่อเริ่ม `gOta.installing()` + คง 240 MHz / `wifi_ps=false` ตลอด `gOta.busy()`
  - เพิ่ม `tvstream::setPaused(true/false)` พักสตรีมชั่วคราวผ่าน `gOta.onPrepare` / `onFinish` (RAII guard คืนค่าเสมอแม้ล้มเหลว) และพัก `WebTools` idle polling ระหว่าง `gOta.busy()`
  - แก้ `tls.setTimeout(15)` → `tls.setTimeout(15000); tls.setHandshakeTimeout(15);` ครบทั้ง 4 สายเฟิร์มแวร์ · อ่าน JSON/sha256 ลง `PsString` (PSRAM) พร้อม `ConnectPriority` boost และ auto-retry 1 ครั้ง

**ทดสอบบนบอร์ดจริง (`COM10` `sp154`, 2026-12-03):**
- ภาพหน้าจอ (`screenshot`) ทั้งหน้า WaveOrb และหน้า Eyes: ไอคอน 4 มุม (Wi-Fi, เฟือง, กระดิ่ง, แบต + `8%` สีเขียวขณะชาร์จ) แสดงตลอดตอนตื่นชัดเจนไม่ทับวงคลื่น/ดวงตา
- `ota check` 3 ครั้งติดขณะ `Gemini` + `TvStream` เปิดอยู่: ผ่าน **3/3 ตั้งแต่รอบแรก** (1.4–1.8 วิ, ไม่ตัด 32 KB อีก, `heap 38 KB / min 27 KB`)
- `ota fetch` ไฟล์จริง `v4.9.30-app-sp154.bin` (4,930,176 B) จาก GitHub: ผ่านครบ 100% (`87.8 s`, SHA-256 ตรง) ไม่หลุดจาก roaming
- host tests **4,893 checks, 0 failures**

---

## T264 ประหยัดแบตเตอรี่ทุกเฟิร์มแวร์โดยไม่ขัดขวางแจ้งเตือน (Wi-Fi Modem Sleep + CPU Scaling + PA Auto-Off + ปิดจอ dimlevel 0)

**อาการ (2026-12-03, ผู้ใช้):** แบตเตอรี่หมดเร็วมากบนบอร์ด ES3C28P (`COM3`) และ Spotpear 1.54 (`COM10`) — ต้องการประหยัดไฟให้มากที่สุด **ทุกเฟิร์มแวร์ที่มี** โดยต้องไม่ขัดขวางการแจ้งเตือน (เช่น `market_anticipation` เฝ้าคาดการณ์ล่วงหน้า, `price_alert`, นาฬิกาปลุก/แจ้งเตือนตามเวลา)

**สาเหตุที่วัดได้ก่อนแก้บนบอร์ดจริง (`COM3` / `COM10`):**
1. **`WiFi.setSleep(false)` ตลอด 24 ชม.** — วิทยุ Wi-Fi รับสัญญาณเต็มกำลังตลอดแม้เข้าโหมดพัก/นาฬิกา (~70–90 mA เฉพาะ Wi-Fi)
2. **CPU ค้าง 240 MHz ตลอด** — prebuilt Arduino SDK ไม่มี `CONFIG_PM_ENABLE` (Auto Light Sleep ใช้ไม่ได้) แต่ไม่ได้ลดความถี่ CPU ขณะพัก
3. **แอมป์ลำโพง (PA) เปิดค้างตลอดเวลา** หลังบูตแม้ไม่มีเสียงออก
4. **Task `audioIn` กิน CPU 18–19% ตลอดแม้ปิดไมค์** — รัน FIR resampler 24→16 kHz ทั้งช่องไมค์และ echo-ref ทุกรอบ
5. **จอ LCD + ไฟ Backlight + RGB LED เปิดตลอด** — วาดนาฬิกาซ้ำ ~1.8–1.9 fps แม้หน้าปัดไม่เปลี่ยน, ไม่มีโหมดปิดจอ (`dimlevel 0`), และ `ledTask` อัปเดต WS2812 ทุก 50 ms
6. **สแกน Wi-Fi roaming ทุก 2 นาทีขณะหลับ** (ช่วงละ ~250 mA) และบนบอร์ดที่ไม่มี SD card (`COM10`, LittleFS) `updateInfo()` เรียก `LittleFS.usedBytes()` ทุก 1 วินาที ทำให้ `agent` กิน 8.4% + `ipc0` 3.8% ต่อเนื่อง

**แก้ครบทั้ง 4 สายเฟิร์มแวร์ (`src/` S3 ทุกรุ่น, `firmware-p4/`, `firmware-s3-mini/`, `firmware-c3-mini/`):**
- **Wi-Fi Modem Sleep (`WIFI_PS_MIN_MODEM`):** เปิด `WiFi.setSleep(true)` ขณะ `_sleeping` (ยกเว้นขณะสแกน Wi-Fi / วิทยุ / OTA / web tool / session เปิด) — TCP/WebSocket ของ `TvStream`, `price_alert`, `market_anticipation` ยังรับข้อมูลสดได้ต่อเนื่อง และปิด sleep ทันทีที่ตื่นหรือแจ้งเตือนดัง
- **Dynamic CPU Scaling:** S3 ลด `240 → 160 MHz` (พัก+เปิดไมค์ฟังคำปลุก) → `80 MHz` (พัก+ปิดไมค์); C3 ลด `160 → 80 MHz` (APB 80 MHz คงเดิม USB/I2S/SPI/Wi-Fi ไม่สะดุด; P4 คงความถี่เดิมเพื่อไม่รบกวน MIPI-DSI/SDIO)
- **PA Auto-Shutdown:** ปิดแอมป์ลำโพงตอนบูต เปิดก่อนเสียงออก 15 ms และปิดอัตโนมัติหลังเงียบ 2 วินาที (รองรับทั้งขา GPIO ตรง, GPIO 11 guard ของ C3, และ IO expander PCA9557 / TCA9555 ผ่าน `setPaHook`)
- **Audio DSP Gate:** เมื่อ `!_captureOn` (ปิดไมค์) ข้าม FIR resampler ทั้งหมดใน `inLoop()`, และเมื่อเปิดไมค์ข้าม echo-ref resampler หลังลำโพงเงียบ 4 บล็อก
- **Event-driven Clock + `dimlevel 0` (ปิดจอ 0%):** วาดหน้าปัดเฉพาะเมื่อ `clockSignature` เปลี่ยน (0 fps ระหว่างนาทีในธีมไม่มีวินาที, สูงสุด 1 fps ในธีมมีวินาที); `dimlevel 0` สั่งแผง LCD `SLPIN` + ปิดไฟจอ (บน OLED สั่ง Display OFF + Charge Pump OFF `0xAE, 0x8D, 0x10`) และปลุกทันทีเมื่อแตะ/กดปุ่ม/คำปลุก/แจ้งเตือน/SignalCard · ปิด RGB LED ระหว่าง `power_save`
- **ลดงานเบื้องหลัง:** ขยายรอบ roaming scan เป็น 10 นาทีเมื่ออยู่เครือข่ายหลักและ RSSI ≥ −75 dBm · แคช `_storageFreeMb` 60 วินาที · `updateInfo()` 30 วิขณะพัก · `TvStream` idle poll 50 ms · เพิ่ม `cpu_mhz`, `wifi_ps`, `pa_on` ใน `diag`

**ผลวัดจริงหลังแฟลช (`COM3` ES3C28P และ `COM10` Spotpear 1.54, `OANDA:XAUUSD` เฝ้าคาดการณ์สดเปิดอยู่):**

| รายการ (Power Save ปิดไมค์) | COM3 ก่อน → หลัง | COM10 ก่อน → หลัง |
|---|---|---|
| `cpu_mhz` / `wifi_ps` / `pa_on` | 240 / false / true → **80 / true / false** | 240 / false / true → **80 / true / false** |
| `audioIn` CPU | 18.2% @ 240 MHz → **0.7% @ 80 MHz** | 19.0% @ 240 MHz → **0.7% @ 80 MHz** |
| `ui` CPU / FPS | 11.2% (1.9 fps) → **9.1% (1.1 fps)** / **0.0 fps (`dimlevel 0`)** | 10.6% (1.8 fps) → **0.9% (0.0 fps)** |
| `agent` / `ipc0` CPU | 3.1% → **1.5%** | 8.4% / 3.8% → **4.4% / 1.7%** |
| `IDLE0` / `IDLE1` | ~80% → **96.0% / 88.4% @ 80 MHz** | ~75% → **92.8% / 93.3% @ 80 MHz** |
| สตรีมสด `OANDA:XAUUSD` (5 วิ) | ปกติ (`242 → 252 msg`, live) | ปกติ (`221 → 228 msg`, live + `[Antic]` verdict ผ่าน) |
| เปิดไมค์ฟังคำปลุกขณะพัก | **160 MHz**, `wifi_ps=true`, `wake_dropped` delta = **0** | **160 MHz**, `wifi_ps=true`, `wake_dropped = 0` |
| `tone` → เงียบ 2.5 วิ / `wake` | `pa_on: true → false` / `240 MHz, wifi_ps=false` | `pa_on: true → false` / `240 MHz, wifi_ps=false` |

**ผลวัดจริงเพิ่มบนอีก 2 บอร์ด (2026-12-03):**
- **`COM9` (`Waveshare ESP32-S3-Touch-LCD-1.54`, env `ws154`, เดิม 4.9.26 → 4.9.29):**
  - Power Save (ปิดไมค์): `cpu_mhz` `240 → 80`, `wifi_ps: true`, `pa_on: false`, `audioIn` **`10.2% → 0.7%`**, `ui` **`11.6% (2.0 fps) → 4.0% (0.2 fps)`**, `agent` **`2.5% → 1.4%`**, `IDLE0` **`96.4%`**
  - `dimlevel 0`: **`0.0 fps`** (SLPIN + ดับไฟจอ) · `tone` → เงียบ 2.6 วิ: `pa_on: true → false` · เปิดไมค์ฟังคำปลุก: **`160 MHz`**, `wifi_ps=true`, `wake_dropped` delta = **`0`** · `wake`: **`240 MHz`**, `wifi_ps=false`
- **`COM5` (`Guition JC4880P443C` ESP32-P4, env `esp32p4-r3-zigbee`, เดิม 4.9.26 → 4.9.29):**
  - Zigbee บน C6 กลับเข้าเครือข่ายเดิมอัตโนมัติ (`pan 0x95c5`, ch 15) + Gemini Live setup complete
  - Power Save (ปิดไมค์): `wifi_ps: true`, `pa_on: false`, `heap 275 KB (min 208 KB)`, `uistat`: **`1.0 fps`** (draw 26.6 ms, push 7.9 ms)
  - `dimlevel 0`: **`0.0 fps`** (draw 0.0 ms, push 0.0 ms, ปิดไฟจอ) · `tone` → เงียบ 2.6 วิ: `pa_on: true → false` · เปิดไมค์ฟังคำปลุก: `wifi_ps=true`, `wake_dropped` delta = **`0`** · `wake`: `wifi_ps=false`

**Build & Tests:** host tests **4,893 checks, 0 failures** (tool JSON 18,356 B < 18.5 KB) · PlatformIO build ผ่านครบ **13 env** (`esp32s3`, `sp154`, `esp32s3-ble`, `es3c35p`, `jc3248w535`, `ws154`, `watcher`, `zhengchen`, `chdbox`, `esp32p4-r3`, `esp32p4-r3-zigbee`, `xh-s3e-ai`, `xmini-c3`) · รายละเอียด [[04-System-Architecture#การจัดการพลังงาน (Alert-Safe Power Save — T264)]]

---

## T263 ES3C35P ลูกค้า: ทัชไม่ทำงาน + สแกนบอกว่าไม่ใช่ ES3C35P

**อาการ (2026-12-02):** แฟลชเฟิร์มแวร์ ES3C35P 4.9.28 แล้วภาพขึ้นจอ ทัชไม่ทำงาน · ผู้ใช้คิดว่าเป็น ES3C35P อีกรุ่น
· รายงานสแกน: "✖ …บอร์ดนี้ไม่ใช่ ES3C35P — ไม่พบ codec ES8311 ที่ SDA 38 / SCL 39" · log บูตในรายงานเดียวกัน: `[Touch] ST77922 (0x55) found`,
`[ES8311] chip id 0x83`, SD 4-bit, Gemini พร้อม → ฮาร์ดแวร์คือ ES3C35P · สแกนเจออีกบัส SDA 42 / SCL 0: 0x17, 0x45, 0x6b, 0x6e (ยังอธิบายไม่ได้ — ไม่ได้ใช้)
**สาเหตุ (สแกน):** ขา 38 อ่าน "D" → ไม่เคยถามบัส 38/39 · ชิปถูกรีเซ็ตกลางการอ่านทัชจึงค้าง SDA ต่ำ — การตรวจก่อนแฟลชส่ง 9 clock ก่อนจึงผ่าน → แก้ใน [[17-Mobile-Flasher]]
**สาเหตุ (ทัช) — คาด:** ตัวอ่าน ST77922 ของเรา (T205) ไม่เคยรันบนบอร์ดจริง และต่างจาก xiaozhi (อ่านแค่ช่องจุด 0, ไม่อ่าน 0x0009) → ทำตาม xiaozhi
+ คำสั่ง `touch [s]` ให้ลูกค้าส่งค่าที่อ่านได้ระหว่างแตะ ([[25-ES3C35P-3.5inch#ทัช]])
**บทเรียน:** ตัวอ่านที่ยังไม่เคยลองบนบอร์ดจริง ให้ทำตามโค้ดที่รันบนบอร์ดจริงแล้ว (xiaozhi) ทีละบรรทัด และมีคำสั่งวินิจฉัยให้ลูกค้าส่ง log ได้

---

## T262 Flasher: สำรอง flash (stub) — attach ตอน stub รันล้ม

**งาน (ผู้ใช้):** เพิ่มการสำรอง flash เดิมใน ESP32-AI-Flasher + ไม่แนบ ESP32-AI-Studio.exe ใน release
**ทำ:** ROM ไม่มีคำสั่งอ่านเร็ว → โหลด esp-flasher-stub v1.2.2 (MIT / Apache-2.0, binary ที่มากับ esptool 5.x) ลง RAM แล้วใช้ `READ_FLASH` ของ stub · รายละเอียด [[17-Mobile-Flasher]]
**ปัญหาที่เจอบนบอร์ดจริง:** stub ขึ้น ("OHAI") แต่ `attach the flash failed (error 0x00)` — แอปส่ง SPI_ATTACH 8 ไบต์แบบ ROM; stub รับ 4 ไบต์
(esptool `flash_spi_attach`: ต่อท้ายอีก 4 ไบต์เฉพาะ ROM) และ esptool ไม่ส่ง SPI_ATTACH หลัง stub เลย (ดูจาก `esptool --trace read-flash`) →
attach ตอนยังอยู่ใน ROM แล้วส่งแค่ SPI_SET_PARAMS ให้ stub · หลังแก้: 16 MB ใน 99 วิ, 8 KB แรกตรงกับ esptool ทุกไบต์
**release v4.9.28 ยังมี Studio .exe** — release เป็น immutable ลบไฟล์ไม่ได้ (นอกจากลบทั้ง release) · ตั้งแต่ v4.9.29 ไม่มี
**บทเรียน:** โปรโตคอล stub ≠ ROM ทุกคำสั่ง — ดู `--trace` ของ esptool บนบอร์ดจริงเทียบก่อนเดา

---

## T261 Flasher: รายงานสแกนไม่ขึ้นชื่อบอร์ด (Waveshare / Spotpear 1.54)

**อาการ (ผู้ใช้):** "มันรู้จักบอร์ด แต่มันไม่ขึ้นชื่อบอร์ด บางรุ่น"
**สาเหตุ:** `readFirmware` (Android) / `ReadFirmware` (Windows) หาเฟิร์มแวร์ที่ติดตั้งจากบรรทัด `Board: <BOARD_LABEL>` ตอนบูต โดยหา `shortName`
(ชื่อในแอปก่อน " (") ในบรรทัดนั้น · Waveshare 1.54 = `Waveshare ESP32-S3-Touch-LCD-1.54` ≠ "Waveshare 1.54", Spotpear = `Spotpear ESP32-S3-LCD-1.54 (muma)`
≠ "Spotpear 1.54 muma" → `installed` = null: ไม่มีบรรทัด "เฟิร์มแวร์ในบอร์ด: ของ …" / "✔ เฟิร์มแวร์ที่ติดตั้งตรงกับบอร์ด" (ชิป I2C ยังบอกรุ่นได้) ·
ชื่อรุ่นตอนเชื่อมต่อมาจาก `config` "chip" จึงถูกอยู่แล้ว
**แก้:** เฟิร์มแวร์ S3 พิมพ์ `Board id: <BOARD_CHIP>` ต่อจากบรรทัด Board · `Chip.fromBanner` / `Esp.FromBanner`: id ก่อน, ไม่มีก็ชื่อย่อ หรือชื่อเต็มของ
เฟิร์มแวร์ (ตารางชื่อ Waveshare / Spotpear) สำหรับเฟิร์มแวร์เก่าที่ไม่มี id · test อ่าน BOARD_CHIP / BOARD_LABEL / BOARD_NAME จากซอร์สทุกเฟิร์มแวร์
**บทเรียน:** อย่าจับคู่ด้วยชื่อที่คนเขียนสองที่ — ใช้รหัสเดียวกัน (`BOARD_CHIP` = `configName`) และให้ test อ่านซอร์สจริง

---

## T259 / T260 บอร์ดกล้อง xiaozhi สองรุ่นของลูกค้า

**อาการ (2026-12-01):** ลูกค้าสแกนสองบอร์ดด้วย Flasher .apk 2.4.0 → "⚠ ขาและชิปบนบอร์ดไม่ตรงกับบอร์ดที่รองรับ" ทั้งคู่
· บอร์ด 1: I2C SDA 1 / SCL 2 = 0x18, 0x19, 0x41 · log บูต xiaozhi: `MCPController`, `self.screen.set_orientation`, GC0308, BoxAudioCodec (ES8311 + ES7210)
· บอร์ด 2: I2C SDA 8 / SCL 18 = 0x18, 0x38, 0x40, 0x68 · log บูต: `Chd-Esp32s3-Box-Board`, `Touch panel ft6336`, GC2145

**หาที่มา:** clone เฉพาะ `main/boards` ของ xiaozhi-esp32 (sparse) แล้ว grep คู่ขา I2C / TAG ใน log → บอร์ด 1 = `zhengchen/cam` (มี `MCPController`
+ จอสองทิศ), บอร์ด 2 = `chd/chd-esp32s3-box` · ทุกขา pull-up / pull-down ในสแกนตรงกับ config.h (ขากล้องที่ "อ่านแปลก" / อ่านต่ำ = สายข้อมูลกล้อง)
· สแกนรายงาน 0x19 ว่า "ES8311 ที่อยู่ที่ 2" — จริงๆ คือ IO expander **PCA9557** (CS จอ / แอมป์ / ไฟกล้อง)

**แก้ (ผู้ใช้: "พอร์ตทั้ง 2 บอร์ด รูปแบบใช้ต้นแบบของ ES3C28P"):** env `zhengchen` / `chdbox` — UI ES3C28P 320x240 ทั้งชุด, จอ ST7789 (LGFX_ST7789_320, init แบบ esp_lcd),
ES8311 + ES7210 (ที่อยู่ ES7210 ตั้งได้: 0x41 / 0x40), PCA9557 (Zhengchen), ไม่มี SD · Zhengchen ไม่มีทัช → ปุ่ม BOOT / VOL+ / VOL− + หน้าต่างตั้งค่าของ T248
· Flasher / Studio / release รู้จักจาก ES7210 บนบัสของแต่ละบอร์ด (ไม่ใช้ขา pull-up — ไม่มีคู่ไหนที่ไม่ชนกับบอร์ดอื่น) · รายละเอียด: [[30-Zhengchen-Camera-and-CHD-Box]]

**ยังไม่รู้ / เสี่ยง:** ไม่มีบอร์ดให้ลอง — ทิศ / สีจอ (MADCTL MV|MX ตาม xiaozhi), MIC1 ของ ES7210 เป็นไมค์จริงไหม, CHD รุ่นจอ 3.5" (ST7796) ใช้ไม่ได้,
ขาแบตของ CHD (ADC1 ch0 = GPIO 1 ชนกับ `EXTRA_BUTTON_GPIO 1` ใน xiaozhi), 0x68 บน CHD ไม่รู้ว่าเป็นชิปอะไร

**บทเรียน:** log ตอนบูตของเฟิร์มแวร์โรงงานบอกรุ่นได้ดีกว่า pull-up — TAG ของ board file (`Chd-Esp32s3-Box-Board`) / ชื่อ MCP tool ค้นใน xiaozhi-esp32 ได้ตรงตัว

---

## T258 AI พูด "ล่าม" เป็น "ลาม" ทุกบอร์ด

**วันที่:** 2026-12-02 · **บอร์ด:** S3 ทุกรุ่น (`src/`) + P4 (`firmware-p4/`) · [[11-Data-Tools-and-Cards#โหมดล่าม + จดประชุม — Gemini 3.5 Live Translate / Transcribe Live (T212, S3 + P4)]]

| # | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 1 | ผู้ใช้: AI พูด "ปิดโหมด**ลาม**ให้แล้วค่ะ" ทุกบอร์ด | ตรวจตัวสะกดในซอร์สทุกบอร์ด: "ล่าม" เรียง ล + ไม้เอก + า + ม ถูกทุกที่ (ไม่มีแบบสลับลำดับ ล + า + ไม้เอก) → โมเดลเสียงออกเสียงคำนี้ผิดเอง |
| 2 | คำที่ AI เอามาพูด | ข้อความ `[ระบบ] ออกจากโหมดล่ามแปลภาษาแล้ว` (ตอนออกจากโหมด), prompt "เป็นล่าม/...ไม่มีโหมดล่าม", ผลของ `live_translate` `mode: "interpreter (...)"`, คำอธิบาย tool "Interpreter:" และชื่อหน้าจอ "language window (interpreter ...)" — โมเดลแปล interpreter เป็น "ล่าม" เอง → เปลี่ยนเป็น "โหมดแปลภาษา" / "Translation mode" / "translation" ทั้งหมด + prompt บอกชื่อโหมด: `ชื่อโหมดนี้คือ "โหมดแปลภาษา"` |
| 3 | ข้อความบนจอไม่ตรงกับที่ AI พูด | "ล่าม: ไทย → อังกฤษ" → "แปล: ไทย → อังกฤษ" · "ออกจากโหมดล่ามแล้ว" → "ออกจากโหมดแปลภาษาแล้ว" · ไทล์ "ล่ามแปล" / หัวข้อ "ล่ามแปลภาษา" → "แปลภาษา" · เมนู "ล่าม • สอน • ประชุม" → "แปล • สอน • ประชุม" (P4: "แปลภาษา สอนภาษา จดบันทึกประชุม") |

**คงไว้:** คำที่ใช้ **จับ** คำพูดของผู้ใช้ / AI ใน `util/LiveLang.h` ("ปิดโหมดล่าม", "เปิดโหมดล่าม", "หยุดล่าม" ฯลฯ) — ผู้ใช้ยังพูดคำนี้ได้ · ประโยคที่ AI พูดใหม่ ("เปิดโหมดแปลภาษาให้แล้ว") ยังเข้าเงื่อนไข T251 ("เปิดโหมดแปล") · prompt ใหม่มีผลทันทีหลังรีบูต (session ใหม่)

**ทดสอบ (2026-12-02):** P4 (env zigbee) + ws154 — `ask ช่วยแปลภาษาไทยเป็นภาษาอังกฤษให้หน่อย` / `ask เปิดโหมดล่ามภาษาญี่ปุ่นให้หน่อย` → เปิดโหมดได้, `live stop` → AI: "ฉันออกจากโหมดแปลภาษาให้เรียบร้อยแล้วนะคะ" / "ตอนนี้ฉันออกจากโหมดแปลภาษาเรียบร้อยแล้วค่ะ", `ask โหมดนี้เรียกว่าอะไร` → "เรียกว่าโหมดแปลภาษาค่ะ" · ไม่มีคำว่า "ล่าม" ในคำตอบเลย (ดูจาก `[Chat] ai:`; เสียงจริงยังไม่ได้ฟัง)

**บทเรียน:** คำที่โมเดลเสียงออกเสียงผิด แก้ที่ตัวสะกดไม่ได้ถ้าสะกดถูกอยู่แล้ว — ต้องเอาคำนั้นออกจากทุกอย่างที่โมเดลอ่าน รวมถึงคำอังกฤษที่โมเดลจะแปลกลับเป็นคำนั้นเอง ("interpreter" → "ล่าม")

---

## T257 ล่าม: กดสลับทิศหลายครั้งแล้วพูดผิดภาษา / ประโยคเดิมวนซ้ำ

**วันที่:** 2026-11-30 · **บอร์ด:** S3 ทุกรุ่น (ทดสอบ ES3C28P COM3; แฟลช ws154 COM9 ด้วย) · [[11-Data-Tools-and-Cards#โหมดล่าม + จดประชุม — Gemini 3.5 Live Translate / Transcribe Live (T212, S3 + P4)]]

| # | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 1 | หลังกดสลับ AI ยังพูดภาษาเดิม (ผิดทิศ) | สลับ = `restart()` แต่คิวขาเข้า (96 ข้อความ) ยังมีเสียง/คำแปลของ session เก่า และโหมดล่ามเล่นทุกก้อน → `_liveDrop` ทิ้งของทิศเก่าจน session ใหม่ (link ที่ต่อหลัง restart: `connections()`) พร้อม |
| 2 | ประโยคเดิมวนซ้ำหลายรอบเมื่อกดสลับไปมา | เสียงทิศเก่าที่ยังเล่นอยู่เล็ดเข้าไมค์ → ทิศใหม่ถือเป็นภาษาต้นทาง แปลกลับ → แก้ด้วย #1 + ไมค์ไม่ส่งให้ session เก่า (`liveUplink()`) + ปล่อย hold |
| 3 | กดรัวๆ = ตัด/ต่อการเชื่อมต่อทุกครั้ง | จอเปลี่ยนทันที แต่ restart ครั้งเดียว 0.4 วิหลังกดครั้งสุดท้าย |
| 4 | (P4) env `esp32p4-r3-zigbee` ที่ v4.9.26 = 6,553,760 B เกินช่อง 6,553,600 อยู่ 160 B | `WEB_ROOT_CA_PEM` เป็น `static` ใน header = สำเนา 8.5 KB ต่อ .cpp (ใน image มี 4 ชุด) → `MarketSentiment` / `MarketHistory` ใช้ `webtools::rootCa()` → 6,545,200 B (เหลือ ~8 KB) |

**บทเรียน:** เปลี่ยน session กลางโหมดที่สตรีมเสียงตลอด = ทุกอย่างที่ค้างในคิวของ session เก่าต้องถูกทิ้ง และ "พร้อม" ต้องมาจาก link ใหม่เท่านั้น · P4 มีโค้ดชุดนี้แยกไฟล์ — แก้แบบเดียวกันแล้ว (2026-12-01)

---

## T256 Flasher: ทดสอบรหัสได้ต่อเมื่อบันทึกลงบอร์ดแล้ว + คำอธิบาย Smart Life รก

**วันที่:** 2026-11-30 · **แอป:** ESP32-AI-Flasher .exe 2.5.0 / .apk 2.4.0 (แอปใหญ่ 2.2.7) · [[17-Mobile-Flasher#ทดสอบรหัสก่อนบันทึก + คำอธิบาย Smart Life พับเก็บ (T256, .exe 2.5.0 / .apk 2.4.0 / แอปใหญ่ 2.2.7)]]

| # | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 1 | ปุ่มทดสอบ Smart Life / API key ทดสอบค่าที่พิมพ์ไม่ได้ ต้องบันทึกลงบอร์ดก่อน (ผู้ใช้: "ควรทดสอบความถูกต้องก่อนแล้วจึงบันทึก") | ปุ่มส่ง `tool smart_home` / `apitest` = บอร์ดทดสอบค่าที่**บันทึกแล้ว** → `CloudCheck` ในแอป (C# + Kotlin): มีค่าในช่อง = แอปถาม Tuya Cloud / Gemini API เอง (ลายเซ็น + คำขอชุดเดียวกับเฟิร์มแวร์) · ช่องว่าง = ค่าบนบอร์ดแบบเดิม |
| 2 | หมวด Smart Life: คำอธิบายยาวทั้งก้อนเหนือช่องกรอก | หัวหมวดบรรทัดเดียว + "วิธีหารหัส ▾" (3 ขั้นตอน พับเก็บ) |
| 3 | ไม่ได้ต่อบอร์ดแต่ขึ้น "กำลังอ่านจากบอร์ด… (ถ้าไม่ขึ้นอะไร = …)" | ส่ง `tuya` ไม่ได้ = "ยังไม่ได้เชื่อมต่อบอร์ด — ทดสอบรหัสได้เลย" · บอร์ดไม่ตอบใน 3 วิ = "เฟิร์มแวร์ยังไม่มี Smart Life" |

**บทเรียน:** ปุ่ม "ทดสอบ" ข้างช่องกรอกต้องทดสอบสิ่งที่อยู่ในช่อง — ถ้าทดสอบได้จากเครื่องผู้ใช้เอง (cloud API) ไม่ต้องพึ่งบอร์ด · ลายเซ็นของ Tuya ตรวจด้วยตัวอย่างในเอกสาร Tuya ชุดเดียวกันทั้ง C++ / C# / Kotlin

---

## T255 sp154 ไม่มีเมนูอัปเดตเฟิร์มแวร์ + smart_home บน Xmini-C3 ต่อ Tuya ไม่ได้ตอน session เปิด

**วันที่:** 2026-11-30 · **บอร์ด:** Spotpear 1.54 `sp154` (COM10) + Xmini-C3 (COM6) · [[29-Spotpear-S3-LCD-1.54-muma]] · [[22-Mini-OLED-Boards-XHS3E-XminiC3#4.7 Smart Life (Tuya Cloud) บน Xmini-C3 (T255)]]

| # | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 1 | sp154 (ไม่มีทัช): ไม่มีทางอัปเดตเฟิร์มแวร์ผ่าน Wi-Fi จากตัวบอร์ด | "อัปเดตเฟิร์มแวร์" อยู่ในเมนูทัชเท่านั้น → รายการที่ 13 ในหน้าต่างตั้งค่าปุ่มเดียว (ตรวจ / ติดตั้ง + ยืนยันใน 8 วิ / ลองใหม่) · `KeySettingsScreen::Item::action` บอกว่ากด 2 ทำอะไรตอนนั้น (ไม่มี = ระหว่างดาวน์โหลด) |
| 2 | ภาพหน้าจอ: ข้อความใต้กล่องและ "กด 2 = ตรวจหาเวอร์ชันใหม่" ถูกตัด | จอ 240 px → ข้อความสั้น ("ตรวจ" / "ติดตั้ง" / "ยืนยัน" / "ลองใหม่") |
| 3 | ตรวจครั้งแรก: `[OTA] Failed: อ่านข้อมูล release ไม่ได้` (GitHub 200) — ครั้งที่สองผ่าน | JSON ของ release ล่าสุด ~90 KB (43 ไฟล์, chunked) — log หลังแก้: ครั้งแรกได้ **32,768 B พอดี** (เร็ว ไม่ใช่ timeout 15 วิ; สาเหตุใน `getString` ยังไม่รู้) → `runCheck` อ่านซ้ำอีกครั้ง + log ขนาด → ครั้งที่สองครบ ✓ (S3 ทุกรุ่น · P4 / XH-S3E-AI ยังไม่ได้ใส่) |
| 4 | Xmini-C3: `[Tuya] GET /v1.0/token -> -1 in 195 ms` ตอน session Live เปิด | heap 24 KB / ก้อนใหญ่สุด 13 KB — TLS สายที่สองไม่พอ (T181) → `SmartHome.cpp` `#if BOARD_XMINI_C3`: `nethold::Hold` + `useBuiltinCACertBundle()` |
| 5 | Xmini-C3: `tool` จาก console / Studio / ปุ่มทดสอบของแอป Flasher ไม่ปิด session (ต้อง `sleep` เอง) → ปุ่มทดสอบ Smart Life จะล้ม | คำขอจาก console นับเข้า `_webPending` (`_consoleWebPending`) → `serviceOfflineTool` ปิด session 0.3 วิ แล้วต่อใหม่เมื่อผลออก · tool ที่ไม่ใช้เน็ตไม่ปิด |

**ผล:** sp154 ติดตั้ง v4.9.25 จาก release จริงผ่านรายการนี้ (build ชั่วคราวเลข 4.9.24): ดาวน์โหลด 99 วิ, sha256 ตรง, ยืนยันหลัง 60 วิ ✓ · รหัสปลอมทั้งสองบอร์ด
(sp154 + C3): ตอน session เปิด token 200 → Tuya 2009 ✓, AI เรียก `smart_home list` เอง ✓, รีบูตรหัสอยู่ ✓, clear ✓ · host tests 4,893 ✓ · ยังไม่ได้ลองรหัสจริงทั้งสองบอร์ด

**บทเรียน:** บอร์ดไม่มีทัช = ทุกอย่างที่อยู่ในเมนูทัชต้องมีทางอื่น (หน้าต่างปุ่มเดียว / AI) · ทดสอบ OTA "มีเวอร์ชันใหม่" ได้ด้วย build ชั่วคราวที่ลดเลขเวอร์ชัน ·
บน C3 ทุกคำขอ HTTPS ต้องผ่าน `nethold::Hold` — โค้ดที่ก๊อปจากบอร์ดที่มี PSRAM ต้องเพิ่มเอง

---

## T254 smart_home บน S3: บอร์ดรีเซ็ตตอนเรียก Tuya ครั้งแรก (อ่าน NVS จาก stack ใน PSRAM) + ช่อง app เหลือ 736 B

**วันที่:** 2026-11-30 · **บอร์ด:** ES3C28P (COM3) + Waveshare 1.54 `ws154` (COM9) · [[19-ESP32-P4-JC4880P443C#T254 — `smart_home` บนบอร์ด ESP32-S3 ทุกรุ่น (ผู้ใช้ 2026-11-30)]]

| # | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 1 | ES3C28P: `firmware.bin` 5,242,144 B จากช่อง 5,242,880 (เหลือ 736 B) | S3 build `src/` พร้อม C++ unwind table (`.eh_frame` ที่ pio ไม่นับ) → `build_src_flags` = no exceptions / unwind tables เหมือน P4 (T187) → 5,031,296 B |
| 2 | ทั้งสองบอร์ด: `tool smart_home` ครั้งแรก → `rst:0xc (RTC_SW_CPU_RST)` · `assert failed: spi_flash_disable_interrupts_caches_and_other_cpu cache_utils.c:127 (esp_task_stack_is_sane_cache_disabled())` | task webTools ของ S3 ใช้ stack ใน PSRAM — `Preferences` (NVS = flash) ปิด cache ทั้งที่ stack ของ task อยู่ใน PSRAM → abort · P4 ไม่เป็น · แก้: `smarthome::begin()` ใน `setup()` โหลดรหัสเข้า RAM, `run()` ใช้สำเนาใน RAM เท่านั้น |

**บทเรียน:** โค้ดที่รันใน task webTools (stack PSRAM) ห้ามอ่าน / เขียน flash (NVS, LittleFS) — เตรียมไว้ใน task ที่ stack อยู่ใน RAM ภายใน

---

## T253 smart_home (Tuya Cloud): env zigbee ล้นช่อง app + error ซ้ำ + error เก่าค้าง

**วันที่:** 2026-11-29 · **บอร์ด:** P4 (JC4880P443C) · [[19-ESP32-P4-JC4880P443C#T253 — สวิตช์ Wi-Fi ของ Smart Life ให้ AI สั่ง: tool `smart_home` ผ่าน Tuya Cloud (ผู้ใช้ 2026-11-29)]]

| # | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 1 | env `esp32p4-r3-zigbee`: pio "SUCCESS" แต่ `firmware.bin` **6,568,528 B > ช่อง 6,553,600** (เกิน 14,928 B) — Smart Life เพิ่ม ~33 KB (โค้ดเอง ~13 KB ที่เหลือคือ template ของ ArduinoJson / std) | pio ไม่นับ `.eh_frame` (ดูขนาดไฟล์จริงเสมอ) · library ZigbeeC6 build ด้วย exception / unwind table (flags ของ src ไม่ครอบ lib) ~9 KB `.eh_frame` + 2.5 KB except table → `library.json` `build.flags` = `-fno-exceptions -fno-unwind-tables -fno-asynchronous-unwind-tables` (โค้ดไม่มี try/catch เหมือน src) · JSON ลง `String` แทน `std::string` (writer ของ String มีใน image แล้ว) · ตัดหมวด Tuya ที่สั่งเปิด/ปิดไม่ได้ออกจากตารางชื่อไทย → **6,553,440 B (เหลือ 160 B)** · P4 ปกติ 6,511,856 B (เหลือ ~41 KB) |
| 2 | ไม่ใส่สำเนา CA ใหม่ | `WEB_ROOT_CA_PEM` เป็น `static const char[]` ใน header → ทุกไฟล์ที่ใช้มีสำเนาของตัวเอง ~10 KB → `webtools::rootCa()` คืนสำเนาของ WebTools.cpp (Tuya = DigiCert Global Root G2 ที่มีอยู่แล้ว) |
| 3 (บอร์ด) | รหัสผิด: error "Tuya 2009 … / Tuya 2009 …" ซ้ำ 2 รอบ (2 คำขอ) | ขอ token ไม่ผ่าน = รายการทางที่สองก็ไม่ผ่าน → ไม่ลองต่อ |
| 4 (บอร์ด) | `tuya clear` แล้ว `last_error` ของรหัสเก่ายังโชว์ | `clearKeys()` ล้าง error ด้วย |
| 5 (ผู้ใช้) | iot.tuya.com > Devices > Link App Account: "Data centers inconsistency, App account cannot be linked" | เอกสารให้สร้างโปรเจคแบบ Western America ตามตาราง regions ของ tuya-home-assistant ที่เก่าแล้ว — บัญชีแอปที่ลงทะเบียนเป็นไทย**ย้ายไป Singapore Data Center ตั้งแต่ 2025-06-03** (ตารางของ Tuya เอง + หน้า privacy ของ Tuya) → เพิ่ม Singapore ในโปรเจค + เลือกมุมขวาบนก่อนเชื่อม · บอร์ด: region ค่าปกติ `sg` (เดิม `us`) + คำแนะนำใน error เป็น Singapore · รหัสปลอม + `sg` บนบอร์ด: TLS `openapi-sg.iotbing.com` ผ่าน (CA ตัวเดิม) ได้ 2009 ✓ · env zigbee 6,553,408 B |
| 6 (ผู้ใช้) | Studio: `tuya set …` ได้ "unknown command - type help" | Studio ต่อ COM3 = บอร์ด S3 (4.9.23, ไม่มี Tuya) ไม่ใช่ P4 ที่ COM5 (มีบอร์ด Espressif 2 ตัวเสียบอยู่) → เลือก COM5 · Studio เคยโชว์ `tuya set` ทั้งบรรทัด (รวม secret) ใน log บนจอ → `send_console` ปิดเป็น `tuya set ***` เหมือน `set key` |
| — | ทดสอบไม่มีรหัสจริง | รหัสปลอมรูปแบบถูก: บอร์ดต่อ TLS / เซ็น / อ่านคำตอบ Tuya ได้ (`2009 clientId is invalid`) · การเซ็นตรงตัวอย่าง 2 ตัวในเอกสาร Tuya (host test) |

**บทเรียน:** ตาราง data center ของ Tuya เปลี่ยนได้ — ใช้ตารางของ Tuya เอง ไม่ใช่สำเนาใน GitHub · header ที่มี `static` array ใหญ่ (CA) = สำเนาต่อไฟล์ · library ใน `lib_extra_dirs` ไม่ได้ `build_src_flags` — ใส่ใน `library.json`

---

## T252 tool zigbee: สอง task อ่านคิว event เดียวกัน + ชื่อไทยไม่พอใน C6 + เซนเซอร์ที่หลับอ่านไม่ได้

**วันที่:** 2026-11-29 · **บอร์ด:** P4 (JC4880P443C) + C6 (firmware-c6-zigbee) · [[19-ESP32-P4-JC4880P443C#T252 — ให้ AI จับคู่และสั่งอุปกรณ์ Zigbee: tool `zigbee` (ทดลอง, ผู้ใช้ 2026-11-29)]]

| # | ปัญหา (ก่อนเขียน / ระหว่างทดสอบ) | แก้ |
|---|---|---|
| 1 | tool ของ AI รันใน agent task แต่ `zigbee::loop()` (Arduino loop task) ก็อ่านคิว event ของ C6 → ตัวหนึ่งอาจกินคำตอบ (`rsp`) ที่อีกตัวรออยู่ | mutex ตัวเดียว: คนที่ถือ (loop / console / tool) อ่าน event ทั้งหมดผ่าน `handle()` ที่อัปเดต cache · loop ใช้ try-lock (ข้ามรอบตอน tool ถืออยู่) · ข้อความให้ AI พูดไปทางคิวแยก (`takeNotice`) ที่ agent task อ่าน — `announce()` แตะจาก task เดียว |
| 2 | ชื่ออุปกรณ์ใน C6 มีแค่ 31 ไบต์ = ไทย 10 ตัว ("ปลั๊กพัดลมห้องนั่งเล่น" 66 ไบต์) และตัดกลางตัวอักษร UTF-8 ได้ | ชื่อจริงเก็บฝั่ง P4 (NVS `zigbee`, ≤ 96 ไบต์) · C6 ได้ฉบับตัดตรงขอบตัวอักษร (`utf8Cut`) ไว้ให้ console |
| 3 | เซนเซอร์ใช้ถ่าน (sleepy end device) ไม่ตอบ read ตอนผู้ใช้ถาม | P4 เก็บค่าล่าสุดทุก attribute ที่รายงานมา → `read` ของเซนเซอร์ตอบจาก cache · อ่านใหม่เฉพาะไฟ / ปลั๊ก |
| 4 (บอร์ด) | ไม่มีอุปกรณ์จริงให้ทดสอบการจับคู่ / แจ้งเตือน | console `zigbee inject <json>` ป้อน event ปลอมเข้า `handle()` ทางเดียวกับของ C6 + `zigbee forget` ล้างชื่อหลังทดสอบ |
| 5 (บอร์ด) | สั่งอุปกรณ์ที่ C6 ไม่รู้จัก → AI ได้ error ดิบ "unknown device" | แปลเป็น "เครือข่ายไม่มีอุปกรณ์นี้แล้ว — รีเซ็ตแล้ว pair ใหม่" · `remove` ของที่ C6 ไม่มีแล้ว = ลืมฝั่ง P4 ด้วย |
| 6 (บอร์ด) | แจ้งเตือนน้ำรั่ว: รอบแรก model จบตาโดยไม่พูด | ตัวถามซ้ำของ announce (T110) ทำงาน → พูดรอบสอง (ไม่ต้องแก้) |
| — | image env zigbee 6,536,416 B จากช่อง 6,553,600 | เหลือ ~17 KB — ดู `firmware.bin` ทุกครั้งที่เพิ่ม (pio ไม่นับ `.eh_frame`) |

**บทเรียน:** ทดสอบทางของ event ได้โดยไม่ต้องมีอุปกรณ์ ถ้าป้อน event เข้าตัวจัดการตัวเดียวกับของจริง · ชื่อภาษาไทยต้องคิดเป็นไบต์ (×3)

---

## T251 AI บอกว่าเปิดโหมดแปลแล้ว แต่ไม่ได้เรียก live_translate

**วันที่:** 2026-11-29 · **บอร์ด:** Spotpear 1.54 muma (log ผู้ใช้) — แก้ใน `src/` (S3 ทุกรุ่น) · [[11-Data-Tools-and-Cards]]

**ผู้ใช้:** AI ยังทำงานมั่วๆ เปิดโหมดแปลภาษาได้บ้างไม่ได้บ้าง (+ log จาก Studio)

**log:** ครั้งแรก "เปิดโหมดแปลภาษา" → `use_tool live_translate {"target":"en"}` → ล่ามเปิด ✓ · พูด "หยุดแป๊บ" → ออก ✓ (session ผู้ช่วยต่อแบบ resumed)
· ครั้งที่สอง ได้ยินเป็น **"แอดมินเพจภาษา"** → AI ตอบ "ฉันเปิดโหมดแปลภาษาไทยเป็นภาษาอังกฤษให้แล้วนะคะ…" **ไม่มี `[Tool]`, ไม่มี `[Live] interpreter on`**
→ "สวัสดี วันนี้เป็นไงบ้าง" ไปถึงผู้ช่วย (ตอบเอง ไม่แปล)

**สาเหตุ:** โมเดลพูดคำเดิมที่เคยพูดหลังเรียก tool จริงเมื่อนาทีก่อน (อยู่ใน context ของ session ที่ resume) โดยไม่เรียก tool — บอร์ดไม่มีอะไรตรวจ

**ทำ:** `livelang::claimsInterpreterOn()` (คำอ้าง + ภาษาที่เอ่ย, host tested 15 แบบ) · `AgentController::checkInterpreterClaim()` ใน `onTurnComplete`:
อ้างว่าเปิดแล้วแต่ล่ามไม่ได้เปิด / ไม่ได้รอเปิด → `startTranslate()` เองด้วยภาษานั้น (ไม่เอ่ย = คู่ล่าสุด / th → en) — เริ่มหลังพูดจบเหมือนเรียก tool ·
ไม่นับ 10 วิ หลังล่ามจบ · ข้อความตอนออกจากล่ามบอก AI ว่าต้องเรียก tool ใหม่ทุกครั้ง · console `live said <ข้อความ>` ·
**P4 (`firmware-p4/src/agent/`) มีโค้ดล่ามชุดเดียวกันแยกไฟล์ — ยังไม่ได้แก้** (อีก session กำลังทำงาน Zigbee บน P4)

**ผล:** host tests 4,792 / 0 (+19 `claimsInterpreterOn`) · Spotpear (console): `live said ฉันออกจากโหมดแปลภาษาให้เรียบร้อยแล้วนะคะ` → ไม่ทำอะไร ✓ ·
`live said ฉันเปิดโหมดแปลภาษาไทยเป็นภาษาอังกฤษให้แล้วนะคะ…` → `starting it (th -> en)` → `interpreter on: th -> en` + session แปลพร้อม ✓ · `live stop` แล้วป้อนคำอ้างซ้ำภายใน 10 วิ → ไม่เปิด ✓ ·
ข้อความตอนออก 203 → 386 B · build sp154 / esp32s3 / es3c35p / jc3248w535 / ws154 / watcher ·
หมายเหตุ: ตอนทดสอบไมค์ของบอร์ดถูกปิดอยู่ (`mic_muted: true` — กด BOOT ค้าง 1.5 วิ ที่หน้าหลัก = เปิด/ปิดไมค์) → ล่ามส่งเสียงขึ้น 0 B/s ·
**ยังไม่ได้: สั่งด้วยเสียงจริง, P4**

---

## T250 Spotpear 1.54: กด BOOT 2 ครั้งที่หน้าหลัก = เปิดหน้าต่างตั้งค่า

**วันที่:** 2026-11-29 · **บอร์ด:** Spotpear 1.54 muma (ไม่มีทัช) · [[29-Spotpear-S3-LCD-1.54-muma]]

**ผู้ใช้:** ทดสอบแล้ว ปุ่มในหน้าต่างตั้งค่า (T248) ใช้ได้ — เพิ่ม: ที่หน้าหลักกด BOOT สั้น 2 ครั้ง = เปิดหน้าการตั้งค่า (เดิมเปิดได้ด้วยเสียงอย่างเดียว)

**ทำ:** `sp154Keys()` — ที่หน้าหลักกด 1 ครั้งจะรอ 0.4 วิ (`pendingHome`) แบบเดียวกับในหน้าต่างตั้งค่า / ล่าม: มีครั้งที่สอง = `gUi.push(&gKeySettings)`,
ไม่มี = `agent.uiTap()` (คุย / หยุด / ปลุก เหมือนเดิม) · **ไม่รอ** ตอนนาฬิกาปลุก / เตือนดัง (`AgentController::ringing()` ใหม่) หรือ AI กำลังพูด
(`AVATAR_SPEAKING`) — กดแล้วหยุดทันที ไม่งั้นกดรัว 2 ครั้งเพื่อปิดเสียงปลุกจะได้หน้าต่างตั้งค่าแทนและเสียงยังดัง · `describeBoard` ของ sp154 บอก AI เรื่องปุ่มนี้ ·
console `keys press [1-3]` = กด BOOT สั้นแทนมือ (ห่างกัน 0.15 วิ) ใช้ทดสอบ

**ผล:** บอร์ดจริง: `keys press 2` → `[Keys] home: two presses - the settings window` + tool `screen` status = settings window ✓ · ในหน้าต่าง `keys press 1` →
รายการถัดไป (เสียงวิทยุ → เสียงผู้ช่วย) ✓ · หน้าหลักตอนหลับ `keys press 1` → `[Agent] Waking up (touch)` ✓ · host tests 4,773 / 0 · build sp154 ·
**ยังไม่ได้: กดปุ่มจริงที่หน้าหลัก** (ผู้ใช้)

---

## T249 Zigbee บน C6 ไม่ต่อสาย: เฟิร์มแวร์ C6 ใหญ่เกินช่อง app ของบอร์ด

**วันที่:** 2026-11-28 · **บอร์ด:** P4 (JC4880P443C) + C6 ของบอร์ด · [[19-ESP32-P4-JC4880P443C#T249 — Zigbee โดยไม่ต้องต่อสาย: coordinator อยู่บน C6, P4 สั่งผ่าน SDIO เดิม (ทดลอง, ผู้ใช้ 2026-11-28)]]

| รอบ | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 1 | build `firmware-c6-zigbee` ผ่าน 1,577,968 B "80% ของ 1,966,080" แต่ `p4_c6_update.py` ล้มที่ **1,572,864 B** พอดี: `HOSTEDPUT ERR the C6 refused the data` | ช่อง app ของ C6 บนบอร์ด = **1536 KB** (ตารางจากโรงงาน — อัปเดตได้แค่ app) ไม่ใช่ 1920 KB ของ `partitions.esp32c6.csv` ใน ESP-Hosted 2.12.13 ที่ build ใช้ตรวจขนาด (ตัวเลข 1920 KB ที่จดไว้ใน T243 ผิด) · ช่องที่ใช้งานอยู่ไม่ถูกแตะ — C6 ยังรันเฟิร์มแวร์เดิม · แก้: `partitions_c6_board.csv` (ช่อง 1536 KB) ให้ build ตรวจขนาดจริง + **ปิด Bluetooth บน C6** (P4 ทั้งสองเฟิร์มแวร์ไม่ใช้ BLE ผ่าน C6; ได้ RAM คืนให้ Zigbee และวิทยุแบ่งกันแค่ Wi-Fi + 802.15.4) |
| — | เลขงานชน: อีก session commit T245–T248 (Spotpear) ระหว่างทำ | งานนี้ใช้ **T249** |
| 2 | build ไม่มี Bluetooth: `esp_bt.h: No such file` / `#error CONFIG_ESP_HOSTED_CP_BT is enabled but CONFIG_BT_ENABLED ... not enabled` | ESP-Hosted มีสวิตช์ของตัวเอง → `CONFIG_ESP_HOSTED_CP_BT=n` ด้วย · ค่าใหม่ใน `sdkconfig.zigbee` ไม่มีผลกับ `sdkconfig.esp32c6-zigbee` ที่สร้างไว้แล้ว (ค่าเดิมชนะ) → ลบไฟล์นั้นให้สร้างใหม่ · ✅ 1,317,168 B (84% ของ 1536 KB) |
| 3 (บอร์ด) | link ใช้ได้ แต่สถานะ "started, formed:false" นาน + ตัวกันบูตวนนับขึ้นเอง | ไม่ใช่ Zigbee: **สคริปต์ทดสอบเปิด COM5 ด้วย `serial.Serial('COM5', ...)` = ยก DTR/RTS → P4 รีเซ็ต (`reset_reason USB`) → P4 รีเซ็ต C6** ทุกครั้ง (boardcon.py ปิด dtr/rts ไว้ ไม่รีเซ็ต) → เปิดพอร์ตแบบ boardcon · ตัวกันบูตวนนับเฉพาะ C6 ที่ดับด้วย panic / watchdog (`esp_reset_reason()`) |
| 4 (บอร์ด) | หลัง `zigbee reset` เครือข่ายใหม่ไม่ขึ้น 5 นาที: `BDB Device Start 0` แล้วเงียบ · สั่ง formation ซ้ำ = `EZB_ERR_BUSY` (9) · `ezb_bdb_cancel_formation` ไม่ช่วย · ปิด Wi-Fi ภายหลังก็ไม่หลุด | วิทยุตัวเดียว: ค่าเริ่มของ IDF ให้ 802.15.4 ตอนฟัง (`idle`) ต่ำสุด (`IEEE802154_IDLE`) → Wi-Fi ที่ต่ออยู่ (P4 ตั้ง `setSleep(false)`) ได้วิทยุตลอด scan ของ formation ไม่จบ (ครั้งแรกที่สร้างได้ = ฟลุก) · MIDDLE ยังค้าง → **HIGH เฉพาะช่วง formation** (`esp_ieee802154_set_coex_config`) = ✅ 1.4 วินาที · + scan 138 ms ต่อช่อง + ตัวเฝ้า 60 วินาที |
| 5 (บอร์ด) | ยกความสำคัญตอนเปิดรับอุปกรณ์ (HIGH / MIDDLE / LOW ลองทั้ง 3) → AI ตอบได้ 1 ครั้งแล้ว `Read error` / `No data for 45 s` ต่อ Gemini ใหม่ไม่ได้จนปิดรับ | ช่วงเปิดรับยาวเป็นนาที วิทยุที่ถูกยกระดับตัด Wi-Fi ของ P4 → ใช้ค่าเริ่มตลอด (AI ตอบ 5/5 ทั้งตอนปิด / เปิดรับ) · ⚠ การจับคู่อุปกรณ์จริงด้วยค่าเริ่มยังไม่ได้ลอง |
| 6 (บอร์ด) | ลองให้ C6 รีสตาร์ตเอง (คำสั่งทดสอบ) | P4 รีสตาร์ตตาม (`reset_reason restart`, ไม่ crash) = เหมือน `reboot` → เอาคำสั่งออก |

**บทเรียน:** ช่องของ C6 ต้องดูจากบอร์ดจริง ไม่ใช่ตารางของ component · วิทยุ 2.4 GHz ตัวเดียว: ยก 802.15.4 ได้แค่ช่วงสั้น ·
สคริปต์ serial ของ P4 ต้องเปิดพอร์ตแบบ dtr / rts ปิด (ไม่งั้นทุกการวัดคือบอร์ดที่เพิ่งบูต)

---

## T248 AI ไม่รู้ว่าจออยู่หน้าไหน + หน้าต่างตั้งค่าปุ่มเดียว + AI แก้การตั้งค่าได้ทุกส่วน

**วันที่:** 2026-11-28 · **บอร์ด:** Spotpear 1.54 muma (ไม่มีทัช) + ทุกบอร์ด S3 (tools) · [[29-Spotpear-S3-LCD-1.54-muma]] · [[20-Tool-Command-Reference]]

**ผู้ใช้:** (1) บางทีสั่งปิดหน้าต่าง AI บอกปิดแล้วแต่ยังไม่ปิด — ให้ AI รู้ว่าจออยู่หน้าไหน (2) คำสั่งเปิดหน้าต่างตั้งค่า แล้วใช้ปุ่ม BOOT ปรับแบบ C3
(ปุ่มเดียว เมนูใหม่ที่ง่าย) และสั่ง AI ปรับได้ด้วย (3) ตรวจว่า AI ตรวจ / แก้การตั้งค่าได้ทุกส่วน ยกเว้น API key / รหัส Wi-Fi

**เดิม:** AI ไม่มี tool เรื่องหน้าจอเลย (มีแค่ `rest_screen`, `stop_radio` ปิดหน้าวิทยุ) · การตั้งค่าที่ AI แก้ได้: โปรไฟล์ / เสียง / นิสัย / เพศ / ชื่อ / สีตา, เสียงวิทยุ,
ความสว่าง, ไมค์ / เวลาหลับ / หน้านาฬิกา / ความสว่างตอนหรี่, ไฟ LED — **แก้ไม่ได้:** เสียงผู้ช่วย, โมเดล, thinking, ภาษา, ธีมนาฬิกา / สี, หน้าหลัก,
แบต, เมือง, หมุนจอ, invert, consolidate, Google Search, คำปลุก / โหมด / เกณฑ์, finance / water · เมนู S3 ใช้ทัชอย่างเดียว (ไม่มี `NavKey` แบบ C3)

**ทำ:** tools กล่อง (boxed) `screen` (status / close / open settings | radio | language) + `settings` (get / set) → `DeviceOps` → `AgentController::UiHooks`
(main.cpp) · `screenName()` จาก `gScreenTop` ที่ UI task ตั้งทุกรอบ · `settings set` ผ่าน `handleSet` + `settingProblem()` (ปฏิเสธ ssid / pass / key / touch,
ตัวเลข, 1/0, ภาษา / wake / facetheme) · `get_device_status` มี `screen` · `mute_microphone` บอกวิธีเปิดคืนตามบอร์ด (`micOnHint`) ·
`KeySettingsScreen` (14 รายการ) + `sp154Keys`: กด 1 รอ 0.4 วิ = ถัดไป, กด 2 = เปลี่ยน, ค้าง = ออก · ขนาด declaration +280 B (host test budget 18,400)

**บั๊กระหว่างทาง:** `settings get` ชื่อผู้ช่วย / ผู้ใช้ / โปรไฟล์เป็นตัวเพี้ยน — `const SettingsData s` เป็นสำเนาในฟังก์ชัน, `v["agent"] = s.agentName`
(`const char[N]`) ArduinoJson 7 เก็บแบบ pointer เหมือน string literal → หลังคืนค่า pointer ชี้ stack ที่หายไป → `(const char*)` ให้มันคัดลอก

**ผล:** บอร์ดจริง (console `tool`): status → "home face" · open settings → หน้าต่าง + `settings_item` / `settings_value` · close → หน้าหลัก ·
close ซ้ำ → "already showing" · get ชื่อถูก · set brightness 60 / "80" (ตัวเลขหรือข้อความ) → saved + ค่าใหม่ · ปฏิเสธ key / volume "สูง" / search "เปิด" ·
host tests 4,773 (+ `screen_and_settings_tools`) · build sp154 / esp32s3 / ws154 / watcher / jc3248w535 · **ยังไม่ได้: กดปุ่มในหน้าต่างจริง, สั่งด้วยเสียงจริง**

---

## T247 Spotpear 1.54: ล่ามสั่ง "หยุดแปล" ไม่ได้ ปุ่ม BOOT ปิดแค่หน้าต่าง + วิทยุปลุก AI เอง

**วันที่:** 2026-11-28 · **บอร์ด:** Spotpear 1.54 muma (ไม่มีทัช) · [[29-Spotpear-S3-LCD-1.54-muma]]

**อาการ (ผู้ใช้ + log จาก Studio):**
1. ระดับเสียง T246 ใช้ได้ แต่ "หลุด AI ตอบวิทยุ 1 ครั้ง": `[Wake] heard "wn9_hiesp" (… เสียงแตก 7912 sample)` + `ปลุกด้วยคำปลุก ขณะวิทยุเล่น` → AI ได้ยิน
   "cảm đi." ตอบ "ฟังไม่เข้าใจ"
2. ล่าม: พูด "หยุดแปล" → `heard: หยุดแป๊บ` / `said: Hold on a second.` · "ปิดโหมดแล้วไปภาษา" / "Turn off the mode" — ไม่ตรงคำหยุด
3. กด BOOT 1 ครั้ง → กลับหน้าหลัก (หน้าต่างล่ามเป็น screen บน stack: กดสั้น = `gUi.pop()`) แต่ล่ามยังแปลต่อ

**ผู้ใช้กำหนดปุ่มใหม่:** ล่ามทำงาน: 1 ครั้ง = สลับภาษา, 2 ครั้งติดกัน = หยุดแปล กลับเป็น AI ปกติรับคำสั่ง · หยุดแล้วหน้าต่างยังเปิด: 1 ครั้ง =
กลับหน้าหลัก + ปิดโหมดล่าม

**แก้:** `sp154Keys` — `SpKeyEvent{key, at}` (เวลาปล่อยปุ่มจาก interrupt) ตัดสินกด 2 ครั้งด้วยเวลาจริง ≤ 450 ms (ไม่ใช่ตอน UI task มาดู) ·
กดครั้งเดียวในโหมดล่ามรอ 450 ms ก่อนสลับ (`UiLiveCmd::Swap`) · 2 ครั้ง = `UiLiveCmd::Stop` + `gLangUi.autoOpened = false` (หน้าต่างไม่ปิดตาม) ·
หน้าต่างภาษาบนสุด + ไม่มีโหมด (หรือรอเริ่ม) = `popToRoot` (+ Stop) · โหมดจดประชุมไม่เปลี่ยน (กดแล้วย้อนกลับ ประชุมยังจดต่อ) ·
คำหยุด: `stopWord` เพิ่ม "ปิดโหมดแปล/ล่าม/ภาษา/การแปล", "ปิดโหมดแล้วไปภาษา", "turnoffthemode"… · `stopWordAlone` ("หยุดแป๊บ" ฯลฯ ทั้งท่อนเท่านั้น) ·
`AGENT_NO_WAKE_WORD_OVER_RADIO` (sp154) ทิ้งคำปลุกขณะเปิดวิทยุ · รุ่นไม่มีทัช: ปุ่มบนจอ "กด1 สลับ" / "กด2 หยุด" (`LangScreen::keyHints`), ข้อความ
บนหน้าหลัก + คำแนะนำที่ AI พูดตอนเริ่มล่ามบอกปุ่ม BOOT (`AgentController::interpHowTo`)

**ผล:** host tests 4,759 checks · บนบอร์ด: `live heard หยุดแป๊บ` → `interpreter off (ผู้ใช้สั่งหยุด)` · `live heard ปิดโหมดแล้วไปภาษา` → หยุด ·
ภาพหน้าจอปุ่ม (ครั้งแรก "กด 1: ส…" ตัดคำ → "กด1 สลับ") · **ยังไม่ได้กดปุ่ม 1 / 2 ครั้งจริง** · วิทยุ + คำปลุกยังไม่ได้ลองซ้ำ

---

## T246 Spotpear 1.54: ระดับเสียง 20 % แทบไม่ได้ยิน 70–100 % ดังเท่ากัน

**วันที่:** 2026-11-28 · **บอร์ด:** Spotpear 1.54 muma (COM10) · [[29-Spotpear-S3-LCD-1.54-muma]]

**อาการ (ผู้ใช้):** 20 % ต้องเอาหูแนบลำโพง · 50 % ได้ยินเบาๆ ที่ 30 ซม. · 70–100 % ดังเท่า 70 % — "ตรวจภาคขยายเสียงแล้วปรับจูนใหม่"

**สาเหตุ (โค้ด ไม่ใช่แอมป์):** (1) `ES8311::volumeReg` = `p × 256 / 100 − 1` → ทะเบียน 0x32 ทีละ 0.5 dB จาก −95 ถึง +32 dB: 20 % = −70.5 dB, 50 % = −32 dB,
75 % = 0 dB, เกินนั้นคือ gain ดิจิทัล (เพลงเต็มสเกล clip) (2) วิทยุเป็น gain ในซอฟต์แวร์ **"relative to the codec volume, never above it"** → aivolume 70 (−6.5 dB)
= เพดานของวิทยุ: วิทยุ 70 / 80 / 90 / 100 ออกเท่ากัน

**ตรวจแอมป์:** console `reg 16 00` (PGA 0 dB) + `reg 17 9F` + `reg 32 XX` + `radiotone` + `recref` (ไมค์ดิบ + DAC loopback 16 kHz) → `volsweep.py`
(RMS / Goertzel / THD ไม่ใช้ numpy) · DAC sweep −26 → +6 dB (สัญญาณ −32 dBFS): เส้นตรงทุกขั้น THD 1–5 % · amplitude sweep ที่ DAC 0 dB: อิ่มที่ −25 dBFS
แต่**ที่ระดับไมค์เท่ากันทุกความถี่** (400 / 1000 / 2500 Hz fund ~0.0155) → ไมค์อิ่ม (ชิดลำโพง) ไม่ใช่แอมป์ → เพดานจริงของลำโพงวัดด้วยบอร์ดเองไม่ได้

**แก้ (`BOARD_SP154` → `AUDIO_SOFT_VOLUME`):** codec ค้างที่ `AUDIO_SOFT_VOLUME_FULL_DB` −4 dB (`ES8311::setVolumeDb`), เสียงผู้ช่วย (`_voiceGain`
ใน `outLoop`) กับวิทยุ (`_radioVolume`) เป็น gain แยกกันบนเส้น `(p/100)^1.3` · `echoVolume()` คงที่ (loopback มี gain อยู่แล้ว — ไม่ scale AEC) · บอร์ดอื่นไม่เปลี่ยน

**ผล (DAC loopback บนบอร์ด, radiotone 16000):** 100 % 0 dB · 70 % −4.0 · 50 % −7.8 · 20 % −18.1 dB (ตรงสูตร) · reg 0x32 = 0xB7 · ตั้งค่าผู้ใช้คืนแล้ว
(volume 50, aivolume 70, micgain 5; reg 16 / 17 กลับเป็น 05 / C8 หลังบูต) · **ยังไม่ได้ฟังด้วยหู** — 100 % แตกไหม ผู้ใช้ตัดสิน ·
บอร์ด ES8311 อื่น (ES3C28P / ES3C35P / Waveshare / Watcher) ยังใช้เส้นเดิม + เพดานเดิม

---

## T245 Spotpear 1.54: เปิดวิทยุแล้วผู้ช่วยไม่รับคำสั่ง คำปลุกไม่ทำงาน

**วันที่:** 2026-11-28 · **บอร์ด:** Spotpear 1.54 muma (ไม่มีทัช, COM10) · [[29-Spotpear-S3-LCD-1.54-muma]]

**อาการ (ผู้ใช้):** ไม่มีทัช = คุมเครื่องเล่นด้วยมือไม่ได้ ต้องสั่ง AI · สั่งเปิดวิทยุได้ แต่หลังจากนั้นคำปลุกไม่ทำงาน · กด BOOT → กลับหน้าหลัก (AI หลับ) · กดอีกครั้ง →
AI ตื่น วิทยุหรี่ แต่ไม่รับคำสั่ง และพูดแล้วไม่มีคลื่นเสียงขึ้น

**วัด (console `audio` / `wake`):** วิทยุเสียง 70 → ไมค์ raw **0.93** (clip) กับสัญญาณอ้างอิง (DAC loopback) 0.16–0.48 · ปลุกแล้ววิทยุหรี่ 12 % → อ้างอิง 0.019
แต่ไมค์ยัง **0.58** · คนพูดในห้อง (ตอนบูต) ดังสุด **0.042** → ลำโพงชิดไมค์ในกล่องเล็ก เสียงวิทยุเข้าไมค์ ~30 เท่า (+30 dB) ของสัญญาณอ้างอิง ·
`AgentMic`: ตอนเปิดวิทยุ ก้อนที่ AEC บอกว่า clip ไม่นับเป็นเสียงพูด (`echoUnreliable` — กันวิทยุไหลไปให้ AI บน ES3C28P) = ตื่นแต่ทิ้งเสียงผู้ใช้ทุกก้อน →
6 วิ ไม่มีเสียงพูด → หลับกลับไปฟังวิทยุ

**แก้ (เฉพาะ `BOARD_SP154`, `AppConfig.h`):** `RADIO_DUCK_GAIN 0` = วิทยุเงียบสนิทขณะผู้ช่วยตื่น · `RADIO_RESUME_MS 10000` (ปลุกด้วย BOOT แล้ว session พร้อมใน
~2 วิ เดิมหลับที่ 6 วิ ทั้งที่ยังไม่ได้พูด) · BOOT กดสั้นบนหน้าเครื่องเล่นของรุ่นไม่มีทัช = `uiTap` (ปลุก / ฟัง) แทนย้อนกลับ

**ผล:** ปลุกขณะวิทยุดัง → วิทยุ 0, ไมค์ 0.014 ใน 3 วิ, session พร้อม 2 วิ หลังกด, ไม่พูด → หลับ + วิทยุกลับมาที่ 10 วิ · ยังไม่ได้ลองพูดสั่งจริง (ผู้ใช้) ·
**คำปลุกขณะวิทยุดัง = ทำไม่ได้บนบอร์ดนี้** (ไมค์ clip ก่อนถึง AEC) — ใช้ BOOT

---

## T244 เพิ่มบอร์ด Spotpear 1.54 muma: สแกนแล้ว Flasher ไม่รู้จัก

**วันที่:** 2026-11-28 · **บอร์ด:** Spotpear ESP32-S3-LCD-1.54 "muma-a" (COM10) · [[29-Spotpear-S3-LCD-1.54-muma]]

**อาการ:** สแกนด้วย ESP32-AI Flasher 2.3.0: "เฟิร์มแวร์ในบอร์ด: xiaozhi 2.4.2 · บอร์ด sp-esp32-s3-1.54-muma-a" + "⚠ ขาและชิปบนบอร์ดไม่ตรงกับบอร์ดที่รองรับ"
· I2C เจอแค่ 0x18 ที่ SDA 15 / SCL 14

**หาขา:** ไม่มี "muma-a" ใน xiaozhi-esp32 — ใช้ `main/boards/spotpear/sp-esp32-s3-1.54-muma` (config.h + .cc) + wiki ของ Spotpear (SD) แล้วเทียบกับสแกน:
pull-up 6 / 7 / 11 = บัสทัช + RST, 13 / 17 / 18 / 21 = SD, 41 = ขาชาร์จ, 42 = ไฟจอ active LOW · pull-down 3 = ล็อกไฟ, 10 = ASDOUT, 46 = แอมป์ ·
ไม่มี pull 2 / 4 / 5 / 47 = สาย SPI จอ, 8 / 9 / 16 / 45 = I2S — **ตรงหมด** · log บูตของ XiaoZhi: "CST816D not found, running in non-touch mode" = รุ่นไม่มีทัช

**ทำ:** env `sp154` (`BOARD_SP154`, UI 240×240 ของ Waveshare) — `LGFX_SP154.hpp` (mode 0, init แบบ esp_lcd + VCOMS 38h, ไฟจอกลับขั้ว), ES8311 ทางเดียวกับ
ES3C28P, ทัชบน `Wire1` ไม่ตอบ = ไม่อ่าน (`pollIfSilent = false`), ปุ่ม BOOT ปุ่มเดียว + ปิดเครื่อง (ล็อกไฟ 3), `BAT_CHARGE_ACTIVE HIGH`, SD 1-bit ·
ข้อความ "ยังไม่ได้ตั้งค่า" ของเครื่องไม่มีทัช = ใช้ Studio / แอปแฟลช (เดิม "แตะไอคอนเฟือง" — แตะไม่ได้) · Flasher / Studio รู้จักบอร์ด

**ปัญหาที่เจอระหว่างทาง:**
- **pull-up ชนกัน:** บอร์ดนี้มี 41 / 42 ดึงขึ้น (ขาชาร์จ / ไฟจอ) = คู่ขา I2C ของ XH-S3E-AI และ Waveshare 1.54 → Studio / Flasher เดิมจะถามว่า "XH-S3E-AI หรือ
  Waveshare" — **เลือก Waveshare = แฟลชผิดบอร์ด** · แก้: ลายเซ็น pull-up 3 ขา 11 / 7 / 21 เป็นแบบ strong ชนะคู่ขา (เทียบสแกนจริงของทั้งสองบอร์ด: Waveshare ขา 7
  ถูกดึงลง) + ลายเซ็นชิป ES8311 ที่ 15 / 14 ตรวจก่อนลบ flash
- **esptool ของ pio ต้องรันด้วย Python ของ pio** (`~/.platformio/penv/Scripts/python.exe`) — Python ระบบไม่มี `rich_click`
- บัสทัชที่ไม่มีชิป: Arduino I2C-ng log `ESP_ERR_INVALID_STATE` ทุกครั้งที่ถาม (= NACK) → ถามแค่ 2 ครั้งตอนบูต แล้วไม่แตะบัสอีก

**ผลบนบอร์ดจริง:** สำรอง XiaoZhi ทั้ง 16 MB แล้วแฟลช · บูตครบ, ES8311 id 0x83, echo reference เปิด, ไมค์มีสัญญาณ (`audio` L 0.013), คำปลุกพร้อม,
แบต 4,076 mV + ชาร์จ 1 ตอนเสียบ USB · **ผู้ใช้ดูจอจริง: "จอขึ้นแล้ว สีปกติ"** · SD: `send_op_cond` 0x107 (ไม่มีการ์ด?) · ยังไม่ได้ฟังลำโพง / กดปุ่ม ·
ยังไม่ได้ใส่ Wi-Fi + API key

---

## T243 Zigbee บน P4: build Zigbee stack 2.x เข้า Arduino (9 รอบ)

**วันที่:** 2026-11-28 · **บอร์ด:** P4 (JC4880P443C) — build เท่านั้น ยังไม่ลงบอร์ด · [[19-ESP32-P4-JC4880P443C#T243 — Zigbee 3.0 coordinator บน P4 (ทดลอง, ผู้ใช้ 2026-11-28)]]

**โจทย์:** Arduino libs ของ P4 ไม่มี Zigbee stack · esp-zigbee-lib 2.x รองรับ P4 (host + RCP ทาง UART) แต่เป็น component ของ ESP-IDF

| รอบ | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 1 | `MSys/Mingw is not supported` แล้วล้ม | สั่ง `pio run` จาก Git Bash — เครื่องมือของ IDF (lib build) ไม่รับ MSYS → สั่งจาก **PowerShell** |
| 2–3 | build ผ่าน แต่ไม่มี Zigbee ใน libs | `custom_component_add` ข้ามชื่อที่มีอยู่แล้ว: `idf_component.yml` ของ Arduino ระบุ esp-zigbee-lib 1.6.8 + esp-zboss-lib 1.6.4 แบบ `target not in [..., esp32p4]` → ต้อง `custom_component_remove` ก่อน · และ libs คอมไพล์ใหม่เฉพาะเมื่อ **`custom_sdkconfig` เปลี่ยน** (hash อยู่บรรทัดแรกของ `sdkconfig.defaults`) — แก้แค่ remove/add ไม่ build ใหม่ → ลบ `sdkconfig.defaults` |
| 4 | `esp_zigbee_core.h: No such file` | เปิด `CONFIG_ZB_ENABLED` แล้ว lib build คอมไพล์ Arduino Zigbee library (API 1.x) ไปด้วย |
| 5 | `ESP_I2S.h: No such file` (ESP_SR) | ลอง `CONFIG_ARDUINO_SELECTIVE_COMPILATION` + `..._Zigbee=n`: library ที่**ไม่มีตัวเลือก Kconfig** (ESP_I2S, Console, ESP_NOW, ESP_HostedOTA, HTTPUpdate, HTTPUpdateServer, USB) หลุดหมด |
| 6 | `zboss_api.h: No such file` | `CONFIG_ZB_SDK_1xx` (header ความเข้ากันได้ 1.x ของ 2.x) ไม่พอ: Arduino Zigbee เรียก ZBOSS ตรง |
| 7 | libs เสร็จแล้วหยุด (`IncompatiblePlatform ... v6.2.0-post.1 ... >=6.2.0`, `.sconsign314.tmp`) | ขั้นสองของ lib build ใช้ PlatformIO ใน penv (6.2.0.post1) — ปกติ, สั่ง `pio run` ซ้ำ |
| 8 | `esp_radio_spinel.h: No such file` | libs สร้าง `libopenthread.a` (spinel) แต่ไม่ส่ง header ออกมาและไม่ link → ใส่ 2 header ของ IDF 5.5.5 ใน library + link เอง |
| 9 | ✅ `firmware.bin` 5,216,272 B | — |

**วิธีที่ใช้ได้:** IDF libs ใหม่ด้วย `CONFIG_OPENTHREAD_SPINEL_ONLY=y` อย่างเดียว (ไม่เปิด `CONFIG_ZB_ENABLED` → Arduino Zigbee ไม่ถูกคอมไพล์) +
stack 2.1.0 เป็น PlatformIO library ในเครื่อง (`include/`, `src/utils` + `src/radio_spinel` เป็น object ตรง, `libArchive: false`) +
`zigbee_link.py` ใส่ `libesp-zigbee` / `-core.zczr` / `-idf.remote` (`.release.a`) 2 รอบ + `libopenthread.a` ไว้หน้า libs ของ framework

**บทเรียน:** hybrid build ของ pioarduino ตัดสินจาก `custom_sdkconfig` อย่างเดียว · ถ้า lib build ล้มกลางทาง framework ถูกติดตั้งใหม่เป็นของเดิม
แต่ hash อาจตรงแล้ว → ลบ `sdkconfig.defaults` ให้ build ใหม่ · hybrid libs ของ P4 ไม่ link esp-dl (image เล็กลง ~1.6 MB เหมือน S3-TCP) — ต้องตรวจบนบอร์ดว่าทุกอย่างยังทำงาน

**ต่อ (ผู้ใช้: แยกเป็นอีกเฟิร์มแวร์ คง P4 เดิมไว้):** ตัวเปล่า `ZigbeeHub` ใน `firmware-p4/src` ทำให้ P4 ปกติมีคำสั่ง `zigbee` เพิ่ม (+624 B) →
ย้าย `ZigbeeHub.*` ไปเป็น library `firmware-p4-zigbee/zigbee-lib/ZigbeeHub` (+ `lib_deps`) และครอบส่วนใน `main.cpp` ด้วย `#if ZIGBEE_HUB` →
P4 ปกติ 6,479,184 B = ไฟล์ release v4.9.24 (ต่าง 70 ไบต์ = เวลา build) ✓ · Zigbee 5,216,272 B ✓ · พบเพิ่ม: hybrid libs ดึง ESP-Hosted ฝั่ง host
รุ่น 2.13.1 (ไม่ใช่ 2.12.13 เท่า C6/Arduino ปกติ) — ยังไม่ได้ตรวจกับ C6 จริง

**ต่อ (ผู้ใช้: ทำเฟิร์มแวร์ C6) — ตรึง ESP-Hosted ฝั่ง P4 ที่ 2.12.13:**

| รอบ | อาการ | สาเหตุ / แก้ |
|---|---|---|
| 10 | `esp32-hal-hosted.c: esp_hosted.h: No such file` (libs ใหม่มี `libespressif__esp_hosted.a` 2.12.13 แล้ว) | `custom_component_remove` + `_add` ชื่อเดียวกัน (`espressif/esp_hosted@==2.12.13`): component manager **ลบ `include/<component>` และ CPPPATH ของตัวที่ remove ทุกครั้งที่ build** → เลิกใช้ ตรึงด้วยการแก้ `idf_component.yml` ของ Arduino ในโฟลเดอร์ทดลองนี้ (`^2.12.13` → `==2.12.13`, ใน `zigbee_link.py`) |
| 11 | libs ใหม่เสร็จแต่ header ยังหาย | ขั้นคัดลอกของ lib build คัดลอก**เฉพาะ `.a`** ไม่คัดลอก header → header ที่รอบ 10 ลบไปไม่กลับมา → คัดลอก `esp32p4_es/include/espressif__esp_hosted` (สต็อก 2.12.13, 43 ไฟล์ตรงกับซอร์ส 2.12.13 ทุกไบต์) กลับไป `esp32p4/include/` |
| 12 | pass 2 ค้าง 1 ชั่วโมง ไม่มีผลลัพธ์ python 100% 1 คอร์ | regex ของตัวตรึงเองใน `zigbee_link.py` (`(?:\s+.*\r?\n)*?` ทั้งไฟล์): รอบแรกเจอเร็ว รอบสองไฟล์ตรึงแล้ว หาไม่เจอ → **catastrophic backtracking** → เปลี่ยนเป็นตรวจทีละบรรทัด (บรรทัด `version:` ใต้ `espressif/esp_hosted:`) 1 ms |
| 13 | ✅ P4 Zigbee `firmware.bin` 5,214,288 B, RAM 89,984 B, `managed_components` esp_hosted 2.12.13 | — |
| 14 (บอร์ด) | แฟลชแล้ว (ผู้ใช้อนุญาต — แฟลชแค่ `partitions.bin` + `firmware.bin`: bootloader / otadata / โมเดลเสียงตรงกับบอร์ดทุกไบต์, NVS ไม่ถูกแตะ) บูตได้ ค่าตั้งครบ แต่ **ไม่มี Wi-Fi**: `wifiLowLevelInit(): esp_wifi_init 0x102: ESP_ERR_INVALID_ARG` | lib build เลือก component ใหม่เอง (esp_wifi_remote **1.6.5**, esp-sr 2.6.2, mdns 1.15.1, esp-dl, esp-dsp, littlefs ...) แต่คัดลอกกลับแค่ `.a` → Arduino คอมไพล์ด้วย header สต็อก (esp_wifi_remote 1.6.4) แล้ว link กับ lib ที่ build จาก 1.6.5: 1.6.5 เพิ่มฟิลด์ `wifi_task_stack_size` ใน `wifi_init_config_t` → `rpc_wifi_init` memcpy struct ขนาดใหม่จาก struct เก่า → C6 เห็น magic ผิด → INVALID_ARG · แก้: `zigbee_link.py` ตรึง**ทุก** component เท่า `esp32p4/dependencies.lock` ของสต็อก (ผ่าน YAML, + ตัวที่มาทางอ้อม esp-dl / dl_fft / eppp ...) แล้ว build libs ใหม่ |
| C6-1 | `firmware-c6-rcp` (espidf): `Failed to find the default IDF component with build information for generic files` ใน 35 วินาที | `set(COMPONENTS ...)` ของ ESP-Hosted จำกัดรายการ component → ตัด `__pio_env` (component ว่างของ PlatformIO ใน `framework-espidf/components` ที่ builder ใช้อ่านค่า build) ออก → ใส่ `__pio_env` ในรายการ |
| C6-2 | ✅ `firmware.bin` 1,321,520 B (ช่อง 1,966,080), magic 0xE9 chip 13, 2.12.13 | — |
| 15 | ตรึงครบแล้ว `checkprogsize`: 6,683,688 B > 6,553,600 | build ที่เพี้ยนก่อนหน้าไม่ได้ link esp-dl (คำปลุก) จึงดูเล็ก (5.2 MB) · ของจริง = P4 ปกติ 6.48 MB + Zigbee → ตาราง Zigbee เป็น**ช่อง app เดียว 12.5 MB** (app0 + app1; nvs / model / zb_storage / LittleFS ที่เดิม) — ไม่มี OTA สำหรับเฟิร์มแวร์ทดลองนี้ · ✅ 6,811,312 B, บอร์ด Wi-Fi + Gemini ใช้ได้ |
| C6-3 (บอร์ด) | `p4_c6_update.py` หยุดที่ 473,088 B `HOSTEDPUT ERR no update in progress` แล้ว `no reply to hostedput` 2 รอบ | ไม่ใช่บรรทัดเสีย: `diag` = `reset_reason panic` · coredump (0xFF0000, `esp_coredump` + gdb no-python): `assert hosted_memcpy (src)` ← `rpc_wifi_sta_get_ap_info` ← `WiFi.RSSI()` ← `publishStatus` ขณะ C6 ลบ / เขียนช่อง OTA (RPC ตอบช้า) — บั๊ก ESP-Hosted 2.12.13 ฝั่ง host, เฟิร์มแวร์ P4 ปกติก็เป็น → tool สั่ง `wifi off` (ไม่บันทึก, จนรีบูต) ก่อน `hostedput` · ✅ 141 วินาที |
| C6-4 | ก่อนส่ง: C6 ไม่มี rollback (bootloader โรงงาน) — เฟิร์มแวร์ที่ crash ตอนบูตจะปิดทาง SDIO ทางเดียวที่อัปเดต C6 ได้ | patch เพิ่ม**ตัวกันบูตวน**: NVS นับบูตที่จบใน 30 วินาที ครบ 3 → บูตถัดไปไม่เริ่ม RCP (Wi-Fi อย่างเดียว) |

---

## T242 จอหรี่เองในหน้าโหมดล่าม จดประชุม และหน้าอื่นๆ

**วันที่:** 2026-11-28 · **บอร์ด:** ES3C28P (+ P4, s3-mini, c3-mini: โค้ดเดียวกัน) · [[06-Avatar-and-Thai-UI#โหมดนาฬิกา ประหยัดพลังงาน (v3.2.1)]]

**อาการ (ผู้ใช้):** อยู่หน้าต่างๆ แล้วไม่แตะจอ จอหรี่เอง เช่น โหมดแปลภาษา โหมดประชุม — ต้องการให้หรี่อัตโนมัติ**เฉพาะหน้าหลัก** หน้าอื่นไม่หรี่ รวมถึงตอนปิดไมค์

**สาเหตุ:** `handleSleepAndRestarts`: พักครบ `clockMinutes` → `enterPowerSave()` หรี่จอเป็น `dimBrightness` **ไม่ว่าหน้าไหนอยู่บนสุด**
(นาฬิกาขึ้นเฉพาะหน้าหลัก แต่ไฟจอหรี่ทุกหน้า) · บอร์ดผู้ใช้ตั้ง `sleep 1` `clock 1` `dimlevel 1` → หน้าไหนก็ตาม ไม่แตะ 2 นาที = จอ 1%
(T190 แก้แค่ "แตะ = นับใหม่ / สว่างขึ้น")

**แก้:** เข้าโหมดนาฬิกาเองได้เฉพาะเมื่อหน้าหลักอยู่บนสุด (`gUi.atRoot()`) · หน้าที่ขึ้นทับนาฬิกาเอง (การ์ดสัญญาณ) = ออกจากโหมดหรี่ (`_powerSaveAtFace`)
แล้วกลับเป็นนาฬิกาเมื่อปิด · สั่งเอง (`powersave`, `power_save_now`) บนหน้าอื่น = หรี่ตามสั่ง · s3-mini / c3-mini: ปุ่มในเมนูไม่ได้นับเวลาใหม่ทุกปุ่ม → กลับหน้าหลักแล้วนับใหม่ (`_wasAtFace`)

**ทดสอบ (ES3C28P, ค่าของผู้ใช้ sleep 1 / clock 1):** หน้าหลัก: พัก → หรี่ 60 วิ (02:25:40) · หน้าจดประชุม: พัก 02:27:15 แล้วไม่หรี่ถึง 02:29:37 ·
กลับหน้าหลัก → หรี่ 02:30:41 · P4 / s3-mini / c3-mini build ผ่าน

**ผลข้างเคียง:** หน้าเครื่องเล่นวิทยุเปิดค้างอยู่ = ไม่หรี่ (เดิมถูกพักไว้แล้วขึ้นนาฬิกาหรี่)

---

## T241 บันทึกประชุมซ้ำซ้อน ยาวติดกัน ดูบนจอไม่ได้ AI ลบไม่ได้ + ซับโหมดล่ามติดกัน

**วันที่:** 2026-11-28 · **บอร์ด:** ES3C28P (+ P4 / S3 ทุกรุ่น: ไฟล์เดียวกัน) · [[11-Data-Tools-and-Cards#โหมดล่าม + จดประชุม — Gemini 3.5 Live Translate / Transcribe Live (T212, S3 + P4)]]

**อาการ (ผู้ใช้ทดสอบ):** (1) อยากดูรายการบันทึกประชุม + ข้อมูลดิบบนจอ — "บันทึกยาวต่อเนื่อง ไม่มีเว้นวรรคหรือขึ้นบรรทัดใหม่"
(2) สั่ง AI ลบบันทึก → AI เรียก `meeting_notes {"action":"delete","id":1}` + `id 2` ได้ `action must be start, list or read` แล้วตอบว่าลบไม่ได้
(3) โหมดล่าม ตัวหนังสือขึ้นติดกัน ไม่เว้นวรรค ไม่ขึ้นบรรทัดใหม่

**สาเหตุ:**
- ไฟล์จริงบนการ์ด (`sdget`): 2 นาที 3.8 KB มีประโยคเดิมซ้ำ 5 รอบ — `gemini-3.5-transcribe-live` โหมด SMART ส่ง `inputTranscription` เป็น**ย่อหน้าจนถึงตอนนี้**
  (เอกสาร: "the cumulative ... transcript ... replaces the client's active transcript buffer") บางครั้งเรียบเรียงใหม่ แล้วเริ่มย่อหน้าใหม่เป็นระยะ — `meetingAppend` ต่อท้ายไฟล์ทุกครั้ง
- ซับตอนจด: `publishLiveState` แทน `\n` ด้วยช่องว่าง · tool ไม่มี action ลบ · หน้า "รายการประชุม" แค่ถาม AI
- ล่าม: `_liveHeard += text` / `_liveSaid += text` — ชิ้นคำภาษาไทยไม่มีช่องว่าง, ชิ้นอังกฤษบางชิ้นไม่มีช่องว่างนำ ("I checked", `"Language Lesson"`), ไม่มีการขึ้นบรรทัดระหว่างประโยค
- ระหว่างทดสอบเจอเพิ่ม: เริ่มจด 2 ครั้งในนาทีเดียวกัน ไฟล์ที่สองทับไฟล์แรก (`fopen "w"`) · ตัดบรรทัด "...วันศุก" + "ร์"

**แก้:**
- `util/LiveText.h` (host tested): `revises()` = final ใหม่คือย่อหน้าเดิม (คู่ตัวอักษร ≥ 60%, ไม่สั้นกว่าครึ่ง) → **เขียนทับย่อหน้านั้นในไฟล์** (`r+` + `ftruncate`) ·
  ไฟล์ = บรรทัดหัว + `\n[HH:MM] ย่อหน้า\n` เว้นบรรทัดคั่น · ต่อ session / จบ = ปิดย่อหน้า · ชื่อซ้ำ = `-2.txt`
- `meeting_notes` action **`delete`** (`id` / `all=true`, เลขจาก list ไม่เลื่อน 20 วิ — AI ส่ง delete 1 + delete 2 พร้อมกัน) · คำประกาศ tool +33 ไบต์ (18,099 < 18,100)
- หน้าจอโหมดภาษา: **รายการประชุม** (วันเวลา + ขนาด, ลากเลื่อน) → **ข้อความดิบ** (`[HH:MM]` สีฟ้า, ย่อหน้าเว้นบรรทัด, ลากเลื่อน) + สรุปให้ฟัง + ลบ (ถามก่อน; ไฟล์ที่กำลังจดลบไม่ได้)
- ซับระหว่างจด: ย่อหน้าละบรรทัด ไม่มีเวลา · ซับล่าม: `livetext::join` เว้นวรรคระหว่างคำอังกฤษ / ไทย↔อังกฤษ, ขึ้นบรรทัดเมื่อจบประโยคหรือผู้พูดเริ่มพูดใหม่หลังหยุด
- `TextWrap.h`: พยัญชนะที่มี ์ (และตัวก่อน "ทร์") ไม่ขึ้นต้นบรรทัด

**ทดสอบ:** host tests 4,749 ผ่าน (final จริงจากไฟล์ → 3 ย่อหน้า) · ES3C28P: `live heard` 5 final → ไฟล์ 3 ย่อหน้าไม่ซ้ำ, ภาพหน้าจอรายการ / ข้อความ / ถามลบ, ลบจากจอ,
AI `list` → `delete id 1` ลบไฟล์ทดสอบ (ไฟล์ของผู้ใช้ 2 ไฟล์ยังอยู่ — สำรองไว้ใน `esp32-test-shots/meetings-backup/` ก่อนทดสอบ) · ซับล่ามด้วย `live heard` · P4 + ws154 build ผ่าน
· ⚠ ยังไม่ได้ทดสอบด้วยเสียงพูดจริง (เกณฑ์ "เริ่มพูดใหม่หลังหยุด" ของล่ามใช้ VAD ของบอร์ด) · ไฟล์เก่าก่อน T241 ยังมีข้อความซ้ำอยู่ (ลบได้จากจอ)

**บทเรียน:** อ่านเอกสารของโมเดลเรื่อง final ว่า "ต่อท้าย" หรือ "แทนที่" ก่อนเขียนไฟล์ · VERBATIM = ต่อท้าย, SMART = แทนที่

---

## T240 แอป Android สแกน / แฟลช S3 / C3 ไม่ได้ — คำตอบของชุดคำสั่งหายบน USB ของมือถือ

**วันที่:** 2026-11-27 · **แอป:** ESP32-AI-Flasher.apk 2.2.0 → 2.2.1 (+ แอปใหญ่ 2.2.4, .exe 2.2.9 → 2.3.0) · [[17-Mobile-Flasher]]

**อาการ (ผู้ใช้):** "ทำไมฉัน แสกนใน app Android บอร์ด Xmini-C3 มันบอกไม่ใช่ Xmini-C3 ตัวบอร์ด ES3C28P ก็เช่นกัน แต่ในเวอร์ชั่น pc แสกนได้ปรกติ"
— รายงานขึ้นทั้ง "✖ … บอร์ดนี้ไม่ใช่ Xmini-C3" และ "✔ ชิปบนบอร์ดตรงกับ Xmini-C3" · ขั้นที่ไม่สำเร็จ "สแกน I2C: บอร์ดไม่ตอบ (ชุดคำสั่ง 1/25)"

**สาเหตุ:** `EspLoader.batch` (T239) ส่งคำสั่ง register ทั้งชุดในการเขียนครั้งเดียว แล้วค่อยอ่านคำตอบ — บน PC ไดรเวอร์ Windows อ่านพอร์ตรอไว้ตลอด
(และ TCP bridge ที่ใช้ทดสอบ T239 ก็อ่านตลอด) แต่ Android ขอข้อมูลจาก USB เฉพาะตอน `read()`: USB-Serial-JTAG ของ ESP32 เก็บคำตอบได้ 1 ก้อน
ROM ทิ้งที่เหลือ → ได้ 1 ใน 25 · รายงานขัดกันเพราะ I2C ล้มก่อน `identifyBoard()` — "ไม่ใช่" มาจากรายการ I2C ว่าง, "ตรงกับ" มาจากขา pull-up ·
ร้ายกว่านั้น: **แฟลช S3 / C3 ผ่านมือถือใน 2.2.0 ล้มทุกครั้ง** ที่ขั้นตรวจชิปก่อนลบ (ไม่ได้ลบอะไร)

**แก้:** `SerialPort.keepsReplies` (ค่าปกติ true) — `UsbCdcPort` / `UsbBulkPort` = false → `batch()` ส่งคำสั่งทีละข้อ รอคำตอบ แล้วค่อยข้อถัดไป ·
`BoardScan.i2cFailed` (Kotlin + `I2cFailed` ใน .exe): สแกนไม่จบ → ไม่ขึ้น "ไม่ใช่" / "ชิปตรงกับ" แต่ขึ้น "⚠ สแกนชิปบนสาย I2C ไม่จบ" และหัวข้อ I2C บอก "สแกนไม่จบ"

**ทดสอบ:** `FakeRom.androidUsb` (+ `claimsToKeep` = วิธีของ 2.2.0) จำลองให้ได้ "ชุดคำสั่ง 1/25" ตรงกับของผู้ใช้ · ใหม่ `aPhonesUsbStillFindsTheI2cChips`,
`aPhoneFlashesTheS3AndC3Boards`, .exe `AScanThatBrokeOffDoesNotJudgeTheBoard` · บอร์ดจริงของผู้ใช้ทีละคำสั่ง (`REAL_SCAN_ONE_BY_ONE=1`):
Xmini-C3 COM6 ✔ 24 วิ, ES3C28P COM3 ✔ 80 วิ

**บทเรียน:** TCP bridge ทดสอบโค้ดของแอปกับบอร์ดจริงได้ แต่การอ่านรอของไดรเวอร์ PC ซ่อนพฤติกรรมของ USB บน Android — โค้ดที่ส่งหลายคำสั่งรวด
ต้องมีเคสจำลองพอร์ตมือถือ (`FakeRom.androidUsb`) และต้องลองบนมือถือจริงก่อนออก release

---

## T239 แอป Android ไม่มีปุ่มสแกนบอร์ด — ทำให้เหมือน ESP32-AI-Flasher.exe

**วันที่:** 2026-11-26 · **แอป:** ESP32-AI-Flasher.apk 2.1.8 → 2.2.0 (+ หน้าบอร์ดในแอปใหญ่ 2.2.3) · [[17-Mobile-Flasher#แอป Android ทำได้เหมือน ESP32-AI-Flasher.exe (T239, .apk 2.2.0 / แอปใหญ่ 2.2.3)]]

**อาการ (ผู้ใช้):** "ตัวโปรแกรม ESP32-AI-Flasher เวอร์ชั่น Android มีปุ่มแสกนบอร์ดมั้ย" → ไม่มี → "ตรวจสอบอย่างอื่นด้วย เพิ่มให้เหมือนเวอร์ชั่น exe"

**สาเหตุ:** T220 / T227–T235 เพิ่มให้ .exe อย่างเดียว (`BoardScan.cs`, ถามชิปก่อนลบ, JEDEC, magic, ชิปแปลง) — .apk ยังตัดสินรุ่นจาก pull-up อย่างเดียว:
Waveshare 1.54 / XH-S3E-AI (ขาเดียวกัน) ต้องเลือกเอง, Watcher ไม่ตรวจเลย, JC3248W535 ที่ขาเหมือน ES3C35P ได้เฟิร์มแวร์ผิดได้, บอร์ด 8 MB รับไฟล์ 16 MB ได้, คุยได้แค่ USB ในตัว (303A)

**แก้:** port ทั้งชุดเป็น Kotlin — `BoardScan.kt` (สแกน + รายงาน + `SIGNATURES` ชิปของแต่ละรุ่น), `FlashJob` ถามชิปก่อนลบ + JEDEC, `EspLoader.batch` (คำสั่ง register
ทีละชุดสำหรับ I2C แบบ bit-bang จาก ROM) + reset แบบคลาสสิก + magic ของ ESP32 / S2, `UsbSerial.kt` (CDC ทุกยี่ห้อ, CH340 / CH341, CP210x) · หน้าแฟลช: ช่องชื่อรุ่น +
ปุ่ม 🔍 สแกนบอร์ด + การ์ดผล (📤 ส่ง / 📋 คัดลอก / 📄 ดูทั้งหมด, บันทึกลงดาวน์โหลด) · วิธีใช้ครบ 8 รุ่น

**ทดสอบ:** unit tests 100 ผ่าน (ScanTest 15 = เคสของ ScanTests.cs) · ใหม่: `tools/serial_tcp_bridge.py` ให้โค้ด Kotlin คุยกับบอร์ดจริงจาก PC (`RealScanTest`) —
ES3C28P: สแกนถูกทุกช่อง + อัปเดต 4.9.21 ผ่าน `FlashJob` แบบ "อัตโนมัติ" สำเร็จ (92 วิ, การตั้งค่าครบ) · P4: สแกนถูก (rev v3.2, flash 16 MB Boya)

**บทเรียน:** ฟีเจอร์ที่เพิ่มให้ Flasher ตัวหนึ่ง ต้องเช็คอีกตัวด้วย (.exe / .apk / Studio ใช้กติกาเดียวกัน) · โค้ดแฟลชของแอปมือถือทดสอบบนบอร์ดจริงได้จาก PC ผ่าน TCP bridge
โดยไม่ต้องมีมือถือ (แต่ส่วน USB ของ Android / ชิปแปลงยังต้องลองบนมือถือจริง)

---

## T238 โหมดล่าม เสียงคำแปลขาดๆ หายๆ พูดประโยคเก่าซ้ำ สั่งหยุดแปลไม่ได้ + หน้าจอโหมดภาษา

**วันที่:** 2026-11-25 · **บอร์ด:** ทุกบอร์ด S3 + P4 (หน้าจอ: S3) · [[11-Data-Tools-and-Cards#หน้าจอโหมดภาษา (T238, S3 ทุกรุ่น)]]

**อาการ (ผู้ใช้):** โหมดล่าม พูดแล้ว AI แปลกลับมา เสียงขาดๆ หายๆ บางทีพูดซ้ำซ้อน เอาประโยคเก่ามาพูดใหม่ และบอก "หยุดแปล" ก็ไม่หยุด ·
อยากให้โหมดภาษา (ล่าม / สอนภาษา / ประชุม) มีหน้าต่างของมันเองให้ควบคุมง่าย

**สาเหตุ (ทดสอบกับ `gemini-3.5-live-translate-preview` จริงจาก PC — `esp32-test-shots/translate_probe.py`, เสียงไทยจาก TTS):**
1. **ขาดหาย:** T223 ให้คำแปลเล่นทีละชิ้นทันที (`flushPlayback()` ทุกชิ้น) เพื่อไม่ให้ jitter buffer โตถึง 3 วิ → ไม่มีบัฟเฟอร์เลย
   ชิ้นเสียงมาช้านิดเดียว (Wi-Fi / เน็ต) ลำโพงก็เงียบกลางคำ
2. **พูดซ้ำ:** บอร์ดที่มี DAC loopback (ES3C28P) เปิดไมค์ส่งให้โมเดลตลอดแม้ขณะพูดคำแปล (พึ่ง echo canceller ~27 dB) ·
   ทดสอบป้อนคำแปลภาษาอังกฤษของโมเดลกลับเข้าไปเบาๆ ที่ −10 dB และ **−26 dB** → โมเดลถอดเสียงตัวเองเป็นภาษาไทย ("อากาศดี", "เราไปกินอาหารญี่ปุ่นกันไหม")
   แล้วแปลประโยคเดิมซ้ำวนไปเรื่อยๆ ทั้งที่ `echoTargetLanguage` false
3. **หยุดไม่ได้:** คำสั่งหยุดดูจาก input transcript อย่างเดียว · "หยุดแปล" สั้นๆ โมเดลได้ยินเป็น "You" + "แปล" (ไม่เจอ) ·
   ขณะคำแปลกำลังเล่น ไมค์ (half duplex บนบอร์ดที่ไม่มี loopback) ปิด พูดสั่งไม่ได้

**แก้ (T238):**
- `AudioManager::setLivePlayback(true)` ในโหมดล่าม: jitter buffer คงที่ 0.4 วิ (`AUDIO_LIVE_PREBUFFER_MS`) ไม่โตตามช่วงเงียบระหว่างวลี ·
  ท้ายวลีที่ไม่มีอะไรตามมา 0.4 วิ = เล่นออก (เดิม 1.5 วิ) · ตัว start/stop ของเสียงย้ายเป็น `voiceGate()` ใช้ร่วมกับ AudioSimplex (JC3248W535)
- **ผลัดกันพูด:** คำแปลรอ (`setPlaybackHold`) จนผู้ใช้เงียบ 0.8 วิ (`AGENT_INTERP_HOLD_MS`, ไม่เกิน 15 วิ) · ขณะลำโพงพูด + 350 ms (500 บน P4) ไม่ส่งเสียงไมค์ให้โมเดล
  และไม่นับเป็นเสียงผู้ใช้ · เงียบ 0.7 วิส่ง `audioStreamEnd` (Hybrid VAD เหมือนจดประชุม) ให้คำท้ายแปลทันที
- **หยุด:** คำปลุก (เช่น "จาวิส") ป้อน WakeNet ตลอดโหมดล่าม (ขณะพูดคำแปลต้องดังกว่า `AGENT_BARGE_IN_MIN_DBFS`) → ออกจากโหมด ·
  ตรวจคำหยุดใน **คำแปลด้วย** ("Stop translating now.") · คำเพิ่ม: หยุดการแปล, จบการแปล, ปิดการแปล, ออกจากโหมดล่าม, stop interpreting (host test) · ปุ่ม ■ หยุดแปล
- **หน้าจอโหมดภาษา** `ui/LangScreen.cpp` (S3 ทุกรุ่น): ปุ่ม 💬 บนหน้าหลัก (320×240) / ตั้งค่า หน้า 3 "โหมดภาษา" ·
  ล่าม: เลือก 2 ภาษา + เริ่ม, ระหว่างแปลมีซับสองฝั่ง + สถานะใครพูด + สลับทิศ / หยุด · สอนภาษา: เริ่ม / ฝึกออกเสียง / ทบทวน / จบ (ส่งถึงผู้ช่วย) ·
  จดประชุม: เริ่ม / หยุด + ข้อความสด, สรุป / รายการ (ถามผู้ช่วย) · เปิดเองเมื่อโหมดเริ่มด้วยเสียง ปิดเองเมื่อจบ ·
  agent: `UiLiveState` / `UiLiveCmd` (`UiTypes.h`), `publishLiveState()` / `doUiLiveCommand()` (`AgentLiveModes.cpp`, P4 มีด้วยแต่ยังไม่มีหน้าจอ)

**ผู้ใช้ลองเสียงจริง (รอบแรก): แปลประโยคแรกแล้วค้าง** จอขึ้น "กำลังพูดคำแปล (ไมค์พักชั่วคราว)" ตลอด → โมเดลแปลส่งเสียง**ตลอดเวลา** ช่วงไม่มีอะไรจะพูดเป็นก้อน 250 ms ที่เป็น 0 ล้วน
(วัดกับโมเดล: `esp32-test-shots/translate_silence.py` — session 25 วิ ได้เสียง 24.8 วิ) → ลำโพง "พูด" ไม่จบ ไมค์ไม่เปิดอีก ·
แก้: `onAudio` ทิ้งก้อนเงียบ (peak < 200) ที่ตามกันเกิน 1 ก้อน (เก็บช่วงหยุดระหว่างวลีไว้ 1 ก้อน) และความเงียบก่อนวลีแรก · ทดสอบ: เปิดล่ามเงียบๆ 14 วิ สถานะยัง "พูดได้เลย"
· (ใน log เดียวกัน "สบายดี" ถูกได้ยินเป็น "Saba baik di" — โมเดลเดาภาษาต้นทางเอง ตั้งไม่ได้)

**ผู้ใช้ลองรอบสอง: คำแปลมาช้าไปหนึ่งประโยค + เสียงก้องๆ ขาดๆ** — log ข้อความทันเวลา (`heard` / `said` วินาทีเดียวกัน) แต่เสียงคำแปลเพิ่งออกตอนพูดประโยคถัดไป
→ ยังหาสาเหตุไม่เจอ · ใส่ log `[Live] voice: … ms buffered, playing|waiting, held, end, last in … ms ago, user voice … ms ago` ทุกวินาทีที่มีเสียงค้าง ·
บัฟเฟอร์ล่าม 0.4 → 0.8 วิ (โมเดลส่งเสียงเท่าเวลาจริงพอดี ก้อนมาช้าสุด 441 ms ในบ้านผู้ใช้ — 0.4 วิบางเกิน = ขาด) ·
เสียงก้อง: Live Translate **เลียนเสียงผู้พูด** (voice replication) จากไมค์บอร์ด รวมเสียงห้อง · `speechConfig.voiceName` setup รับแต่ไม่เปลี่ยนเสียง
(ทดสอบ: ไม่ใส่ / Aoede / Charon ได้ pitch 226 / 220 / 195 Hz — `esp32-test-shots/translate_voice_pitch.py`) → เลือกเสียงไม่ได้

**ผู้ใช้ลองรอบสาม (มี log `[Live] voice:`): แปลได้ทุกประโยคแต่ช้าหลายวินาที + ขาดกลางประโยค** — ข้อความมาทันที แต่เสียงรอ
"750 ms buffered, waiting" (ต้องครบ 800 ms = 4 ก้อน × 250 ms ที่มาตามเวลาจริง ≈ 1 วิ) และกลางประโยคหล่นเหลือ "250 ms buffered, waiting" แล้วต้องเติมใหม่ทุกครั้ง ·
สาเหตุจริง: เสียงของโมเดลเป็น**สตรีมต่อเนื่องเท่าเวลาจริง** การตัดความเงียบทิ้ง (แก้รอบแรก) ทำให้แต่ละวลีต้องรอบัฟเฟอร์ใหม่ ·
แก้: เล่นเป็นสตรีมเดียว (ความเงียบด้วย) บัฟเฟอร์ 0.45 วิ (2 ก้อน) ทิ้งก้อนเงียบเฉพาะตอนบัฟเฟอร์เต็มแล้ว (latency ไม่สะสม) ·
"กำลังพูด" ดูจากความดังที่เล่นจริง (`AudioManager::msSinceLoud()`, > 0.01 = เสียงพูด) + 500 ms (`AGENT_INTERP_TAIL_MS`) แทน `_playing` ·
ผู้ใช้พูด = หยุดสตรีมไว้ (`voiceGate`: live + hold = pause) · ทดสอบ: เปิดล่ามเงียบ 14 วิ สถานะ "พูดได้เลย" · รอผู้ใช้ลองเสียงจริงอีกรอบ

**รอบสี่ — ต้นเหตุจริงของ "ช้า / ขาด / ข้อความขึ้นพร้อมคำแปล": เน็ตของบอร์ดรับส่งสตรีมสองทางไม่ทัน** (ทดสอบเองด้วยลำโพง PC → ไมค์บอร์ด, `esp32-test-shots/t238_live_test.py`, `t238_rec.py`, `translate_latency*.py`):
- เสียงที่บอร์ดส่งจริง (อัดด้วย `rec`) ส่งจาก PC → โมเดลแปลทันที (คำแรก ~2.4 วิหลังเริ่มพูด, คำสุดท้าย +0.8 วิ) ทั้งตามด้วยเสียงห้อง / `audioStreamEnd` / ก้อน 40 ms → เนื้อเสียงไม่ใช่ปัญหา
- โมเดลเดินคำแปล**ตามเสียงที่ได้รับ**: หยุดส่ง 3 วิ = คำท้ายค้าง 4 วิ → ระหว่างลำโพงพูดส่ง**เสียงเงียบ**แทนไมค์ (ไม่หยุดส่ง)
- log `[Live] link:` — ขาออก 16 kHz ต้อง ~45 KB/s (base64) ได้ ~27 KB/s: คิวส่งเต็ม (64 ก้อน = 2.5 วิ) ก้อนใหม่ถูกทิ้ง ·
  ขาเข้า: โมเดลส่งเสียง 24 kHz ต่อเนื่อง (เงียบก็ส่ง) ต้อง 48,000 B/s ได้ 24,000–36,000 B/s (50–75%) → เสียงขาด + ช้าสะสม
- สาเหตุ: TCP window ของ framework ที่ build มาแล้ว `CONFIG_LWIP_TCP_WND_DEFAULT=5760` / `SND_BUF=5744` (แก้ใน code ไม่ได้) × เน็ตที่หน่วง ~150-200 ms
  (OTA api.github.com 2.3 วิ) = ~30 KB/s ต่อทิศ · PC / มือถือใช้ window 64 KB+ จึงไม่เป็น · WakeNet ไม่ใช่สาเหตุ (ปิดแล้วเหมือนเดิม) · Wi-Fi power save ปิดอยู่แล้ว
- แก้ในเฟิร์มแวร์: คิวขาออกเหลือ < 24 ช่อง → เปิด session ใหม่ ไมค์ 8 kHz ([1 2 1]/4 แล้วเก็บทุกตัวที่สอง; เปลี่ยน rate กลาง session ไม่ได้ —
  เซิร์ฟเวอร์ปิด 1007 "Sample rate changed") ล่ามครั้งต่อไปของ boot เริ่มที่ 8 kHz · ขาออกพอแล้ว แต่ขาเข้ายัง ~75% → ทางแก้จริง = TCP window ใหญ่ขึ้น
  (`custom_sdkconfig` ของ pioarduino build framework ใหม่) หรือเน็ตที่หน่วงน้อย

**รอบห้า — ทดลองขยาย TCP window (ผู้ใช้เลือก, 2026-11-26): โฟลเดอร์ `firmware-s3-tcp/`** (ซอร์สเดียวกับ `src/` ทุกอย่าง, core แยก `.pio-core/` แบบ C3 T181 — ไม่แตะ framework ที่ release / P4 ใช้)
- `custom_sdkconfig`: `LWIP_TCP_WND_DEFAULT=28720` (20×MSS) · `TCP_SND_BUF_DEFAULT=22976` (16×MSS) · `TCP_RECVMBOX_SIZE=22` (ESP-IDF แนะนำ window/MSS + 2)
- **กับดัก:** pioarduino build libs ใหม่จาก sdkconfig ฐานของแบบ **quad PSRAM** ไม่ใช่ `qio_opi` → build แรกได้ PSRAM ที่ไม่ init ตอนบูต + Wi-Fi TX แบบ static 8 ก้อนใน RAM ภายใน
  (diff `sdkconfig.h` สองชุด) → ใส่ค่าที่ `qio_opi` เพิ่มกลับใน custom_sdkconfig (SPIRAM_BOOT_INIT / HW_INIT / IGNORE_NOTFOUND / PRE_CONFIGURE_MEMORY_PROTECTION, DYNAMIC_TX_BUFFER 32,
  RX_BA_WIN 6, TCP_OOSEQ_MAX_PBUFS 4) → ต่างจาก stock แค่ค่า TCP + `SPIRAM_MEMTEST` (ทดสอบ PSRAM ตอนบูต) · esp-sr / esp-dl ที่ build ใหม่ = 2.6.2 / 3.3.13 (stock 2.5.3 / 3.3.11) — คำปลุกโหลดได้
- build ครั้งแรก ~16 นาทีแล้วล้มที่ `.sconsign314.tmp` (เหมือน C3) → `pio run` ซ้ำผ่าน (~6 นาที) · firmware.bin 4.37 MB (stock 5.17 MB: esp-dl ไม่ถูก link) · IRAM −5 KB
- **A/B บนบอร์ดเดียวกัน Wi-Fi บ้านเดียวกัน (RTT ~17 ms, เสียงไทย 5.9 วิจากลำโพง PC):**

  | | stock (window 5,760) | window 28,720 |
  |---|---|---|
  | ขาออก 16 kHz / คิวว่าง | 42–47 KB/s / 59–64 | 44–45 KB/s / 63–64 |
  | ขาเข้า เสียง (เวลาจริง 48,000) | เฉลี่ยทัน แต่แกว่ง 42,000–60,000 | 47,800–48,000 นิ่ง |
  | เขียน / อ่านช้าสุดต่อก้อน (2 วิ) | 40–126 / 110–186 ms | 6–14 / 37–108 ms |
  | `heard` → `said` | 0.2–0.5 วิ | 0.2–0.4 วิ |

  โหมดคุยปกติ (นิทาน 5 ประโยค): "เน็ตส่งเสียงทัน 542% ของเวลาจริง", กระตุก 1 ครั้ง 32 ms · RAM ภายใน: ต่ำสุด 53 KB (stock หลังทดสอบล่ามนานๆ 49 KB) — window ใหญ่ใช้ PSRAM
  (`SPIRAM_TRY_ALLOCATE_WIFI_LWIP` เปิดอยู่แล้วใน stock)
- **ข้อสรุป:** บนเน็ตที่หน่วงต่ำ stock ก็ทัน — ปัญหารอบสี่เกิดบน hotspot มือถือ (HONOR X9d, RTT 150–200 ms → stock ~30 KB/s, window 28,720 → ~140–190 KB/s ตามทฤษฎี) ·
  **ยังไม่ได้ทดสอบบน hotspot** (ตอนทดสอบบอร์ดหา hotspot ไม่เจอ ต่อ Wi-Fi บ้านแทน) · ไม่ได้ทำเป็นค่า release — ถ้าใช้ต้องย้าย env S3 ทุกรุ่นไป core แยก
  (build ครั้งแรกนาน, esp-sr เวอร์ชันใหม่ ต้องทดสอบคำปลุกทุกบอร์ด) · บอร์ด COM3 ตอนนี้เป็นตัว `firmware-s3-tcp` (ไมค์ปิดเสียงไว้เหมือนเดิม)

**รอบหก — ผู้ใช้: ยังกระตุกทั้ง Wi-Fi และ hotspot · เสียงอัดเปิดให้ฟังลื่น แต่พูดสดกระตุก/พูดซ้ำ · รอบแรกลื่น รอบ 2–3 กระตุก ทิ้งไว้สักพักลื่นอีก ·
ตอนกระตุกตัวหนังสือขึ้นทีละคำสองคำ** (ต้นเหตุจริง: **USB serial ค้างเมื่อไม่มีใครอ่านพอร์ต** — ทุกบอร์ด)
- เทียบกับแอป Android (`LiveSpecialistService` + `PcmAudioEngine`): เล่นทุกก้อนทันที ไมค์ส่งตลอด ไม่มีผลัดกันพูด (มือถือมี AEC ของระบบ)
- อัดสิ่งที่ลำโพงเล่นจริงด้วย `recref` (DAC loopback, `esp32-test-shots/t238_recref.py`): เสียงต่อเนื่อง ไม่ clip · เจอ 2 อย่าง:
  (1) **พูดประโยคใหม่ระหว่างบอร์ดพูดคำแปล = หายทั้งประโยค** (ส่งเสียงเงียบแทน) → **พูดแทรกได้**: เสียงที่เหลือหลังตัด echo > 2.5× echo ที่ตัดออก และ > 0.01
  ใน 6 จาก 8 ก้อน → หยุดเสียงไว้ (hold) + ส่ง 8 ก้อนล่าสุด (~0.3 วิ) ก่อน (`AGENT_INTERP_OVER_*`; เกณฑ์ 0.8 ของวิทยุทำงานกับเสียงบอร์ดเอง — ตัว AEC ตัดเสียงพูดได้น้อย
  1.0–1.5× — แล้วส่งเสียงบอร์ดให้โมเดล ได้ยิน "แต่" แปลเป็น "But") · ตรวจเจอช้า ~1 วิ และตอนบอร์ดพูดประโยคยาวยังจับไม่ได้ (ยังต้องปรับ)
  (2) บัฟเฟอร์ล่ามคงที่ 0.45 วิ: diag ของผู้ใช้ underrun 205 ครั้ง ช่วงละ ~440 ms → **ขยายเอง** +250 ms ต่อครั้งที่ขาด สูงสุด 1.5 วิ ลด 50 ms ทุก 20 วิ (`AUDIO_LIVE_PREBUFFER_MAX_MS`)
- รอผู้ใช้เงียบ 0.8 → **1.2 วิ** (`AGENT_INTERP_HOLD_MS`: คนพูดสดหยุดคิดกลางประโยค) · ขณะ hold ไมค์เป็นของผู้ใช้ (เดิม 0.5 วิแรกหลังหยุดส่งเงียบ)
- "บอร์ดกำลังพูด" ตัดสินจาก**สัญญาณลำโพงของก้อนไมค์นั้นเอง** (refLevel > 0.003 + หาง 0.5 วิ) แทนเวลาเสียงดังล่าสุด · ตัวนับ "leaks" = 0 ตลอด 7 ประโยค (สมมติฐานเสียงรั่ว: ไม่ใช่)
- เสียงสดของผู้ใช้ (อัดด้วยตัวรอ `t238_live_watch.py`): ไม่ clip (สูงสุด ~10,000), SNR 31 dB เท่ากับเสียงจากลำโพง, แปลครบ 4 ประโยค ไม่ซ้ำ — แต่ตอนนั้นสคริปต์อ่านพอร์ตอยู่
- **ต้นเหตุ:** log 20 นาทีที่เก็บตอนเปิดพอร์ต มี `loop held 403 ms (slowest: liveModes 401 ms)` พร้อม log ค้างไหลออกมาทีเดียว → Arduino 3.3 `HWCDC::write()`:
  บัฟเฟอร์ส่งเต็ม + โฮสต์ยังเสียบอยู่แต่ไม่อ่าน (ไม่มีโปรแกรมเปิดพอร์ต) = "host backpressure" → ลองซ้ำ 20 ครั้ง × `setTxTimeoutMs(20)` (T065) = **400 ms ต่อ log หนึ่งบรรทัด**
  (framework เก่าลองครั้งเดียว) · โหมดล่าม log ทุก 1–2 วิ → agent loop ค้างเป็นพักๆ = เสียงสะดุด ตัวหนังสือขึ้นทีละคำ, รอบแรกลื่นเพราะบัฟเฟอร์ยังไม่เต็ม,
  ตอนผมทดสอบสคริปต์อ่านพอร์ตตลอดจึงไม่เคยเจอ · วัด (`t238_noreader.py`: เปิดล่าม → ปิดพอร์ต → เสียง 3 ประโยค → เปิดพอร์ตอ่าน diag): **agent loop ค้างสูงสุด 1,641 ms**
- **แก้ (S3 ทุกรุ่น, P4, XH-S3E-AI, Xmini-C3):** `serialTxGuard()` ใน `pollConsole()` — interrupt ของ USB ส่ง `ARDUINO_HW_CDC_TX_EVENT` ทุกครั้งที่โฮสต์อ่าน:
  ไม่มีเกิน 0.5 วิ + บัฟเฟอร์ว่าง < 512 ไบต์ = ไม่มีคนอ่าน → `setTxTimeoutMs(0)` (log ถูกทิ้งทันที) · โฮสต์อ่านอีก → 20 ms เหมือนเดิม ·
  ผล: ปิดพอร์ตแบบเดียวกัน agent loop ค้างสูงสุด **21 ms**, underrun 0 · ส่ง `recref` 384,000 ไบต์ครบพร้อม `END` (Studio รับไฟล์ได้ตามเดิม) · Watcher ใช้ UART ไม่เกี่ยว
- log ใหม่: `[Live] hold:` (อะไรทำให้หยุดเสียง), `talk-over check`, `leaks` ในบรรทัด `link:`, `plays at` (บัฟเฟอร์ล่ามตอนนี้)

**รอบ 7 (2026-11-26) — ผู้ใช้ลองเอง: "แปลได้ราบรื่นขึ้น" + log จาก Studio:**
- log 2 รอบล่าม (~45 วิ/รอบ): ขาเข้า 47,700–48,000 B/s ตลอด, คิวส่งไม่ทิ้ง, บัฟเฟอร์ล่าม `plays at` ลดลงเรื่อยๆ 850 → 650 ms (ไม่มีช่วงขาดให้ขยาย)
  · พูดยาวต่อเนื่อง ("คิดถึงท้องทะเล… ไข่เจียว… เลขคณิต") คำแปลค้างรอ 5.6 วิ แล้วเล่นต่อกันจนจบ = ตั้งใจ (แปลแบบผลัดกันพูด ไม่พูดทับผู้ใช้)
- **บั๊ก: ก่อนเปิดล่ามได้ AI บอก "เปิดโหมดล่ามไม่ได้ เชื่อมต่อระบบไม่ได้"** — ข้อความแจ้ง 230 ไบต์ตรงกับ
  `[ระบบ] เปิดโหมดล่ามแปลภาษาไม่สำเร็จ (เชื่อมต่อโมเดลไม่ได้) — บอกผู้ใช้สั้นๆ 1 ประโยค` ทุกไบต์ → `onDisconnected` นับ 2 ครั้งก่อน setup เสร็จ ·
  ต้นเหตุ: `restart()` ตั้ง `Connecting` ทันที → `Disconnected` ของการเชื่อมต่อเก่าที่บอร์ด**สั่งปิดเอง**ได้ `wasReady = false` → นับเป็นความล้มเหลวครั้งที่ 1
  (เข้าโหมด / สลับทิศ / เปลี่ยนเป็น 8 kHz / หมุน session ประชุม) → หลุดจริงแค่ครั้งเดียวก็ยอมแพ้ · ฝั่งผู้ช่วยก็นับเป็น transient 1 ใน 3 ทุกครั้งที่ restart
  → แก้ (S3 + P4): `GeminiLiveClient` ส่ง `Disconnected` ที่ `restart()` ขอด้วย code `kDropAsked` → `wasReady = true` (ไม่ใช่ความล้มเหลว), log
  `[Gemini] Disconnected (restart)` · `restart(true)` = ทิ้งการเชื่อมต่อที่เสีย (setup ไม่ตอบ 15 วิ) ยังนับเหมือนเดิม
- ล่ามของผู้ใช้เป็น `(8 kHz)` ตั้งแต่เริ่ม = ทั้ง boot นั้นเคยมี "uplink too slow" (คิวส่งว่าง < 24 ช่อง ครั้งเดียว) — burst ตอน loop ตามทันหลังค้าง
  (เช่น serial 1.6 วิ) ทำให้คิวเต็มชั่วขณะได้ → ต้องต่ำค้าง **1 วิ** ก่อนเปลี่ยนเป็น 8 kHz (`_liveSlowSince`)
- `talk-over check` เคยขึ้นอัตราส่วนหลักล้าน (เสียงแทบเงียบ ÷ echo ~0) → นับค่าสูงสุดเฉพาะก้อนที่ดังพอจะโหวต (`> AGENT_INTERP_OVER_MIN`)
- ทดสอบ (`t238_restart_test.py`, COM3 `firmware-s3-tcp`): เปิดล่ามจากปุ่ม → สลับทิศ 2 ครั้ง → เสียง "ผมจะไปตลาดนะครับ" → "I'm going to the market." →
  `live stop` → ผู้ช่วยตอบ · restart ทั้ง 4 ครั้งขึ้น `Disconnected (restart)` · build `esp32s3`, `esp32p4-r3`, `firmware-s3-tcp` ผ่าน · host tests 4,708 ผ่าน

**รอบ 8 (2026-11-26) — ผู้ใช้ใช้งานจริงบน hotspot (HONOR X9d): "แปลได้ราบลื่น":**
- 2 รอบหลังรีบูต: ไมค์ 16 kHz ขาออก ~44 KB/s, ขาเข้า 48,000 B/s, ไม่มีเสียงไมค์ทิ้ง, `Disconnected (restart)` ทุกครั้งที่สลับโหมด ·
  เน็ตสะดุดครั้งเดียว (11:43:48) → `plays at` 450 → 700 ms ตามที่ออกแบบ
- **ก่อนรีบูต (บอร์ดเปิดมา ~99 นาที):** ขาออกตัน — คิวส่งเต็ม, ทิ้ง 26–51 ก้อน/2 วิ, เขียนช้าสุด 1.5–5 วิ, `transport_poll_write` error → ต่อใหม่แล้วยังตัน →
  ผู้ใช้สั่ง `reboot` แล้วหาย (hotspot ตัวเดิม RSSI −48) · ยังบอกไม่ได้ว่าฝั่งเน็ตมือถือหรือสถานะ Wi-Fi ของบอร์ด (ต่อ WebSocket ใหม่ไม่ช่วย = ไม่ใช่ TCP ค้างตัวเดียว)
  → ถ้าเกิดอีก: เก็บ `status` / `diag` / `mem` ก่อนรีบูต
- **แก้ 1 — แตะ "เริ่ม" แล้วล่ามเริ่มช้า 14 วิ:** ผู้ช่วยกำลังรอตอบเสียงสั้นๆ ที่ไมค์ส่งไป (ไม่มีคำตอบ) → `handleLiveModes` รอ `_awaitingReply` ถึง 15 วิ ·
  ตอนนี้ `_livePendingUi`: เริ่มจากปุ่มบนจอ = ไม่รอคำตอบใดๆ (รอแค่เสียงผู้ช่วยที่กำลังพูดอยู่จบ) · tool / ฝึกออกเสียงยังรอคำตอบเรื่องการสลับเหมือนเดิม
- **แก้ 2 — แตะ "หยุดแปล" 2 ครั้งไม่ติด:** ปุ่มอยู่ y 194–234 แต่แตะที่ y 237–238 (ขอบล่างจอ 240) → `LangScreen::addHit`: ปุ่มที่อยู่ห่างขอบจอ ≤ 10 px
  ขยายพื้นที่กดถึงขอบ (ซ้าย / ขวา / ล่าง)
- `[OTA] Failed: อ่านข้อมูล release ไม่ได้` (11:43:11 ช่วงสลับเข้าล่าม) = ชั่วคราว: `ota check` ซ้ำ → `Up to date (v4.9.20)`
- ผู้ช่วยตอบ "ออกจากโหมดล่ามแล้ว" มี `กระตุก 1 ครั้ง (นานสุด 1699 ms)` (เคยเห็น 1699 ms ตอน 09:48 ด้วย) — น่าจะเป็นท้ายคำตอบที่สั้นกว่าบัฟเฟอร์ 200 ms
  รอ 1.5 วิ (กฎ T223) ก่อนเล่น · ยังไม่ได้แก้
- ทดสอบ (`t238_ui_test.py`): `ask สวัสดีครับ` แล้วแตะเริ่มทันที → `interpreter on` 0.1 วิหลังแตะ · `ui tap 234 238` → `screen: stop` ·
  build `esp32s3`, `esp32p4-r3`, `firmware-s3-tcp` ผ่าน · host tests 4,708 ผ่าน

**รอบ 9 (2026-11-26) — แฟลช + ตรวจบน Waveshare 1.54 (COM9, env `ws154`) และ P4 (COM5, `esp32p4-r3`), commit `5c5d7be`:**
- ก่อนแฟลช: Waveshare 4.9.16, P4 4.9.17 · image: ws154 5,058,400 B (ช่อง 5,242,880), P4 6,448,736 B (ช่อง 6,553,600) · hash ตรงทั้งคู่
- บูต v4.9.20 ทั้งคู่ → Wi-Fi → `Setup complete` (Waveshare: HONOR X9d −42 dBm · P4: เลือก katebooncho_2.4G −73 dBm เอง ก่อนแฟลชอยู่ HONOR X9d −65)
- `t238_board_check.py`: (บอร์ดหลับอยู่ = ต้อง `wake` ก่อน — โหมดที่สั่งผ่าน tool ตอนหลับถูกทิ้ง, ปุ่มบนจอปลุกให้เอง) เปิดล่ามด้วย tool `live_translate` →
  ปิดพอร์ต (ไม่มีใครอ่าน) + เปิดเสียง 2 คลิปจากลำโพง PC → เปิดพอร์ต `diag` → สลับทิศ 2 ครั้ง → คลิปอีกครั้ง → `live stop` → ผู้ช่วยตอบ · คืนสถานะไมค์ตามเดิม
  - **Waveshare:** loop ค้างสูงสุด 21 ms, underrun 0, ทิ้ง 0 · แปล "…อากาศดีมากแต่คนเยอะไปหน่อย เราเลยกลับบ้านเร็วกว่าที่คิดไว้" ถูก · restart 4 ครั้ง = `Disconnected (restart)`
  - **P4:** loop ค้างสูงสุด 29 ms, underrun 0 · Wi-Fi −73 dBm → คิวส่งเต็มค้าง ≥ 1 วิ = `uplink too slow` → 8 kHz (ของจริง ไม่ใช่ burst) → ต่อใหม่
    `Connect failed (errno 0)` หนึ่งครั้ง → **ล่ามไม่ยอมแพ้** (ก่อนรอบ 7 = 1 ที่สั่งเอง + 1 จริง = "เปิดโหมดล่ามไม่สำเร็จ") · ที่ 8 kHz ได้ยินคำเกิน
    ("วันนี้… น้องแอดมิน" ในคลิป "ผมจะไปตลาดนะครับ")
  - P4 ไม่ได้ปิดไมค์ → ได้ยินคลิปตอนทดสอบ Waveshare แล้วผู้ช่วยตอบ "เดินทางปลอดภัยนะคะ…" (อยู่ในประวัติคุยของ P4)

**ทดสอบ (ES3C28P, fw 4.9.20+T238):** เปิดหน้าจอทุกหน้า (ภาพ), เริ่มล่ามจากปุ่ม → `translate session ready`, สลับทิศ th↔en, หยุดจากปุ่ม → ผู้ช่วยบอก "ออกจากโหมดล่าม",
`live heard หยุด แปล ได้แล้ว` → ออก, tool `live_translate` → หน้าจอเปิดเอง, `live stop` → ปิดเองกลับหน้าหลัก, จดประชุมเริ่ม/หยุดจากปุ่ม ·
host tests 4,708 checks ผ่าน · **ยังไม่ได้ลองด้วยเสียงพูดจริงในห้อง** (เสียงจากลำโพง PC ไปไม่ถึงไมค์บอร์ด) — ต้องฟังว่าเสียงไม่ขาด, ไม่แปลซ้ำ, คำปลุกออกจากโหมดได้

---

## T237 การ์ด SD 128 GB (exFAT) บอร์ดมองไม่เห็น + Flasher ตรวจการ์ด / ปุ่มฟอร์แมต

**วันที่:** 2026-11-24 · **บอร์ด:** ทุกบอร์ด S3 (env `esp32s3` และรุ่นที่ใช้ซอร์สเดียวกัน) + P4 · [[17-Mobile-Flasher]] · [[02-Installation-and-Setup]]

**อาการ (คำถามผู้ใช้):** ใส่การ์ด 128 GB แล้วบอร์ดเห็นไหม — การ์ด SDXC (64 GB ขึ้นไป) มาจากโรงงานเป็น **exFAT** → บอร์ดขึ้นแค่
"No SD card - using internal flash" แยกไม่ออกว่าไม่มีการ์ด หรือมีแต่อ่านไม่ได้

**สาเหตุ:**
1. FatFs ใน framework ที่ build มาแล้ว (`framework-arduinoespressif32-libs/.../fatfs/src/ffconf.h`) ตั้ง `FF_FS_EXFAT 0` — อ่านได้แค่ FAT12/16/32
   (เปิดเองไม่ได้ถ้าไม่ build IDF ใหม่) · ตัวการ์ด/ไดรเวอร์ `SD_MMC` รับ SDXC ได้ปกติ, FAT32 รับได้ถึง 2 TB
2. `SD_MMC.begin()` คืนแค่ `false` — ไม่บอกว่า `esp_vfs_fat_sdmmc_mount` ได้ `ESP_FAIL` (การ์ดตอบ แต่ระบบไฟล์ mount ไม่ได้) หรือ error ของ bus (ไม่มีการ์ด)
3. ฟอร์แมตผ่าน `SD_MMC.begin(..., format_if_mount_failed = true)` ไม่ได้: Arduino ส่ง `allocation_unit_size = 0` → IDF ใช้ 1 sector
   = cluster 512 B → การ์ด 128 GB ได้ FAT ~1 GB (ช้ามาก) · `sdformat` ของ P4 (T148) ใช้ได้เฉพาะการ์ดที่ mount แล้ว

**แก้ (T237):**
- `-Wl,--wrap=esp_vfs_fat_sdmmc_mount` (platformio.ini ทั้ง S3 และ P4) → `src/system/SdProbe.cpp` ครอบการ mount ของ Arduino:
  เก็บผล mount, ถ้า `ESP_FAIL` เปิด bus ใหม่ด้วยค่าเดิม (ขา / ความกว้าง / ไฟ LDO ของ P4 ที่ Arduino ยังถืออยู่) แล้วอ่าน MBR + boot sector
  (`src/system/SdBoot.cpp` — แยก exFAT / NTFS / ว่าง / FAT + ขนาด cluster, host test `test_sdboot.cpp`) · ตั้ง allocation unit 32 KB เสมอ
- `sdformat confirm` ได้ทั้ง S3 และ P4 แม้การ์ดอ่านไม่ได้: ตั้ง flag ใน NVS แล้วรีสตาร์ท → ตอนบูต การ์ดที่ mount ไม่ได้ถูกฟอร์แมตในตัวครอบ
  (FAT32, cluster 32 KB, MBR 1 พาร์ทิชัน) · การ์ดที่ mount ได้ฟอร์แมตด้วย `esp_vfs_fat_sdcard_format_cfg` แบบเดิม (เก็บ `secrets.json` / `wifi_known.json` คืน)
  · การ์ดที่อ่านไม่ได้: Wi-Fi / API key อยู่ใน NVS อยู่แล้ว → หลังฟอร์แมตย้ายไปการ์ดเอง ("NVS wins") · ความจำที่เคยเก็บใน LittleFS ไม่ถูกย้ายไปการ์ด
- คำสั่งใหม่ `sdinfo` → `SDINFO {"state":"ok|none|unreadable|error","fs":"FAT32|exFAT|NTFS|none|…","card_mb","cluster","bus","storage","total_mb","free_mb","format":true,"formatted":{ok,ms,error}}`
- Flasher .exe 2.2.9 / .apk 2.1.8: ส่วน 💾 ไฟล์ SD มีการ์ดสถานะ (ใช้ได้ / ต้องฟอร์แมต / ไม่มีการ์ด / มีปัญหา / cluster เล็กบนการ์ดใหญ่)
  + ปุ่ม 🔍 ตรวจการ์ด + 🧹 ฟอร์แมต (ยืนยันก่อน, รอบอร์ดรีสตาร์ทแล้วแสดงผล) · เฟิร์มแวร์เก่าที่ไม่รู้จัก `sdinfo` → บอกให้อัปเดตเฟิร์มแวร์
  (`Shared/SdCheck.cs` + `SdCheckTests` 7 ข้อ, `SdCheck.kt` + `SdCheckTest` 5 ข้อ)

**ยืนยัน:** build `esp32s3`, `esp32p4-r3`, `watcher` ผ่าน · objdump: `SDMMCFS::begin` → `__wrap_…` → `esp_vfs_fat_sdmmc_mount` จริง ·
host tests 4,700 ผ่าน · dotnet 46 ผ่าน · gradle `:esp32:testDebugUnitTest` ผ่าน
**ยังไม่ได้ลอง:** การ์ด exFAT จริงบนบอร์ด (การอ่าน boot sector ตอน mount ไม่ผ่าน + เวลาฟอร์แมตการ์ด 128 GB) · บอร์ดจิ๋ว XH-S3E / Xmini-C3 ยังไม่มี (`sdinfo` → Flasher บอกให้อัปเดต)

---

## T235 SenseCAP Watcher ของลูกค้า: สแกนแล้วไม่พบ I2C + console อยู่ผิดพอร์ต (CH342) + ขั้ว VBUS กลับ

**วันที่:** 2026-11-23 · **บอร์ด:** SenseCAP Watcher ของลูกค้า (xiaozhi 2.5.2, COM4 ผ่าน CH342 1A86:55D2) · [[28-SenseCAP-Watcher]] · [[17-Mobile-Flasher]]

**อาการ:** รายงานสแกนจาก Flasher 2.2.6 ขึ้น "สาย I2C: ไม่พบ (ลองคู่ขาที่ดึงขึ้น 19 คู่ … หมดเวลาก่อนครบ)" และ "⚠ ขาและชิปบนบอร์ดไม่ตรงกับบอร์ดที่รองรับ"
ทั้งที่ pull-up 47/48 ขึ้นครบ

**สาเหตุ:**
1. **สแกนหมดเวลาก่อนถึงคู่ 47/48** — ROM I2C แบบ bit-bang คุยผ่าน CH342 ที่ 115200 ช้ากว่า USB ในตัวราว 10 เท่า (~1.5 วิ/คู่) · 10 ขา pull-up = 90 คู่
   ไล่ตามเลขขา 0, 2, 4 … 47/48 อยู่ท้ายสุด · งบ 30 วิ หมดที่ 19 คู่
2. **console ของเฟิร์มแวร์ Watcher อยู่ที่ USB CDC ของ S3** (`ARDUINO_USB_CDC_ON_BOOT=1` จาก env `esp32s3`) แต่ช่อง Type-C ของบอร์ดนี้ต่อ CH342 → UART0
   (log ของ xiaozhi: "GPIO 44 and 43 are used as console UART") → หลังแฟลช Studio / Flasher จะไม่เห็นอะไรเลย ตั้ง Wi-Fi / API key ผ่านสายไม่ได้
3. **`Tca9555::usbPower()` กลับขั้ว** — log xiaozhi `IO expander initialized: ffd9` ขณะเสียบ USB: P0.2 VBUS_IN_DET = 0 (xiaozhi: ชาร์จ = VBUS == 0)

**แก้:** (1) Flasher .exe 2.2.8 `BoardScanner.Pairs` ลองคู่ขาจาก `Signatures` ของชิปนั้นก่อน แล้วค่อยไล่ทุกคู่ + test
`ASlowLinkStillReachesTheWatchersBusFirst` (นาฬิกาจำลอง — ตกกับลำดับเดิม ผ่านกับลำดับใหม่) · (2) env `watcher`: `build_unflags` CDC=1 +
`-DARDUINO_USB_CDC_ON_BOOT=0` → `Serial` = UART0 115200; `setTxTimeoutMs` / ย่อ-ขยายบัฟเฟอร์รับตอนรันเฉพาะ USB CDC, UART ได้ 12 KB ตั้งแต่บูต ·
(3) `usbPower()` = `!(in0 & kVbus)` และตัววัดแบตใช้ค่านี้เป็น "เสียบสาย" แทน `HWCDC::isPlugged()`

**ตรวจผลสแกนอื่น:** chip / flash 32 MB / PSRAM 8 MB octal ตรง build · ขา pull-up / ไม่มีอะไรดึง ตรงทุกขา (ตาราง wiki 28) · knob 41/42 ไม่มี pull-up บนบอร์ด
(เฟิร์มแวร์เปิดของชิปอยู่แล้ว) · SCL ทัช 38 อ่านต่ำ → ทัชอาจไม่ตอบ (ใช้ knob ได้)

**บทเรียน:** บอร์ดที่ต่อ USB ผ่านชิปแปลง (CH34x / CP210x) — console ต้องเป็น UART0 และทุกอย่างที่คุย ROM ช้าลงมาก: สแกนต้องลองขาที่รู้จักก่อน ·
อ่าน log บูตของเฟิร์มแวร์เดิม (xiaozhi) ใช้ยืนยันขั้วสัญญาณได้

---

## T234 P4 ถอดการ์ด SD แล้วต่อ Wi-Fi / ใช้ API key ไม่ได้ ตั้งรหัสจากบอร์ดไม่ได้ หุ่น 3D หาย + Flasher ติดตั้งใหม่ทั้งหมดเหมือนค้าง

**วันที่:** 2026-11-22 · **บอร์ด:** JC4880P443C (ESP32-P4 rev v3.2, COM5, env `esp32p4-r3`) · [[19-ESP32-P4-JC4880P443C]] · [[17-Mobile-Flasher]]

**อาการ (ผู้ใช้):** 1) ถอด SD card ออก → บอร์ดต่อ Wi-Fi ไม่ได้ ใช้ API key ไม่ได้ เมนู Wi-Fi ไม่ถามรหัส (ลองต่อ Wi-Fi เดิมวนไป) และหุ่น 3D หาย
2) ตั้ง Wi-Fi + API key ผ่าน ESP32-AI-Flasher แล้วใช้ได้ แต่หุ่น 3D ยังไม่มา — ดวงตาที่ขึ้นแทน "ไม่ใช่แบบที่เราใช้"
3) แฟลช "ติดตั้งใหม่ทั้งหมด" ใน Flasher .exe แล้วค้างตอนเขียน (แถบอยู่ที่ 0)

**สาเหตุ:**
1. **รหัสอยู่ในการ์ด:** ตั้งแต่ T042 ถ้ามีการ์ด รหัส Wi-Fi / API key ถูกย้ายไป `/sdcard/agent/secrets.json` (เข้ารหัส) และลบออกจาก NVS — แต่ **ชื่อ Wi-Fi (SSID) ยังอยู่ใน NVS**
   ถอดการ์ด = บอร์ดมี SSID แต่รหัสว่าง → `WiFi.begin(ssid, "")` วนไปเรื่อยๆ (reason 201/202 ไม่ใช่ "รหัสผิด") · รายชื่อ Wi-Fi ที่จำไว้ (`wifi_known.json`) ก็อยู่ในการ์ด
2. **เมนู Wi-Fi:** แตะชื่อเครือข่ายหลัก = "ต่อเดี๋ยวนี้ด้วยรหัสที่มี" (T102) — ถามรหัสใหม่เฉพาะเมื่อ router ตอบว่ารหัสผิด (`wifiReasonIsAuth`)
   รหัสว่างไม่เข้าเงื่อนไขนั้น จึงไม่เคยขึ้นแป้นพิมพ์
3. **หุ่น 3D:** `avatar/robot.pak` (~6–9 MB) อ่านจากการ์ดเท่านั้น (flash เหลือ LittleFS 640 KB ใส่ไม่ได้) · ไม่มี pack → `drawPlainGlass()` วาดกระจกขอบขาว + ตาหุ่นสีฟ้าคงที่ (ไม่ใช่สีตาที่ตั้ง)
4. **Flasher "ค้าง":** ไม่ได้ค้างจริง — ทดลองด้วยโค้ด `Flasher.Flash` ตัวเดียวกับ .exe บนบอร์ดจริง (สำรอง flash 16 MB ก่อน แล้วคืน NVS): ขั้นก่อนลบ 1 วิ, ดาวน์โหลด 15.8 MB 3 วิ,
   **`FLASH_DEFL_BEGIN` ครั้งเดียวทั้ง 15.8 MB = ROM ลบ 34 วิก่อนตอบ (แถบ 0 % ไม่มีข้อความ)** แล้วเขียน ~2 นาที แล้ว **MD5 ทั้งก้อน 20 วิที่ 100 %** — รวม 175 วิ สำเร็จ
   ผู้ใช้เห็นแถบนิ่งที่ 0 จึงคิดว่าค้าง

**แก้:**
- `Settings` (P4): ตั้ง NVS `cfg/secsd` เมื่อรหัสย้ายไปการ์ด → boot ที่ไม่มีการ์ดและ NVS ไม่มีรหัส = `secretsOnMissingCard()` → หน้าจอบอก
  "รหัส Wi-Fi และ API Key เก็บอยู่ในการ์ด SD ที่ถอดออก — เสียบการ์ดกลับแล้วรีสตาร์ต หรือแตะไอคอนเฟืองเพื่อใส่ใหม่" (แทน "ต่อ Wi-Fi ไม่ได้") · ใส่รหัสใหม่โดยไม่มีการ์ด → ลบ flag (รหัสอยู่ใน NVS)
- เมนู Wi-Fi: เครือข่ายหลักที่ **ไม่มีรหัสเก็บไว้** (และไม่ใช่เครือข่ายเปิด) ขึ้น "ยังไม่มีรหัสผ่าน แตะใส่" → แตะแล้วขึ้นแป้นพิมพ์ · แถวบนบอกว่ารหัสอยู่ในการ์ดที่ถอดออก
- หน้าหลัก P4 ไม่มี robot pack → **ดวงตาแบบบอร์ดอื่น (`Eyes`, สปริงเด้ง, สีตาที่ตั้ง, อารมณ์/โหมดเดียวกับ ES3C28P) ขนาด 1.6 เท่า** แทนกระจกเปล่า (ผู้ใช้เลือก) + hint 60 วิ
  "ไม่มีการ์ด SD: ใช้ดวงตาแทนหุ่น 3D" / "ไม่พบไฟล์หุ่น 3D (avatar/robot.pak)" · `Eyes::setBaseScale()` (สำเนา P4 เท่านั้น)
- Flasher .exe **2.2.7** (`Shared/EspFlash.cs`): ลบ + เขียน + ตรวจ MD5 **ทีละ 1 MB** (`Esp.WriteChunk`) → แถบขยับตั้งแต่วินาทีแรก และข้อความ
  "กำลังลบ + เขียน factory … ราว N นาที — ห้ามถอดสาย" · ผลพลอยได้: เร็วขึ้น (app 6.4 MB 66 → 46 วิ — เดิม `z.Skip(from)` ไล่ stream ที่บีบอัดทั้งก้อนใหม่ทุกแพ็กเก็ต 1 KB)

**ต่อ (ผู้ใช้: "ทำ .apk กับ Studio ให้เขียนทีละ 1 MB ด้วย"):** .apk **2.1.7** (`EspLoader.writeFlash`, แอปใหญ่ 2.2.2 ใช้โมดูลเดียวกัน) และ Studio (`esp_flash.py`)
แบ่งชิ้นละ 1 MB + ข้อความ "ราว N นาที" แบบเดียวกัน · Kotlin tests ผ่าน (ใหม่ `bigImagesGoOutInPieces`) · Python 16 ผ่าน (ใหม่ `test_big_images_go_out_in_pieces`) ·
Studio ลองบน P4 จริง (app1 ที่ไม่ได้รัน): แถบขยับวินาทีที่ 3, 6.4 MB 63 วิ, MD5 ผ่าน, บอร์ดบูตกลับปกติ

**ทดสอบ:** P4 build 6,437,776 / 6,553,600 B · host tests 4677 checks ผ่าน · Flasher tests 38 ผ่าน (ใหม่ `BigImagesGoOutInPieces`) ·
real-board tests ใหม่ใน `Tests/RealBoardTests.cs`: `FlashDryRunOnARealBoard` (ทั้งเส้นทางจนก่อนลบ, `REAL_DRY_WRITE=1` = แฟลชจริง) และ `WriteTheIdleSlotOnARealBoard` (เขียน app1 ที่ไม่ได้รัน) ·
บอร์ดจริง: ภาพหน้าจอดวงตาสีน้ำเงินตามที่ตั้ง (ไม่มี SD) · Wi-Fi + API key ของผู้ใช้กลับมาครบหลังคืน NVS
**ยังไม่ได้ตรวจบนบอร์ด:** เมนู "ยังไม่มีรหัสผ่าน" และข้อความรหัสอยู่ในการ์ด (ต้องมีการ์ด SD ที่เก็บรหัสแล้วถอดออก — console `set pass` ใส่ค่าว่างไม่ได้) ·
.apk ยังไม่ได้ลองกับมือถือจริง · ES3C28P มีปัญหารหัสอยู่ในการ์ดแบบเดียวกัน (ยังไม่ได้แก้)

## T233 เพิ่มบอร์ด SenseCAP Watcher: ขาในโน้ตผู้ใช้ผิด ใช้ขาจาก xiaozhi

**วันที่:** 2026-11-22 · **บอร์ด:** Seeed SenseCAP Watcher W1-A · [[28-SenseCAP-Watcher]]

**ปัญหา:** โน้ตขาที่ผู้ใช้ส่งมา (จอ QSPI CLK 40 / D0 46 / D1 42 / D2 41 / D3 39, ทัชบน I2C 47/48, knob A 41, LED 40) ชนกันเอง — 41 เป็นทั้ง D2 กับ knob,
40 เป็นทั้ง CLK กับ LED — ถ้าใช้ตามนั้นจอจะไม่ขึ้นและ knob จะยุ่งกับสายจอ

**สาเหตุ / ที่มาของค่าจริง:** อ่าน `main/boards/sensecap-watcher/config.h` + `sensecap_watcher.cc` ของ xiaozhi-esp32 โดยตรง: จอ QSPI อยู่บน **SPI3**
(CS 45, CLK 7, D0 9, D1 1, D2 14, D3 13), ทัชอยู่บน **I2C1 39/38** (xiaozhi ไม่ได้เปิดทัชเลย), knob A 41 / B 42 + ปุ่มบน expander P0.3,
ไมค์เป็นชิปแยก **ES7243E (0x14)** ไม่ใช่ ADC ของ ES8311, ไฟเลี้ยงจอ / codec / SD / แอมป์ ทั้งหมดผ่าน **TCA9555** — ไม่เปิด rail = จอดำ ไม่มีเสียง

**แก้:** env `watcher` + ไดรเวอร์ใหม่ (SPD2010 จอ + ทัช, TCA9555, ES7243E) ตามค่าจริง · ลำดับเปิดไฟ: เขียนบิต SYSTEM ในรีจิสเตอร์เอาต์พุตก่อนตั้งขาเป็นเอาต์พุต
(xiaozhi เขียน 0 ทั้งหมดก่อน = SYSTEM ตกชั่วขณะ บนแบตอาจดับ) · หน้าต่างจอเริ่มที่ x 44 กว้าง 324 (ทวีคูณ 4 ตามที่ SPD2010 ต้องการ)

**ยังต้องตรวจบนบอร์ดจริง:** จอ / สี, ทัช, ทิศ knob + ขอบต่อคลิก, ช่องไมค์, ขั้วสัญญาณชาร์จ, ตัวคูณแบต 4.1, ปิดเครื่องบนแบต

## T232: รีวิวและปรับปรุงเฟิร์มแวร์ Waveshare 1.54 (Flash 98%→94%, ปลุกจอพักนาฬิกา, ISR IRAM, ปิดเครื่องสะอาด, ลด CPU audioIn)

**วันที่:** 2026-11-21
**สิ่งที่พบจากรีวิวโค้ด + วัดจริงบน COM9:**
1. Flash `ws154` อยู่ที่ **98.05%** (`5,140,432 / 5,242,880` bytes, เหลือ ~100 KB) เพราะยังลิงก์ `src/vehicle/*`, `DashScreen`, `Eyes`, เลย์เอาต์ 320×240 และ `Adafruit_NeoPixel`
2. `keyEdgeIsr` (`IRAM_ATTR`) เรียก `millis()` และอ่าน `kKeyPins` จาก Flash เสี่ยง crash ระหว่างเขียน NVS/OTA
3. หน้าจอนาฬิกาพักจอ (`_powerSave`) บน 240×240 แตะกลางจอไปติด `onMic` (สลับไมค์แทนปลุกจอ) และแตะที่อื่นติด `cornersVisible()` (ต้องแตะ 2 รอบ)
4. `ws154PowerOff()` ตัดไฟ/หลับทันทีโดยไม่ flush SD/NVS และไม่สั่ง sleep `ST7789` / `CST816S` / `QMI8658` / `ES8311` / `ES7210`; ป้าย hint บน `gFace` มองไม่เห็นถ้าอยู่หน้าเมนู/วิทยุ
5. หน้า `AnticCardViewerScreen`, `SignalCardScreen`, `NavScreen` มีความกว้างตายตัว 300/124 px ล้นหรือทับกันบน 240×240
6. `audioIn` กิน Core 0 **21.3%** ตอนเงียบ, `WaveOrb::makeBackground` บล็อกบูต **2.36 วิ**, `ledTask` กิน RAM 3 KB ทั้งที่ไม่มี LED, `_echoRefRing` ไม่ถูกล้างตอน `clearPlayback()`, `setTilt` ไม่หมุนตาม `gUi.turn()`, `BAT_CHARGE_PIN` ไม่ได้ยืนยัน `_present` ใน `BatteryGauge`

**วิธีแก้ไข:**
- `platformio.ini` `[env:ws154]`: เพิ่ม `-DVEHICLE_DASH=0` และ `build_src_filter` ตัด `vehicle/*`, `ui/DashScreen.cpp`, `ui/Eyes.cpp` + ครอบ `#if VEHICLE_DASH` / `#if !defined(LCD_SQUARE_PANEL)` / `#if RGB_LED_PIN >= 0` → Flash ลดเหลือ **94.0%** (`4,928,675` bytes, ประหยัด > 210 KB), Internal RAM free เพิ่มจาก **58 → 65 KB** (min 40 → 48 KB)
- `src/main.cpp`: เปลี่ยน `keyEdgeIsr` เป็น `esp_timer_get_time()` + `DRAM_ATTR kKeyPins`; เพิ่ม `AgentController::requestShutdown()` (`CMD_SHUTDOWN`) + `sleep()` ให้ `ES8311`/`ES7210`/`TouchCST816`/`Qmi8658`/`AudioManager` + `rtc_gpio_hold_en/dis` ใน `ws154PowerOff()`/`setup()`; แปลง `setTilt` ตาม `gUi.turn()`; เพิ่ม `UiManager::setToast()` แสดงป้ายปุ่มบนทุกหน้า; ปรับ `help` และ `describeBoard` ให้ตรงรุ่น
- `src/ui/FaceScreen.cpp`: ดัก `if (_powerSave)` ให้แตะ 1 ครั้งปลุกทันที
- `src/audio/AudioManager.cpp`: ยุบ `inLoop()` ของ `AUDIO_ES7210` เป็น integer pass เดียว + ข้าม `_refResampler` เมื่อเงียบ + เคลียร์ `_echoRefRing` ตอนหยุดเล่น → Core 0 `audioIn` ลดจาก **21.3% → 11.0%**
- `src/ui/WaveOrb.cpp`: คำนวณ nebula 120×120 แล้ว bilinear upscale เป็น 240×240 → เฟรมแรกบูตลดจาก **2.36 วิ → 0.65 วิ**
- `src/ui/SettingsScreens.cpp`, `SignalCard.cpp`, `NavScreen.cpp`: ปรับเลย์เอาต์ responsive รองรับ 240×240 ไม่ล้น/ไม่ทับ
- `src/util/BatteryGauge.h` (+ `host_tests/test_battery.cpp`): รับพารามิเตอร์ `chargerActive` เพื่อยืนยัน `_present = true`; `PhoneLink.cpp` / `OtaUpdater.cpp` เงียบ error log NVS ที่ยังไม่มี key

**ผลทดสอบ:** `host_tests` 4,675 checks ผ่านทั้งหมด · บิลด์ `ws154` และ `esp32s3` ผ่าน · แฟลชและตรวจบนบอร์ดจริง COM9 ผ่านทุกข้อ

---

## T231: เครื่องเล่นเพลงบนจอ 240×240 ใช้หน้าแบบจอใหญ่ย่อลง — ทำใหม่เป็นแบบ smartwatch

**อาการ / คำขอ:** ผู้ใช้: "ออกแบบ UI ของเครื่องเล่นเพลงให้ใหม่ แบบธีม Smartwatch" — หน้าเดิม (หัวแท็บ / แผงชื่อ / ชิปสถานีเลื่อนข้าง / ปุ่ม 5 ช่อง) จัดมาสำหรับจอ 320×240
บน 240×240 แน่น ตัวหนังสือถูกตัด

**แก้:** `src/ui/RadioWatch.cpp` (คอมไพล์เฉพาะ `LCD_SQUARE_PANEL`) — หน้าเล่น (ปุ่มเล่นกลมในวงแหวนความคืบหน้า + ขีดรอบวงเต้นตามเสียง, ⏮ ⏭ วงกลม,
แถบเสียงลากได้) + หน้ารายการ (แถวการ์ดมน ลากเลื่อน) · การกระทำของปุ่ม (`togglePause` / `closePlayer` / `setVolume` / `nowPlaying`) ย้ายเป็นฟังก์ชันร่วมใน
`RadioScreen.cpp` ใช้ทั้งสองหน้าตา · `RadioPlayer::fileProgress()` = ตำแหน่งในไฟล์ / ขนาดไฟล์ (หลัง ID3) สำหรับวงความคืบหน้า

**ปัญหาระหว่างทำ (บันทึกไว้กันซ้ำ):**
1. ลิงก์ไม่ผ่าน `undefined reference to RadioScreen::watchDraw` — `#if defined(LCD_SQUARE_PANEL)` อยู่**ก่อน** `#include`: มาโครนี้มาจาก header ของบอร์ด
   ไม่ใช่ build flag → ต้องวาง `#if` หลัง include เสมอ
2. `error: expected unqualified-id before 'int'` — ตั้งชื่อฟังก์ชันว่า `sq()` ชนมาโคร `sq` ของ Arduino → เปลี่ยนชื่อ
3. แก้ไฟล์ C++ ด้วย Python heredoc: `'\\0'` กลายเป็นไบต์ NUL จริงในไฟล์ (git เห็นเป็น binary) และ Python บน Windows เขียน CRLF → ใช้ Edit / Write tool ตามกติกาใน CLAUDE.md
4. ขีดรอบวงสีกลับข้าง (ฟ้าขวา) และสีหมุนตามขีด — มุมของ `fillArc` เริ่ม 3 นาฬิกาตามเข็ม: สีต้องคิดจากมุมบนจอ `u = 0.5 + 0.5·cos(มุม)` → ซ้ายฟ้า ขวาชมพูเหมือนหน้าหลัก

**เพิ่มตามผู้ใช้: เขย่าซ้าย / ขวา = เปลี่ยนเพลง** — `motion::Tracker` เดิมบอกแค่ "เขย่า" ไม่มีทิศ → เพิ่ม `flick` + แรงกระตุกแรกของท่า (`fx/fy/fz`)
แปลงเป็นแกนจอใน `ws154Motion()` → `gRadioUi.requestStep(±1)` (thread-safe, ทำใน `tick()` ของ UI task) · host tests 3 ข้อใหม่ (สะบัดสองทิศ, เขย่าไม่นับเป็นสะบัด
แต่บอกทิศ, ขยับเบาๆ ไม่นับ)
5. แอนิเมชันชื่อเลื่อนเข้าไม่ขึ้น — เฟรมถัดจากการเปลี่ยนเพลงรอ `playIndex()` (เปิด stream / ไฟล์) จน `dt` ใหญ่ ใช้แอนิเมชันหมดในเฟรมเดียว → จำกัด `dt` ของ
   แอนิเมชันที่ 50 ms · (สคริปต์แคปจอรอ 0.8 วิหลังทุกคำสั่ง — แคปแอนิเมชันสั้นต้องลดเวลารอ)

**ทดสอบบนบอร์ดจริง (COM9):** แคปจอ หยุด / เล่น MP3 (วงความคืบหน้า + ขีดเต้น) / หน้ารายการวิทยุ + MP3 / ปัดขวากลับ / `ui flick ±1` (สถานีถัดไป / ก่อนหน้า,
ชื่อเลื่อนเข้า + ⏭ สว่าง) · build `esp32s3` (หน้าเดิม) ผ่าน · host tests 4671 checks ผ่าน
· ยังไม่ได้ลองแตะ / ลากด้วยมือจริง (ทดสอบผ่าน `ui tap` / `ui drag`) · **เขย่า / สะบัดบอร์ดจริง: ผู้ใช้ลองแล้ว ทำงานได้** (2026-11-21)

---

## T230: เฟิร์มแวร์สำหรับ Waveshare ESP32-S3-Touch-LCD-1.54: วงคลื่นเสียง 5 แบบแทนดวงตา + IMU

> ภายหลัง (ข้อ 16): เหลือแบบเดียว — ไมค์กลางจอ + คลื่นฟ้าซ้าย (คนพูด) / ชมพูขวา (AI พูด)

**ผู้ใช้:** ทำเฟิร์มแวร์ให้บอร์ด Waveshare 1.54 (จอ TFT 240×240) — เปลี่ยนดวงตาเป็น Voice Assistant Sound Wave Circle เลือกได้ 5 แบบ และใช้ IMU QMI8658 ของบอร์ด

**ทำ:** env `ws154` บนซอร์สเดียวกับ ES3C28P (รายละเอียดทั้งหมด [[27-Waveshare-S3-LCD-1.54]]) — `LGFX_WS154` (ST7789 SPI mode 3), `TouchCST816`, `ES7210`,
`Qmi8658` + `util/Motion.h` (host tests), `ui/WaveOrb` (5 แบบ), `UiManager::present()` แบบจอจัตุรัส (หน้าหลัก 1:1, หน้าอื่นย่อ 3:4 เฉลี่ยพิกเซล, หมุน 4 ทิศ),
ปุ่ม 3 ปุ่ม + ล็อกไฟ + ปิดเครื่อง, settings `wavestyle` / `autorotate` + เมนู, console `imu` / `adc`, release / Studio / Flasher

**ปัญหาที่เจอระหว่างทำ (วัดบนบอร์ดจริง):**
1. **ไมค์ไม่ส่งข้อมูลเลย** (`i2s rx blocks 0`) — ตั้งตาม xiaozhi: TX แบบ I2S ปกติ + RX แบบ TDM 4 ช่องบนพอร์ตเดียวกัน → RX ไม่เคยได้บล็อกบน IDF 5.5 นี้ (full duplex ให้ RX ใช้นาฬิกาของ TX)
   → ใช้ I2S ปกติทั้งสองทาง
2. **เฟรม 16 บิตได้ MIC1 / MIC2 ไม่มีเสียงอ้างอิง** — ลด gain ทีละช่อง (`adc 43..46 10`) ระหว่างเล่นเสียงทดสอบ: ซ้าย = MIC1, ขวา = MIC2 → เปลี่ยนเป็น**ช่องละ 32 บิต**
   (BCLK 64 fs): ช่องซ้าย 32 บิต = MIC1 สูง / MIC2 ต่ำ, ช่องขวา = MIC3 / MIC4
3. **MIC3 ไม่มีเสียงลำโพงย้อน** (0.00005 ตอนลำโพงดังจนไมค์ได้ 0.5) — บอร์ดนี้ไม่มี loopback ที่ xiaozhi อ้าง → เสียงอ้างอิงตัดเสียงสะท้อน = สิ่งที่ส่งออกลำโพง (`_echoRefRing`)
4. **ข้อความแนะนำ 3 บรรทัดเห็นแค่ 2 บรรทัดท้าย** บนความกว้าง 220 px (ขึ้นกลางคำ "งมุมขวาบน") → จอจัตุรัสใช้ซับไตเติล 3 บรรทัด ตัว 24 px
4b. **ผู้ใช้ขอ (หลังเห็นภาพแรก):** วงคลื่นใหญ่เกือบเต็มจอ ไอคอน / ข้อความเป็นเลเยอร์บนทับวง และไม่ต้องมีซับไตเติล → วงอยู่กลางจอ scale 1.3 ตลอด ·
   ไอคอนเดิมแคชเป็นภาพทึบพื้นดำ (จะเป็นกรอบดำบนวง) → เก็บค่าความทึบต่อพิกเซลแล้วผสม · ตัวเลขเวลาผสมกับพิกเซลจริง · ซับไตเติลบทสนทนาปิด
   (เหลือข้อความของบอร์ดเองบนแถบมืดโปร่งแสง) · แท่งคลื่น / วงแหวนลดความยาวสูงสุดให้อยู่ในจอ
4c. **ผู้ใช้ขอ (รอบสาม "ยังไม่ค่อยสวย"):** ซ่อนไอคอน แตะแล้วค่อยแสดงเป็นแท็บโค้งเข้ามุม 4 มุม (Wi-Fi / ตั้งค่า / แบต / กระดิ่ง) · ไม่มีไอคอนไมค์ → ปุ่ม PWR กดสั้น
   เปิด/ปิดไมค์ (วงเป็นสีเทาตอนปิด) · ไม่มีไอคอนเพลง → ปัดจอเปิดเครื่องเล่น · เอาหน้าปัดรถ / OBD-II ออกจากบอร์ดนี้ (`VEHICLE_DASH 0`) — ตรวจด้วยภาพหน้าจอ +
   `ui tap` / `ui drag` / `mute` / `tools` (ไม่มี `vehicle`)
7. **ผู้ใช้: "บอร์ดช้าๆ ค้างๆ, Flasher ค้าง, จอกระพริบ"** — console `uistat` (ใหม่): วาด 50–70 ms + ส่งภาพ 36 ms ต่อเฟรม = 8–14 fps และ UI task กินแกน 1
   เกือบตลอด (console ที่ Flasher คุยด้วยได้คิวน้อย) → (ก) ตัววาดเส้นนุ่มขอบเอง `band()` แทน `drawWideLine` (ไลบรารีคำนวณระยะทุกพิกเซลในกรอบ: 0.2 ms/ท่อน,
   37 ms ต่อเฟรมของแบบวงแหวน → 9 ms) (ข) ส่งภาพผ่าน DMA สลับ 2 แถบ, หน้าหลักอ่านจาก canvas ตรง (ไม่ก๊อป 115 KB) (ค) พักครึ่งหนึ่งของเวลาเฟรมให้ task อื่น
   (ง) ย่อ 3:4 แบบ RGB565 กระจายใน 32 บิต (บวกทีเดียวทั้งพิกเซล) → หน้าหลัก 13–17 fps, เมนู 11 fps
8. **ลองเร่ง SPI จอเป็น 80 MHz แล้วสีเพี้ยน** (ภาพถ่ายผู้ใช้: สีเข้มกลายเป็นเทา / เขียวขี้ม้า, เส้นมีจุดแตก — ภาพหน้าจอจาก canvas ยังถูก เพราะเพี้ยนระหว่างส่ง) →
   กลับเป็น 40 MHz (ขา 38/39 ผ่าน GPIO matrix) · ระหว่างนั้นเปลี่ยน init ของ ST7789 เป็นค่าโรงงาน (SLPOUT / NORON / DISPON แบบ esp_lcd) แทนตาราง gamma/VCOM
   ของ LovyanGFX (ของจอ JLX240)
9. **ปุ่ม PWR:** ค้าง 10 วิไม่ปิดเครื่อง ปล่อยแล้วเปิด/ปิดไมค์ · กดสั้นในเมนูไม่ติด → เดิมอ่านปุ่มครั้งเดียวต่อเฟรม (70–100 ms ในเมนู) → task `keys` อ่านทุก 10 ms
   ส่งเหตุการณ์เข้าคิว · PWR: สั้น < 0.6 วิ = ไมค์, ค้าง 0.6 วิขึ้นป้าย, 2 วิ = ปิดเครื่อง · interrupt จับขอบขา PWR + `keys log` (16 เหตุการณ์ล่าสุด) ไว้หา
   สาเหตุที่ค้างไม่ติด
10. **ผู้ใช้: กด PWR สั้น 3–4 รอบแล้วไม่ติด ค้างที่ "ปิดไมค์" (กดค้างปิดเครื่องได้)** — `keys log`: interrupt เห็นทุกการกดสั้น (LOW 200 ms) แต่ task `keys`
    (priority 4) ไม่เห็น — task `agent` (priority 5, แกนเดียวกัน) กินแกนนานกว่าการกดหนึ่งครั้งตอนต่อ Wi-Fi / Gemini ใหม่ → ทุกปุ่มมี interrupt เก็บเวลาขอบลง-ขึ้น
    (วง 32 ช่อง), task `keys` (priority 7) วัดการกดจากเวลาขอบเอง (ช้าไปก็ยังรู้ว่าสั้น / ค้าง), เด้งของหน้าสัมผัส < 25 ms ไม่นับ
11. **ผู้ใช้: พื้นหลังหน้าคลื่นเสียงดูเทากว่าหน้าเมนู** — พื้นเป็น 0 (ดำ) ทั้งคู่ แต่จอนี้แสดงโทนมืดสว่างเกินจริง: แผ่นเรืองแสง 5–18 % ของวงกลายเป็นแผ่นสีใหญ่
    → `WaveOrb::col` กดความสว่าง < 1 ด้วยยกกำลัง 1.8 (เส้นสว่างคงเดิม)
12. **ผู้ใช้เทียบสีกับภาพใน Flasher: "หน้า 1/2" / "จาวิส • Aoede" (ACCENT ฟ้า) บนบอร์ดเป็นเหลือง, ส้ม↔ฟ้า, ม่วงสลับ, เขียวตรง** → จอนี้เรียงสี **BGR**: แดง
    กับน้ำเงินสลับกันมาตลอด (เส้นวงคลื่นสีฟ้าในภาพถ่ายจึงเป็นส้ม/เหลือง — ข้อ 8 ไม่ได้มาจาก 80 MHz อย่างเดียว) → `LGFX_WS154` `cfg.rgb_order = true`
13. **ผู้ใช้: ความสว่าง 5 % ยังสว่าง อยากลอง 0 % (มืดสนิท)** → `set brightness` / settings รับ 0–100 (ทุกบอร์ด; 0 = ไฟหลังจอดับ) · แถบใน Flasher .exe / .apk และ
    Studio เริ่มที่ 0 · บอร์ดที่บันทึก 0 ไว้บูตที่ 10 % (ไม่ดูเหมือนเสีย; ค่าที่บันทึกยังเป็น 0) · AI (`set_brightness`) และเมนูบนบอร์ดยังต่ำสุด 5 / 10 %
21. **ผู้ใช้: "พูดแป๊บเดียว คลื่นเสียงค้าง กระตุก ไม่ขยับ"** → `uistat` ตอนคุย: draw 180–300 ms (สูงสุด 1.25 วิ) แต่ present ปกติ = ตัววาดช้าเอง (ไม่ใช่
    ถูกแย่ง CPU — `tasks` ใหม่: คอร์ 1 ว่าง ~30 %) · แยกเวลา: "burst + mic" ไต่ 10 → 400 ms ระหว่างคุย, คลื่นปกติ · **สาเหตุ:** สปริงเด้งของวงกลาง
    (k 170, Euler ทีละเฟรม) ไม่เสถียรเมื่อ dt > ~0.15 วิ → แกว่งโตขึ้น วง + เส้นแสงใหญ่ออกนอกจอ วาดนานขึ้น dt ยิ่งยาว (feedback) · **แก้:** สปริงทีละ
    ≤ 1/60 วิ, จำกัด pop ±1.5, `band()` ข้ามพิกัดนอก ±2048 / NaN → ทดสอบซ้ำ 2 คำถามติด: 7–12 fps, burst ≤ 28 ms
20. **ผู้ใช้: "ลดเฟรมเรตเลย" (เครื่องร้อน)** → หน้าหลักตอนเงียบวาดทุก ≥ 100 ms (`FaceScreen::calm()`: สถานะว่าง / หลับ / ผิดพลาด, ไม่แตะ 3 วิ, แท็บมุมซ่อน)
    = ~8.4 fps จาก ~13–15 · ทัช / ปุ่มยังอ่านทุกรอบเหมือนเดิม (ข้ามแค่การวาด) · วัด 9 นาที: อุณหภูมิไม่ลด (ชิป 62–66 °C) — การวาดไม่ใช่แหล่งร้อนหลัก
19. **ผู้ใช้: "ของจริงสว่าง สีจืดทุกจุด ไม่เหมือนภาพที่แคป ต้องลดไฟจอเหลือ 10 % ถึงจะคล้าย + จอร้อนไว — ตรวจไดรเวอร์ให้แน่ชัด"** → เทียบกับโค้ดผู้ผลิต:
    init ของเรา = Waveshare ESP-IDF + XiaoZhi (esp_lcd ST7789 ใช้ค่า OTP, RGB, INVON, mode 3 40 MHz, ไฟจอ 5 kHz) ทุกข้อ · ตัวอย่าง Arduino ของ Waveshare
    เขียน VCOM / แรงดัน / gamma เอง · ทำหน้าทดสอบ + สลับชุดค่าจอสด (`lcd`, SWRESET แล้วเขียนใหม่) ให้ผู้ใช้เทียบ 5 แบบ → **gamma 2.5 (GAMSET 26h = 04h)
    ดำสุด สีสดสุด** (ทั้งบนค่าโรงงานและชุด Waveshare) → ใส่ GAMSET 2.5 ใน init · เส้นโค้ง 2.2 ของโรงงานทำให้โทนมืด / กลางสว่างเกิน = สีซีด, ดำเป็นเทา
    (ปัญหา "พื้นหลังเทา" ตั้งแต่ข้อ 8 ก็มาจากนี่ — ตอนนั้นแก้แค่ลำดับสี) · ความร้อน: บอร์ด 52.6 °C / ชิป 64 °C (ไฟจอ 60 % + CPU วาดภาพต่อเนื่อง)
18. **ผู้ใช้: "เส้นแสงรอบไมค์ยาว เด่นขึ้น ตอนพูดพุ่งกระจายเกือบ 80 % ของจอ" + "พื้นหลังดำสนิทไม่ได้ อยากให้เป็น nebula"** → เส้นแสงยาว 10–25 px ตอนเงียบ,
    ~60–80 px ตอนพูด (สว่างใกล้วง จางปลาย) · nebula สร้างครั้งเดียวใน PSRAM + memcpy ทุกเฟรม + ดาวกะพริบ · **เวลาวาดตอน AI พูดขึ้นไป 54 ms (~8 fps)**
    → 72 → 48 เส้น, คลื่น 7 → 6 เส้น: เงียบ 17.5 ms / พูด ~41 ms — ส่วนหนึ่งเป็นงานเสียงแย่ง CPU (เวลา present ก็ช้าลง 24 → 41 ms ตอนพูด)
17. **ผู้ใช้: "สีจืดกว่าในรูป" + "ตอนไม่มีเสียงคลื่นสั่นเร็วไป" + "คลื่นออกจากกลางแล้ววิ่งกลับเข้ากลาง ให้ออกอย่างเดียว"** → ไล่สีอิ่มเต็มที่,
    เส้นสว่าง/หนาขึ้น · นาฬิกาเฟสแยกต่อฝั่ง (ช้า 0.45 rad/s ตอนเงียบ เร่งตามเสียง) · สาเหตุคลื่นถอยกลับ: ฮาร์มอนิกที่ 2 หมุน ~17 rad/s ที่ ~12 เฟรม/วิ
    = เกือบ π ต่อเฟรม (wagon-wheel) + การบิดของริบบิ้นที่ขึ้นกับเวลาอยู่กับที่ → ทุกส่วนขึ้นกับ (k·d − เฟส) อย่างเดียว, ความเร็วสูงสุด ~4.5 rad/s
16. **ผู้ใช้ส่งรูป Voice Assistant (ไมค์กลาง แสงแตกรอบวง คลื่นฟ้าซ้าย / ชมพูขวา): "เหลือแบบเดียว แตะไมค์เปิด/ปิด คนพูดฝั่งซ้ายขยับ AI พูดฝั่งขวาขยับ"**
    → `WaveOrb` เขียนใหม่เป็นแบบเดียว (ตัด 5 แบบ + เมนู + setting `wavestyle`) · `setLevels(user, ai)` แยกพลังงานซ้าย/ขวา · แตะวงกลาง = `uiToggleMic`
    · ภาพหน้าจอตอน AI พูดยืนยันฝั่งขวาคลื่นสูงกว่า · ฝั่งซ้ายตอนคนพูดยังไม่ได้ดูบนบอร์ดจริง (ต้องพูดใส่ไมค์) · แรกๆ คลื่นเตี้ยแบน → ย้ายยอดคลื่นไปนอกวงแสง
    (~40 % ของทาง) + สูงขึ้น · เส้นแสงยาวเท่ากันดูเป็นขีดนาฬิกา → ยาวไม่เท่ากัน 3 ความถี่ + อนุภาคลอยออก
15. **ผู้ใช้: "หน้าต่างต่างๆ ไม่เต็มจอ เหลือบน-ล่าง" + "ตั้งค่า / เมนูเล็กมาก ทำใหม่ให้อ่านง่าย สวย แบบ Smartwatch"** → canvas 240×240 บนบอร์ดนี้
    (`ui::W` = 240): ทุกหน้า 1:1 เต็มจอ · หน้าตั้งค่า = ไอคอนกลม 2×2 · รายการ = แถวสองบรรทัด · หน้าการแจ้งเตือน / วิทยุ / คีย์บอร์ด / การ์ด / นาฬิกาพักจอ 7 ธีม
    จัดใหม่สำหรับ 240 — ตรวจด้วยภาพหน้าจอทุกหน้า (`esp32-test-shots/ws154/shots.ps1`) · การ์ดราคาน้ำมัน / ราคาตลาดยังไม่ได้เห็นจริง
14. **ผู้ใช้หมุนบอร์ด: ซ้าย ↔ ขวาสลับกัน, 180° ถูก** → แกน x ของ QMI8658 กลับทิศจากที่เดา → `gMotion(motion::Axes{3, 1, 0, 2})` ใน `main.cpp` (host tests ใช้ค่าเริ่มต้นเดิม)
5. **แอปแฟลชแยกบอร์ดด้วย pull-up:** ขา I2C 42/41 ของบอร์ดนี้ = ขา 41/42 ของ XH-S3E-AI → ถ้าไม่ใส่ ws154 บอร์ดนี้จะถูกเดาเป็น XH-S3E-AI แล้วแฟลชผิดรุ่น ·
   ใส่แล้วเจอทั้งสอง → Windows ถามชิป (ES7210 0x40 / OLED 0x3C), Studio + .apk ให้ผู้ใช้เลือก (และไม่ยอมรุ่นที่สาม) · C# `ToDictionary` ซ้ำขา → `Distinct()`
6. heredoc / Python แปลง `\n` ใน printf C++ เป็นขึ้นบรรทัดจริง (กฎใน CLAUDE.md) → แก้ด้วย Edit

**ผล:** build ผ่าน (96.5% ของ 5 MB) · แฟลช COM9 แล้ว (สำรอง XiaoZhi 16 MB ไว้ก่อน): CST816 id 0xB6, QMI8658 ready, SD 4-bit, ES8311 + ES7210 ready, ไมค์ได้ยินเสียงทดสอบ,
เสียงอ้างอิงตามเสียงที่ส่ง · ภาพหน้าจอวงคลื่น 5 แบบ, เมนูย่อ 3:4, หน้าเลือกแบบ ถูกต้อง · host tests 4661 · Flasher C# 34 / Python 15 / Android ผ่าน ·
ES3C28P / ES3C35P / JC3248W535 build ผ่าน

**ยังไม่ได้ตรวจ:** แตะจอจริง, ปุ่ม, ทิศแกน IMU ตอนหมุนบอร์ด, เขย่า, ปิดเครื่องตอนใช้แบต, คุยกับ AI (ยังไม่ได้ตั้ง Wi-Fi / API key ให้บอร์ดนี้)

---

## T229: สแกนบอร์ด: สาย I2C ที่ไม่มี pull-up บนบอร์ด + เวลาสแกนตามจำนวนขา

**วันที่:** 2026-11-20 · **ที่มา:** ผู้ใช้ถามว่าบอร์ดรุ่นอื่นจะเจอปัญหาแบบ T228 อีกไหม → ข้อจำกัดที่เหลือ 2 ข้อที่แก้ได้โดยไม่เสี่ยงกับบอร์ด:
(1) สแกน I2C ลองแค่ขาที่มี pull-up บนบอร์ด (`U`) — บอร์ดที่ใช้ pull-up ในชิปแทน (เฟิร์มแวร์เปิดเอง) ขา I2C อ่านเป็น `-` → "ไม่พบ" ·
(2) เวลาจำกัด 60 วิคงที่ แต่คู่ขาโตเป็น n·(n-1) — 15 ขา = 210 คู่ 27 วิ, 20 ขา = 380 คู่ เกิน 60 วิ → "หมดเวลาก่อนครบ"

**แก้ (exe 2.2.3 → 2.2.4, `BoardScanner.ScanI2c` / `Pairs` / `Budget`):**
- รอบสอง: คู่ของขา `-` ที่ยังไม่อยู่ในสายที่เจอ — `WithI2cPins` เปิด pull-up อ่อนในชิปให้อยู่แล้ว · สายที่เจอมี `InternalPullup` →
  รายงาน "SDA GPIO x · SCL GPIO y: (ไม่มี pull-up บนบอร์ด — ใช้ pull-up ในชิป)", raw `(wpu)` · "ไม่พบ" บอกจำนวนคู่ทั้งสองรอบ
- เวลาต่อรอบ = จำนวนคู่ × 250 ms อยู่ในช่วง 30–150 วิ · แจ้งความคืบหน้าทุก 60 คู่ ("สแกน I2C: ลองแล้ว 120 / 210 คู่ขา…")
- ชื่อที่อยู่ 0x6A เพิ่ม "ทัช CST8xx ในโหมด bootloader": บนบอร์ดจริง sweep ทันทีหลังเข้า ROM ได้ `15 18 40 6b` ทุกรอบ (4/4) แต่ในการสแกนเต็ม
  ทัช 0x15 หายแล้ว 0x6A มาแทน (ตอบ 3 ครั้งติด = ACK จริง) — ตัวสแกนดึงขา 47 (RST ของทัช) ลงตอนลองคู่ขา · 0x6A = bootloader ของ CST8xx
  มาจากความรู้ ยังไม่ได้ยืนยันกับเอกสาร (ตรงกับที่เห็น: 0x15 หายเมื่อไร 0x6A ขึ้น)

**ทดสอบ:** `dotnet test` 34 ผ่าน (ใหม่ `ABusWithoutBoardPullupsIsFoundWithTheChipsOwn`, `TheI2cTimeGrowsWithThePins`; ชุด test ช้าขึ้น 9 → 38 วิ เพราะรอบสอง) ·
สแกนบอร์ดจริง COM9: รอบแรก 204 คู่ เจอ 42/41, รอบสอง 72 คู่ ไม่มีสายหลอก, รวม 31.2 วิ, ยังระบุ Waveshare 1.54 ถูก ·
ยังไม่ได้ลองกับบอร์ดจริงที่ไม่มี pull-up บน I2C (ไม่มีบอร์ดแบบนั้น) — unit test ครอบคลุม

---

## T228: สแกนบอร์ดใน Flasher บอก "ไม่พบชิปบนสาย I2C" ทั้งที่บอร์ดมี codec / ไมค์ / ทัช / IMU

**วันที่:** 2026-11-20 · **บอร์ด:** Waveshare ESP32-S3-Touch-LCD-1.54 (COM9, รัน XiaoZhi 2.0.5) · ผู้ใช้ส่งรายงานสแกนจาก exe 2.2.2 มาให้ตรวจ

**ตรวจรายงานกับของจริง:** ชิป / revision / MAC / flash 16 MB (XMC `20 40 18`) / PSRAM 8 MB Octal 3.3V / ล็อกปิด = ถูก (ตรงกับ log บูตและ MAC ของ Wi-Fi) ·
ขา pull-up ตรงกับ pinout ของบอร์ด (จาก `main/boards/waveshare/esp32-s3-touch-lcd-1.54/config.h` ของ XiaoZhi): ปุ่ม 0 / 4 / 5, I2C 42 / 41,
จอ ST7789 MOSI 39 / RST 40, ทัช RST 47 / INT 48 · ขาดึงลง: เปิดไฟแบต 2, ชาร์จ 3, PA 7, I2S DIN 11, จอ CLK 38, ไฟจอ 46 ·
**ผิด: "ชิปบนสาย I2C — ไม่พบ"** — บอร์ดมี ES8311 + ES7210 + ทัช CST816S + IMU บน SDA 42 / SCL 41

**สาเหตุ:** ตัวสแกนถามที่อยู่ 0x7E (สงวนไว้) ก่อน — ถ้ามี "ACK" ถือว่าสาย SDA ถูกดึงต่ำ ไม่ใช่สาย I2C แล้วข้ามคู่ขานั้น · บนบอร์ดนี้มีชิปที่ตอบ 0x7E จริง
(ถามตรงๆ ที่ 42/41 ไม่ใช้ตัวกันหลอก: `15 18 40 6b 7e`) → ทั้งสายถูกข้าม · การตรวจเดียวกันอยู่ใน `HasSignature` (ก่อนลบ flash) ด้วย →
บอร์ดของเราที่มีชิปแบบนี้จะถูกปฏิเสธการแฟลชผิดๆ · ผลรอบต่อมาไม่นิ่ง: ทัช 0x15 หายบ้าง และบางรอบมี 0x6A ขึ้นมา (T229: เป็น ACK จริง — ทัชถูกรีเซ็ตโดยตัวสแกน ไม่ใช่สัญญาณหลอก)

**วิธีแก้ (exe 2.2.2 → 2.2.3, `tools/pc_flasher/Shared/BoardScan.cs`):**
- `RomI2c.Recover()` คืนค่าว่าสายว่างจริง (SDA และ SCL อ่านได้ 1 หลังปล่อย) → ใช้แทนตัวกันหลอก 0x7E ทั้งในการสแกนและ `HasSignature`
- ที่อยู่ที่เจอตอนกวาด 0x08–0x77 ต้องตอบซ้ำอีก 2 ครั้งถึงนับ (กันสายที่อ่านได้ต่ำเป็นครั้งคราว)
- `BoardScanner.KnownBoards` = บอร์ดที่รู้จักแต่ยังไม่มีเฟิร์มแวร์: Waveshare ESP32-S3-Touch-LCD-1.54 = ES8311 0x18 + ES7210 0x40 ที่ 42/41
  (ไม่ใช้ทัชเป็นเงื่อนไข เพราะหลับ) → ผล "ℹ ชิปบนบอร์ดตรงกับ Waveshare ESP32-S3-Touch-LCD-1.54 … อย่าแฟลชรุ่นอื่นลงไป" แม้ล้างเฟิร์มแวร์เดิมแล้ว
- ผลสรุปบอกชิปที่เจอเป็นคำ ("ℹ บนสาย I2C SDA 42 / SCL 41: 0x18 ES8311 … · 0x40 ES7210 … · 0x6b IMU …") ต่อท้ายผล ✔/✖
- log บูตตัดเศษของการบูตครั้งก่อน (เริ่มที่ `ESP-ROM:`) · รายงานมีหมายเหตุว่าทัชบางรุ่นหลับเอง
- `BoardScanner.ProbeBus()` + test `REAL_I2C_PORT=COMx REAL_I2C_PINS=42,41` (+ `REAL_I2C_HIGH=2` ขับขาให้ high ก่อน) ไว้ถามขาที่สงสัยบนบอร์ดจริง

**ทดสอบ:** `dotnet test` 32 ผ่าน (ใหม่ `AChipThatAnswers0x7eDoesNotHideTheBus`, `ALineHeldLowIsNotABus`) ·
สแกนบอร์ดจริง (`REAL_SCAN_PORT=COM9`) 2 รอบติดกัน ผลตรงกัน: I2C 42/41 = 0x18 0x40 0x6b + "ตรงกับ Waveshare ESP32-S3-Touch-LCD-1.54" ·
ยังไม่ได้ลองตัวตรวจก่อนแฟลช (`HasSignature`) ใหม่กับบอร์ดของเราจริง (ES3C28P / P4 ไม่ได้เสียบ) — unit test ครอบคลุม

---

## T227: ESP32-AI-Flasher ค้าง / เชื่อมต่อขาดๆ หายๆ กับบอร์ดใหม่ (Waveshare ESP32-S3-Touch-LCD-1.54 ที่รัน XiaoZhi)

**วันที่:** 2026-11-20 · **บอร์ด:** บอร์ดใหม่ของผู้ใช้บน COM9 (`303A:1001` USB-Serial-JTAG ของชิปเอง) — สแกนแล้วเป็น ESP32-S3 rev v0.2,
flash 16 MB (XMC), PSRAM 8 MB Octal · เฟิร์มแวร์ในบอร์ด: XiaoZhi 2.0.5, `SKU=waveshare-s3-lcd-1.54` (จอ QSPI, ทัช CST816, ES8311 + ES7210)

**อาการ:** เปิด ESP32-AI-Flasher (exe 2.2.1) เลือก COM9 → โปรแกรมค้างเป็นพักๆ, ขึ้นเชื่อมต่อ-หลุดสลับไปเรื่อยๆ

**ตรวจ:** ฟัง COM9 15 วิ: บอร์ดไม่รีบูต พิมพ์ `SystemInfo: free sram` ทุก 10 วิ · เขียน `\n` / `config` ไปที่บอร์ด → **ทุกครั้งค้าง 2 วิแล้ว
`IOException` "The semaphore timeout period has expired" (HRESULT `0x80070079` = ERROR_SEM_TIMEOUT)** ขณะที่พอร์ตยังเปิด และ log ยังอ่านได้ ·
ยืนยันบน .NET Framework 4.8 (ตัวเดียวกับแอป) ได้ค่าเดียวกัน

**สาเหตุ:** แก้ T207 ใน Windows Flasher ดักแค่ `TimeoutException` — แต่ usbser.sys ของ Windows รายงานการเขียนที่บอร์ดไม่รับเป็น `IOException`
→ แอปถือว่า "การเชื่อมต่อหลุด" → ปิดพอร์ต → port timer ต่อใหม่ใน 1.5 วิ → ส่ง `config` อีก → วน (T207 บน Windows จึงไม่เคยทำงาน; Android / Studio
ไม่โดนเพราะได้ exception ของตัวเอง) · ซ้ำร้าย `Link.Send` เขียนบน **UI thread** (WriteTimeout 2 วิ): `Open` เขียน `\n`, ตัวจับเวลาหลังต่อส่ง
`config` / `options` / `diag`, `diag` ทุก 3 วิ → หน้าต่างค้าง 2–6 วิทุกรอบ

**วิธีแก้ (exe 2.2.1 → 2.2.2, ไม่แก้เฟิร์มแวร์):**
- `BoardConsole.IsWriteTimeout()` (Shared, มี unit test): `TimeoutException` หรือ `IOException` ที่ HRESULT = Win32 121 / 1460 = "บอร์ดไม่อ่าน" ไม่ใช่สายหลุด
  → `Link.NotReading` ("● เชื่อมต่อแล้ว · บอร์ดไม่รับคำสั่ง" แจ้งครั้งเดียว ค้างการเชื่อมต่อ log ยังมา ลองใหม่ทุก 30 วิ ตาม T207)
- `Link.Send` / `Probe` ใส่คิว → thread `board-link-out` เขียนให้ (UI ไม่รอพอร์ตอีก) · รู้ว่าไม่อ่านแล้ว = ทิ้งคำสั่งที่ค้างในคิว ·
  `\n` ตอนเปิดพอร์ตเขียนไม่ออกไม่นับ (บอร์ดเฟิร์มแวร์เราที่ยังบูตอยู่) · อัปโหลดเพลงใช้ `SendNow` (เขียนตรงบน thread ของงานอัปโหลด)
- รายงานสแกนบอร์ดบอกเฟิร์มแวร์อื่นในบอร์ด: `ℹ เฟิร์มแวร์ในบอร์ด: xiaozhi 2.0.5 · บอร์ด waveshare-s3-lcd-1.54` (จาก `Project name` / `App version` / `SKU=` ใน log บูต)

**ทดสอบ:** `dotnet test` 29 ผ่าน (ใหม่ `WriteTimeoutIsNotALostLink`, `AnotherFirmwareIsNamed`) · โหลด `Link` จาก exe ใหม่แล้วต่อ COM9 จริง: open 15 ms,
ส่ง 3 คำสั่ง 1 ms (เดิม 2 วิต่อคำสั่ง), หลัง 6 วิ `Connected=True NotReading=True` ไม่หลุด, ส่งตอนไม่อ่าน = false ทันที, ปิด 12 ms ·
สแกนบอร์ดจริง (`REAL_SCAN_PORT=COM9`) สำเร็จ 38 วิ — แต่ **ไม่พบชิปบน I2C** (ลอง 210 คู่ขา) ทั้งที่ XiaoZhi บอกว่ามี CST816 / ES8311 / ES7210:
น่าจะต้องเปิดไฟ/ปลด reset ก่อน (ยังไม่ได้ตรวจ) · ยังไม่ได้เปิดหน้าต่าง exe ใหม่กับบอร์ดนี้ด้วยมือ

**บอร์ดนี้ยังไม่มีเฟิร์มแวร์ PersonalAIBot** — สแกน: "⚠ ขาและชิปบนบอร์ดไม่ตรงกับบอร์ดที่รองรับ" (อย่าแฟลชรุ่นอื่นลงไป)

---

## T226: ฟังตัวเลขที่ AI พูดไม่ทัน อ่าน subtitle ไม่ทัน ต้องให้พูดใหม่

**วันที่:** 2026-11-20 · **บอร์ด:** ES3C28P (+ ES3C35P ซอร์สเดียวกัน) + ESP32-P4 · ผู้ใช้: ตอน AI พูดผลคาดการณ์ ถ้าฟังตัวเลขไม่ชัดหรืออ่าน subtitle ไม่ทัน ต้องขอให้พูดใหม่ — อยากได้กล่องข้อความลอย (ตัวเลขสำคัญ + อีโมจิ) ขึ้นมาแล้วจางหาย

**ที่ทำ:** ให้บอร์ดดึงตัวเลขจากคำพูดของ AI เอง (ผู้ใช้เลือกแบบนี้ ไม่ใช่ให้ AI เรียก tool เพราะงบประกาศ tool เหลือแค่ 34 ไบต์ และ AI อาจลืมเรียก) → `src/util/KeyFacts.h` อ่านตัวเลข + หน่วยที่ตามหลัง + คำก่อนหน้า (เครื่องหมาย, TP/SL) · `src/ui/FactBox.*` วาดกล่องโปร่งแสง (`fillRectAlpha` มุมตัด) สูงสุด 2 แถว 4 ค่า ไอคอนวาดด้วย primitive (ฟอนต์ไม่มีอีโมจิ) ค้าง 9 วิ จาง 0.7 วิ · รุ่นแรกวางใต้ดวงตาซ้อนบน subtitle → ผู้ใช้ขอให้**สลับกัน**: กล่องขึ้น = ไม่วาด subtitle (`!_facts.visible()`), กล่องหาย = subtitle กลับมา · แล้วขอให้ลงต่ำไม่ทับดวงตา → `kFactsY` 130 → 166 (กล่อง 2 แถวจบที่ 230 จาก 240) · P4 ทับครึ่งล่างหุ่นยนต์ — wiki [[06-Avatar-and-Thai-UI#กล่องตัวเลขลอย (T226, ES3C28P / ES3C35P + ESP32-P4)]]

**ปัญหาที่เจอตอนลองบนบอร์ด:**
1. **ตัวเลขที่พูดไปแล้วในรอบก่อนไม่เด้งขึ้นอีก** — `FaceScreen` ต่อข้อความ AI ไว้ใน `_text` ตราบที่ยังเป็น role เดิม (`say a` สองครั้ง / AI ตอบสองรอบโดยผู้ใช้ไม่ได้พูดคั่น) ตัวที่ "เห็นแล้ว" เลยไม่ถูกล้าง → แก้: `pushTranscript` เริ่มข้อความใหม่เมื่อ subtitle หมดเวลาแล้ว (เงียบ 7 วิ) + ตั้ง `_newTurn` ให้ `tick` ล้าง `FactBox`
2. **ขึ้นทั้ง "TP 58" และ "TP 58 ไม้"** — คำพูดถูกปล่อยตามจังหวะเสียงทีละช่วง (T210) ช่วงแรกจบที่ "TP ไป 58" ยังไม่มี "ไม้" → ตัวเลขเปล่าคู่กับ TP ถูกนับไปก่อน → แก้: `extract(text, open=true)` ตัวเลขที่อยู่ท้ายข้อความ (หรือตามด้วยคำที่ยังพูดไม่จบ เช่น "ดอล", "15.") รอช่วงถัดไปก่อน

**ผล (S3, 2026-11-20):** ถาม "สรุปผลคาดการณ์ทองย้อนหลัง 7 วัน เป็นเงินกี่ดอลลาร์" → กล่องขึ้น 🎯 TP 58 ไม้ · ⛔ SL 63 ไม้ · ⬆ +15.47R · 🪙 +$154 ระหว่างที่พูด แล้วจางหาย · host tests 4647 checks ผ่าน · flash S3 5,136,848 / 5,242,880 B · **P4 แฟลชแล้ว** (6,429,488 B): `say a …` กล่องลอยบนครึ่งล่างหุ่นยนต์ถูกต้อง (ครั้งแรก COM5 "A device attached to the system is not functioning" — ถอดเสียบสายแล้วแฟลชได้)

**ข้อจำกัด:** ตัวเลขที่พูดเป็นคำไทย ("หนึ่งพันดอลลาร์") ไม่จับ · ตัวเลขท้ายสุดของคำตอบที่ไม่มีคำตามหลังจะไม่ขึ้น · บอร์ด OLED จิ๋ว (S3-mini / C3-mini) ไม่มี

---

## T225: คาดการณ์ล่วงหน้าบอกผลเป็น R อย่างเดียว ไม่รู้ว่าได้เสียกี่ดอลลาร์

**วันที่:** 2026-11-19 · **บอร์ด:** ES3C28P + ESP32-P4 · ผู้ใช้: อยากให้ตั้ง Balance / Spread / Lot / Leverage ได้ (ค่าเริ่มต้น 1000 USD, 32 จุด, 0.01, 1:2000) ให้ AI บอกกำไรขาดทุนเป็นเงิน

| อาการ / สาเหตุ | แก้ |
|---|---|
| ผลของมุมมอง (TP/SL/หมดเวลา) เก็บเป็น R (1R = ระยะ SL) — ไม่มีขนาดสัญญา/lot ให้แปลงเป็นเงิน | `util/AnticMoney.h`: บัญชีใน `wake::Config.acct` (เก็บ `antic.json`), ขนาดสัญญาตามสินทรัพย์, P/L = R × ระยะ SL × สัญญา × lot − spread; `summary` / `analyze` / ข้อความ NOTIFY บอกเป็น USD |
| `set` แปลงค่าด้วย `toInt()` — lot 0.01 กลายเป็น 0 | คีย์บัญชีอ่านด้วย `toFloat()`; lot ปัดเป็นขั้น 0.01 (0.01–100) |
| เพิ่มคำอธิบาย `set` ใน declaration แล้ว host test `tool_declarations_per_model` เกินงบ 18,100 B | ย่อคำอธิบายให้สั้น (18,066 B) |
| ประวัติ 30 วัน (`antic_track.json`) เก็บแค่ผลรวม R ต่อวัน — แปลงเป็นเงินไม่ได้ (ระยะ SL ต่างกันทุกไม้) | v2 เพิ่มผลรวมระยะราคา (R × ระยะ SL) + จำนวนไม้ + ราคาเข้า ต่อวัน; แถวเก่าเติมจาก `antic_views.json` ตอนบูต (S3: ครบทุกไม้) → `summary.history_usd` |
| สคริปต์ Python แก้ไฟล์ผ่าน heredoc ของ Bash tool: `\n` ในสคริปต์กลายเป็นขึ้นบรรทัดจริง (จับข้อความ C++ ไม่เจอ) | เขียนสคริปต์ด้วย Write tool แทน heredoc เมื่อมี backslash |
| สินทรัพย์ที่ไม่รู้ขนาดสัญญา/ไม่อ้าง USD (EURGBP, หุ้น SET, น้ำมัน) | ไม่เดา — `money_note` ให้ AI บอกเป็น R |

---

## T224: บทเรียนภาษา AI พูดอังกฤษมากกว่าไทย + จอโชว์คำศัพท์ช้าไปหนึ่งคำ

**วันที่:** 2026-11-19 · **บอร์ด:** ES3C28P + ESP32-P4 · ผู้ใช้ (ทดสอบบน S3 หลัง T223): AI พูดภาษาอังกฤษเยอะกว่าไทยตอนสอน ·
จอโชว์ "Thank you" ขณะ AI ให้ตอบ "Excuse me" — คำ "Excuse me" ขึ้นจอหลังผู้เรียนพูดตามไปแล้ว

| อาการ | สาเหตุ | แก้ |
|---|---|---|
| ผู้เรียน A1 แต่ AI พูด/ชม/ถามเป็นอังกฤษ ("Perfect! … Good try! Next question …") | กติกาข้อ 1 สั่ง "พูดภาษา X ช้าและชัด อธิบาย/แปลเป็นไทยเมื่อไม่เข้าใจหรือขอ" ทุกระดับ | `lessonRules()` ข้อ 1 ตามระดับ: ยังไม่รู้ / A1–A2 = **ไทยเป็นหลัก** ภาษา X เฉพาะคำ/ประโยคที่สอนหรือถาม · B = ประโยคสั้นง่าย อธิบาย/แก้เป็นไทย · C = ภาษา X เป็นหลัก · ข้อ 7 วัดระดับ: ตัวคำถามเป็นภาษา X ลำดับข้อ/คำชมเป็นไทย · ระดับเปลี่ยน (progress level) = system prompt ใหม่ (`wantPromptRefresh()`) |
| การ์ดคำศัพท์ช้าไปหนึ่งเทิร์น (log: AI พูด "Thank you" 12:36:23 แต่ `show Thank you` 12:36:41 หลังผู้เรียนพูดตาม) | กติกาข้อ 3 "show … จอแสดงตัวอักษร แล้วพูดให้ฟัง" ไม่บอกลำดับ โมเดลพูดก่อนแล้วค่อย show ตอนได้ยินผู้เรียนพูดตาม | ข้อ 3: "เรียก show ก่อนแล้วค่อยพูดคำนั้น … ไม่ใช่หลังผู้เรียนพูดตาม" · คำอธิบาย action ใน tool: "show = a new word/sentence on the screen BEFORE you say it" · ผล show มี `next_step` "จอแสดงคำนี้แล้ว: พูดคำนี้ … (คำถัดไป: show ก่อนพูดเช่นกัน)" |
| (เจอระหว่างทดสอบ) พิมพ์ "สอนภาษาอังกฤษ…" → AI เรียก start + show แล้ว**ไม่ได้พูด** — session ใหม่ของ T223 เริ่มก่อน AI ตอบ | เงื่อนไข refresh ดูแค่ "เสียง AI ล่าสุด > 1.5 วิ" — คำตอบนั้นยังไม่มีเสียงเลย | `_promptRefreshAt`: รอให้ AI **พูดหลังคำขอ** ก่อน (หรือ 20 วิ ถ้าไม่พูดเลย) |

**ทดสอบ (P4, พิมพ์ `ask`):** "สอนภาษาอังกฤษ ระดับ A1 อยากเรียนคำทักทาย" → start → show "Good morning" → AI พูด "คำทักทายแรกคือ Good morning แปลว่าสวัสดีตอนเช้าค่ะ ลองพูดตามฉันนะคะ"
→ แล้วจึง session ใหม่ · "ต่อคำถัดไป" → show "Good afternoon" (13:04:16) ก่อนพูด (13:04:24) · ลบโปรไฟล์ทดสอบ en บน P4 แล้ว (`lessonreset en`) ·
host tests 4,582 ผ่าน · **ยังไม่ได้:** บทเรียนด้วยเสียงจริงบน S3 หลังแก้ (โมเดลอาจยังเรียก show ช้าบ้าง — เป็นกติกาใน prompt ไม่ใช่การบังคับของเครื่อง)

---

## T223: โหมดล่าม / โหมดสอนภาษา คุยไปสักพัก AI ออกจากโหมด กลับหน้าจอปกติ

**วันที่:** 2026-11-19 · **บอร์ด:** ES3C28P + ESP32-P4 · ผู้ใช้: "โหมดล่าม โหมดสอนภาษา มันเหมือนยังมีปัญหา คุยไปสักครู่ ai ออกจากโหมด กลับมาหน้าจอปรกติ"
· รายละเอียด → [[11-Data-Tools-and-Cards]] (โหมดล่าม, สอนภาษา)

| อาการ | สาเหตุ | ทางแก้ |
|---|---|---|
| สอนภาษา: คุยไปสักพัก AI เลิกสอน คุยแบบผู้ช่วยปกติ | กติกาการสอนมากับผลของ `language_lesson start` (อยู่ในบทสนทนา) — session เริ่มที่ ~9.8k token (prompt + tools) ค่าบีบเดิม 13,000 → 10,000 จึงเหลือที่ให้บทสนทนาไม่กี่ร้อย token: sliding window ตัดผลของ tool ทิ้งภายในไม่กี่นาที | ระหว่างบทเรียน กติกาอยู่ใน **system prompt** (`lessonPrompt()` — sliding window ไม่ตัด) · `start` / `stop` → **session ใหม่** หลังคำตอบจบ (บทสนทนาล่าสุดติดไปใน prompt) · พักเครื่อง = จบบทเรียน · `AGENT_CTX_TRIGGER/TARGET_TOKENS` → 15,500 / 12,500 |
| (ระหว่างแก้) resume ด้วย prompt ใหม่ไม่ได้ผล | session ที่ resume ใช้ system instruction ตอนเปิดครั้งแรก — ถาม AI: "ไม่พบหัวข้อ บทเรียนภาษา… กำลังดำเนินอยู่", ตอบภาษาเดิม (ญี่ปุ่น) ทั้งที่เริ่มเกาหลีแล้ว | ใช้ `startFreshSession` แทน `restart()` → "กำลังเรียนภาษาเกาหลี และเลขที่ให้จำคือ 4721" (เลขที่บอกก่อนเริ่ม session ใหม่) |
| หลังออกจากโหมดล่าม บอร์ดค้าง "กำลังพูด" (state 5) ไม่ฟัง ไม่ตอบ คำที่พิมพ์ถูกเข้าคิวไว้ เซิร์ฟเวอร์ตัด `1008 client inactivity` ทุก 2 นาที | ในโหมดล่าม ช่วงเงียบระหว่างวลีนับเป็น gap → prebuffer โตถึง 3,000 ms · เสียงท้ายที่เหลือในบัฟเฟอร์ < prebuffer และไม่มีสัญญาณจบประโยค ไม่เล่นและไม่หาย → `isPlaying()` ค้าง true → half duplex ปิดไมค์, `deliverAnnouncements` ไม่ส่ง | `outLoop`: เสียงท้ายที่ไม่มีอะไรตามมา 1.5 วิ = เล่นออก · คำแปลเล่นทันที (`flushPlayback` ทุกชิ้น) · `leaveLiveMode` ทิ้งเสียงที่ session ของโหมดยังส่งมาจนผู้ช่วยพร้อม |
| ไม่รู้ว่าโหมดได้ยินอะไร ออกเพราะอะไร | ไม่มี log ข้อความในโหมด | `[Live] heard: …` / `[Live] said: …` (+ `[Live] … off (เหตุผล)` เดิม) |

**ทดสอบ (ES3C28P, เสียงจริงในห้อง):** โหมดล่าม 19 นาที แปลต่อเนื่อง, goAway ที่ ~15 นาที → ต่อใหม่ไม่หลุดโหมด, ออกเพราะเงียบ 3 นาทีตามกติกา ·
ก่อนแก้: ออกแล้วค้าง state 5 (`voice_prebuffer_ms` 3000) · หลังแก้: `live stop` → state idle + AI พูด "ออกจากโหมดล่ามแปลภาษาให้แล้ว" ·
**P4:** สอนภาษา start → `[Lesson] system prompt changed - a new session with it` (prompt 26.9 → 29.7 KB) → รู้ภาษาที่เรียนจาก prompt + จำบทสนทนาก่อนหน้าได้ ·
host tests 4,582 ผ่าน · ลบโปรไฟล์ทดสอบ (ja, ko) + ความจำทดสอบ ("เลข 4721") ออกจาก P4 แล้ว ·
**ยังไม่ได้ทดสอบ:** บทเรียนยาวด้วยเสียงจริงจนเกิดการบีบ context, ฝึกออกเสียง (drill) ด้วยเสียงจริง, เงื่อนไขที่ทำให้ค้างเกิดซ้ำตรงๆ (ทดสอบทางออกด้วย `live stop` ตอนไม่มีเสียงค้าง)

---

## T222: จอบอร์ดของลูกค้าสีกลับด้าน (พื้นขาว) — ปุ่ม 🌓 สลับสีจอบอร์ด ใน Flasher

**ที่มา (ผู้ใช้, 2026-11-18):** รูปจากลูกค้า (TikTok) บอร์ดจอ 2.8" แนวนอน — หน้าดวงตาพื้นหลังเป็นสีขาว ไอคอนสีชมพู (สีกลับด้านทั้งจอ) ·
"ใน ESP32-AI-Flasher มีปุ่มตั้งค่าสลับสีมั้ย" → "เพิ่ม 🌓 สลับสีจอบอร์ด button"

**สาเหตุ:** จอ IPS ของบอร์ดรุ่นเดียวกันต่างล็อตต้องการคำสั่ง INVON ตรงข้ามกัน — เฟิร์มแวร์ตั้งค่าเริ่ม `lcdInvert = true` (ล็อตที่ทดสอบ) ·
เฟิร์มแวร์มีทางสลับอยู่แล้ว (เมนูบนบอร์ด "สลับสีจอ (พื้นดำ/ขาว)", `set invert`, ปุ่มใน Studio) แต่ Flasher ซึ่งลูกค้าใช้ไม่มี

**แก้ (แอปอย่างเดียว ไม่แก้เฟิร์มแวร์):** ปุ่ม "🌓 สลับสีจอบอร์ด" + คำอธิบาย ในแท็บตั้งค่า หมวด "เครื่อง" — exe (`MainWindow.xaml.cs` `ToggleInvert`)
และ apk (`SettingsPage.kt` `toggleInvert`) · คำสั่งจาก `SettingsForm.InvertCommand` / `invertCommand`: กลับค่า `invert` ใน `config` (ไม่มี = เปิด) ·
จำค่าที่ส่งไว้ในเครื่องทันที (กดซ้ำก่อนอ่านค่ากลับ = สลับกลับ) แล้วอ่าน `config` ใหม่ · ยังไม่ได้อ่านค่า = ขอ `config` ก่อน ·
exe 2.2.0 → 2.2.1, apk 2.1.3 → 2.1.4 (code 15)

**ทดสอบ:** `dotnet test` 27 ผ่าน (ใหม่ `InvertButtonFlipsWhatTheBoardReported`) · `:esp32:testDebugUnitTest` ผ่าน (ใหม่ `invertButtonFlipsWhatTheBoardReported`) ·
build exe 192,000 ไบต์ / apk 819,572 ไบต์ · ยังไม่ได้กดปุ่มกับบอร์ดจริง (คำสั่ง `set invert` เดิม ใช้จาก Studio มานาน — ทุกบอร์ดสลับทันที)

---

## T221: เฟิร์มแวร์สำหรับ Guition JC3248W535 (จอ 3.5" AXS15231B, ไม่มีไมค์)

**ที่มา (ผู้ใช้, 2026-11-18):** บอร์ดของผู้ใช้ (T220: ติดเฟิร์มแวร์ ES3C35P แล้วจอเป็นจุดสี) → "Build its firmware" · ไม่มีบอร์ดในมือ —
ขา / ชิปจากใบสเปคที่ผู้ใช้ถ่ายมา + config ที่ใช้งานจริงบนบอร์ดนี้ (done.land, ESPHome, Arduino_GFX `JC3248W535`, JC3248W535-Driver MIT)

**ทำ (env `jc3248w535`, ซอร์สเดียวกับ ES3C28P / ES3C35P — รายละเอียด wiki 26):**
- `pins_config.h` บล็อก `BOARD_JC3248W535` (+ `LCD_PORTRAIT_PANEL`), `AppConfig.h` (`-jc3248w535`, `BOARD_CHIP "jc3248w535"`), `platformio.ini`
- จอ: `LGFX_JC3248W535.hpp` — `Panel_AXS15231B` บน `Panel_ST77916` + init table type1 ของ Arduino_GFX (BSD) · **AXS15231B ทาง QSPI ไม่รับ RASET ปกติ**:
  แถบแรก (แถว 0) RAMWR 0x2C, แถบต่อไป RAMWRC 0x3C (ตาม `esp_lcd_axs15231b` ของ Espressif) — `present()` ของจอแนวตั้งเขียนเต็มแถวจากบนลงล่างอยู่แล้ว
- ทัช: `TouchAXS15231B.h` (0x3B, คำสั่ง 11 ไบต์ → 8 ไบต์) + `I2cBus::writeThenRead()`
- เสียง: ไม่มี codec → `AUDIO_SIMPLEX` / `AudioSimplex.cpp` (จากของ XH-S3E-AI): ลำโพง I2S0 stereo ซ้ำสองช่อง, ไมค์ภายนอก I2S1 (IO15/16/7, pull-down เมื่อไม่ต่อ
  + log บอกวิธีต่อ), echo ref = สิ่งที่ส่งออกลำโพง · ฟังก์ชัน ES8311 ของ `AudioManager.cpp` อยู่ใน `#if !defined(AUDIO_SIMPLEX)`
- SD: ช่องต่อแบบ SPI → SDMMC 1-bit บนสายเดียวกัน (D3/CS ค้าง HIGH) — โค้ดอื่นที่ใช้ `SD_MMC` ไม่ต้องแก้ · ไม่มีไฟ RGB (`#if RGB_LED_PIN >= 0`) · แบต GPIO5 ×1.33
- `DeviceConfig.h` ขาเสริม 6 / 9 / 14 / 17 / 18 / 43 / 44 · release / Studio / Flasher C# (บอร์ด + pull-up 4/8 + ลายเซ็นทัช 0x3B) / Flasher Android 2.1.3

**ทดสอบ:** `pio run -e jc3248w535` ผ่าน — flash 95.5 % (5,008,919 / 5,242,880), firmware.bin 5,107,856 · ES3C28P build ขนาดเท่าเดิมทุกไบต์ (5,007,895: ทางเดิมไม่เปลี่ยน)
· ES3C35P ผ่าน (5,009,551) · host tests 4,580 ผ่าน · Flasher C# 26 ผ่าน (รวม release v4.9.12 จริงใน dist — `RealReleaseFiles` ข้ามบอร์ดที่ใหม่กว่า release นั้น) ·
Studio `test_esp_flash` ผ่าน · Flasher Android `:esp32:testDebugUnitTest` ผ่าน · **ยังไม่ได้รันบนบอร์ด JC3248W535 จริง** (รายการตรวจ: wiki 26)

**บทเรียน:** บอร์ดจอ 3.5" 320×480 หน้าตาเหมือนกันแต่คนละชิปจอ — ตัดสินจากชิปบนบอร์ด (T220) ไม่ใช่ขนาดจอ · หน้าร้านอาจเขียนสเปคผิด (ILI9488/GT911)

## T220: ลูกค้าใช้บอร์ด ESP32 รุ่นอื่น — Flasher สแกนบอร์ดเป็นรายงาน + กันแฟลชเกินขนาด flash

**ที่มา (ผู้ใช้, 2026-11-18):** ผู้ใช้ซื้อบอร์ดเองแล้วชิป/รุ่นไม่ตรงกับบอร์ดที่เรามี ใช้ไม่ได้ — ต้องการให้ ESP32-AI-Flasher สแกนบอร์ด ESP32 ได้ทุกบอร์ด
แล้วเก็บเป็นไฟล์ log ให้เราเอามาดูเพื่อแก้เฟิร์มแวร์ให้ตรงบอร์ด (ไม่ต้องทำ server/client)

**ที่เจอระหว่างตรวจ:**
- Flasher ถือว่าทุกบอร์ดมี flash 16 MB (`SPI_SET_PARAMS`) ไม่เคยอ่านขนาดจริง → บอร์ด 8 MB: เขียนเกิน 8 MB วนกลับไปทับ bootloader / แอปที่ต้นชิป
  และ MD5 หลังเขียนก็อ่านที่วนกลับเดียวกัน → "แฟลชสำเร็จ" แต่บอร์ดไม่บูต
- `Loader.ChipId()` รู้จักแค่ magic ของ C3 → ESP32 รุ่นแรก / S2 ได้ `null` → `Resolve(null, รุ่นที่เลือก)` ใช้รุ่นที่ผู้ใช้เลือก
  (เช่น ES3C28P) และไฟล์ก็เป็นชิปเดียวกับรุ่นนั้น → เขียนเฟิร์มแวร์ S3 ลง ESP32 รุ่นแรกได้
- reset เข้าโหมดแฟลชมีแค่ลำดับของ USB ในตัวชิป (USB-Serial-JTAG) → บอร์ดชิป CH340 / CP2102 (ESP32 DevKit ทั่วไป) เข้าโหมดแฟลชเองไม่ได้

**ทำ (exe 2.2.0, `tools/pc_flasher/Shared/BoardScan.cs` ใหม่ — ใช้ร่วมกับ tests):**
- ปุ่ม **🔍 สแกนบอร์ด** ในแท็บแฟลช (ไม่เขียนอะไรลง flash): (1) รีสตาร์ตบอร์ดเข้าเฟิร์มแวร์เดิม เก็บ log ตอนบูต 8 วิ (+ ข้อความที่ค้างก่อนรีสตาร์ต)
  (2) โหมด ROM: ชิป (GET_SECURITY_INFO หรือ magic: ESP32, S2, S3, C2, C3, C5, C6, C61, H2, P4, ESP8266) · eFuse → package, revision, MAC,
  flash / PSRAM ในตัวชิป (S3: 8/16 MB = Octal, 2/4 MB = Quad + 3.3/1.8 V) · ล็อก Secure Boot / Flash Encryption · flash จริงจาก JEDEC id
  (RDID ผ่าน "user command" ของ SPIMEM1) · สแกนขา S3 / C3 (pull-down แล้ว pull-up ทีละรอบ: U ดึงขึ้น, D ดึงลง, - ไม่มีอะไร — ข้ามขา flash,
  PSRAM, USB, UART0, VDD_SPI แล้วคืนค่าทุกขา) → เทียบ ES3C28P / XH-S3E-AI / ES3C35P / Xmini-C3 (I2C 3/4 หรือ 0/1) (3) รีสตาร์ตกลับเฟิร์มแวร์เดิม
  → ผล ✔/✖/⚠ เป็นภาษาไทย + ไฟล์ `Documents\ESP32-AI-Flasher\board-scans\board-scan-<ชิป>-<MAC>-<เวลา>.txt` (UTF-8 BOM) + ข้อมูลดิบ
  (eFuse words, JEDEC, ขา) ให้ถอดเพิ่มทีหลังได้ · ปุ่มคัดลอก / เปิดโฟลเดอร์ · USB VID:PID + ชื่ออุปกรณ์จาก registry (`Link.UsbInfo`)
- **กันแฟลชเกินขนาด flash:** ก่อนเขียน อ่าน JEDEC แล้วถ้าส่วนที่ต้องเขียนเลยขนาดจริง → หยุดก่อนลบ ("flash ในบอร์ดนี้มี 8 MB แต่ไฟล์ต้องเขียนถึง …")
  · อ่าน JEDEC ไม่ได้ = ไม่บล็อก (เหมือนเดิม)
- `ChipId()` รู้จัก magic ของ ESP32 / S2 → ไม่ใช้รุ่นที่เลือกแทนชิปจริงอีก · `Connect` สลับลำดับ reset แบบ USB ในตัว / แบบคลาสสิก (CH340/CP2102) ทุกครั้งที่ไม่ติด
- ค่า register / ตำแหน่งบิต eFuse = ข้อเท็จจริงของฮาร์ดแวร์ (TRM / ตาราง eFuse ของ ESP-IDF, เทียบกับ esptool ที่ติดมากับ PlatformIO) — โค้ดเขียนเอง ไม่คัดลอก esptool (GPL)

**เพิ่มรอบสอง (ผู้ใช้: "เพิ่มได้"):**
- **ชิปบนสาย I2C** (S3 / C3): ทุกคู่ของขาที่ดึงขึ้นเป็น (SDA, SCL) — bit-bang จากโหมด ROM: ดึงสายลง = เปิด output (out = 0), ปล่อย = ปิด output
  (ไม่ขับไฟสูงเลย, FUN_DRV อ่อนสุด, matrix = simple GPIO + OEN จาก GPIO_ENABLE) · ก่อนลองคู่: 9 clock + STOP (ปลดชิปที่ค้างจากคู่ที่ลองกลับด้าน)
  → ที่อยู่สงวน 0x7E ต้องไม่ตอบ → ที่อยู่ชิปที่พบบ่อย 21 ตัว → คู่ที่ตอบ ไล่ 0x08–0x77 + ชื่อชิปที่น่าจะเป็น (ES8311, FT6336, GT911, CST816, OLED,
  AXP2101, ES7210, IO expander, IMU, RTC …) · คืน IO_MUX / FUNC_OUT_SEL / GPIO OUT / ENABLE ทุกตัว · จำกัด 60 วิ
- `Loader.Batch`: ส่งคำสั่ง register ทั้งชุดในการเขียนครั้งเดียวแล้วอ่านคำตอบตามลำดับ (1 probe ≈ 30 คำสั่ง — ทีละรอบไปกลับจะช้าหลายวินาทีต่อคู่ขา)
- ช่อง **ชื่อรุ่นบอร์ด / ลิงก์ร้านค้า / หน้า wiki ผู้ผลิต** เหนือปุ่มสแกน → บรรทัด "บอร์ด (ผู้ใช้บอก)" ในรายงาน
- **ES3C28P จริง:** พบสายเดียว SDA 16 / SCL 15: 0x18 ES8311 + 0x38 FT6336 (ตรงผัง) — 111 คู่ขาใน 15 วิ (ทั้งการสแกน ~30 วิ) · บอร์ดบูตกลับปกติ, Wi-Fi + สตรีมต่อได้

**รอบสาม — บอร์ดจริงของผู้ใช้: JC3248W535 ติดเฟิร์มแวร์ ES3C35P แล้วจอเป็นจุดสี (2026-11-18):**
- **อาการ:** แฟลชเฟิร์มแวร์ "S3 จอ 3.5"" (ES3C35P) ลงบอร์ด ESP32-S3 3.5" อีกรุ่น → ไฟจอติดแต่ภาพเป็นจุดสีเต็มจอ (RAM ของจอที่ไม่เคยถูก init)
- **ต้นเหตุ:** บอร์ดเป็น **Guition JC3248W535** (บนแผ่นพิมพ์ "SC3248W535") — ใบสเปคของบอร์ด: ชิปจอ + ทัช **AXS15231B** (QSPI, ทัช I2C 0x3B)
  ส่วน ES3C35P ใช้ **ST77922** คนละขา (หน้าร้านเขียน ILI9488 + GT911 ซึ่งขัดกับใบสเปค — สแกน I2C จะตัดสิน: GT911 = 0x5D/0x14, AXS15231B = 0x3B)
  · ขา 38 / 39 (สาย QSPI) อ่านเป็น "ดึงขึ้น" เหมือน I2C ของ ES3C35P → สแกน pull-up (T198) เลือก ES3C35P ให้ และเฟิร์มแวร์ที่ลงผิดก็บอก `config`
  ว่า es3c35p ต่อไป (ถ้าแฟลชอีกจะเชื่อตาม `trustTold`)
- **แก้ใน Flasher:**
  - **ลายเซ็นบอร์ด** (`BoardScanner.Signatures`): ชิปที่บอร์ดเราต้องมีบนขา I2C ของตัวเอง — ES3C28P: ES8311 0x18 ที่ 16/15 · ES3C35P: ES8311 0x18 ที่ 38/39 ·
    XH-S3E-AI: OLED 0x3C ที่ 41/42 · Xmini-C3: 0x18 / 0x3C ที่ 3/4 (V1/V2) หรือ 0/1 (V3)
  - **ก่อนแฟลช (S3 / C3):** ถามชิปนั้นบนขานั้น (`HasSignature`, ไม่กี่ probe) — ไม่ตอบ = **ไม่ลบ ไม่เขียน**: "บอร์ดนี้ไม่ใช่ ES3C35P: ไม่พบ codec ES8311 (0x18)
    ที่ SDA 38 / SCL 39" (+ "เฟิร์มแวร์เดิมบอกว่าเป็นรุ่นนี้ — น่าจะติดตั้งผิดรุ่นมาก่อน" / "ชิปตรงกับ … ให้เลือกรุ่นนั้น") · ใช้ทั้งโหมดอัตโนมัติ, รุ่นที่เลือก
    และรุ่นที่เฟิร์มแวร์บอก · pull-up แยกรุ่นไม่ได้ → ลายเซ็นเลือกให้ · ไฟล์ .bin ในเครื่อง (chipOnly) ไม่ตรวจ
  - **ในรายงานสแกน (การวินิจฉัย):** อ่าน banner `Board: …` ของเฟิร์มแวร์เราใน log บูต (`Installed`) + บรรทัดที่เฟิร์มแวร์บอกว่าหาไม่เจอ
    (`[Touch] … NOT found`, `[ES8311] not found at 0x18`, `[Audio] ERROR …`) → "✖ ในบอร์ดติดตั้งเฟิร์มแวร์ของ ES3C35P อยู่ แต่บอร์ดนี้ไม่ใช่ ES3C35P …
    จอขึ้นจุดสีหรือดำ ไม่มีเสียง ทัชไม่ทำงาน" · ชิปของบอร์ดที่ยังไม่รองรับ (`Foreign`: 0x3B AXS15231B → "เช่น Guition JC3248W535") ·
    บอร์ดเราถือว่า "ตรง" เมื่อชิปตอบเท่านั้น — pull-up อย่างเดียวเหลือเป็น "ขาดึงขึ้นคล้าย … แต่ไม่พบ …"
- **ES3C28P จริง:** ลายเซ็น ES3C28P = ตอบ, ES3C35P / XH-S3E-AI = ไม่ตอบ (`REAL_SIG_PORT`) · สแกนเต็ม: "✔ เฟิร์มแวร์ที่ติดตั้ง (ES3C28P) ตรงกับบอร์ด"
  + "✔ ชิปบนบอร์ดตรงกับ ES3C28P — แฟลชรุ่นนี้ได้" · บอร์ด JC3248W535 จริงไม่มีในมือ — ทดสอบด้วย FakeRom ที่จำลองตามใบสเปค (0x3B, ขา 38/39 ดึงขึ้น,
  banner ES3C35P + บรรทัด NOT found) · **ยังไม่รู้ขา I2C จริงของ JC3248W535** (ในเทสต์สมมติ 4/8) — รายงานจากบอร์ดจริงจะบอก

**ทดสอบ:** unit tests 25 ผ่าน (รอบสามเพิ่มกรณี JC3248W535 + ลายเซ็นในทุกเทสต์แฟลช: เชื่อเฟิร์มแวร์ได้เมื่อ codec ตอบ, ติดตั้งผิดรุ่น = ปฏิเสธ, Xmini-C3 V3, C3 ไม่มีชิป = ปฏิเสธ) ·
รอบสอง 24 (ใหม่ 8: S3 แบบ ES3C28P + ชิป I2C จำลอง, S3 ที่ flash 8 MB + PSRAM 2 MB Quad, ESP32 รุ่นแรกบนชิป USB-UART, Xmini-C3 + I2C,
ขาดึงขึ้นที่ไม่มีชิป I2C, ชื่อบอร์ดที่ผู้ใช้พิมพ์, แฟลชหยุดที่ขนาด flash จริง, log ไม่มีรหัสสี/API key — FakeRom มีชิป I2C ที่ตาม START/บิต/ACK/STOP จากระดับสาย) ·
**บอร์ดจริง** (`REAL_SCAN_PORT=COMx` ใน `RealBoardTests`):
ES3C28P — ESP32-S3 (QFN56) v0.2, flash 16 MB Zbit (5e 40 18), PSRAM 8 MB Octal 3.3V, ขาดึงขึ้น 0, 1, 6, 15–18, 39–41, 47, 48 / ดึงลง 38, 45
(ตรงผัง: I2C 15/16, ทัช INT/RST 17/18, สาย SD, PA 1, ไฟจอ 45) → "ตรงกับ ES3C28P" + log บูตครบ (ROM, banner, PSRAM, FT6336G, ES8311 0x83) ·
P4 — v3.2, flash 16 MB Boya (68 40 18), บูตกลับปกติ · exe เปิดหน้าต่างได้ (ยังไม่ได้กดปุ่มสแกนผ่านหน้าจอจริง — ทดสอบที่ core + พอร์ตจริง)

**บทเรียน:** พอร์ตที่เพิ่งเปิด (DTR = RTS = 1) แล้วไป (0,1) ตรงๆ → ES3C28P รีเซ็ตเข้า**โหมดแฟลช** (USB ในตัวชิปเอา GPIO0 จาก DTR ก่อนรีเซ็ต) —
ต้องผ่าน (1,0) → (0,0) ก่อน (`Loader.ResetToFirmware`) · พอร์ต USB ในตัวชิปเก็บข้อความของเฟิร์มแวร์ไว้จนมีคนเปิดอ่าน (log ค้างหลายนาทีออกมาตอนเปิดพอร์ต)

**ยังไม่ได้ทำ:** แอปมือถือ (.apk) ยังไม่มีปุ่มสแกนและยังไม่กันแฟลชเกินขนาด flash · Studio (`esp_flash.py`) ก็ยังไม่กัน · สแกนขาบน ESP32 รุ่นแรก / S2 / C6 / P4
(pull ของขา RTC บน ESP32 ตั้งที่ RTCIO ไม่ใช่ IO_MUX) และสแกน I2C บนชิปเหล่านั้น · จอ SPI / ไมค์ I2S มองไม่เห็นจากการสแกน (ไม่มีตัวต้านทาน) — ต้องได้จากชื่อรุ่น / รูป / log บูต ·
บอร์ดจริงอื่นนอกจาก S3 / P4 (C3, ESP32 รุ่นแรก, บอร์ด CH340) ยังไม่ได้ลอง · exe ยังเป็น 2.2.0 (ยังไม่ได้ออก release)

---

## T219: ถาม AI "สรุปผลคาดการณ์" กิน RAM ภายใน 51 KB ครั้งเดียว

**ที่มา (2026-11-18):** ต่อจาก T218 — ผู้ใช้ให้แก้จุดที่เหลือ · วัดบน ES3C28P (เฟิร์มแวร์ T218) หลังรีบูต: `tool market_anticipation {"action":"summary","period":"all"}`
ครั้งเดียว → `internal_min_kb` **64 → 13 KB** (ถ้า TLS จองตอนนั้นจะได้ `esp-aes: Failed to allocate memory` แบบ T218)

**สาเหตุ:** action `summary` อ่าน `antic_views.json` แล้วสร้าง `wake::View` ครบ 240 ตัวพร้อมเหตุผล (เฉลี่ย 244 ไบต์ รวม ~58 KB + overhead ของ malloc)
เป็น `std::string` ทีละก้อน ≤ 4 KB → อยู่ RAM ภายในทั้งหมด · `buildSummary` ต้องใช้เหตุผลทุกตัวของ SKIP เพื่อนับหมวด "ทำไมไม่แจ้ง" แต่พิมพ์เหตุผลจริงแค่ 6 ตัว

**แก้ (S3 + P4, `WakeLogic.h` ใช้ร่วมกับ host tests):**
- `skipCategories` แยกเป็น `addSkipReason` (นับทีละเหตุผล) + `sortSkipCats` · `buildSummary(..., const SkipCats* cats)` — ส่งผลนับมาแล้วไม่ต้องมีเหตุผลทุกตัว
- `newestFirst(views)` = ลำดับเดียวกับ `buildSummary` (นับตามลำดับนี้ หมวดที่คะแนนเท่ากันจึงเรียงเหมือนเดิม — test แรกพังเพราะนับตามลำดับไฟล์)
  · `summaryReasonIndexes(views, order)` = ตัวที่ต้องพิมพ์เหตุผล (แจ้งเตือนล่าสุด 5 + SKIP ล่าสุด 1)
- `MarketAnticipation.cpp`: สร้าง views **ไม่มีเหตุผล** (vector จองครั้งเดียว → PSRAM) + จำ `JsonObjectConst` ของแต่ละตัว → อ่านเหตุผลจาก JSON (PSRAM)
  ทีละตัวเพื่อนับ แล้วใส่เหตุผลกลับแค่ 6 ตัวที่พิมพ์

**ทดสอบ:** host test ใหม่ใน `wake_summary`: วิธีของบอร์ด (ตัดเหตุผล + นับเอง + ใส่กลับ 6 ตัว) ได้ข้อความ**ตรงทุกตัวอักษร**กับวิธีเดิม · host tests 4,582 ผ่าน ·
ES3C28P: `summary` ทั้งหมด / วันนี้+ทอง / 7 วัน+BTC → `internal_min_kb` คงที่ 54 KB (เดิมลด 51 KB) · ข้อความสรุปเหมือนของเฟิร์มแวร์เดิมทุกบรรทัด
(240 ครั้ง แจ้ง 104 ข้าม 136, หมวดและจำนวนเรียงเหมือนกัน) · P4: สรุป 240 = แจ้ง 51 + ข้าม 189, TP 22 SL 28 +4.29R ตรงกับ T218 ·
หลังบูตสตรีม TradingView ต่อไม่ได้ช่วงแรก ("connect failed: -1") ทั้งเฟิร์มแวร์เดิมและใหม่ — S3 อยู่บนฮอตสปอตมือถือ −68 dBm, P4 −80 dBm + DNS ล้ม
→ ต่อได้เองภายใน ~2 นาที ("TradingView connected in 1038 ms") ไม่เกี่ยวกับการแก้นี้

**บทเรียน:** ถ้าต้องสรุปข้อมูลข้อความจำนวนมากบน S3 ให้อ่านทีละตัวจาก JSON (PSRAM) แล้วเก็บแค่ผลนับ — อย่าแปลงทั้งชุดเป็น `std::string` ·
วัดผลด้วย `internal_min_kb` หลังรีบูต (ค่าต่ำสุดตั้งแต่บูต) ก่อน/หลังเรียก tool ผ่าน console `tool <name> <json>`

---

## T217: AI คาดการณ์บนบอร์ดไม่เห็นกรอบรายวัน และไม่รู้ว่าตัวเองเพิ่งโดน SL

**ที่มา (2026-11-18):** ผลวิเคราะห์ T216 + เทียบแอป → ผู้ใช้สั่ง "เพิ่ม 2 อย่าง": (1) D1 + สูง/ต่ำของเมื่อวาน/สัปดาห์ก่อน (2) สถิติ 30 วันของตัวเอง

**สาเหตุ:** prompt ของบอร์ดมีแค่ H4..M5 — ไม่มีอะไรบอกว่าราคาอยู่ก้นกรอบของวัน (SELL ส่วนล่างของกรอบชนะ 1/13) · ผลงานตัวเองมีแค่ 4 มุมมองล่าสุด
ซึ่งปลุกราว 25 ครั้ง/ชม. จึงเป็น SKIP เกือบหมด — AI ไม่เห็นว่า SELL เพิ่งชน SL ติดกัน (SELL ซ้ำใน 1 ชม.หลัง SL ชนะ 29 %) · แอปมีทั้งสองอย่าง

**แก้ (S3 + P4, wiki 11 ข้อ 10):**
- อ่านแท่ง `1D` 300 แท่งจาก TradingView (ช่องที่ 6 ของ `wantSymbol`; cache ถามใหม่เมื่อแท่งวันปิด — วันละครั้ง) → `[D1]` ในภาพตลาด + บรรทัดทิศ
- `wake::dayLevels` / `addToday` / `dayLine`: สูง/ต่ำวันนี้ + % ของกรอบ, PDH/PDL, PWH/PWL พร้อมระยะ ATR + "ราคาอยู่ใกล้ …" + แนวทางระวังขายก้นกรอบ/ซื้อยอดกรอบ · สตรีมสดเฝ้า 4 ระดับนี้
- `wake::recordLines`: สถิติ 24 ชม. (+ ชน SL ติดกันกี่ครั้ง) และ 30 วันจาก `antic_track.json` (ใหม่ — นับตอนปิดผล, เริ่มจาก views ที่มีอยู่) + บรรทัดของแอป "ถ้าช่วงนี้ชน SL บ่อย ให้ระวังมากขึ้น"
- บันทึกตรวจย้อน: `day`, D1 ใน `tfs`, `rec`; `nearestLevel` รู้จัก PDH…/D1

**ทดสอบ:** host tests 4,579 ผ่าน (`wake_day_levels` ใช้แท่งวันจริงของทอง 6–17 พ.ย.) · S3: เริ่ม `antic_track.json` จาก 96 ครั้ง (TP 41 / SL 55 / +0.72R),
อ่าน `1D=300` ผ่านสตรีม, ระดับในบันทึกตรงกับ TradingView (PDH 3901.37 PDL 3832.46 PWH 4148.71 PWL 3852.58, วันนี้ 3891.07/3836.96), prompt 15.2–15.7 KB

**บทเรียน:** หัวบรรทัดภาษาไทยใน `snprintf` บัฟเฟอร์ 160 ไบต์ถูกตัด ("+ = อ…") — เห็นจาก `scan` บนบอร์ด ไม่ใช่จาก test (test หาแค่ส่วนต้น) → ต่อ string แทน + test หาทั้งประโยค ·
D1 ของทองตอนนี้ "ขาขึ้น" จาก CHoCH เมื่อ 175 แท่งก่อน ทั้งที่ EMA เรียงลงและอยู่โซน 15 % — ป้ายทิศ swing ล้าหลังเหมือน TF อื่น (AI เห็น EMA/โซนประกอบ)
· การอ่านแบบเดิมหลังบูต (ก่อนสตรีมต่อ) timeout ครั้งหนึ่ง — ชุดแท่งเสร็จแยกกัน วัดซ้ำ 6.5–10.8 วิ ใต้เส้น 15 วิ

---

## T216: คาดการณ์ทองบน S3 ชน SL เยอะ — ตรวจย้อนเหตุผลไม่ได้

**อาการ (ผู้ใช้, 2026-11-17):** ตั้งคาดการณ์ล่วงหน้าทองคำ (OANDA:XAUUSD M15) บน S3 แล้ว "คาดการณ์ผิดเยอะ"

**ข้อมูล:** `antic_views.json` 12–17 พ.ย. — NOTIFY 94 ครั้ง **SELL ทั้งหมด** · ปิดแล้ว 92: TP 40 / SL 52 (43 %), RR เฉลี่ย 1.45 → รวม **+1.3R (เท่าทุน)**
· ผลที่บอร์ดตัดสินตรงกับแท่ง M15 จริง 91/92

**สาเหตุ (เทียบแท่งเทียนจาก TradingView):**
- ทองลง 4141 → 3852 (10–12 พ.ย.) แล้ว**วิ่งในกรอบ 3832–3923** (13–17 พ.ย.) — โครงสร้าง swing ยัง "ขาลง" ทั้ง H4/H1/M15 กติกาห้ามสวนเทรนด์จึงเหลือแต่ SELL
  (ทิศไม่ผิด: BUY ที่จังหวะเดียวกัน = −29R) แต่**จังหวะเข้าผิด**
- SELL ในสามส่วนล่างของกรอบ 24 ชม. ชนะ 1/13 · SELL ตอน M15 ปิดใต้ EMA50 (ลงมาแล้ว) 34 % −12R vs เหนือ EMA50 (เพิ่งเด้ง) 61 % +13.3R
- 35/41 ครั้งที่ AI อ้าง "แนวต้าน/OB" ราคาเข้าต่ำกว่าจุดสูง 2 ชม. เกิน 0.5 ATR (แนวเล็กๆ ของ M1/M5)
- เตือน SELL ซ้ำภายใน 1 ชม.หลังโดน SL: 42 ครั้ง ชนะ 29 % (−13.4R) · 81/91 เตือนตอนไม้ก่อนยังเปิด · SL ติดกันสูงสุด 13
- 26/52 ไม้ที่โดน SL เคยกำไร ≥ 0.5R ก่อน
- เทียบแอป: prompt ของแอปมี D1 + High/Low วันก่อน, สถิติ 30 วันของตัวเอง + "ถ้าช่วงนี้ชน SL บ่อยให้ระวัง", ปฏิทินข่าว — บอร์ดไม่มี (wiki 11 ตาราง "ต่างจากแอป")

**ทำแล้ว:** บอร์ดเก็บเหตุผลแค่ 1 ประโยค (300 ไบต์) — ตรวจไม่ได้ว่าแนวที่ AI อ้างคือราคาไหน → **บันทึกตรวจย้อน** `antic_audit/YYYY-MM-DD.jsonl`
(เหตุการณ์ที่ปลุก, ทุก TF: ทิศ/โซน/แนว/OB, แนวที่ SL/TP วางอยู่ — `wake::nearestLevel`, เหตุผลเต็ม) — ทดสอบบน S3: 2 การปลุกแรก (SKIP) ~2 KB/บรรทัด
· สคริปต์ PC: `esp32-test-shots/antic_why.py`, `antic_sim.py`, `antic_audit.py`

**ยังไม่ได้ทำ (รอผู้ใช้เลือก):** กติกาไม่ SELL ที่ก้นกรอบ / พักหลังโดน SL / เลื่อน SL มาที่ทุน · การจำลองย้อนหลังทำบนข้อมูล 5 วัน — แนวทาง ไม่ใช่ผลรับประกัน

---

## T215: ตัวหนังสือบนจอ 2.8" เล็กอ่านยาก + การ์ดสอนภาษาเป็นแค่ตัวหนังสือขาว

**อาการ (ผู้ใช้, 2026-11-17):** ตัวหนังสือบน S3 เล็กเกินจะมองชัด · หน้าบทเรียน (T214) มีแต่ตัวหนังสือขาวบนพื้นดำ ไม่มีไอคอน/กรอบสี

**สาเหตุ:** ฟอนต์ UI คือ TH Sarabun New 26 / 20 px — ฟอนต์ตระกูล "TH" มี x-height เล็กมากเทียบกับขนาด (20 px สูงแค่ 7 px, 26 px สูง 9 px) และเส้นบาง การ์ดบทเรียนใช้การ์ด Text ทั่วไป

**แก้:**
- ฟอนต์: TH SarabunPSK **Bold** 24 / 28 px (x-height 8 / 10 px, บรรทัด 26 / 31) + `--gamma 0.8` (ขอบ anti-alias เข้มขึ้น) — ไฟล์/ชื่อในโค้ดคงเดิม (`ThaiFont20/26`, `thai20()/thai26()`) LangExt เป็น Noto Sans Bold 15 / 18 (`gen_lang_fonts.py`) — ใช้ฟอนต์ที่มีในเครื่อง ไม่ต้องดาวน์โหลด (TH Sarabun New ไม่อยู่ในเครื่อง build แล้ว; ลิขสิทธิ์ SIPA เหมือนกัน)
- เลย์เอาต์ที่ตัวใหญ่ขึ้นชน: ระยะบรรทัดการ์ดข่าว/ข้อความ 21 → 25 px, รายละเอียดอากาศ 20 → 22 px, ช่องว่างป้าย-ค่าในรายการตั้งค่า 10 → 16 px, ชื่อการ์ดเมนูที่ถูกตัด ("ผู้ช่วย", "ระบบ", "MP3 • OBD", "คาดการณ์", "ตั้งเตือน")
- การ์ดบทเรียน: kind ใหม่ `CardData::Lesson` + `CardData::ls` วาดใน `src/ui/CardLesson.cpp` (4 แบบ: Word / Drill / Stats / Result) ไอคอนวาดเอง (ฟอนต์ไม่มีอีโมจิ) · `AgentLessons.cpp` ใช้ `#ifdef CARD_LESSON_VIEW` — P4 ไม่มีมาโครนี้ ยังเป็นการ์ดข้อความ (ไฟล์เดียวกันทั้งสองบอร์ด)
- ตัวญี่ปุ่น/จีน/เกาหลีเป็นบิตแมป 16 px — บนการ์ดบทเรียนขยาย `setTextSize(2)` (ยาวเกินใช้ 1.5) MultiFont ส่งต่อขนาดให้ฟอนต์ย่อยอยู่แล้ว

**บทเรียน:** ช่อง `badge[40]` ตัด "คำใหม่ • บันทึกแล้ว" (ไทย 3 ไบต์/ตัว = 53 ไบต์) → 64 · สคริปต์จับภาพ: JSON ในคำสั่ง console ต้องห่อด้วย `'...'` ไม่ใช่ `"..."` (shlex) · บอร์ดหลับ (ภาพ zzz) = drill ไม่เริ่ม — สั่ง `wake` ก่อน

---

## T214: สอนภาษา — 3.1 Flash ไม่ใส่ action / ไม่เรียก review, ลืมภาษาหลังรีบูต

**วันที่:** 2026-11-17 · **บอร์ด:** ES3C28P + ESP32-P4 · ผู้ใช้: "ออกแบบฟังก์ชันสอนภาษา เป็นเหมือนโปรแกรมฝึกภาษาต่างๆ สำหรับการเรียนรู้" → "เริ่มสร้างได้"
· รายละเอียด → [[11-Data-Tools-and-Cards]] (สอนภาษา)

**ที่ทำ:** `language_lesson` 🧰 (start / show / review / drill / listen / progress / stop) — โปรไฟล์ + คลังคำใน `agent/lang/<code>.json`,
drill เป็นโหมดที่ 3 ของ T212 (`LiveMode::Drill`: transcribe-live + `languageCodes` ของภาษาที่เรียน, Hybrid VAD เหมือนจดประชุม) — คะแนนคำนวณบนบอร์ด (`util/LessonMath.h`)
ไม่ให้ AI ตัดสินเอง · การ์ดแบบ `live` (แตะ = ส่งให้ agent แทนการปิด) + `CardScreen::replace()` (แทนที่ทันที ไม่เข้าคิว T210) ทั้งสองบอร์ด

**ปัญหาที่เจอบนบอร์ด → แก้**
- 3.1 Flash เรียก `use_tool language_lesson {"correct":true,"text":"食べる (taberu)"}` — **ไม่มี `action`** และใส่คำอ่านต่อท้าย → handler เดา action จาก argument; ตัด " (..." ก่อนค้นคลังคำ
- ถามสองคำในประโยคเดียวแล้ว**ไม่เรียก review เลย** (คลังคำไม่ถูกบันทึก) → ผลของ start / review มี `next_step` สั้นๆ ("ถามคำเดียว ... ต้องเรียก review ทุกครั้ง") → ครั้งถัดไปเรียกถูกทั้ง 2 คำ
- หลังรีบูต (session ใหม่) "ทบทวนคำศัพท์" → ผู้ช่วยถามว่าเรียนภาษาอะไร → บอร์ดจำภาษาล่าสุดใน `lang/current` (ไม่มีก็ใช้โปรไฟล์ที่เขียนล่าสุด) และคืนกติกาการสอนมากับคำสั่งแรกของบทเรียนที่ไม่ได้ `start`
- การ์ดตัดข้อความ: ช่อง `big` ของ S3 = 47 ไบต์ ("ยังไม่ได้วัดระดับ" 51 ไบต์ → "ยังไม่วัดระดับ") · บรรทัด subtitle ภาษาไทยชนแถบหัวการ์ด → ย้ายคำแนะนำไปไว้ในหัวการ์ด · หัวการ์ด P4 แคบกว่า ("ฝึกออกเสียง" → "ฝึกพูด")
- P4 ไม่มีฟอนต์ญี่ปุ่น/จีน/เกาหลี → การ์ดแสดงคำอ่าน (romaji / pinyin) แทน, ข้อความที่ถอดได้แสดง "(ได้ยินแล้ว)"

**บอร์ดรีบูตเอง 1 ครั้ง (S3, ยังไม่รู้สาเหตุ):** `Guru Meditation ... Core 0 panic'ed (StoreProhibited)` ราว 20 วิ หลังแฟลช ตอนสั่ง `ask` ครั้งแรก — ก่อนโค้ดบทเรียนทำงาน (ไม่มี log `[Lesson]`)
- อ่าน core dump จาก flash (`esptool read-flash 0xFF0000 0x10000` + `esp_coredump` ไม่มี GDB → อ่าน note ESP_EXTRA_INFO เอง): task **`tiT` (lwIP)**, EXCVADDR 0x00060123,
  EPC1 = `esp_psram_check_ptr_addr` (ใน free) → ตัวชี้เสีย / heap เสียจากที่อื่น ไม่ใช่โค้ดบทเรียน
- รีบูตแล้วสั่งเหมือนเดิม 2 รอบไม่เกิดอีก · T212 ก็เคยเจอ Guru Meditation หลังแฟลช 1 ครั้ง (Cache error) → ถ้าเจออีกให้อ่าน core dump แบบเดียวกัน

**ผล:** host tests 4,535 checks ผ่าน (+ `lesson_schedule_score_and_tool`) · คำประกาศ S3 18,032 ไบต์ · S3 5,030,688 ไบต์, P4 6,379,040 ไบต์ ·
`ask` ครบวงจร: เริ่ม → ทบทวน 2 คำ (review ถูกทั้งคู่) → ฝึกออกเสียง 3 ประโยค (`live heard`: こんにちは 100%, ありがと 89% ขาด う, すいません 80% ขาด み) →
ผู้ช่วยบอกเฉลี่ย 90% แล้วสอน "す-み-ま-せ-ん" ทีละพยางค์ · **ยังไม่ได้ทดสอบ:** พูดจริง, ภาษาอื่นนอกจากญี่ปุ่น · ลบโปรไฟล์ทดสอบออกจากทั้งสองบอร์ดแล้ว

## T213: จอแสดงญี่ปุ่น / จีน / เกาหลีไม่ได้ — ฟอนต์เต็มชุดสามภาษาเหลือ flash 20 KB

**วันที่:** 2026-11-17 · **บอร์ด:** ES3C28P (ES3C35P ใช้ซอร์สเดียวกัน) · ผู้ใช้: "ทดสอบการใช้ฟอนต์ภาษาต่างๆก่อน ว่ารองรับได้กี่ภาษา กับพื้นที่ที่เหลืออยู่" →
"บน s3 ฉันอยากได้ 3 ภาษา จีน ญี่ปุ่น เกาหลี" (เตรียมไว้สำหรับฟังก์ชันสอนภาษา) · รายละเอียด → [[06-Avatar-and-Thai-UI]]

**อาการ / ข้อจำกัด**
- จอมีแค่ฟอนต์ไทย + ASCII (VLW): ซับของ `live_translate` ภาษาญี่ปุ่น/จีน/เกาหลี และตัวมีเครื่องหมาย (é ö ñ ỏ) เป็นช่องว่าง
- ที่ว่างใน app partition 788 KB · VLW (8 บิต/พิกเซล ไม่บีบ) ใช้ ~260 ไบต์/ตัวที่ 16 px: คันจิ 2,965 ตัว = 753 KB, จีน 3,771 ตัว = 1.0 MB, ฮันกึล 2,401 ตัว = 615 KB → ไม่พอแม้ภาษาเดียว
- ฟอนต์ 1 บิตที่มากับ LovyanGFX: `lgfxJapanGothic_16` 159 KB, `efontCN_16` 318 KB, `efontKR_16` 324 KB — สามตัวที่ 16 px เกินที่ว่าง;
  ลดจีน/เกาหลีเป็น 14 px (262 + 266 KB) ใส่ได้แต่ **เหลือ 20 KB** (build + แฟลชจริง: image 5,222,736 จาก 5,242,880)

**ที่ทำ**
- `efontCN_16` มี 7,428 ตัว (GB 2312 สองระดับ + อื่นๆ), `efontKR_16` มี 8,194 ตัว (เกินครึ่งเป็นฮันจา) → **ตัดย่อ**เหลือ GB 2312 ระดับ 1 (3,873 ตัวรวมเครื่องหมาย)
  และฮันกึล 2,350 + จาโม (2,561 ตัว): 318 → 168.5 KB, 324 → 90.9 KB ที่ **16 px** เท่าเดิม · `tools/gen_lang_fonts.py` คัดลอก glyph record ของฟอนต์ U8g2 ทีละตัว
  แล้วสร้างตารางค้นหา Unicode ใหม่ — ไม่ต้องเขียนตัววาดใหม่ (`lgfx::U8g2font` เดิม)
- ตัวมีเครื่องหมาย / เวียดนาม / ซีริลลิก: Noto Sans → VLW สองขนาด (16 / 13 px) ให้ x-height เท่าฟอนต์ไทย 26 / 20 — ขนาดเดียว (16) วางข้างตัว ASCII ของ Sarabun 20 แล้วตัวโตกว่าเห็นชัด
- `MultiFont` (IFont): เลือกฟอนต์ทีละ glyph + เลื่อน y ให้เส้นฐานตรงกัน → ใส่แทนที่ `gUi.thai26()` / `thai20()` ที่เดียว ทุกหน้าจอได้ทุกชุดอักษร
  (3 จุดที่ cast เป็น `VLWfont` เพื่อวัดความกว้างตอนตัดบรรทัด เปลี่ยนเป็น `IFont`)

**ข้อผิดพลาดระหว่างทำ**
- ตัวอ่านอาร์เรย์ C ของฟอนต์ขาดไบต์สุดท้าย: record ปิดท้าย (รหัส 0 สองไบต์) ใช้ NUL ที่ string literal เติมให้เองเป็นไบต์ที่สอง — ต้องเติมให้ครบขนาดที่ประกาศ
- `NotoSans-Regular.ttf` บน PC ที่ build เป็น v1.04 (2012) สัญญา **Apache 2.0** ไม่ใช่ SIL OFL อย่างรุ่นปัจจุบัน — อ่านจากตาราง `name` ของไฟล์ ไม่เดาจากชื่อฟอนต์

**ผล (ภาพหน้าจอจากบอร์ด):** ซับญี่ปุ่น / จีน / เกาหลี / ฝรั่งเศส / สเปน / เยอรมัน / เวียดนาม / รัสเซีย และการ์ดคำศัพท์ที่ผสมทุกภาษากับไทย แสดงถูกและตัดบรรทัดถูก ·
ตัวที่ไม่มีในฟอนต์ใดเลย (㐀, อาหรับ, ฮินดี, กรีก) เป็นกล่องเปล่า บอร์ดไม่ค้าง (จำ 48 ตัวล่าสุดที่หาไม่เจอ ไม่ค้นซ้ำทุกเฟรม) ·
image ES3C28P 4,989,520 ไบต์ (เหลือ 253 KB), ES3C35P 4,990,768 · host tests 4,482 checks ผ่าน
- **env `esp32s3-ble` ใส่ไม่พอ:** `firmware.bin` 5,245,568 ไบต์ เกินพาร์ทิชัน 2,688 ไบต์ ทั้งที่ pio รายงาน "Flash 98.1% (5,145,131)" — pio ไม่นับ `.eh_frame`
  (เหมือน P4) → env นั้นตั้ง `-DUI_LANG_FONTS=0` (ไทย + ASCII เหมือนเดิม)
- **ยังไม่ได้ทดสอบ:** ซับจากโหมดล่ามด้วยเสียงพูดจริง

## T212: ล่าม + จดประชุม — Gemini 3.5 Live Translate / Transcribe Live เรียก tool ไม่ได้

**วันที่:** 2026-11-16 · **บอร์ด:** ES3C28P + ESP32-P4 · ผู้ใช้: "tool ที่ใช้ประโยชน์จาก โมเดล Gemini 3.5 Transcribe Live / Gemini 3.5 Live Translate"
· รายละเอียด → [[11-Data-Tools-and-Cards]] (โหมดล่าม / จดประชุม)

| อาการ / ข้อจำกัด | สาเหตุ | ทางแก้ |
|---|---|---|
| ใส่เป็น tool ใน session ผู้ช่วยไม่ได้ | `gemini-3.5-live-translate-preview` รับแค่เสียง → เสียงแปล + transcript ทั้งสองฝั่ง (ไม่มี tool), `gemini-3.5-transcribe-live` ออกเป็น TEXT อย่างเดียว (interim + final, 10 นาที/session) | tool ใน 🧰 ตั้ง "โหมด" → หลังคำตอบจบ บอร์ด `restart()` session เป็นโมเดลนั้น (`buildSetup` → `buildLiveSetup`) · ออกแล้ว restart กลับเป็นผู้ช่วย ด้วย resumption handle เดิม (handle ไม่ถูกทับระหว่างโหมด) + แจ้งผลผ่าน announce |
| ไมค์ถูกตัดตอนลำโพงพูด (half duplex) | ล่ามต้องฟังอีกฝั่งระหว่างพูดคำแปล | ในโหมด: ไมค์ส่งตลอด ข้าม VAD / คำปลุก / พูดแทรก · ล่ามเปิดไมค์ขณะพูดเฉพาะเมื่อมี DAC loopback (ตัดเสียงสะท้อน) · `echoTargetLanguage: false` = เสียงที่เป็นภาษาปลายทางอยู่แล้วโมเดลเงียบ |
| ถอดเสียงช้ากว่าจะได้ final | รอ silence timeout ของเซิร์ฟเวอร์ | Hybrid VAD: เงียบ 700 ms หลังมีเสียงพูด → `audioStreamEnd` ทันที (เฉพาะจดประชุม) |
| session ถอดเสียงตัดที่ 10 นาที | ข้อจำกัดของโมเดล | ต่อใหม่ทุก 8 นาทีตอนเว้นวรรค (interim ที่ค้างเก็บลงไฟล์ก่อน) |
| ประกาศ / แจ้งเตือนส่งเข้าโมเดลแปล | `deliverAnnouncements` ส่ง clientContent เมื่อ session พร้อม | งดส่งระหว่างโหมด (รอกลับเป็นผู้ช่วย) · nudge / รายงานคำตอบ / ตัดสินใจ fallback ของผู้ช่วยข้ามทั้งหมด |
| จดประชุมที่ไม่มีเสียงพูดทิ้งไฟล์ว่าง | สร้างไฟล์ตอนเริ่ม | ลบตอนจบถ้า 0 ตัวอักษร · `list` ลบไฟล์ที่มีแค่หัว |
| P4 (3.8 Live) ตอบ "พร้อมเป็นล่ามแล้ว" โดยไม่เรียก tool | บทสนทนาก่อนหน้ามี "ออกจากโหมดล่ามแล้ว" ซ้ำหลายรอบ โมเดลเลียนแบบ | prompt: "เรียก use_tool live_translate ทุกครั้ง (คุณแปลเองไม่ได้ … ห้ามตอบว่าพร้อมแล้วโดยไม่เรียก)" → เรียก 2/2 (อังกฤษ, "เพื่อนชาวจีน" → zh) · S3 (3.1 Flash) เดิมแปลเองทีละประโยค → เรียกถูกหลังเพิ่ม hint |

- หยุด: ล่าม = "หยุดแปล" / เงียบ 3 นาที / console `live stop`; แตะจอ = สลับทิศ (`live swap`) · จดประชุม = "จบการประชุม" / "หยุดจด" / แตะจอ / เงียบ 15 นาที / 3 ชม. (`util/LiveLang.h`: วลีเทียบแบบตัดช่องว่าง เพราะ transcript แยกคำไทย)
- พักเครื่องระหว่างโหมด = ออกจากโหมดก่อน · โมเดลไม่ยอมเปิด (close / 2 ครั้ง) = กลับผู้ช่วยพร้อมบอกเหตุผล
- ทดสอบบนบอร์ด: setup ทั้งสองโมเดลผ่าน (248 / 168-212 ไบต์), swap, stop → ผู้ช่วยพูด "ออกจากโหมดล่ามแล้ว", `ask` → AI เรียก tool เอง ทั้ง ES3C28P + P4 · **ยังไม่ได้ทดสอบด้วยเสียงพูดจริง** (คุณภาพแปล, เสียงสะท้อนระหว่างแปล, ซับ interim บนจอ)
- ระหว่างทดสอบ ES3C28P เคยขึ้น `Guru Meditation (Cache error)` 1 ครั้งหลังแฟลช — รีบูตซ้ำ 2 ครั้ง (2.5 นาที) ไม่เกิดอีก ยังไม่ทราบสาเหตุ (log ไม่มี backtrace)

---

## T211: tool การเงินจากแอปมือถือ — งบหุ้นไทยเป็น USD, S3 ขาด tool ของ P4

**วันที่:** 2026-11-16 · **บอร์ด:** ES3C28P + ESP32-P4 · ผู้ใช้: "เพิ่ม tool การเงิน การลงทุนเพิ่มเติม โดยการตรวจสอบ จาก tool ใน app มือถือ"
(ไม่เอา: trading_smc_flow, trading_backtest / mix_config, คลัง Quantpedia strategy_*, แปลวิทยุสด)

| อาการ | สาเหตุ | ทางแก้ |
|---|---|---|
| fundamentals มีแค่ P/E P/BV ปันผล มูลค่าตลาด | ดึง 6 field | 40+ field (TradingView scanner เดียวกับแอป): หนี้รวม / สุทธิ, เงินสด, current ratio, margin, ROE/ROA/ROIC, EPS growth, ราคาเป้า + upside, นักวิเคราะห์, free float, beta, 52W · การ์ด 8 ค่า |
| หุ้นไทย: EPS 0.15, ราคาเป้า 1.32 ทั้งที่ราคา 38.7 บาท | field เงินของงบเป็น `fundamental_currency_code` = USD แม้หุ้น SET | แปลงเป็นสกุลของราคาด้วย FX_IDC:USDTHB (สำรอง: ราคา × จำนวนหุ้น / มูลค่าตลาด) → PTT ราคาเป้า 44.6 บาท (+15 %) มูลค่าตลาด 1.07T บาท |
| S3 ไม่มี tool ที่ P4 ได้ใน T160 / T151 | port ไว้แค่ P4 | S3: combined, scan squeeze / breakout, view patterns, `market_signals` + `day_trade` ใน 🧰, `set_reminder` ai_task · `day_trade` บน S3 ใช้การ์ดตาราง (ไม่มีการ์ด Trade) |
| สแกน squeeze คริปโตได้ USDC/USDT, USD1 อันดับแรก | stablecoin แบนด์แคบสุดเสมอ | ตัด base stablecoin / fiat แบบ `STABLE_OR_FIAT_BASES` ของแอป (ทั้งสองบอร์ด) |
| (ไม่ต้องทำ) อนุพันธ์คริปโต | มีครบแล้ว (retail vs top trader, taker, สัญญาณ squeeze) | — |

- ขนาดคำประกาศ S3 17,397 → 17,741 ไบต์ (รวม T212) ยังต่ำกว่าก่อนมี 🧰 (18,074) · S3 image 4.43 MB / 5.24 MB · P4 6.34 MB / 6.55 MB
- ทดสอบ: PTT / AAPL / KBANK fundamentals + combined, squeeze, patterns (BTC 4h), day_trade backtest BTC, market_signals stats บน S3 · fundamentals บน P4 · `ask` "วิเคราะห์ปัจจัยพื้นฐานหุ้น PTT" บน S3

---

## T210: หลาย tool ในคำสั่งเดียว — จอแสดงแต่ผลของคำสั่งสุดท้าย ไม่ตรงกับที่พูด

**วันที่:** 2026-11-16 · **บอร์ด:** ES3C28P + ESP32-P4 · ผู้ใช้: "ai จะแสดงผล ต่างๆ ออกมารวดเดียว ก่อนจะพูดแต่ละอย่าง … สิ่งที่จะแสดงคือ ผลของคำสั่งสุดท้าย เท่านั้น"
· รายละเอียด → [[11-Data-Tools-and-Cards]] (สถาปัตยกรรม)

| ต้นเหตุ | บอร์ด | แก้ |
|---|---|---|
| `gCard.show()` มีช่องเดียว — ผลที่มาทีหลังทับใบก่อน ก่อน AI เริ่มพูด | S3 | คิว 3 ใบ (มาภายใน 15 วิ = คำตอบเดียวกัน) + `hearSpeech()` เลือกใบที่ถูกพูดถึง (พอร์ตกติกา T149 ของ P4) |
| คิว T149 รับเฉพาะตอน `_showing` (ตั้งใน UI task) — ผล 3 อย่างใน 0.1 วิ (`[Card] show` 3 ครั้ง ไม่มี `queued`) ทับ `_next` · `activate()` ล้างคิว | P4 | เข้าคิวเมื่อ `_pending` ด้วย · ล้างคิวใน `show()` ตอนเริ่มฉากใหม่แทน |
| ข้อความ AI ขึ้นจอตอนที่มาถึง — 3.8 Live ส่ง transcript ทั้งคำตอบ 24 วิมาใน 1.4 วิแรก (`trace on`) → P4 การ์ดกระโดดไปข่าว 7 วิหลังเริ่มพูด (เสียงยาว 36 วิ) | ทั้งคู่ | `SpeechPacer`: วางคำตามสัดส่วนตัวอักษร × ไบต์เสียงต่อตัวอักษร (วัดตอน `generationComplete`) ปล่อยเมื่อลำโพงเล่นถึง — ลองแบบ "ตำแหน่งตอนมาถึง" ก่อน ใช้ไม่ได้กับ 3.8 |
| "ให้ลด**ราคา**น้ำมัน" ในข่าวดึงการ์ดทองกลับ · "ฝนตกหนัก" ในข่าวดึงการ์ดอากาศกลับ | ทั้งคู่ | ตัด "ราคา" ออกจากคำของการ์ดราคา · การ์ดที่ถูกพูดถึงแล้วตอนอยู่หน้า ไม่ถูกดึงกลับ (จำทันทีที่ถูกพูดถึง — บัฟเฟอร์คำเก็บแค่คำใหม่) |

**ทดสอบ:** host test `speech_pacer_follows_playback` · บอร์ดจริง `ask` ทอง + อากาศ + ข่าว พร้อม `trace on` (log `[Say]`): ทั้งสองบอร์ดเปลี่ยนการ์ดตรงคำว่า "อากาศ" / "ข่าว"
ไม่เด้งกลับ · **ยังไม่ได้ทดสอบ:** สั่งด้วยเสียงจริง, ถูกพูดแทรกกลางคำตอบ · ข้อจำกัด: S3 (3.1 Flash) ข้อความท้ายคำตอบยาวมาหลังเสียง → ขึ้นรวดเดียวตอนท้าย

---

## T209: เพิ่ม tool ไม่ได้อีกแล้ว — คำประกาศ tool กินงบโทเคนทุกเทิร์น → กล่องเครื่องมือ `use_tool`

**วันที่:** 2026-11-16 · **บอร์ด:** ES3C28P (COM3) + ESP32-P4 (COM5) · รายละเอียด → [[09-Assistant-Profiles-and-Tools]]

**ปัญหา:** คำประกาศ tool ถูกคิดโทเคนซ้ำทุกเทิร์น · S3 46 ตัว = 18,074 ไบต์ JSON (เพดาน host test 18,100) · setup ~8k โทเคน ใกล้
`AGENT_CTX_TARGET_TOKENS 10000` (เพิ่มอีกจะกลับไปเป็นอาการ T111: บีบ context จนคำถามล่าสุดหาย) · ~160 ไบต์/ตัว เป็นโครง JSON (`"type":"STRING"`, `"properties"` ...)

**แก้:** `box()` แทน `declare()` สำหรับ tool ที่ใช้ไม่บ่อย → 1 บรรทัดในคำอธิบายของ `use_tool` (สร้างจากตาราง `Param` เดิม) · บอร์ดแกะ `use_tool`
แล้วส่งต่อแบบเรียกตรง ตอบกลับในชื่อ `use_tool` · 8 ตัว (S3) / 7 ตัว (P4) · 18,074 → **16,471 ไบต์** (−1,603)

| เจอระหว่างทำ | ต้นเหตุ | แก้ |
|---|---|---|
| ฉบับแรกประหยัดแค่ ~900 ไบต์ | บรรทัดในกล่องใส่คำอธิบายพารามิเตอร์ครบ (configure_assistant 7 ตัว) | รายการตัดคำอธิบายพารามิเตอร์ ส่งเป็น `usage` เฉพาะตอนเรียกผิด → −1,603 |
| "พอร์ต 1000$ เสี่ยง 1% ทอง 3860 สต็อป 3850" → AI ตอบ **1 lot** (ที่ถูก 0.01) | AI ส่ง `symbol: "ทองคำ"` (คำอธิบาย "e.g. XAUUSD" ไม่อยู่ในกล่อง) → `position_size` ไม่รู้จักชื่อไทย ใช้ contract 1 | `runPositionSize` (S3 + P4) รู้จัก "ทอง…" = 100 oz, "เงิน" / "โลหะเงิน" = 5000 · ทดสอบซ้ำ: S3 + P4 ตอบ 0.01 lot |
| P4 (3.8 Live) ครั้งแรก `args` ไม่ใช่ JSON → error → ถามซ้ำ 1 รอบถึงได้คำตอบ | โมเดลไม่ได้ส่ง JSON string ตามที่ประกาศ | `unbox` อ่าน `{'a': 1}` และ `key=value, key: value` ได้ด้วย · log args ดิบเมื่อแกะไม่ได้ |
| P4 (3.8 Live) "ราคาทอง + เวลาลอนดอน + 5 ไมล์" → เรียก `get_world_time` / `convert_units` **ตรงด้วยชื่อ** (ไม่ผ่าน `use_tool`) บอร์ดทำให้ แต่คำตอบพูดแค่ราคาทอง | โมเดลเห็นชื่อ tool ในรายการ | คำอธิบายกล่อง: "callable ONLY as use_tool(name, args) - never by their own name" (+29 ไบต์) · รอบถัดไปเรียกผ่านกล่อง ตอบครบ · S3 ตอบครบ 3 เรื่องตั้งแต่แรก |
| ทดสอบ `configure_assistant` ผ่านกล่องบน P4 → สีตาเปลี่ยนเป็นเขียวจริง | tool เปลี่ยนการตั้งค่า (ไม่มีค่าเดิมบันทึกไว้) | ต่อไปทดสอบ tool ที่เปลี่ยนค่าด้วย `tool ...` ที่คืนค่าได้ หรือจดค่าเดิมก่อน |
| แท็บ 🧰 ของ Studio / `background_task` ของ P4 จะไม่เห็น tool ในกล่อง | อ่านจาก `addDeclarations` | `expandBox = true` (ประกาศเต็ม + `"boxed": true`; P4 ลบ field นี้ก่อนส่งให้โมเดลข้อความ — API ไม่รู้จัก) |

**ทดสอบ:** host tests 4,396 checks ผ่าน (+ `toolbox_use_tool`) · บอร์ดจริง: S3 (gemini-3.1-flash-live) 7 คำถาม / P4 (gemini-3.8-live) 5 คำถาม
เรียกผ่านกล่องถูกทุกครั้ง ไม่พูดชื่อ tool ออกเสียง · console `tool use_tool {...}` ทั้งสองบอร์ด ·
**ผู้ใช้ทดสอบด้วยเสียงบน S3:** สั่ง 3 tool ในประโยคเดียว ตอบถูกทั้ง 3 อย่าง · **ยังไม่ได้ทดสอบ:** เสียงจริงบน P4, `configure_device`, `control_led` ผ่าน AI

---

## T206: CORE-11 รีวิวเทียบ xiaozhi-esp32 — เทียบโปรเจคคนอื่นให้ถูกต้องและยุติธรรม

**วันที่:** 2026-11-15 · **งาน:** คลิป CORE-11 ([[23-Video-Series-Plan]])

| อาการ | ต้นเหตุ | แก้ |
|---|---|---|
| ข้อมูลของ xiaozhi อาจผิด/ล้าสมัย ถ้าเขียนจากความจำ | โปรเจคเขาเปลี่ยนเร็ว (ดาว บอร์ด เวอร์ชัน IDF) | อ่านหน้า GitHub ของเขาวันที่ทำคลิป ใช้เฉพาะที่เขาเขียน · ใส่วันที่ไว้บนจอ ("ข้อมูล xiaozhi จากหน้า GitHub · 15 พ.ย. 2026") · ส่วน 4 ของ CORE-11.txt บอกที่มาทุกข้อ |
| คลิปเทียบเสี่ยงดูเป็นการอวยของตัวเอง | — | ฉากจุดเด่นของ xiaozhi แยกเต็มฉาก + แถว "จำว่าใครพูด: ของเรายังไม่มี" (grep ยืนยันไม่มี speaker ID ในโค้ด) + ปิดด้วย "ไม่มีตัวไหนดีกว่าทุกด้าน" |
| motion graphic วงจร (CORE-11-flow) ฉบับแรกวาด tool call ฝั่งเราฝั่งเดียว (ไม่ยุติธรรม: xiaozhi ก็มี MCP cloud) และอาจทำให้เข้าใจว่าใครเร็วกว่า | คุยธรรมดา: xiaozhi 4 ขา เรา 2 ขา · ถามข้อมูลสด: เรา 6 ขา (ย้อนมาบอร์ดดึงเน็ตเอง) xiaozhi ทำบน cloud — ไม่มีตัวเลขหน่วงที่วัดจริง | v2 (ผู้ใช้เลือก): กรอบ "มีตัวกลาง / ไม่มีตัวกลาง" ซึ่งเป็นข้อเท็จจริงด้านโครงสร้าง · ตัด pipeline และ tool loop · ทั้งสองฝั่งเริ่ม/จบพร้อมกัน + ป้าย "ภาพแสดงเส้นทาง ไม่ใช่ความเร็ว" |
| บทฉาก 1 ที่ผู้ใช้เขียน: "ทั้งคู่ Open-source", "xiaozhi ผู้ร่วมพัฒนากว่า 200 คน", "xiaozhi พูดไทยไม่ค่อยชัด" | โค้ดของเราไม่อยู่บน GitHub ตั้งแต่ T178 · GitHub API นับได้ 174 บัญชี (179 รวม anonymous) · ภาษาไทยของ xiaozhi ยังไม่ได้ทดสอบ | ใช้ "ใช้ได้ฟรี · MIT" เป็นจุดเหมือน, "โอเพนซอร์ส" เฉพาะ xiaozhi, "170+", "โมเดลจีนเป็นค่าเริ่ม เน้นจีน-อังกฤษ" — แจ้งผู้ใช้แล้ว แก้ได้บรรทัดเดียวถ้าเปิดโค้ดอีกครั้ง |
| ฉาก 3 ต้องเทียบความจำอย่างแน่ชัด | README/หน้าแรก xiaozhi.me ไม่พูดถึงความจำ · บทความชุมชนพูดถึง server ตั้งเอง (mem0ai / mem_local_short) หรือรุ่นดัดแปลง (小智Pro + MemOS) | ใช้เอกสารทางการของ xiaozhi.me (หน้าบอร์ด Xmini-C3: ระยะสั้น 1,000 ตัวอักษร สรุปอัตโนมัติ เกินแล้วเขียนทับ ระยะยาวรอปรับปรุง) + ป้าย "ไม่ระบุวันที่" ใต้จอ · ของเราอ้าง wiki 08 / `src/memory/` |
| ไอคอนธงชาติ (🇨🇳 🇹🇭) แสดงเป็นตัวอักษร "CN" / "TH" ใน render | ฟอนต์อีโมจิของ Windows ไม่มีธงชาติ | ใช้ไอคอนอื่น (🧠 💬) |
| `list` ที่มี `vo` ระดับฉากเป็น string ทำ `layout()` พัง (`forEach is not a function`) | `Common.vo` ต้องเป็น array | ใส่เป็น `[ "…" ]` |

---

## T208: ไม่มีเสียงหลังแฟลชกลับจาก XiaoZhi — ES8311 ค้าง DAC mute

**วันที่:** 2026-11-16 · **บอร์ด:** ES3C28P หลังแฟลช v4.9.10 (factory) ทับ XiaoZhi 2.6.0

**อาการ:** ไม่มีเสียงเลย — ทั้งเสียง AI และเพลง MP3 · log บูตปกติ (`chip id 0x83`, echo reference on, `codec ok`) ไมค์ได้ยินปกติ

**ตรวจ:** `radiotone 1000 3000 16000` + `audio`: echo reference (R, DAC loopback ดิจิทัล) = 0.109 → codec ส่งเสียงออก · ไมค์ (L) 0.0007 → ลำโพงเงียบ ·
`regs`: **`31:60`** = บิต DAC mute ทั้งสอง (DSM + DEM) · เฟิร์มแวร์เราไม่เคยเขียน REG31 (`setMute()` ไม่มีใครเรียก) · ไม่มีแบต (`bat`: present 0)

**สาเหตุ:** XiaoZhi ปิด DAC เมื่อว่าง ("Set output enable to false") ด้วยการ mute REG31 · soft reset ของเรา (REG00 = 0x1F) ไม่ล้าง REG31 และรีเซ็ต/แฟลช
ไม่ได้ตัดไฟ codec → init ของเราที่อาศัยค่าเริ่มต้นตอนจ่ายไฟ เริ่มทำงานโดยลำโพงถูก mute

**ยืนยัน:** `reg 31 00` แล้วเล่น tone → ไมค์ได้ยิน 0.18 (เสียงกลับมา, ชั่วคราวจนรีบูต)

**แก้:** `ES8311::begin()` (ทุกบอร์ดที่มี ES8311: S3 / ES3C35P / P4 / C3 + s3-mini) เขียนเองทุกครั้ง: REG0B = 00, REG0C = 00, REG10 = 1F, REG11 = 7F (ค่าจากบอร์ดที่ทำงานอยู่)
และ **REG31 = 00 (ไม่ mute)** · **ทดสอบบน ES3C28P:** `reg 31 60` (สภาพแบบ XiaoZhi) → `reboot` (ไม่ตัดไฟ codec) → บูตแล้ว `reg 31` = 00,
tone ไมค์ได้ยิน 0.18 · ระหว่างรอเฟิร์มแวร์ใหม่: ถอดสาย USB (และแบต ถ้ามี) แล้วเสียบใหม่ = codec กลับค่าเริ่มต้น

---

## T207: แอปแฟลชบนมือถือเชื่อมต่อ-หลุดวนไปกับบอร์ดที่รัน XiaoZhi

**วันที่:** 2026-11-16 · **บอร์ด:** ES3C28P ที่ผู้ใช้แฟลช XiaoZhi 2.6.0 (build บนเว็บ xiaozhi.me, บอร์ด `freenove-esp32s3-display-2.8-lcd` — ขาตรงกับ ES3C28P ทุกขา)

**อาการ:** ESP32-AI Flasher (Android) ขึ้น "เชื่อมต่อ" แล้ว "หลุด" สลับไปเรื่อยๆ — บอร์ดอื่น (เฟิร์มแวร์เรา) ปกติ

**ตรวจ (ไม่แฟลช):** บน PC บอร์ด XiaoZhi ไม่รีบูตเลย (ฟัง 25 นาที) · โค้ดเชื่อมต่อของแอปไม่แตะ DTR/RTS และไม่เปลี่ยนตั้งแต่ v4.9.7
(การเพิ่ม ES3C35P ไม่เกี่ยว) · ส่ง `config` ไปที่บอร์ด → **เขียนไม่ออกเลย (timeout 2 วิ)**: XiaoZhi ไม่อ่าน USB console

**สาเหตุ:** แอปถือว่าเขียนไม่ออก = สายหลุด → ปิด link → ต่อใหม่อัตโนมัติ → ส่ง `config` อีก → วน · Studio แย่กว่า: ไม่มี write timeout → ค้าง

**วิธีแก้:** แยก "บอร์ดไม่อ่านคำสั่ง" (ยังอยู่บน USB) ออกจาก "สายหลุด" ทั้ง 3 แอป — ค้างการเชื่อมต่อ ไม่ส่งต่อ แจ้งครั้งเดียว ลองใหม่ทุก 30 วิ
(รายละเอียด [[17-Mobile-Flasher]]) · Flasher Windows / Android 2.1.2 (release v4.9.10) · ทดสอบ Studio link กับบอร์ด XiaoZhi จริง: ค้าง 2 วิครั้งเดียว ไม่หลุด

**ทางแก้ทันทีสำหรับแอปเก่า:** กด BOOT ค้าง แตะ RESET ปล่อย BOOT (โหมดดาวน์โหลด: ROM อ่าน USB) แล้วแฟลชที่แท็บแฟลช

**สำรองก่อนแฟลช XiaoZhi:** flash ES3C28P ทั้ง 16 MB (fw 4.9.8) ใน `E:/APP-JARVIS/esp32-test-shots/backups/` (นอก repo)

---

## T205: เฟิร์มแวร์ ES3C28P (2.8") ใช้กับบอร์ด ES3C35P (3.5") ไม่ได้ — เพิ่ม build es3c35p

**วันที่:** 2026-11-15 · **บอร์ด:** LCDWIKI ES3C35P (ESP32-S3-N16R8, 3.5" 320×480)

**อาการ:** ผู้ใช้มีบอร์ด ESP32-S3 จอ 3.5" — เฟิร์มแวร์ ES3C28P ใช้ไม่ได้

**สาเหตุ:** คนละฮาร์ดแวร์แม้ชิปเดียวกัน — จอ ST77922 แบบ QSPI (ไม่ใช่ ILI9341 SPI), ทัช ST77922 ในตัวที่ I2C 0x55 (ไม่ใช่ FT6336 0x38),
ขา I2C / I2S / SD / ไฟจอ / RGB / แบต ต่างกันหมด (ตาราง: [[25-ES3C35P-3.5inch]])

**วิธีแก้:** build env `es3c35p` (`-DBOARD_ES3C35P`) ในโปรเจคหลัก — `include/pins_config.h` แยกชุดขา, `LGFX_ES3C35P.hpp`
(`Panel_ST77922` = `Panel_ST77916` + init table, MIT), `TouchST77922.h`, `UiManager::present()` หมุน + ขยายภาพเอง (จอสลับแกนไม่ได้),
`OTA_ASSET_VARIANT "-es3c35p"`, `DeviceConfig` ขาว่าง 45 / 46 / 43 / 44, `make_release` / `publish_release` / Studio / Flasher (C# 2.1.1, Android 2.1.1)

**ข้อควรระวังที่เจอระหว่างทำ:**
- LovyanGFX: `Panel_ST77916::getInitCommands()` ไม่ virtual → override `init()` ทั้งก้อน · `setInvert()` ไม่สน `cfg.invert` → XOR เอง
- driver ST77922 ของ Espressif มี init ของจอ 532 คอลัมน์ ไม่ใช่จอนี้ · ผู้ผลิตใช้ 80 MHz แต่ LovyanGFX ข้อมูลเพี้ยน → 60 MHz
- ขา I2C ของ ES3C35P (38/39) บน ES3C28P เป็นสาย SD — วัดจริง 38=0 39=1 จึงแยกบอร์ดด้วย pull-up ได้ไม่ชนกัน

**ยังไม่ได้ทดสอบบนบอร์ดจริง** — รายการตรวจใน [[25-ES3C35P-3.5inch#สถานะ (2026-11-15)]]

---

## T204: งานดึงข้อมูล (web tool) ค้าง = ทั้งบอร์ดไม่ตอบ — ตัวกันค้าง ทุกบอร์ด

**วันที่:** 2026-11-15 · **บอร์ด:** ทั้ง 4 (`AgentSession.cpp` `handleWebResults()`, `WebTools.h/.cpp`)

**อาการ:** XH-S3E-AI (fw 4.9.5) ค้างที่ `[Web] job stuck? stage "market_chart: yahoo"` > 35 นาที (ดู T203) — task `webTools` (priority 4 ระหว่างทำงาน)
วนไม่ยอมคืน CPU → `loopTask` (priority 1: console / Studio) ไม่ได้รัน และ tool ข้อมูลสดทุกตัวหลังจากนั้นเข้าคิวรอไม่มีวันจบ T105 แค่พิมพ์เตือน

**สาเหตุต้นทาง:** ยังไม่รู้ (อยู่ใน `httpGet()` ของ Yahoo fallback หลัง TradingView ต่อไม่ติด — เกิดซ้ำไม่ได้, ไม่มี log ตอนเริ่ม)

**วิธีกัน (T204):**
- ค้างที่ stage เดียว > 60 วิ → `vTaskPrioritySet(webtools::gTask, 1)`: console กลับมาตอบ (`JobPriority` คืนค่าเองเมื่องานจบ) · log `stuck job "...": its task now runs at the console's priority`
- ค้าง > 5 นาที → `ESP.restart()` (ปลด session TLS ที่ค้างจากข้างนอกอย่างปลอดภัยไม่ได้) · log `job stuck in "..." for 300 s - restarting the board`
- ทดสอบ: `tool _hang {"seconds":900}` (งานจำลองที่วนไม่คืน CPU — ไม่ถูกประกาศให้ AI) บน XH-S3E-AI: `status` ไม่ตอบช่วง 0–60 วิ, ตอบหลังลด priority, รีสตาร์ตที่ 300 วิ แล้วบูตปกติ
- build ผ่านทั้ง 4 บอร์ด (P4 `firmware.bin` 6,297,216 B จากพาร์ทิชัน 6,553,600) · host tests 4,348 ผ่าน · ออกใน v4.9.8 (ทดสอบ `_hang` บนบอร์ดจริงเฉพาะ XH-S3E-AI)

**ข้อจำกัด:** เฝ้าเฉพาะงานที่ถูกสั่ง (`_web.busy()`); งานเบื้องหลังตอนว่าง (อากาศหน้านาฬิกา, แจ้งเตือนราคา, คาดการณ์ล่วงหน้า) ที่ค้างยังไม่ถูกจับ ·
Xmini-C3 (แกนเดียว) ยังไม่ได้ทดสอบ `_hang`

---

## T203: Xmini-C3 — tool ข้อมูลสด 8 คำสั่งล้มเพราะ RAM (ThaiWater, ปฏิทิน, TradingView หลายชุด) + console `tools` ว่าง

**วันที่:** 2026-11-15 · **บอร์ด:** Xmini-C3 (`firmware-c3-mini/`, ไม่มี PSRAM: heap ว่าง ~60 KB, ก้อนใหญ่สุด ~39 KB, เหลือ ~11–25 KB ตอนเปิด TLS)

**ที่มา:** ตรวจ tool ทุกตัวของทั้ง 4 บอร์ด (ซอร์ส + ยิง `tool <ชื่อ> <json>` ใส่บอร์ดจริง): ES3C28P ผ่านครบ 60 คำสั่ง, Xmini-C3 ล้ม 8

| อาการบน C3 | สาเหตุ | วิธีแก้ |
|---|---|---|
| `water` ทุก action: "unreachable - check the Internet" (code -4 ใน ~0.9 วิ) | ตัวคลาย gzip ต้องการ 43 KB (หน้าต่าง 32 KB + สถานะ 11 KB) ข้าง session TLS | ขอ body แบบไม่บีบ (`Accept-Encoding: identity`) — JSON ถูกกรองระหว่างสตรีมอยู่แล้ว (จังหวัดหนึ่ง 82–91 KB, 2.5–3.5 วิ) · -4 ได้ข้อความ "not enough memory" ของตัวเอง |
| `water` ระดับจังหวัด "no data" หลังแก้ข้อบน | เอกสารของทั้งจังหวัด (47 สถานี ~20 KB) ไม่พอ heap → ว่างเปล่า | `fetchItems()` อ่านทีละสถานี (`parseJsonArrayItems`) แล้วจัดอันดับสะสม — ผลเท่ากับ `pickWaterLevels` / `pickRain` |
| `water` ไม่ระบุจังหวัด: "out of memory" | ทั้งประเทศ 4.8 MB + ตารางอันดับ ~25 KB | C3 ตอบ error ให้ถามจังหวัด + คำอธิบายพารามิเตอร์ `province` เปลี่ยน |
| `economic_calendar` "อ่านไม่ได้" (และค้างแบบนั้น 30 นาที) | `http.getString()` ของ feed 14 KB ถูกตัดที่ 6–9 KB แล้วถูกเก็บ cache ทั้งที่อ่านไม่ได้ | `httpGetObjects()` (HTTP/1.0, อ่านทีละ object ระหว่างสตรีม) เก็บเฉพาะ High / Medium (~1.5 KB) · ไม่ครบ = ไม่ cache · cache ที่อ่านไม่ได้ถูกทิ้ง |
| `market_sentiment economy`, `market_chart` compare / signals: "TradingView: timeout" | ขอทุก series พร้อมกัน → คำตอบรวมเป็น websocket message เดียว 18–20 KB (economy 10 series: heap หมดกลาง write) | ขอทีละ series บนสายเดียว + `chart_delete_session` เมื่อครบ · message ใหม่ที่ต้องขยาย buffer ปล่อยของเดิมก่อน · งานที่ RAM ไม่พอถูกนับว่าจบ (เดิมรอจน timeout) · timeout 10 → 20 วิ |
| `market_sentiment stocks` ล้มทุกครั้ง | ต้องใช้ 6 series × 420 แท่ง (~120 KB; คำตอบเดียว 49 KB) | **ไม่มีบน C3**: ถอด `stocks` ออกจาก enum + error แนะนำ `get_market_quote TVC:VIX` |
| console `tools` พิมพ์ว่าง | ข้อความ ~17 KB ใน `String` สองชุดข้างเอกสาร | `describeTools(Print&)` สตรีมออก Serial |

**ผลหลังแก้ (บอร์ดจริง, ตอนหลับ):** 40 คำสั่ง — ผ่าน 38, อีก 2 คือ error ที่ตั้งใจ (stocks, น้ำทั้งประเทศ) · economy 3.1 วิ · ปฏิทิน 3.2 วิ · ระดับน้ำ 2.5 วิ

**ยังเปิดอยู่:**
- `get_oil_price` ทำ C3 รีบูต 1 ครั้งก่อนแก้ (Guru Meditation, Store access fault — ไม่ได้เก็บ backtrace) ลองซ้ำ 5 ครั้งหลังแก้ไม่เกิดอีก ยังไม่รู้สาเหตุ
- ThaiWater `provinces/rain3d|rain5d|rain7d?province_code=NN` ตอบ `"data":[]` ทุกจังหวัด (ตรวจด้วย curl 2026-11-15) → ฝนหลายวันระดับจังหวัดตอบ "no rain station reports" **ทุกบอร์ด**; 24 ชม. ใช้ได้
- คำสั่ง console `tool` ไม่ปิด session ของ Gemini ให้ (ต่างจากตอน AI เรียก) — ทดสอบ tool ข้อมูลสดบน C3 ต้อง `sleep` ก่อน
- P4 ยังประกาศ `set_expression` (S3 ถอดใน T140)
- **XH-S3E-AI ค้างทั้งบอร์ด 1 ครั้ง (fw 4.9.5, ยังไม่รู้สาเหตุ):** ระหว่าง `market_chart` compare ตอน TradingView ต่อไม่ติด (P4 บน Wi-Fi เดียวกันก็ได้
  "TradingView connect failed" 5 คำสั่งในช่วงเดียวกัน ~00:49) งานตกไป Yahoo แล้ว log ขึ้น `[Web] job stuck? stage "market_chart: yahoo"` นาน > 35 นาที —
  console ไม่ตอบแม้ `status` (agent task ยังพิมพ์ได้) ต้องรีเซ็ต (RTS ผ่าน esptool) · ไม่ได้เก็บ log ตอนเริ่มค้าง · ยิงกราฟ 40 คำสั่งพร้อมกันสองบอร์ดซ้ำไม่เกิดอีก ·
  `httpRequest()` + `fetchYahooBars()` ของ XH-S3E-AI เหมือน ES3C28P ทุกบรรทัด → ES3C28P เสี่ยงเท่ากัน

**P4 + XH-S3E-AI บนบอร์ดจริง (2026-11-15, หลังเสียบเพิ่ม):** รายการ `tools` ตรงกับซอร์ส (P4 fw 4.9.3 ประกาศ 50: ไม่มี `device` / `modbus` เพราะไม่ได้ตั้งค่า;
XH-S3E-AI fw 4.9.5 ประกาศ 45: ไม่มี `device`, `navigate` ยังไม่จับคู่) · P4: 69 คำสั่งผ่านครบเมื่อยิงบอร์ดเดียว (รวม `day_trade`, `market_signals`,
`market_anticipation`, patterns / squeeze / breakout / combined, `background_task list`, `camera` — กล้องต้องมี session เปิดอยู่ ไม่งั้นตอบ "connection busy") ·
XH-S3E-AI: 57 คำสั่งผ่านครบเมื่อยิงบอร์ดเดียว (`vehicle` ตอบ "not installed" ตามที่ตั้งใจ) · ทั้งสองบอร์ด: ฝน 3 วันทั้งประเทศ "ThaiWater has no data right now"
(ต้นทางตอบ `data: []`) · เฟิร์มแวร์บนบอร์ดเก่ากว่าซอร์ส (4.9.7) — ไม่ได้แฟลชใหม่

**เอกสารที่เกี่ยวข้อง:** [[20-Tool-Command-Reference]] · [[22-Mini-OLED-Boards-XHS3E-XminiC3]]

---

## T199: ESP32-AI Flasher.exe (C#) — บอร์ดรีบูตทุกครั้งที่ต่อ + คอนโซลบอร์ดค้างหลังปิดแอป

**งาน:** แอปแฟลช + ตั้งค่าสำหรับ PC แบบไม่ต้องติดตั้ง (ผู้ใช้ไม่เอา Python/Tkinter: คัดลอก-วางยาก หน้าตาเก่า) → C# WPF บน .NET Framework 4.8
(`tools/pc_flasher`, .exe ~100 KB) — [[10-PC-Studio-App]]

**ปัญหาที่เจอกับบอร์ดจริง (ES3C28P):**
1. **ต่อพอร์ตแล้วบอร์ดรีบูต** (log บูตต่อจาก "เชื่อมต่อแล้ว", uptime 0): `System.IO.Ports.SerialPort.Open()` ตั้ง DTR กับ RTS แยกกัน → ผ่าน
   (DTR 0, RTS 1) ซึ่ง USB-Serial-JTAG ตีความเป็นรีเซ็ตชิป · แก้: เปิดที่ (1,1) (ไม่รีเซ็ต) → RTS=0 → DTR=0 (ผ่าน (1,0) = GPIO0 ต่ำ อ่านเฉพาะตอนรีเซ็ต)
   ทดสอบด้วย PowerShell + SerialPort ตัวเดียวกัน: uptime เดินต่อ 62 → 66 → 70 วิ
2. **คอนโซลบอร์ดเงียบหลังปิดแอปแบบบังคับ** ตอนที่แอปค้าง DTR=1: ทั้ง pyserial และ ROM sync ไม่ตอบ (เฟิร์มแวร์ยังรันแต่ USB CDC ส่งไม่ออก)
   ต้องรีเซ็ต · แก้: ไม่ค้าง DTR=1 อีก จบที่ (0,0) แบบ Studio
3. **CONFIG ตอนต่อหาย** (คำสั่งแรกๆ หลังเปิดพอร์ต) → ชื่อรุ่นไม่ขึ้น · แก้: ส่ง config/options/diag หลัง 0.6 วิ แล้วซ้ำทุก 2 วิจนได้ CONFIG

**ทดสอบ:** xunit 11 ข้อ (ROM จำลอง + ไฟล์ release v4.9.6 จริง) · ES3C28P: ต่อเอง ไม่รีเซ็ต, ตั้งค่า, แฟลชอัปเดตจากปุ่มในแอปสำเร็จ แล้วต่อกลับเอง

## T197: Studio .exe แฟลชบอร์ดผ่าน USB — แฟลชเสร็จแต่บอร์ดค้างในโหมดแฟลช (usbser.sys ไม่ส่ง RTS)

**งาน:** ผู้ใช้ขอให้ ESP32-AI-Studio.exe แฟลชบอร์ดใหม่ (ยังไม่เคยมี PersonalAIBot) ได้ โดยดึงไฟล์จาก GitHub → `tools/pc_app/esp_flash.py`
(ROM loader เขียนเอง — esptool เป็น GPL แพ็กรวมใน .exe ที่ซอร์สไม่เปิดไม่ได้) + ส่วน "แฟลชผ่านสาย USB" ในแท็บ 🔧 ([[10-PC-Studio-App]])

**ปัญหาที่เจอตอนลองกับบอร์ดจริง (ES3C28P, COM3):**
1. **เขียนช้าจนหมดเวลา (300 วิแล้วยังไม่ถึง 20%):** `serial.read(4096)` ของ pyserial **รอให้ครบ 4096 ไบต์หรือจนหมด timeout** → ทุกคำตอบของ ROM
   (สั้นๆ) รอเต็ม timeout · แก้: `read(1)` แล้วตามด้วย `read(in_waiting)` → อัปเดต 4.3 MB เหลือ ~50 วิ
   (บอร์ดค้างกลางทางชั่วคราว: otadata เขียนแล้ว app ยังไม่ครบ — แฟลชซ้ำแล้วกลับมาปกติ ROM ไม่เสีย)
2. **SYNC ครั้งแรกหลังรีเซ็ตพลาดเป็นบางครั้ง** (ROM ยังพิมพ์ banner) → ล้าง input + รอ 50 ms ก่อน sync แต่ละครั้งแบบ esptool, ลอง 5 รอบ
3. **แฟลชครบ MD5 ผ่าน แต่บอร์ดเงียบ — ยังอยู่ในโหมดแฟลช:** ไดรเวอร์ `usbser.sys` ของ Windows ส่ง `SET_CONTROL_LINE_STATE` **เฉพาะตอน DTR เปลี่ยน**
   → `port.rts = True/False` ไม่ถึงบอร์ด (รีเซ็ตเข้าโหมดแฟลชได้เพราะขั้นนั้นมีการเปลี่ยน DTR ด้วย) · แก้: ทุกครั้งที่ตั้ง RTS ให้ตั้ง DTR ค่าเดิมซ้ำ
   (esptool ทำแบบเดียวกัน) · แอปมือถือไม่โดน (Android ส่ง DTR+RTS พร้อมกันทุกครั้ง)

**ทดสอบ:** `test_esp_flash.py` 13 ข้อ + ไฟล์ release v4.9.6 จริง 4 บอร์ด · ES3C28P อัปเดตจริง 2 รอบ (สคริปต์ + ปุ่มใน Studio) → บูต v4.9.6, Wi-Fi + API key อยู่ครบ,
Studio ต่อกลับเอง · .exe ใหม่เปิดได้โดยไม่มี Python ใน PATH · ยังไม่ได้ลอง: บอร์ดเปล่า (factory), P4 (ระบบไม่ให้แตะบอร์ดหลักของผู้ใช้), บอร์ด mini

## T195: หน้าแฟลชในแอปมือถือเห็นแต่ P4 เมื่อเสียบบอร์ด mini + แอป ESP32-AI Flasher เดิมใช้กับโปรเจกต์ปัจจุบันไม่ได้

**อาการ:** เสียบบอร์ด mini แอปเจอบอร์ด แต่หน้าแฟลชพูดถึงแต่ "ESP32-S3 / ESP32-P4" · `dist/ESP32-AI-Flasher.apk` (1.0.1, 22 ต.ค.) มี notification
listener (Play Protect บล็อก, T182), Wi-Fi handshake v1 (เฟิร์มแวร์ปัจจุบันปฏิเสธ), แฟลชได้แค่ S3

**สาเหตุ:** โค้ดแฟลช (`:esp32`) รู้จักแค่ 2 ชิป — ตัดสินบอร์ดจากชิปของ ROM อย่างเดียว:
- XH-S3E-AI = ESP32-S3 → แอปจะเลือก `-factory.bin` / `-app.bin` ของ **ES3C28P** ไปแฟลชลงบอร์ด mini (ผิดเฟิร์มแวร์)
- Xmini-C3 (chip 5) → "บอร์ดนี้ไม่ใช่ ESP32-S3 / ESP32-P4"
- เจอเพิ่ม: P4 `appSize` ยังเป็น 6 MB ทั้งที่ T193 ขยายเป็น 6.25 MB → `-app-p4.bin` v4.9.4 (6,296,720 ไบต์) ถูกปฏิเสธ "ใหญ่เกิน partition"
  และถ้าไม่ปฏิเสธ บอร์ด P4 v4.9.3 (app0 6 MB) จะได้แอปที่ยาวเกินพาร์ติชันของตัวเอง

**แก้:** `Chip` เป็นรุ่นบอร์ด 4 ตัว + ช่องเลือกรุ่นในหน้าแฟลช + ไม่เดาเมื่อ S3 ไม่รู้รุ่น + อ่าน magic register ของ C3 + ตรวจ entry app0 ในบอร์ดก่อนอัปเดต
(รายละเอียด [[17-Mobile-Flasher#แอปเล็ก ESP32-AI Flasher + แฟลชได้ครบ 4 รุ่น (T195)]]) · แอปเล็กใหม่ `tools/mobile_app/flasher` (ESP32-AI Flasher 2.0.0, ~0.8 MB,
สิทธิ์แค่อินเทอร์เน็ต) แทน 1.0.1 · แอปใหญ่ขึ้นเป็น 2.2.1

**ทดสอบ:** `:esp32:testDebugUnitTest` 70 ผ่าน (รวมไฟล์ release v4.9.4 จริงทั้ง 4 บอร์ด) · `:flasher:assembleRelease` + `:composeApp:compileReleaseKotlinAndroid` ผ่าน
· มือถือจริง (Galaxy S22 Ultra, Android 16): แอปเล็กเจอครบ 4 บอร์ด, **อัปเดต XH-S3E-AI ผ่านมือถือสำเร็จ** (ไฟล์ `-app-xh-s3e-ai.bin` ถูกรุ่น)
· ผู้ใช้ขอหน้าตาสะอาดขึ้น: แถบบนแสดงแค่ชื่อรุ่น, ตั้งค่าแยกเป็นแท็บหมวด, หน้าแฟลชตัดคำอธิบาย → ปุ่ม ❔ วิธีใช้ (popup)
· บทเรียน: ข้อความ strings.xml ที่มีบรรทัดใหม่จริง (ไม่ใช่ `\n`) Android ยุบเป็นช่องว่าง — popup ติดกันเป็นก้อน
· ยังไม่ได้: แฟลช Xmini-C3 / P4 ด้วยมือถือ

## T194: ESP32-AI Studio ใช้ไม่ได้บน PC ที่ไม่มี Python

**อาการ:** Studio เป็นสคริปต์ Python (`tools/pc_app/esp32_ai_studio.py`) — PC ที่ไม่มี Python + pyserial เปิดไม่ได้ และซอร์สโค้ดไม่ขึ้น GitHub (T178) ผู้ใช้ทั่วไปจึงไม่มีทางได้แอป PC เลย

**แก้:**
- `tools/build_studio_exe.py`: PyInstaller `--onefile --windowed` → `dist/ESP32-AI-Studio.exe` (~14 MB, มี Python + Tkinter + pyserial; ตัด `cryptography` ออก) + `.sha256` + เลขเวอร์ชันใน Properties
- Studio รู้ว่ารันเป็น .exe (`sys.frozen`) และหาโปรเจกต์จาก `platformio.ini` (โฟลเดอร์ .exe หรือแม่ 2 ชั้น) — ไม่เจอ = **โหมดพกพา**: ซ่อน Build / Upload / host tests;
  กุญแจ OTA ไม่อยู่ใน .exe เลย (เดิมจะเรียก `sys.executable -m pip install cryptography` ซึ่งใน .exe คือตัวแอปเอง) · `PROJECT_DIR` ไม่ใช้ `Path(__file__).parents[2]` ใน .exe
  (ชี้ไปโฟลเดอร์ชั่วคราว `_MEIxxxx`) · ไฟล์อัดเสียงไป `Documents\ESP32-AI Studio\recordings` แทนโฟลเดอร์โปรเจกต์
- `publish_release.py` build + แนบ .exe ทุก release (+ คำอธิบายใน release notes) · `run_studio.bat` เปิด `dist\ESP32-AI-Studio.exe` เมื่อไม่มี Python

**ทดสอบ:** รัน .exe จากโฟลเดอร์ว่างโดย PATH มีแค่ `C:\Windows` → หน้าต่าง "ESP32-AI Studio" ขึ้น ไม่ crash · โหมดซอร์สยังเจอโปรเจกต์ + pio + ปุ่มกุญแจครบ
· ยังไม่ได้ลองบน PC เครื่องอื่นจริง / ยังไม่ได้ต่อบอร์ดผ่าน .exe

## T192: market_anticipation แบบเรียลไทม์ — สตรีมราคาสด + M1 + เหตุการณ์ระหว่างแท่ง + ตัวตัดสินโมเดล Live

**วันที่:** 2026-11-12 · **ที่:** `src/`, `firmware-p4/` (`agent/TvStream.*`, `agent/MarketAnticipation.cpp`, `agent/MarketHistory.*`,
`util/LiveWatch.h`, `util/WakeFactors.h`, `util/WakeLogic.h`) · รายละเอียด: [[11-Data-Tools-and-Cards]] (ตาราง "เรียลไทม์ (T192)")

**ความต้องการ (ผู้ใช้):** "ให้ระบบคาดการณ์ติดตามตลาดได้แบบเรียลไทม์จริงๆ เหมือนคนที่นั่งเฝ้ากราฟทั้งวัน" · งบปลุกไม่ใช่ปัญหาถ้าใช้โมเดล Live

**ที่ทำ:** (1) websocket TradingView เปิดค้าง 1 เส้น = ราคาสด ~1 ครั้ง/วิ + แท่ง M1 + อ่าน TF อื่นผ่านเส้นเดิม · (2) M1 เป็น TF ที่ 5 ·
(3) เหตุการณ์สด `LIVE_LEVEL` / `LIVE_FAST_MOVE` + ภาพแท่งที่ยังไม่ปิดให้ AI · (4) TP/SL ของสัญญาณที่แจ้ง บอกผลทันที ·
(5) ตัวตัดสิน = `gemini-3.8-live` ไม่มีงบจำนวนครั้ง

**สิ่งที่เจอระหว่างทำ:**
- **โมเดล Live ไม่รับ `responseModalities: ["TEXT"]`** — ปิดการเชื่อมต่อด้วย "The requested combination of response modalities (TEXT) is not
  supported by the model" (หน้าโมเดลเขียน Output: Text and audio = transcript ของเสียง) → ตั้งเป็น AUDIO + function `submit_view` แล้วปิดการเชื่อมต่อ
  ทันทีที่ได้ function call (ไม่รอเสียง) · ได้คำตัดสินใน ~4–5 วิ ทั้ง P4 และ S3 · เพราะปิดก่อน `usageMetadata` มา จำนวนโทเคนจึงเป็นค่าประมาณ
- **S3 ใช้ `User-Agent: Mozilla/5.0` กับ TradingView** (P4 บอกตัวตนจริงอยู่แล้ว) → แก้เป็น `ESP32-AI/<version>` ทั้งคู่
- **ตรวจผลจริงหลังรัน 4.7 ชม. บน P4 (16:07–20:48, Gold M15, ตลาดขาลง 3,950 → 3,896):** ปลุก 158 ครั้ง/วัน (~27/ชม.), แจ้ง 10 ครั้ง (SELL ทั้งหมด)
  บอร์ดบันทึก TP 8 / SL 1 / เปิด 1 = +13.13R · **เทียบกับแท่ง M1 ของ TradingView ที่ดึงเองบน PC: ตรงกัน 10/10** (`esp32-test-shots/verify_views.py`) ·
  แต่ **5 ใน 8 TP ใช้เป้าเดียวกัน (3,924.68) และถึงพร้อมกัน 20:14** = การเคลื่อนไหวเดียวถูกนับ 5 ครั้ง, 2 คู่ SL/TP เหมือนกันทุกตัว (17:37 กับ 17:40,
  19:09 กับ 19:25) · ตัวอย่างน้อย + ทิศเดียว + เทรนด์แรง → ยังสรุปความแม่นไม่ได้ บอกได้แค่ว่าตามเทรนด์ถูกและการติดตามผลถูกต้อง
- **บั๊กจากอัตราปลุกที่สูงขึ้น (แก้แล้ว + host test `antic_busy_watch_rules`):**
  1. แจ้งซ้ำไอเดียเดิม → `wake::enforceNoRepeat` (ทิศเดียวกับที่ยังเปิด + SL/TP ห่าง ≤ ¼ ATR = SKIP)
  2. เก็บคำตอบแค่ 80 = 3 ชม. และคาดการณ์ที่แจ้งแล้วยังเปิดอยู่อาจถูกดันออกก่อนถึง TP/SL → 240 + `evictIndex` (ไม่ทิ้งตัวที่แจ้งแล้วยังเปิด)
  3. รายการรอวัดผล 80 ช่องถูก M1 ยึด (หลัง 4 ชม.: M1 31 / M5 27 / M15 9 / H1 0 / H4 0) → 200 + `wake::addPending` ทิ้งของ TF ที่มากสุดก่อน
  4. `EQ_POOL_FORMED@1m` n = 118 ใน 4 ชม. (สภาวะบน M1 เริ่ม/หยุดรายนาที) → ไม่เก็บสภาวะบน M1
  5. โหมด Live ไม่ตัด `wakes` ที่เก่ากว่า 1 ชม. (ไฟล์โตเรื่อยๆ) → ตัดก่อน return
- **สตรีมหลุด 4 ครั้งใน 4.5 ชม. บน hotspot** — ต่อใหม่เองทุกครั้ง (ครั้งล่าสุดถือได้ 98 นาที) ยังไม่ได้จับสาเหตุแต่ละครั้ง

**RAM ของ S3 (คำถาม: ถอด OBD2 แล้วได้ RAM คืนไหม):**
| build | heap ว่าง | ต่ำสุด |
|---|---|---|
| `esp32s3-ble` (มี OBD Bluetooth) ก่อน T192 | 70 KB | 30 KB |
| `esp32s3` (ไม่มี Bluetooth) ว่าง | 93 KB | 62 KB |
| `esp32s3` + สตรีม + ตัวตัดสิน Live ทำงาน | 52–59 KB | 49 KB |
→ **Bluetooth ของ OBD = ~23 KB** (IRAM 21.6 KB + data/bss 1.6 KB, flash 240 KB) · โค้ด OBD ที่เหลือ (ELM327 UART, K-Line, หน้าปัด, ตัวจำลอง)
อยู่ใน PSRAM เกือบหมด: RAM ภายใน ~1.5 KB static + TCB ของ 2 task → ถอดทั้งหมดได้เพิ่มอีกแค่ ~2–3 KB (flash ~110 KB) · สตรีมค้างใช้ ~9 KB,
ตัวตัดสิน Live ใช้ชั่วคราว ~30 KB ระหว่าง TLS · **ผู้ใช้เลือก: `default_envs` + release = `esp32s3` (ไม่มีบลูทูธ) โค้ด OBD อื่นคงไว้** — บอร์ดที่ตั้ง `obd_ble` ไว้ปิดแหล่งเองตอนบูต (`Vehicle.cpp`)

**ทดสอบ:** host tests 4,346 checks (เพิ่ม `antic_live_watch`, `antic_busy_watch_rules`, M1 / Live ใน `wake_factor_table` / `wake_governor_cooldown_and_budget`) ·
P4 `esp32p4-r3` image 6,274,544 B (เหลือ 17 KB จาก 6,291,456) · S3 `esp32s3` flash 80.5 % · ทั้งสองบอร์ด: สตรีม live, อ่านส่วนต่างผ่านเส้นเดิม 0.3–1 วิ,
คำตัดสินจากโมเดล Live · **ยังไม่ได้เห็นบนบอร์ดจริง:** การพูดแจ้งผล TP/SL จากสตรีม (ต้องรอสัญญาณจริงชน) และ `enforceNoRepeat` ทำงานกับคำตอบจริง

---

## T191: market_anticipation อ่านแท่งเทียนชุดเต็มใหม่ทุกนาที (~145 KB / นาที, ต่อ TradingView 60 ครั้ง / ชม.)

**วันที่:** 2026-11-12 · **ที่:** `src/`, `firmware-p4/` (`agent/MarketAnticipation.cpp`, `util/CandleCache.h`) · รายละเอียด: [[11-Data-Tools-and-Cards]] (ขั้นตอน 2)

**อาการ / คำถามผู้ใช้:** "ดึงทั้งหมดใหม่ทุกครั้ง หรือดึงแค่แท่งใหม่" — บอร์ดอ่าน M5/M15/H1/H4 × 300 + DXY 60 = 1,260 แท่ง ทุกนาที
(log `=300@` ทุกรอบ) ไม่มีแคช · แอปมือถือ (`SmcApiService.fetchCandlesWithSource`) เก็บใน DB แล้วขอแค่ส่วนที่ขาด ·
ทุกปัจจัยใช้แท่งที่ปิดแล้ว → 4 ใน 5 นาทีเป็นการอ่านซ้ำที่ไม่ได้อะไรใหม่ และเพิ่มจำนวนการเชื่อมต่อที่ทำให้ hotspot ถูกจำกัด (T190)

**แก้:** แคชต่อซีรีส์ใน PSRAM (`loadCached`) · ขอเฉพาะซีรีส์ที่แท่งล่าสุดปิดแล้ว และขอแค่ส่วนต่าง (`candlecache::barsToAsk`) ·
รวมเข้าแคชตามเวลาเปิดแท่ง (`merge`, ไม่ต่อกัน = อ่านชุดเต็มรอบหน้า) · แท่งที่ยังก่อตัวตอนอ่านแล้วปิดไปโดยไม่ได้อ่านใหม่ไม่ถูกนับ (`usable`) ·
อ่านพลาดใช้ของเดิม ลองนาทีถัดไป · ตลาดเงียบเว้น ≤ 5 นาที · เหตุการณ์ที่ติดงบปลุกพร้อมการอ่าน M5 ถัดไป · host test `antic_candle_cache`

**พบระหว่างทดสอบ:** รอบแรกอ่านล้มติดกัน 3 นาที แท่ง M5 ล่าสุดค้างนานกว่าปกติ → `pruneFired` ลบ cooldown ตามเวลา → เหตุการณ์บนแท่งเดิม
กลายเป็น "ใหม่" แล้วปลุก AI ด้วยราคาที่ล้า ~6 นาที (14:26) → **ปลุก AI เฉพาะนาทีที่อ่าน M5 สำเร็จ** เหตุการณ์ของนาทีอื่นเก็บไว้ (`defer`)
ปลุกพร้อมการอ่านถัดไป

**ผลบนบอร์ด (P4, hotspot เดียวกับ T190, งานเฝ้า Gold M15 บอร์ดเดียว, 14:41–14:50):**
| เวลา | อ่าน | หมายเหตุ |
|---|---|---|
| 14:41:09 | ชุดเต็ม 4 × 300 + DXY 60 (บูตใหม่) | ปลุก AI 2 เหตุการณ์ |
| 14:42–14:44 | — ไม่ต่อเลย | ไม่มีแท่งไหนปิด |
| 14:45:08 | M5 4 แท่ง + M15 4 แท่ง (json 5 ms) | 4 เหตุการณ์ติดงบ 12/ชม. → เก็บไว้ |
| 14:46–14:49 | — ไม่ต่อเลย | |
| 14:50:08 | M5 4 แท่ง (json 2 ms) | ปลุกพร้อม 4 เหตุการณ์ที่เก็บไว้ |
→ 3 การเชื่อมต่อใน 9 นาที (เดิม 9) ข้อมูลต่อรอบหลังแรก ~4–8 แท่ง (เดิม 1,260) · ต่อไม่ติด 0 ครั้ง ·
host tests 3,972 checks ผ่าน · P4 image 6,232,208 B

---

## T190: ประวัติคาดการณ์แสดงผล "ข้าม" เป็น 0 ทุกครั้ง + การ์ดสัญญาณเด้ง + จอหรี่ทั้งที่ผู้ใช้กำลังเลื่อนรายการ

**วันที่:** 2026-11-12 · **ที่:** `src/`, `firmware-p4/` · รายละเอียด: [[11-Data-Tools-and-Cards]] (ขั้นตอน 7)

**อาการ (จากรีวิว T187–T189 + ผู้ใช้):**
1. รายการ "ข้าม" ในหน้าประวัติคาดการณ์ขึ้น `+0.0R` / `+0.00 ATR` ทุกรายการ
2. ไม้ที่ครบเวลาโดยไม่ชน TP/SL ขึ้นว่า "12 แท่ง" ทั้งที่ระบบติดตาม 48 แท่ง
3. NOTIFY ที่ไม่มีทิศ (NEUTRAL) ค้างสถานะ "รอผล" สีเหลืองไปตลอด
4. ผู้ใช้อยากได้การ์ดแจ้งเตือนที่เน้นออเดอร์ / ความมั่นใจ / ราคาเข้า / TP / SL แทนข้อความยาว
5. ตอนเปิดดูรายการแจ้งเตือน / เลื่อนรายการ ขณะ AI หลับ ถึงเวลาจอก็หรี่เป็นนาฬิกาเอง ทั้งที่ผู้ใช้แตะจออยู่

**สาเหตุ:**
1–3. view ที่ไม่มี SL/TP ให้ติดตาม (SKIP หรือ NOTIFY ไม่มีทิศ) ปิดด้วยสถานะ `Closed` และเก็บผลไว้ใน `move` (ATR) ส่วน `r` เป็น 0 —
   แต่ `listAnticipationViews` ไม่ส่ง `move` ออกมา (`UiAnticView` ไม่มีช่องนี้) หน้าจอจึงอ่าน `resultR` = 0 · ป้าย "12 แท่ง" เขียนตายตัว
   (`kMaxTrackBars` = 48) · ฝั่ง NOTIFY ของฟังก์ชันสถานะไม่มีกรณีสถานะ 4
5. ตัวนับเข้าหน้านาฬิกา (`_sleepSince` + `clockMinutes`) ถูกรีเซ็ตเฉพาะตอนแตะในหน้าวิทยุ / นำทาง / หน้าปัดรถ (`uiActivity()`) —
   การแตะ / เลื่อนในเมนูและรายการไม่นับ

**แก้:**
1–3. ส่ง `move` (และ `atr`) ถึงหน้าจอ · สถานะ 4 แสดง "ครบ 12 แท่ง • ขยับ ±x.xx ATR" ทั้ง NOTIFY และ SKIP · สถานะ 3 ใช้จำนวนแท่งจริง
4. **การ์ดสัญญาณใหม่** `ui/SignalCard.*` (S3 320×240, P4 480×800): `checkAnticipation(env, msg, &card)` เลือก NOTIFY ที่มีทิศ + SL + TP
   ที่มั่นใจที่สุดของรอบ → task เว็บเรียก `gSignalCard.show()` → task จอดันการ์ดขึ้นทับทุกหน้า (ยกเว้นคีย์บอร์ด) · ไม่แตะ 1 นาทีปิดเอง ·
   แตะการ์ด = ค้างจนกด ✕ / BOOT · ผลที่ส่งให้ agent มี `"card": true` → ไม่ขึ้นข้อความยาวบนหน้าตาซ้ำ
5. `UiManager::handleRawTouch` เรียก `uiActivity()` ทุกการแตะทุกหน้าจอ (กดลง + ทุก 1 วิระหว่างลาก) → รีเซ็ต `_sleepSince`
   และถ้าจอหรี่อยู่ในเมนู/รายการ แตะแล้วสว่างกลับ (`leavePowerSave()` ใน task agent; แตะที่หน้าตายังปลุก AI ตามเดิม)

**เพิ่มจาก log บอร์ด (2026-11-12):** บรรทัดสถิติในเหตุการณ์ที่ส่งให้ AI ขึ้น `(ตัวอย่างน้�` — `wake::describeStat` ใช้บัฟเฟอร์ 96 B
แต่ข้อความยาว ~100 B (ไทย 3 B/ตัว) → ตัดกลางตัวอักษร UTF-8 เสียเข้า prompt · แก้เป็น 160 B (S3 + P4) + host test ตรวจท้ายข้อความ ·
`Connection reset by peer` ทุก 4→8→16→…วิบน S3 = PhoneLink ลองต่อแอปที่ gateway (hotspot มือถือ) แต่แอปไม่ได้เปิดรับ — ตามที่ออกแบบ (back-off ถึง ~4 นาที)

**TradingView ต่อไม่ติดเป็นช่วงๆ บน hotspot มือถือ (ยังไม่หาย):** `start_ssl_client: connect failed: -1` = TCP ไม่ตอบทั้งช่วง timeout ·
ลอง (1) ให้แต่ละบอร์ดสแกนคนละวินาที (`nextTickDelayMs(..., extraMs)` 1.0–4.0 วิหลัง :03 จาก MAC — S3 :04.7, P4 :06.3, แอปมือถือ :03)
และ (2) ต่อใหม่อีกครั้งหลัง 1.5 วิ → เฝ้า 6 นาทีพร้อมกัน: **ต่อซ้ำไม่ช่วยเลย (0/6)** และนาทีที่ล้ม **ล้มทั้ง S3 และ P4 ในนาทีเดียวกัน**
แม้ต่อคนละวินาที (13:05, :06, :08, :09 ล้ม · :07, :10 ติดทั้งคู่) ขณะที่ Gemini / open-meteo ต่อได้ในช่วงเดียวกัน → ไม่ใช่การชนกันในวินาทีเดียว
แต่ data.tradingview.com (IP เดียว 45.135.231.53) ไม่รับการเชื่อมต่อจาก IP ของ hotspot นี้เป็นนาทีๆ — สงสัยถูกจำกัดอัตรา (2 บอร์ด + แอป
ต่อทุกนาที) · เอาการต่อซ้ำออก (เพิ่มการเชื่อมต่อโดยไม่ได้อะไร) เหลือการเหลื่อมวินาทีไว้ ·
**ทดลองทีละบอร์ด (ผู้ใช้: ใช้งานจริงบอร์ดเดียว, งานเฝ้า Gold M15 เป็นตัวเดียวที่ใช้ TradingView บนแต่ละบอร์ด):**
| อุปกรณ์ที่เฝ้า (hotspot เดียวกัน) | ต่อติด / นาที |
|---|---|
| S3 + P4 พร้อมกัน (13:05–13:10) | 2 / 6 |
| S3 ตัวเดียว (13:34–13:43) | 9 / 10 (ล้มนาทีแรกหลังปิด P4) |
| P4 ตัวเดียว (13:45–13:54) | 7 / 10 (ล้มนาทีแรกหลังสลับ + 13:53, 13:54) |
→ สองบอร์ดพร้อมกันทำให้ล้มมากขึ้นชัดเจน (สอดคล้องกับถูกจำกัดอัตราต่อ IP และนาทีแรกหลังลดภาระยังล้ม = ยังโดนอยู่ชั่วครู่) ·
บอร์ดเดียวยังล้มบ้าง 1–3 / 10 (ไม่รู้ว่าแอปมือถือบน hotspot เดียวกันเฝ้าอยู่ด้วยหรือไม่) — นาทีที่ล้มแค่เลื่อนการเห็นแท่งไป 1 นาที

**ทดสอบ:** console ใหม่ `signaltest [buy|sell]` = การ์ดตัวอย่าง (ตัวเลขสมมติ) ทั้งสองบอร์ด ·
build S3 (`esp32s3-ble`) + P4 (`esp32p4-r3`, image 6,227,616 B < 6,291,456) ผ่าน · host tests 3,956 checks ผ่าน ·
**บนบอร์ดจริง (2026-11-12, P4 COM5 + S3 COM3):** การ์ด BUY / SELL แสดงครบทั้ง 2 จอ · แตะกลางการ์ด → "ค้างไว้" แถบนับถอยหลังหาย
รอ 65 วิยังอยู่ · กด ✕ → กลับหน้าเดิม · ไม่แตะ → แถบลดครึ่งที่ 30 วิ แล้วปิดเองหลัง 1 นาที · หน้า "รายการที่ข้าม" ขึ้น +0.1 … +2.7 ATR
(เดิม 0 ทุกรายการ) และหน้ารายละเอียด "ครบ 12 แท่ง • ขยับ +2.72 ATR" · ข้อ 5 (จอหรี่) ต้องใช้นิ้วแตะจริง — `ui tap` ของ console
ฉีดเข้า `UiManager::send` ตรงๆ ไม่ผ่าน `handleRawTouch`

---

## T187: tool คาดการณ์ล่วงหน้า (market_anticipation) บน S3 + P4 — และ P4 บูตไม่ขึ้นเพราะ image เกิน partition

**วันที่:** 2026-11-11 · **ที่:** `src/`, `firmware-p4/` (บอร์ดจิ๋วไม่ได้แตะ) · รายละเอียดการทำงาน: [[11-Data-Tools-and-Cards]]

**งาน:** ตรวจ tool `trading_signal_anticipation` ของแอปมือถือ แล้วให้บอร์ด S3 / P4 มี tool แบบเดียวกัน

**ผลตรวจแอป (`automation/wake/`):** action `create` สร้างงานเฝ้า "ปลุก AI SYMBOL TF" (ตรวจทุก 1 นาที, เงื่อนไข `wake >= 1`, delivery ai, voice true, TF ปกติ 15m,
`all` = 5m/15m/1h/4h) · ทุกรอบ: ตลาดปิด → ข้าม · ดึง M1/M5/M15/H1/H4 (~800 แท่ง) + DXY/US10Y หรือ BTC/BTC.D + ปฏิทินข่าว + Fear&Greed ·
สแกน 115 ปัจจัย × ทุก TF (EVENT ปลุกได้ / STATE เป็นบริบท) · cooldown 3 แท่งของ TF ที่เกิด · ปัจจัยปลุกได้เฉพาะ TF ที่เหมาะ · งบ 40/ชม./สินทรัพย์ 3000/วัน ·
ติดงบ = พกไปรอบหน้า ≤ 10 นาที · 60 นาทีก่อนปิดสัปดาห์ไม่ปลุก · ปลุก AI ด้วย prompt (เหตุการณ์ + สถิติ, สภาวะ, มุมมองเดิม 24 ชม., ภาพ 5TF, กติกา) ·
AI ตอบ 7 บรรทัด DECISION/BIAS/LEVEL_SL/LEVEL_TP/CONFIDENCE/REASON_TH/SUMMARY_TH · ระบบตรวจซ้ำ (`sanitize`, `enforceStopDistance` 1 ATR, RR ≥ 1:1, `enforceTrend`) ·
NOTIFY = notification + การ์ด + เสียง, SKIP = เงียบ · ติดตาม TP/SL 48 แท่ง, วัดปัจจัย 12 แท่ง, ลดชั้น n ≥ 40 เฉลี่ย ≤ 0, เลื่อนชั้น ≥ 0.2R ชนะ ≥ 55 % ·
action อื่น: scan / analyze, list_factors, config, learning, inspect, recommend, status, summary

**ผลตรวจบอร์ด:** S3 มี `price_alert` (ราคา + RSI/MACD/EMA/CHoCH ทีละเงื่อนไข), P4 มี `market_signals watch` (โหวต 5 กลยุทธ์ TF เดียว) —
**ไม่มีตัวไหนเป็นระบบปลุก AI** → เพิ่ม `market_anticipation` ให้ทั้งคู่ (35 ปัจจัยบน M5–H4, governor, แบบฟอร์ม 7 บรรทัด + ตรวจซ้ำ, ติดตามผล, เรียนรู้, summary)

**ปัญหาที่เจอระหว่างทำ**

| # | อาการ | สาเหตุ | แก้ |
|---|---|---|---|
| 1 | **P4 บูตไม่ขึ้นหลังแฟลช** — `6363312 doesn't fit in partition length 6291456`, `No bootable app partitions` ทั้งที่ pio บอก Flash 97.0 % | pio ไม่นับ `.eh_frame` (ตาราง unwind ของ C++ exception, 258,700 B) ที่อยู่ใน `firmware.bin` จริง — partition เหลือจริงแค่ ~48 KB ก่อนงานนี้ | `firmware-p4/platformio.ini`: `build_src_flags = -fno-exceptions -fno-unwind-tables -fno-asynchronous-unwind-tables` (โค้ด `src/` ไม่มี try/catch/throw) → bin 6,167,280 B เหลือ 124 KB · **ดูขนาดจาก `firmware.bin` ไม่ใช่ Flash % ของ pio** |
| 2 | host test `tool_declarations_per_model` ตก: declaration 18.9 KB เกินงบ 17 KB | declaration แรกยาว 2 KB (12 พารามิเตอร์) — ส่งทุก session | ย่อเหลือ 7 พารามิเตอร์ (`factors: "+A,-B"`, `set: "hourly_budget=12,..."` แทน 6 ตัว) = +1,130 B, งบใหม่ 18.1 KB / 18.7 KB (รวม vehicle) |
| 3 | ข้อความไทยใน `events` / `market_picture` ขาดกลางตัวอักษร (`แล้วปิด\ufffd`) | `vsnprintf` ลง buffer 112 B ตัดกลาง UTF-8 | buffer 176 B + ตัดท้ายให้จบที่ขอบตัวอักษร (`detail::add`), host test ตรวจ |
| 4 | `symbol: "BTCUSDT"` (ชื่อแบบแอป) → "ไม่พบสัญลักษณ์นี้" บน S3 | `tickerCandidates` ของ S3 ลองแค่ SET / NASDAQ / NYSE | ชื่อไม่มี `:` ที่ลงท้าย `USDT` → `BINANCE:` (ใน `scanToken`) |
| 5 | สคริปต์ทดสอบ serial ค้างเงียบ ไม่พิมพ์อะไร | ตั้งชื่อไฟล์ `con.py` — `CON` เป็นชื่ออุปกรณ์สงวนของ Windows (python เปิด console แทนไฟล์) | เปลี่ยนชื่อไฟล์ (ไม่เกี่ยวกับเฟิร์มแวร์) |

**ทดสอบ:** host tests 3,871 checks ผ่าน (ชุดใหม่ `wake_*` 13 ชุด) · build S3 (`esp32s3-ble` 83.5 %) + P4 (`esp32p4-r3`, bin 6.17 MB / 6.29 MB) ·
บนบอร์ดจริง — S3: `scan` BTC 6.0 วิ, `analyze` 28 วิ (AI เสนอ SELL → ระบบเปลี่ยนเป็น SKIP เพราะ RR 1:0.68), `create` · P4: `analyze` ทอง 16 วิ (SKIP: H4 สวน H1/M15),
`create` ทอง (ai) + BTC (direct)
**รอบตรวจเบื้องหลังจริง (ปล่อยเฝ้า ~4 ชม. 04:55–08:55 เวลาไทย):** S3 เฝ้า BTC M15 — ปลุก AI 32 ครั้ง, **NOTIFY 2 ครั้ง (SELL ทั้งคู่) ระบบติดตามเองว่าชน TP ทั้ง 2 ครั้ง รวม +3.39R**, SKIP 30 ครั้ง;
ข้อความแจ้งถูกส่งเข้า session เสียง (`[Chat] sent text turn`) · P4 เฝ้าทอง M15 (ai) + BTC M5 (direct) — ปลุก 36 ครั้ง SKIP ทั้งหมด (เหตุผลหลัก: H4 ขาลงสวน H1/M15 ขาขึ้น),
โมเดลแรกตอบ 503 แล้วสลับไปตัวสำรองเอง · รอบดึงแท่งเทียน S3 3.6–6.4 วิ, P4 1.2–2.1 วิ (2 สินทรัพย์ + DXY ใน websocket เดียว) · AI ตอบ 2–3 วิ บน P4, 18–22 วิ บน S3 ·
RAM ภายในต่ำสุดของ S3 หลังรอบที่มีการปลุก 31 KB (ก่อนมี tool นี้ ~49 KB) · action `summary` / `list` / `config` (รวมชื่อปัจจัยผิด → error) / `factors` / `learning` / `remove` ลองครบทั้งสองบอร์ด ·
งานเฝ้าที่ใช้ทดสอบลบออกแล้ว (ประวัติคำตอบยังอยู่ใน `antic_views.json`)

**ยังไม่ได้ทำ / ข้อจำกัด:** ระหว่าง AI ตอบ (14–22 วิ) task `webTools` ไม่ว่าง — tool ที่ผู้ใช้ถามช่วงนั้นรอ (งบ 12 ครั้ง/ชม. จำกัดไว้) ·
ยังไม่ได้ลองสั่งด้วยเสียงจริง / ฟังเสียงแจ้งเตือนจากลำโพง · บอร์ดจิ๋ว (XH-S3E / Xmini-C3) ไม่มี tool นี้ · ยังไม่ได้ commit / ออก release

---

## T186: Review เฟิร์มแวร์ทั้ง 4 บอร์ด — P4 ขาดแก้ T134 / T138, วิทยุ chunked ไม่เคยทำงาน, ชื่อไฟล์เพลง P4, OTA ของ Xmini-C3

**วันที่:** 2026-11-11 · **ที่:** `src/`, `firmware-p4/`, `firmware-s3-mini/`, `firmware-c3-mini/` (review ทั้ง 4 ต้นโค้ด ~190k บรรทัด)

| อาการ / ความเสี่ยง | ต้นเหตุ | แก้ |
|---|---|---|
| P4: คำตอบยาวจนคิวขาเข้าเต็ม → ข้อความ Connected หาย → ไม่ส่ง setup, เซสชันค้าง "Ready" (S3 เคยเจอจริง = T134) | `firmware-p4/` แยกออกจาก S3 ที่ T130–T133 ก่อน T134 — `pushMessage` รอคิวแค่ 100 ms ทุกชนิด | Connected / Disconnected / Closed รอ 3 วิ (Data ยัง 100 ms) เหมือน S3 |
| P4: AI อาจพูด `set_expression{...}` / `<div>` ออกเสียงหรือขึ้นจอ | T138 (ตัด tag HTML + call ในวงเล็บปีกกา) ไม่เคยมาถึง P4 | `TranscriptClean.h` เท่ากับ S3 + กฎใน prompt |
| วิทยุสถานีที่ส่งแบบ `Transfer-Encoding: chunked` (CDN) จะมีขนาด chunk ปนในเสียง + ชื่อเพลง ICY เพี้ยน (ทั้ง 4 บอร์ด) | `HTTPClient` เก็บเฉพาะ header ที่ส่งให้ `collectHeaders()` — รายการมี 4 ตัว ไม่มี `transfer-encoding` → ตัวอ่าน chunked ไม่เคยเปิด | เพิ่ม `transfer-encoding` ในรายการ (นับขนาดจาก array) |
| P4: ชื่อไฟล์เพลงที่มี `\` ผ่านการตรวจ (FAT ถือเป็นตัวคั่นโฟลเดอร์) | สตริง `"/\:*?..."` — backslash หายไปหนึ่งตัว (สคริปต์กิน escape แบบที่ CLAUDE.md เตือน) · สแกน escape เสียทั้ง 4 ต้นโค้ดแล้ว เจอที่นี่ที่เดียว | `"/\\:*?\"<>|"` เหมือนอีก 3 บอร์ด |
| Xmini-C3 น่าจะเช็คอัปเดต OTA ไม่ได้ ("ติดต่อ GitHub ไม่ได้ (HTTP 200)") | โหลด JSON ของ release ทั้งก้อน (~43 KB, 19 ไฟล์) ลง String เดียว — C3 ไม่มี PSRAM | อ่าน tag จาก redirect ของ `github.com/<repo>/releases/latest` แทน + สร้าง URL จาก tag + ยืนยันด้วย `.sha256` ([[13-OTA-Update]]) |
| บอร์ดจิ๋วอาจได้ไลบรารีคนละรุ่นใน release ถัดไป | `lib_deps` ใช้ `^` | ล็อกเลข: ArduinoJson 7.4.3, LovyanGFX 1.2.36 (รุ่นที่ใช้อยู่), NeoPixel 1.15.5 |

**หน้าปัดรถ / OBD:** มีเฉพาะ ES3C28P — ตรวจทั้งโค้ดและบอร์ดจริง ([[16-Vehicle-Dash]])
**ทดสอบ:** build ครบ 4 บอร์ด + host tests (เพิ่ม test redirect/URL ของ OTA) · แฟลช + ตรวจบน S3 (COM3) และ P4 (COM5) · บอร์ดจิ๋ว build อย่างเดียว

---

## T185: ปรับความสว่างจอ OLED แล้วเหมือนเดิม + ฟอร์มตั้งค่าใน Studio เด้งกลับค่าเดิมเอง

**อาการ (ผู้ใช้):** ปรับความสว่างใน ESP32-AI Studio แล้วจอ XH-S3E / Xmini-C3 สว่างเท่าเดิม · เลื่อนแถบเสียง/ความสว่างแล้วแถบเลื่อนกลับที่เดิมเอง · เลือกตัวเลือกในเมนูตั้งค่ายังไม่เสร็จ มันเปลี่ยนกลับเป็นค่าเดิม

**สาเหตุ 1 (จอ):** `OledDisplay::setBrightness` ส่งแค่ contrast (0x81) — SSD1306 ที่ pre-charge 0xF1 + VCOMH 0x40 (ขับเต็ม) แทบไม่ต่างระหว่าง 5 % กับ 100 % (คำสั่งไปถึงบอร์ดครบ: `OK set brightness`)
→ แก้ทั้งสองบอร์ด: pre-charge phase 2 = 1..15 ตามระดับ, VCOMH 0.65 / 0.77 / 0.83 Vcc ต่ำกว่า 30 / 60 / 85 % (ค่าเริ่มตอน init ใช้ค่าเดียวกัน) · ระหว่างหน้านาฬิกา (พักจอ) ใช้ "ความสว่างโหมดนาฬิกา" แทน — ค่าปกติมีผลตอนตื่น

**สาเหตุ 2 (Studio):** `sync_diag_to_settings` เขียน volume / aivolume / brightness / mic_gain จาก DIAG (ทุก 3 วิ) ลงแถบเลื่อน และทุก CONFIG (สลับแท็บ ฯลฯ) เรียก `load_settings_form()` เติมฟอร์มใหม่ทั้งหมด
→ ฟอร์มเติมจากบอร์ดเฉพาะตอนเชื่อมต่อ/เปลี่ยนพอร์ต หลังบันทึก และปุ่มอ่านค่า (`reload_form_from_board`, ธง `_form_reload`) · DIAG อัปเดตเฉพาะสถานะ · log ยังสด

**ตรวจการตั้งค่าอื่น:** ทุกช่องในฟอร์มของ Studio มีคำสั่ง `set` ที่บอร์ดรับ (C3 ไม่มี `wakeword` — บอร์ดไม่มีคำปลุก) และ `applySettings` ใช้ค่าทันทีครบ (เสียง/ไมค์/ความสว่าง/สีตา/ชุด tool/โมเดล → session ใหม่) — โค้ดสองบอร์ดตรงกัน

---

## T183: Xmini-C3 ดวงตาสองสี — ยกขึ้นไปโดนแถบสีเหลืองของ OLED ตอนมีซับไตเติล

**อาการ (ผู้ใช้):** จอ 0.96" ของ Xmini-C3 เป็น OLED สองโซน แถวบน ~16 px สีเหลือง ที่เหลือสีฟ้า (ภาพ screenshot เป็นสีเดียว จึงไม่ตรงกับจอจริง) —
หัวการ์ด ("Gold • วิเคราะห์ 1/4") อยู่ในโซนเหลืองพอดี แต่ตอนมีซับไตเติลคำพูดของ AI ดวงตาเลื่อนขึ้นไปครึ่งบนเป็นสีเหลือง · XH-S3E จอสีฟ้าทั้งจอ ไม่มีผล

**สาเหตุ:** `FaceScreen` ยกจุดกลางตาจาก y 36 เป็น 24 เมื่อมีซับไตเติล/hint — ตาสูงสุด 34 px (ตกใจ ×1.22) + มองขึ้น 3 px ขอบบนจึงอยู่แถว ~4–7

**แก้ (`firmware-c3-mini/src/ui/FaceScreen.cpp` เท่านั้น):** ไม่แสดงซับไตเติลคำพูดของผู้ใช้/AI (`pushTranscript` 'u'/'a' ข้าม — ผู้ใช้: ตัวเล็กนิดเดียวบนจอนี้, เอาออก)
ข้อความระบบ (`setSystemText`) และ hint ยังแสดง · จุดกลางตา 36 ตลอด (ขอบบน ≥ แถว 16) กล่อง hint ทับขอบล่างของตาชั่วครู่
**XH-S3E ด้วย (ผู้ใช้สั่ง):** `firmware-s3-mini/src/ui/FaceScreen.cpp` ข้ามซับไตเติลคำพูดเหมือนกัน (จอสีฟ้าทั้งจอ: ตายังยกขึ้นตอนมี hint ได้ตามเดิม) — แฟลช COM7 แล้ว screenshot ไม่มีกล่องด้านล่าง
**หน้านาฬิกา (พักจอ) ของ C3 (ผู้ใช้):** แถบวันที่ + อากาศ (หรือวิทยุ) ย้ายจากล่างขึ้นบนในโซนเหลือง (ฟอนต์ไทยวาดจาก y −1 เหมือนหัวการ์ด, เส้นคั่น y 16)
เวลาลงมาอยู่โซนฟ้า ทุกธีม: ปกติ/Weather Hub (เวลา y 30, ไอคอนอากาศขวาล่าง), Flip (การ์ด y 21–60), Analog (วงกลม cy 40 r 22 + HH:MM ขวา), Big Digits (Font4 ×1.5 กลาง y 42) — screenshot ทั้ง 4 แบบ
**แถบสถานะ (ทั้งสองบอร์ด, ผู้ใช้):** สูงเต็มแถบเหลือง — ทุกอย่างกลางแถว 8 (ขีด Wi-Fi แถว 4–13, นาฬิกา Font2, ป้ายไมค์ปิด/กระดิ่ง/แบต/เฟือง) ใช้แถว 2–14 (เดิม 0–10) · XH-S3E ความสูงเท่ากัน + ตาอยู่ y 36 ตลอด
**ข้อความแจ้งเตือน (hint / ข้อความระบบ) ขึ้นแถบสถานะแทนกล่องทับดวงตา:** `FaceScreen::drawBanner` บรรทัดเดียวแทนแถบสถานะชั่วคราว — พอดีจอ = กลาง, ยาว = ค้าง 1 วิ แล้ววิ่งซ้าย 32 px/วิ วนต่อกัน (ห่าง 40 px) — screenshot ห่างกัน 2 วิเห็นข้อความเลื่อน
**ตรวจ:** screenshot หลัง `say a …` ไม่มีกล่องด้านล่าง, ตาปกติเริ่มแถว 21, ตกใจแถว 18 (แถบสถานะยังอยู่แถว 0–10 ในโซนเหลืองตามเดิม)

---

## T182: แอปมือถือติดตั้งไม่ได้ — Play Protect "แอปถูกบล็อกเพื่อปกป้องอุปกรณ์ของคุณ" + คำปลุกแย่งไมค์จนแอปกล้องอัดวิดีโอไม่ได้

**วันที่:** 2026-11-10 · **ที่:** `tools/mobile_app` (แอป 2.1.2 → **2.2.0**) · [[17-Mobile-Flasher]] · [[18-Phone-Link-Navigation-Plan]]

| อาการ | ต้นเหตุ | แก้ |
|---|---|---|
| ดาวน์โหลด `PersonalAIBot-Mobile.apk` จาก GitHub ใน Chrome แล้วติดตั้ง → "Google Play Protect: แอปถูกบล็อกเพื่อปกป้องอุปกรณ์ของคุณ — แอปนี้สามารถขอสิทธิ์เข้าถึงข้อมูลที่ละเอียดอ่อนได้…" → ไม่ได้ติดตั้ง | Play Protect **enhanced fraud protection** (นำร่องสิงคโปร์ 2024 แล้วขยายถึงไทย) บล็อก APK จากเบราว์เซอร์ / แอปแชท / ตัวจัดการไฟล์ที่ขอ RECEIVE_SMS, READ_SMS, notification listener หรือ Accessibility — แอปมี `JarvisAccessibilityService`, `JarvisNotificationListener`, `MapsListener` (มีมาตั้งแต่ T088, 2026-10-23 ไม่ใช่ผลจากการล้าง GitHub ใน T178) | ผู้ใช้สั่งตัดโหมดขับขี่ / โหมดควบคุม ให้เหลือแต่โหมดอวตาร: ลบ 3 service + หน้า/ตัวควบคุมโหมดขับขี่ + tool 11 ตัวที่ต้องใช้มัน + now_playing · Always Live = อวตารเท่านั้น · persona ไม่เสนอสิ่งที่ทำไม่ได้แล้ว |
| เปิดคำปลุก "Hey Jarvis" แล้วแอปกล้องอัดวิดีโอไม่ได้ | `WakeWordService` ถือไมค์ (VOICE_RECOGNITION) ทุกครั้งที่ไม่มี Live ไม่ว่าแอปอื่นจะต้องใช้ไมค์หรือไม่ · Live ที่เปิดจากคำปลุกค้างในพื้นหลังถือ VOICE_COMMUNICATION (แชร์ไม่ได้) | `MicSharing`: แอปอื่นเปิดกล้องขณะแอปเราไม่อยู่หน้าจอ → หยุดฟังก่อนกดอัด + ปิด Live ที่ค้างพื้นหลัง · แอปอื่นอัดเสียง (ไม่นับ session ของเราเอง `OwnMic` และ hotword ของระบบ) → หยุดฟัง · หมดแล้วกลับมาฟังเอง |

**ทดสอบ:** unit tests `:esp32` + `:composeApp` · APK release ไม่มี `BIND_ACCESSIBILITY_SERVICE` / `BIND_NOTIFICATION_LISTENER_SERVICE` (aapt) ·
**ยังไม่ได้ลองบนมือถือจริง** (ติดตั้งจาก Chrome ผ่าน Play Protect, อัดวิดีโอขณะเปิดคำปลุก)

**ถ้ายังถูกบล็อก:** ดูสิทธิ์ที่เหลือใน APK (`aapt dump permissions`) — ทางเลี่ยงที่ไม่ต้องตัดฟีเจอร์คือติดตั้งจาก PC ด้วย `adb install` (ไม่ใช่แหล่งที่ Play Protect ตัวนี้ตรวจ)

---

## T181: Xmini-C3 บูตไม่ขึ้น — abort ใน AgentController begin แล้ว RAM ภายในเหลือ 18 KB

**อาการ:** แฟลช `firmware-c3-mini/` (v4.9.1) ลงบอร์ดจริงครั้งแรก → `abort() was called` วนรีบูต (`rst:0xc RTC_SW_CPU_RST`) หลัง `[Phone] not paired`

**สาเหตุ 1:** addr2line → `PsramAllocator::allocate` ← `PcmRing::init(kWakeBufferSamples)` = 6 วิ × 16 kHz = 192 KB; C3 ไม่มี PSRAM จึงขอจาก RAM ภายใน (มี ~83 KB) แล้ว `abort()`
→ แก้: `kWakeBufferSamples` 2 วิ และขนาดจริงคำนวณตอนบูตจาก RAM ที่ว่าง (เว้น 96 KB) ขั้นต่ำ = pre-roll 600 ms · log `[Agent] pre-roll ring … ms`

**สาเหตุ 2 (แก้แล้ว): ค้างที่ `audio.startTasks()`** — ESP32-C3 ไม่มี FPU: ตัวแปลง 24→16 kHz (FIR float 24 MAC ต่อ output + ตัวนับ 64-bit, ทั้งไมค์และ echo reference)
ใช้ CPU เกือบหมด task `audioIn` (priority 6) ไม่เคยว่าง setup() จึงไม่ได้ทำต่อ (console เงียบ ไม่รีบูต) → `audio/Resampler.h` เป็นจำนวนเต็ม Q14 + ตัวนับ `_lead` 32-bit
(ทดสอบบน PC เทียบเกณฑ์เดียวกับ host test: DC 10000 → 10000, 1 kHz rms 7040, 10 kHz ถูกตัดเหลือ 4.5) และ `AUDIO_ECHO_REF` 0

**ตัดเพื่อคืน RAM (C3 เท่านั้น — ผู้ใช้: ตัดฟีเจอร์ได้ แต่คุยด้วยเสียง + การลงทุนต้องอยู่):** วิทยุ/เพลง SD (task 16 KB + รายชื่อสถานี 5 KB + บัฟเฟอร์ 8 KB, เอา `play_radio`/`stop_radio` ออก),
echo canceller (~10 KB), task text model เริ่มเมื่อใช้ครั้งแรก (8 KB), pre-roll 600 ms, แคชการ์ด tool 4 → 2

**ยังไม่พอ:** บูตเสร็จ ตอบ console ได้ แต่ heap เหลือ **18 KB** (task ที่เคยสร้างไม่สำเร็จ — webTools 12 KB — ตอนนี้สร้างได้แล้ว). งบหลังตัด:
เสียง 74 KB (playback 40, capture 16, DMA) · UI 17 (sprite RGB565 16) · agent 66 (pre-roll 19, Gemini 19, webTools 12, memory 5 …) · task 31 (audio 12, agent 13, ui 6)
สิ่งที่ต้องการเพิ่มตอนคุย: Wi-Fi ~40 KB + TLS ของ Gemini ~37 KB (Arduino ตั้ง mbedTLS 16 KB ขาเข้า + 16 KB ขาออก) + JSON setup ~38 KB + TLS ของ tool อีก ~37 KB พร้อมกัน
→ ต้องลด TLS ด้วย sdkconfig เอง (pioarduino `custom_sdkconfig`: MBEDTLS_DYNAMIC_BUFFER, ASYMMETRIC_CONTENT_LEN, บัฟเฟอร์ Wi-Fi) + ลดบัฟเฟอร์เสียง/sprite 1-bit/ส่ง setup แบบ stream

**รอบ 2 — framework สร้างเอง + ตัด RAM ต่อ (ผู้ใช้ให้ลุยต่อ):**
- `custom_sdkconfig` (pioarduino สร้าง Arduino IDF libs ใหม่ใน `firmware-c3-mini/.pio-core` — core แยก ไม่ให้ S3/P4 ต้องติดตั้ง framework ใหม่): mbedTLS dynamic buffer
  (ต้องปิด DTLS), out record 4 KB, ไม่เก็บ peer cert, Wi-Fi RX/TX dynamic 8, ไม่มี AMPDU, ไม่มี BT, stack esp_timer 3.5 KB / Tmr Svc 2 KB / tcpip 3 KB
  · ต้อง build จาก PowerShell (idf_tools ไม่รับ MSYS/Git Bash) · build ครั้งแรกขั้น "Arduino compile with custom libraries" ล้มเพราะ penv มี PlatformIO 6.2.0-post.1 — สั่ง `pio run` ซ้ำผ่าน
  · `# CONFIG_X is not set` ใน custom_sdkconfig ถูกข้าม ต้องใช้ `CONFIG_X=n` · `CONFIG_ARDUINO_LOOP_STACK_SIZE=4096` ทำ setup() stack overflow → `SET_LOOP_TASK_STACK_SIZE(8 KB)` แล้ว loop task ลบตัวเองหลัง setup (console ย้ายไป UI task)
- JSON ไป Gemini เป็น WebSocket fragment 4 KB (FragWriter, `_txLock` กันเสียงไมค์แทรก), prompt linked ไม่ copy, ข้อความขาเข้าส่งต่อบัฟเฟอร์ + ตัด Base64 เสียงก่อน parse, inbox 8
- playback 40→24 KB, capture 16→8, DMA 6→4, pre-roll 300 ms, sprite 8 บิต (OLED/screenshot แปลงเอง), การ์ดสำเนาเดียว + ขนาดเล็กลง, cache tool 1, task agent 6 KB / webTools 10 KB (เริ่มเมื่อใช้)
- crash ระหว่างทาง: บัฟเฟอร์ static ที่จองตอนเรียกครั้งแรก (readCapture, sendMic …) ได้ null หลัง Wi-Fi จอง RAM ไปแล้ว → ย้ายเป็น array ใน BSS

**ผล:** heap หลังบูต (ยังไม่ต่อ Wi-Fi) 18 → 71 KB · ต่อ Wi-Fi ได้ (Wi-Fi ใช้ ~30–45 KB) · TLS ไป Gemini ต่อสำเร็จ ("Connected, sending setup") เหลือ heap 11 KB (ต่ำสุด 5 KB)
→ `abort()` ตอนสร้าง prompt 21 KB (`PsString::reserve`) — setup (prompt 21 KB + tool declarations ~17 KB ใน ArduinoJson) ใส่ไม่ได้ และ tool การลงทุนยังต้องการ task 10 KB + TLS สายที่สอง ~20 KB

**รอบ 3 — คุยเสียงได้ + tool การลงทุนได้ (ผู้ใช้เลือก "ลด prompt/tool + stream"):**
- **IRAM → flash** (C3: IRAM กับ DRAM เป็น SRAM ก้อนเดียว): `FREERTOS_PLACE_FUNCTIONS_INTO_FLASH`, `HEAP_PLACE_FUNCTION_INTO_FLASH`, `RINGBUF_PLACE_FUNCTIONS_INTO_FLASH`, RMT ISR ไม่อยู่ IRAM → IRAM 68.8 → 44.8 KB = heap +24 KB
- **setup แบบ stream** (`ai/JsonStream.h`, `GeminiListener::streamSetup`): ส่วนเล็กเป็น JSON document แล้ว prompt (`PromptOut` escape ตรงเข้า fragment) + tool declarations (`AgentTools::streamDeclarations` ทีละตัว) ต่อท้ายข้อความเดียวกัน — 38 KB ไม่เคยอยู่ใน RAM ทั้งก้อน · about_me ใช้ `NullJsonStream` แทน document 17 KB
- **`psramMalloc` เกณฑ์สำรอง 24 KB → 4 KB บน C3**: ไม่มี PSRAM ทุกบล็อกเป็น "fallback" — fragment 4 KB ถูกปฏิเสธทั้งที่ว่าง 27 KB
- **เสียงขาเข้าถอด Base64 ระหว่างอ่าน** (I/O task, `MsgKind::Audio` ก้อน 2 KB): ข้อความเสียง 20–28 KB ประกอบทั้งก้อนไม่ได้ ("message too large") · ข้อความที่เหลือ (`"data":""`) ต่อทีละ 256 B เริ่ม 512 B
- **คิวขาออก 64 → 6** (เสียงไมค์ 1.8 KB/ก้อน: เน็ตขาขึ้นช้าแล้วกอง 100+ KB) · inbox 6 · stack geminiIO 6 KB, ui 5.5 KB, memWriter 3 KB · playback 16 KB · fragment 2 KB · `MBEDTLS_SSL_OUT_CONTENT_LEN` 2048 (ทุก write จอง 4.2 KB ก้อนเดียว)
- **ใบรับรอง: IDF certificate bundle** (`useBuiltinCACertBundle` / `esp_transport_ssl_crt_bundle_attach`) แทน PEM 7–17 ใบที่ parse เข้า RAM ทุก session
- **TLS สองสายพร้อมกันไม่พอจริง:** ระหว่าง session heap ว่าง 22–39 KB เป็นชิ้น 7–28 KB — handshake ของ TradingView ล้ม (`SSL - Memory allocation failed`, `PK verify failed 0x4290` = MPI alloc) แต่ปิด session แล้วผ่าน (65 KB / 41 KB)
  → **`AgentController::serviceOfflineTool` + `ai/NetHold.h`:** tool เว็บถูกเรียก → รอโมเดลพูด "ขอเช็คสักครู่" จบ turn → ตอบ call แบบ SILENT → ปิด session → ดึงข้อมูล (Hold รอ link ปิด, ห้าม Gemini ต่อใหม่ระหว่างนั้น) →
  ผลลัพธ์ทุกตัวเข้า → session ใหม่ (fresh) → ส่งผลเป็นข้อความ "[ผลข้อมูลที่ผู้ใช้ขอ (…)]" ≤ 1.5 KB · ช้ากว่าเดิม ~3–5 วิ
  · ปิด session ตอน turn ยังไม่จบ/มี call ค้าง = server ถือ session ไว้ การต่อใหม่ upload ค้าง 10 วิ ซ้ำ 3–4 รอบ (~30 วิ) · cache การ์ด tool ปิด (~5 KB กลาง heap ทำให้ต่อใหม่เจอชิ้น 4 KB)
  · งานเบื้องหลัง (อากาศหน้าปัด, แจ้งเตือนราคา, สรุปความจำ) ทำเมื่อไม่มี session มา 20 วิ เท่านั้น · task webTools สร้างตอนบูต (8 KB) ไม่ใช่กลาง session
- **กราฟแท่งเทียน:** คำตอบ 300 แท่งของ TradingView ~35 KB ก้อนเดียว → `abort` → C3 ขอ 100 แท่ง (EMA200 ข้ามเอง) + เช็ค heap ก่อนจองใน `readMessage` / bars (คืน error แทน abort)
- **ก่อนส่ง setup** รอ heap ≥ 20 KB / ก้อน ≥ 6 KB (ไม่งั้นต่อใหม่ทีหลัง) — สร้าง prompt ตอน RAM หมดเคย abort ใน `buildRecentContext`
- ตัด `control_led` (บอร์ดไม่มี RGB LED) · ตรวจสเปกบอร์ดกับ log จริง: rev V1/V2 (SDA 3 / SCL 4, PA GPIO 11 — eFuse VDD_SPI เผาแล้ว), ไม่มีวัดแบต (`vbat_adc` −1 ตรงสเปก), ไม่มีคำปลุกออฟไลน์ (ใช้ VAD)

**ผลรอบ 3 (log บอร์ดจริง):** setup 38 KB ส่งผ่าน (heap ระหว่างส่ง 25–38 KB) · AI ตอบเสียงได้ไม่กระตุก (เน็ตส่งเสียงทัน 97–107%) ·
`get_market_quote` ทองคำ/บิทคอยน์, `market_overview`, `market_analysis` (PTT), `market_chart` ทองคำ 1d ใช้ได้ (4–8 วิ จากถามถึงเริ่มตอบ) ·
**ยังเหลือ:** heap แตกเป็นชิ้นมากขึ้นหลังใช้หลายรอบ (session ว่าง 18–30 KB ก้อนใหญ่สุด 4–7 KB) · `market_chart` SMC 15m ของ BTC ได้ "no bars" และ Yahoo สำรอง parse ไม่ไหว · ยังไม่ได้ทดสอบคุยด้วยเสียงจริงนานๆ

**รอบ 4 — ช้าตอนดึงข้อมูล (ผู้ใช้ทดสอบเสียงจริง: คุยได้ แต่ดึงข้อมูลช้า เช่นแท่งเทียน):** log ของผู้ใช้ ราคาทอง 24 วิกว่าจะเริ่มตอบ
- 3.1 Flash เรียก tool แบบ blocking: ไม่พูด "ขอเช็ค" ไม่จบ turn → รอปิด session จนหมดเวลา 10 วิ → **ตอบ call ทันทีใน `onToolCall`** (3.1: ให้พูดแค่ "รอสักครู่นะ", 3.8: SILENT) แล้วปิดหลังจบ turn (สำรอง 8 วิ)
- ราคาทอง = 3 request ไป scanner.tradingview.com แต่ละอันเปิด TLS ใหม่ ~1 วิ → **`KeptConnection` keep-alive ต่องาน** (`WebToolsCommon.h`, ปิดก่อนส่งผล) request ที่ 2–3 เหลือ 0.1–0.4 วิ
- รอ heap ต่อ request 1.5 วิ → 0.4 วิ (ก้อน ≥ 16 KB) · พักก่อนต่อใหม่ 1.5 → 0.5 วิ
- `stop()` ระหว่างที่ inbox เต็มเสียง: task I/O ค้างรอช่อง 8 วิ link ยังไม่ปิด tool เริ่มทั้งที่ heap 1 KB → `bad_alloc` ใน `NetworkClientSecure()` (abort)
  → `stop()` ทิ้ง inbox ระหว่างรอ, `sendInbox` เลิกรอเมื่อถูกสั่งปิด, `Hold::ok()` (ก้อน < 12 KB = ปฏิเสธ request แทน abort) · บัฟเฟอร์ `_rx`/`_aud`/`_tx`/`_pcm` คืนเมื่อปิด session
- กราฟ 100 แท่งยังจองเวกเตอร์ไม่ได้ข้างข้อความ + JSON → **60 แท่ง** (การ์ด 31 + EMA50/MACD/RSI, SMC ขั้นต่ำ 50)
- **ผล:** ราคาทอง 5.6 วิ / บิทคอยน์ 4.7 / PTT 4.1 วิ (นับจากเรียก tool ถึงได้ผล, ต่อ session ใหม่อีก ~2 วิ) · กราฟทองคำ 1d 5.0 วิ · SMC บิทคอยน์ 15m 5.9 วิ (ส่วนใหญ่คือต่อ TradingView websocket 4–5 วิ)

**หมายเหตุการอ่าน log:** C3 ใช้ USB-Serial/JTAG — reset แล้วพอร์ต re-enumerate จึงพลาดข้อความตอนบูต ต้องเปิดพอร์ตทันทีหลัง `esptool --after hard-reset` (เฟิร์มแวร์รอ host 1.5 วิ)

---

## T180: XH-S3E-AI การ์ดผลของ tool ไม่พอดีจอ OLED 128×64 — วรรณยุกต์หาย, ข้อความทับ, ตัวเลขโดนตัด

**วิธีตรวจ:** `tools` (รายการ 45 ตัว) → สั่งทีละตัว `tool <ชื่อ> <json>` ผ่าน serial แล้ว `screenshot` (RGB565 128×64) แปลงเป็นขาวดำด้วยเกณฑ์เดียวกับ `OledDisplay::pushRgb565`
(r5 ≥ 5 หรือ g6 ≥ 10 หรือ b5 ≥ 5 = จุดติด) — การ์ดไม่ขึ้นตอนจออยู่โหมดนาฬิกา ต้อง `wake` ก่อน

**วัดฟอนต์ไทย 20 px (THSarabunNew, VLW):** พยัญชนะแถว 9–16 ของบรรทัด, สระบนแถว 4–7, วรรณยุกต์แถว 0–3, สระล่างแถว 18–21
→ หัวการ์ดเดิม 14 px วาดแบบ middle ที่ y 6 = ข้อความเริ่ม y −5 วรรณยุกต์/สระบนหายหมด ("น้ำมัน" → "นามน", "เชียงใหม่" → "เชียงใหม")
→ เนื้อหา 4 บรรทัดห่าง 12 px: วรรณยุกต์บรรทัดล่างทับบรรทัดบน และบรรทัดที่ 4 หลุดจอ

**ปัญหาอื่นที่เจอ:** `°` ไม่มีใน Font2 (ขึ้นกล่อง) · "ฝน 0%" ใช้ `w.rain` ซึ่งเป็นมิลลิเมตร · PM2.5 หลุดท้ายบรรทัด · ราคา + % ในช่อง 54 px ถูกตัด ("38.50 +..", "1472.47..") ·
การ์ด Analysis ไม่วาด `big` (ราคา) และ `gauge` (สัญญาณรวม) · Candles ไม่มีราคา/แนวรับ-ต้าน/โซน SMC และเว้นที่ว่างด้านขวา · Bars ไม่แสดงค่ารวม (`subtitle`) · ระดับน้ำ (% ของตลิ่ง) ไม่มี "%"

**แก้ (`firmware-s3-mini/src/ui/CardScreen.*` เท่านั้น, เมนู/หน้าตั้งค่ายังใช้หัว 14 px เดิม):**
- ตาราง: หัว 17 px (ข้อความ top-left ที่ y −1, เส้นที่ y 16) + 3 แถว top 17/32/47 ห่าง 15 px
- ตัวเลขที่ห้ามตัดใช้ Font0 6×8: ตารางราคา = ราคาซ้อนบน % แถวละ 23 px หน้าละ 2 แถว (15 px ชิดจนแยกไม่ออกว่าตัวเลขไหนของแถวไหน), ค่ายาวที่เป็น ASCII ย่อเป็น Font0 (ค่าภาษาไทยยังใช้ฟอนต์ไทย เพราะ Font0 ไม่มีอักษรไทย)
- เลื่อนหน้าอัตโนมัติทุก 4 วิ (ข่าว 5.5 วิ) + ตัวบอก "1/3" · Vol+/Vol− เลื่อนเองแล้วพักการเลื่อนอัตโนมัติ 12 วิ (กดปุ่มอื่น = ปิดการ์ด)
- อากาศ: °C วาดวงกลมเอง, ฝน = โอกาสฝนวันนี้ (`day[0].pop`), PM2.5 มุมขวา, หน้า 2 = พยากรณ์ 3 วัน
- ราคาเดี่ยว/แปลงเงิน: ราคา Font2 + % และเปลี่ยนแปลง + สัญลักษณ์/อัตรา + H/L + 1W/1M (หรือ RSI)
- Analysis: บรรทัดนำ = ราคา + "ซื้อ/ขาย/กลางๆ" จาก gauge · Bars: บรรทัดนำ = subtitle, ดัชนีกลัว/โลภ (ref[1] = 100) มีแถบ 0–100, ระดับน้ำ (ref[0] = 100) แสดง "%" สีเตือนเมื่อ ≥ 100
- Candles: เต็มความกว้าง (≤ 31 แท่ง), เส้นประแนวรับ/ต้าน, กรอบจุดโซน SMC, บรรทัดล่าง = ราคา + % และ High ของช่วง

**ผล:** build + แฟลช แล้วจับภาพจริงทั้ง 31 การ์ดอีกรอบ (+ หน้า 2 ของอากาศ/ข่าว/ภาพรวมตลาด/ขนาดสัญญา)

---

## T179: XH-S3E-AI พูดเอง ตอบเอง — ไมค์ MEMS ส่งเสียงห้อง / เสียงลำโพงที่ยังก้องให้ AI

**อาการ:** หลังแฟลช `firmware-s3-mini/` ครั้งแรก ผู้ใช้ทดสอบแล้ว "ทำงานได้ แต่พูดเอง ตอบเอง มั่วๆหน่อย" (รอบทดสอบถัดมาไม่เกิด)

**หลักฐาน (serial 4 นาที):** `[Mic] เริ่มส่งเสียงให้ AI` ~8 ครั้งที่ผู้ใช้ไม่ได้พูด — เสียงพูด 0.2–0.4 วิ, ดังสุด 0.03–0.07, เริ่มที่ 0.018–0.042
(เกณฑ์ปรับตัวเอง 0.014–0.022) แต่ละครั้งส่ง 2.5–5.6 วิ + `audioStreamEnd` → ส่วนใหญ่ AI ไม่ตอบ (`ไม่มี transcript`) แต่บางครั้งตอบเสียงห้องมั่วๆ
เสียงคนพูดจริงเริ่มที่ 0.13–0.21 ดังสุด 0.2–0.38 · ครั้งหนึ่งเกิดในช่วง "ฟังต่อ 6 วิ" ทันทีหลัง AI พูดจบ (ดังสุด 0.062) = เสียงลำโพงยังก้องหลัง tail 350 ms

**สาเหตุ:** ค่า VAD ยกมาจาก ES3C28P (ES8311 + ไมค์อนาล็อก) — บน XH-S3E ไมค์ MEMS ติดกับลำโพง NS4168 พื้นเสียงสูงกว่า (~0.010–0.017):
ก้อนเสียงดัง 2 ก้อนติดกัน (80 ms) ก็เปิดส่งเสียงให้ AI แล้ว และเสียงลำโพงยังก้องนานกว่า 350 ms (TX DMA 80 ms + ห้อง) ที่ระดับเสียง 100

**แก้ (`firmware-s3-mini/src/app/AppConfig.h` + `agent/AgentMic.cpp`, ไม่กระทบ ES3C28P / P4 / C3):**
- `AGENT_ECHO_TAIL_MS` 350 → 700
- `AGENT_VAD_ONSET_CHUNKS` 2 → 3
- ใหม่ `AGENT_VAD_ONSET_MIN_LEVEL` 0.04 — ช่วงเริ่มพูดต้องมีอย่างน้อย 1 ก้อนที่ดังถึงเกณฑ์ (`_onsetPeak`) ช่วงเสียงเบาจะนับต่อไปจนกว่าจะมีก้อนดังเข้ามา
  (ช่วง "ฟังต่อ" หลัง AI ตอบไม่ใช้กติกานี้)

**ผลทดสอบ:** แฟลชแล้วผู้ใช้คุยกับบอร์ด — "ปกติดีแล้ว" ไม่พูดเอง ตอบเองอีก

**ถ้ายังเกิด:** ดู `[Mic] เริ่มส่งเสียงให้ AI (ระดับ …)` ใน serial — ลดเสียงลำโพง (`vol 70`) หรือขึ้น `AGENT_VAD_ONSET_MIN_LEVEL` · ถ้าพูดไกลแล้วไม่ติด ให้ลดค่านี้ลง

---

## T177: CORE-10 ตอนยาว (ระบบคำปลุก บอร์ด + มือถือ) — ต้องการคลิปแบบไม่มีเสียงพูดให้ผู้ใช้พากย์เอง

**วันที่:** 2026-11-09 · **งาน:** CORE-10 เจาะลึกคำปลุก 2:56 2 แบบ (`media/video-series/remotion/scripts/build-audio.mjs`, [[23-Video-Series-Plan]])

| อาการ | ต้นเหตุ | แก้ |
|---|---|---|
| ผู้ใช้ขอ 2 แบบเนื้อหาเดียวกัน: มีเสียงพากย์ + เอฟเฟกต์ / มีแต่เอฟเฟกต์ (พากย์เอง) — เครื่องสร้างตอนส่งออกแค่ไฟล์ที่ผสมเสียงแล้ว | `build-audio.mjs` ทำ `out/<รหัส>-sfx.mp4` เป็นไฟล์ชั่วคราวก่อนผสมเสียงพากย์ แต่ไม่ได้คัดลอกไปโฟลเดอร์ตอน | `Episode.novoice` (หรือ `--novoice`): คัดลอกไฟล์เอฟเฟกต์ล้วน (−20 LUFS ไม่ถูกกดเสียง) เป็น `<รหัส>-no-voice.mp4` + เขียน `<รหัส>-script.srt` ทุกบรรทัดตามเวลาที่เสียง AI พูด ([ผม] / [Jarvis] = ใครพูด) — ภาพ เวลา ซับบนจอ เหมือนกันทุกเฟรม เพราะมาจาก render เดียว |
| คำอังกฤษในบท ("WakeNet9", "openWakeWord", "Hi ESP") ทำให้ตัวตรวจเสียงให้คะแนนต่ำ | ตัวถอดเสียงเขียนคำพวกนี้หลายแบบ | ใส่ `say` แบบไทย ("เวคเน็ตไนน์", "โอเพ่นเวคเวิร์ด") + LOANWORDS ใน `make-vo.mjs` (wakenet, openwakeword, espressif, hi) |

---

## T176: TOOL-11 ตอนยาว (tool คาดการณ์ล่วงหน้า) — ขั้นเดียวมีเนื้อหาหลายการ์ด, ตาราง 15 หมวดหดจนอ่านไม่ออก, ป้ายตัวอย่างทับแถว

**วันที่:** 2026-11-08 · **งาน:** TOOL-11 `trading_signal_anticipation` ~2.5 นาที (`media/video-series/remotion/src/engine/Pipe.tsx`, [[23-Video-Series-Plan]])

| อาการ | ต้นเหตุ | แก้ |
|---|---|---|
| ขั้น "ดึงข้อมูล" / "วิเคราะห์" ของ tool นี้มีเรื่องเล่า 2–4 เรื่อง (5TF + แหล่งข้อมูล · 115 ปัจจัย + ทุก TF + TF ที่ปลุกได้ + งบ) ใส่การ์ดเดียวไม่พอ | ฉาก `pipe` มีการ์ดเดียวต่อขั้น | `PipeStep.more` = การ์ดถัดไปของขั้นเดียวกัน (จุดบนแถบอยู่ที่เดิม หัวการ์ดมีจุดบอกหน้า เสียง pop เบากว่า ไม่มี whoosh) · `pipeCards()` ใน `layout.ts` ใช้ร่วมกันทั้งเวลาและภาพ · `sheet.mjs` = 1 ภาพต่อการ์ด |
| การ์ด 15 หมวดปัจจัย: ทุกส่วนหดเหลือ 55 % ชื่อหมวดเล็กจนอ่านไม่ออก | ช่องแบบตัวเลขบน-ชื่อล่าง สูง ~126 px × 5 แถว เกินพื้นที่การ์ด | `grid` แบบตัวเลขซ้าย-ชื่อขวา สูง ~77 px · 3 คอลัมน์ · ชื่อหมวดย่อ ("จุดสำคัญ/โซน") → ไม่ต้องย่อ |
| ป้าย "ภาพจำลอง · ตัวเลขตัวอย่าง" ทับแถวสุดท้ายของการ์ด / ขอบโค้ด | ป้ายวางตำแหน่งตายตัวที่มุมล่าง ส่วนเนื้อหาเต็มการ์ด | การ์ด `sample` เว้นขอบล่าง 70 px และหักความสูงนั้นออกก่อนคำนวณการย่อ |

---

## T175: ฉาก `pipe` ของหมวด TOOL — การ์ดล้นขอบ, contact sheet ไม่ตรงกับคลิปที่มีเสียง

**วันที่:** 2026-11-07 · **งาน:** หมวด TOOL 10 ตอน (`media/video-series/remotion/src/engine/Pipe.tsx`, [[23-Video-Series-Plan]])

| อาการ | ต้นเหตุ | แก้ |
|---|---|---|
| TOOL-09 ขั้น "เรียก tool": วงเล็บปิดของโค้ด 9 บรรทัดหลุดขอบการ์ด · TOOL-02 ขั้น "วิเคราะห์": แถวที่ 5 (STRONG SELL) ถูกตัด | ขนาดตัวอักษรคิดจากความกว้างอย่างเดียว ไม่ดูความสูงของการ์ด | ประเมินความสูงรวม (หัวข้อ + โค้ด + แถว + ป้าย) แล้วย่อทุกส่วนพร้อมกันให้พอดีการ์ด (ต่ำสุด 55 %) — ตรวจด้วย contact sheet ทุกขั้น |
| การ์ดโล่งครึ่งล่าง ตัวหนังสือเล็กบนจอมือถือ | ขนาดเริ่มต้นเล็ก (หัวข้อ 56, แถว 32) | ขยาย (หัวข้อ ≤ 74, แถว 38/48, ป้าย 38) + ไอคอนจางใหญ่มุมการ์ด |
| หัวข้อ hook ทับขอบล่างมือถือ | มือถือกว้าง 380 สูงลงมาถึงบรรทัดหัวข้อ | ตอน TOOL ใช้ `w: 330` |
| `sheet.mjs` ถ่ายภาพนิ่งคนละจังหวะกับคลิปจริงในตอนที่อัดเสียงแล้ว + ฉาก `pipe` ได้ภาพเดียวทั้งฉาก | เรียก `layout(ep)` ไม่ส่งเสียงที่อัดไว้ (ใช้เวลาประมาณ) · 1 ภาพต่อฉาก | `layout(ep, loadVo(code))` · ฉาก `pipe` = 1 ภาพต่อขั้น · ภาพย่อ 360×640 |

---

## T174: เสียงพากย์ AI ของซีรีส์ — TTS free tier ได้ 10 ครั้ง/วัน, Live ไม่ได้ถูกสร้างมาอ่านบท, key ใน secrets.h ใช้ไม่ได้

**วันที่:** 2026-11-07 · **งาน:** `media/video-series/remotion/scripts/make-vo.mjs` ([[23-Video-Series-Plan]])

| อาการ / ข้อจำกัด | ต้นเหตุ | แก้ |
|---|---|---|
| `gemini-3.8-flash-tts` free tier = 3 RPM · 10K TPM · **10 RPD** (ผู้ใช้ดูใน AI Studio) — ทั้งซีรีส์ ~400 บรรทัด | โควต้า free tier ของโมเดล TTS | ใช้ `gemini-3.8-live` (ตัวเดียวกับบอร์ด, free tier ไม่จำกัดต่อวัน) อ่านทีละบรรทัดแทน — ผู้ใช้เลือก "แบบ ก" |
| Live เป็นโมเดลคุย อาจเรียบเรียงใหม่ / ตอบคำถามในบท / เติม "ได้เลย" | ไม่ได้ออกแบบมาอ่านบทตามตัว | session ใหม่ต่อบรรทัด + system instruction "อ่านข้อความใน «» ตามตัว ห้ามเติม" + เทียบคำที่ Live ถอดเสียงกลับมา (`outputAudioTranscription`) กับบท — ตัดช่องว่าง/วรรคตอน แปลงตัวเลขเป็นคำไทย, ต่ำกว่า 0.8 หรือยาวเกิน 1.4 เท่า = อ่านใหม่ (สูงสุด 4 ครั้ง) ไม่ผ่าน = ⚠ ให้ฟังเอง |
| ตรวจด้วย `outputTranscription` แล้วยังพลาด: บางครั้งว่างทั้งที่มีเสียง, ครั้งหนึ่งเป็นความคิดของโมเดล ("The user wants me to read…") ทั้งที่เสียงถูก | output transcription ของ Live = ข้อความที่โมเดลตั้งใจพูด (ยังมี « » ติดมา) ไม่ใช่การฟังเสียงจริง | ตรวจจากเสียงจริงด้วย `gemini-3.5-transcribe-live` ทุก take (ส่งเสียง + เงียบ 1 วิ + `audioStreamEnd`, ข้อความ = finals + interim ท่อนสุดท้าย) · `--verify` ฟังทุก take ที่มีอยู่ · ผลจริงที่จับได้: "แล้วคุย" → "เล่าขุย", **"2026" → "2526"** (ตัวเลขในคำถอดต้องตรงกับบท = ไม่งั้นอัดใหม่), คำแรก/คำท้ายหาย — อัดใหม่ผ่านหมด |
| คำท้ายหายในคำถอด ("…พิมพ์คำถามไม่") | ใช้ finals อย่างเดียว ท่อนสุดท้ายยังเป็น interim | finals + interim ที่ค้าง · ตัดเงียบหัวเสียงเหลือ 100 ms (เสียง ม ของ "ไม่" เบา) |
| เสียงรวม true peak +0.1 dBTP ทั้งที่ตั้ง limiter −1 dB | `alimiter` ค่าเริ่ม `level=enabled` ดันเสียงกลับขึ้น 0 dBFS | `alimiter=limit=0.89:level=disabled` → CORE-01: −16.9 LUFS, −0.8 dBTP |
| ผู้ใช้ฟังแล้ว: เสียง "หลุดคาแรกเตอร์ หลุดโทน" อารมณ์แข็ง (วัดได้: pitch แต่ละบรรทัดห่างกันถึง −3.0 … +2.9 semitone) | session ใหม่ทุกบรรทัด = สุ่มน้ำเสียงใหม่ทุกครั้ง ไม่มีบรรทัดก่อนหน้าให้ยึด | **session เดียวต่อเสียง** อ่านเรียงบรรทัด + บททั้งตอนใน system instruction (ไว้ดูบริบท) + สไตล์ของผู้ใช้ "Upbeat, enthusiastic podcast intro with a bright vocal smile and brisk tempo" · วัด pitch (autocorrelation) ทุก take ห่างค่ากลาง > 2.5 semitone = อ่านใหม่ 1 รอบ (อุ่นเครื่องด้วย 2 บรรทัดก่อนหน้า) เก็บอันที่ใกล้กว่า · ความดังเท่ากันทุกบรรทัด (rmsDb → −20 dBFS) |
| สไตล์ใหม่ช้าลง (8.3 ตัว/วิ จากเดิม 10.9) ทั้งที่ขอ brisk tempo · ตัววัด tone ตอนแรกลงโทษบรรทัดที่พูดเร็ว | บริบท "performer" ทำให้อ่านแบบเน้นจังหวะ | prompt "brisk and punchy, no pauses inside a line" + บรรทัดที่ช้ากว่า 10.5 ตัว/วิ ถูกเร่งตอนผสม (`atempo` เสียงไม่เพี้ยน สูงสุด 1.25×) · tone ดูแค่ pitch (+ ความเร็วที่ผิดปกติมาก 0.6× / 1.7×) → CORE-01: 10.2 ตัว/วิ, ความดัง ±2.4 dB |
| "ปัญหาที่สอง" ถูกตีว่าตัวเลขผิดทุกรอบ | คำถอดเขียน "ที่ 2" แต่บทเขียนเป็นคำ | เทียบตัวเลขเฉพาะเมื่อบทมีตัวเลขเอง |
| ตอนอัดทุกตอน: take ดีถูกตีตก 4 รอบ — "บิตคอยน์" ถอดได้ "Bitcoin", "แฟลชเฟิร์มแวร์" ได้ "flash firmware", "หนึ่ง หุ่น 3D" ได้ "1 หุ่น 3D" (ตัวเลขไม่ตรง) | ตัวถอดเสียงเขียนคำทับศัพท์เป็นอังกฤษ · กฎตัวเลขเทียบลำดับตัวเลขทั้งหมด | รายการคำทับศัพท์ `LOANWORDS` สลับเป็นตัวสะกดของบทก่อนเทียบ · ตัวเลขในบททุกตัวต้องมีในคำถอด (เป็นคำหรือตัวเลขก็ได้) · สคริปต์ต่างกัน (ไทย/อังกฤษ) ที่รายการไม่รู้จัก: ผ่านถ้าข้อความของโมเดลเองตรง ≥ 0.9 และคำถอด ≥ 0.5 — ยังจับ "2526" และ "เล่าขุย" ได้ |
| รัน make-vo 2 ตัวพร้อมกัน (เร็วขึ้นเท่าตัว) เสี่ยงลบ take ของกันและกัน / อ่านไฟล์ครึ่งๆ | ขั้นลบ take ที่ไม่มี manifest ใช้ ทำตอนจบโปรเซส · เขียน manifest / `vo.gen.ts` ทับตรงๆ | `--no-prune` ตอนรันคู่ · เขียนไฟล์ชั่วคราวแล้ว rename (ลองซ้ำถ้า Windows ล็อกไฟล์) |
| EP00 / CORE-03 (ทำมือ) ซับมีช่วงเวลาตายตัว สั้นกว่าเสียงจริง (เช่น 1.75 วิ กับประโยคที่พูด ~3 วิ) | `timeline.ts` เขียนเวลาไว้ก่อนมีเสียง | `src/engine/warp.ts`: ยืดช่องซับให้พอดีเสียง (ไม่หด) ช่องว่างคงเดิม เวลาอื่นทั้งหมด (T, จุดเสียง SFX) เลื่อนตามแบบเส้นตรงเป็นช่วงๆ — ภาพกับ build-audio ใช้ฟังก์ชันเดียวกัน |
| ทดลองครั้งแรก: `closed 1007 API key not valid` ทุกบรรทัด | key ใน `include/secrets.h` เป็นตัวเก่า (บอร์ดใช้ key ที่ตั้งผ่าน Studio / NVS) | สคริปต์อ่าน `GEMINI_API_KEY` ก่อน, เจอ 1007 / PERMISSION_DENIED หยุดทันทีไม่ลองซ้ำ · ข้อความ error ถูกลบ key ออกก่อนพิมพ์ |
| ซับกับเสียงจะไม่ตรงกัน ถ้าใช้เวลาประมาณ (~10.5 ตัว/วิ) | ความยาวเสียงจริงไม่เท่าค่าประมาณ | `layout(ep, vo)` ใช้ความยาวของ take จริง (+0.12 วิ) · `build-audio.mjs` วางเสียงตามเวลาซับ, −16 LUFS, SFX ถูก sidechain กดลงตอนมีเสียงพูด, limiter −1 dBFS — ทดสอบด้วยเสียงหลอก (sine) บน CORE-01 แล้ว |

---

## T173: เครื่องสร้างตอน — หัวข้อไทยตัดบรรทัดครึ่งจอ, ป้ายค้างข้ามขั้น, สคริปต์ PowerShell ทำไฟล์ .txt เสีย

**วันที่:** 2026-11-07 · **งาน:** สร้างครบ 32 ตอนด้วย `media/video-series/remotion/src/engine/` ([[23-Video-Series-Plan]])

| อาการ | ต้นเหตุ | แก้ |
|---|---|---|
| หัวข้อสั้นๆ ขึ้น 2 บรรทัด ("ปัญหา 1: พิมพ์ / ไม่ถูก") | กล่อง `position: absolute` ที่ `left: 540` + `translate(-50%)` กว้างได้แค่ครึ่งจอ (shrink-to-fit ถึงขอบขวา) | `whiteSpace: "pre"` (ตัดบรรทัดเฉพาะ `\n` ที่ใส่เอง) + ขนาดตัวอักษรคำนวณจากความยาวที่มองเห็น (`vlen` ไม่นับสระบน/ล่าง วรรณยุกต์) |
| หัวข้อของฉาก hook ขึ้นช้า (หลังพากย์จบ) / คำถามปิดท้ายทับป้าย "ตอนหน้า" | ของในฉากถูกวางหลังประโยคทั้งหมด · ตำแหน่งตายตัวไม่ดูจำนวนบรรทัด | หัวข้อ hook / คำถาม outro ขึ้นตั้งแต่ต้นฉาก · ป้ายถัดไปวางใต้ความสูงจริงของคำถาม |
| ป้ายรอง ("16 สถานีไทย") ค้างไปถึงขั้นต่อไป | ป้ายแสดง "อันล่าสุด" ไม่ดูหัวข้อ | ป้ายผูกกับหัวข้อของมัน — หัวข้อใหม่ที่ไม่มีป้าย = ไม่มีป้าย |
| ไฟล์ .txt 4 ตอนตัวอักษรเพี้ยน ("S3 02", "อัวใหญ่") | สคริปต์แทนข้อความใน PowerShell: `@(@('เดิม','ใหม่'))` คู่เดียวถูกแตกเป็นสตริง 2 ตัว → `$pair[0]` กลายเป็นตัวอักษรแรก แล้ว `.Replace(char,char)` ทั้งไฟล์ | เขียน 4 ไฟล์ใหม่ทั้งไฟล์ + สร้างบทพากย์ใหม่ด้วย `export-vo.mjs` · ต่อไปแก้ข้อความด้วย Edit tool หรือ `,@(...)` ใน PowerShell |

---

## T172: ชุดสร้างคลิป v2 — `npm` ไม่รู้จักใน terminal เดิม, ซับไทยตัดกลางคำ, หุ่น Godot ในคลิปเล็กไป

**วันที่:** 2026-11-07 · **งาน:** แผนซีรีส์ v2 + EP00 สไตล์ใหม่ ([[23-Video-Series-Plan]], `media/video-series/`)

| อาการ | ต้นเหตุ | แก้ |
|---|---|---|
| `npm run render:ep00` ใน PowerShell: "npm is not recognized" | terminal เปิดไว้ก่อนติดตั้ง Node.js (PATH เก่า) + สั่งจากรากของ repo ซึ่งไม่มี `package.json` ของคลิป | เปิด terminal ใหม่ (หรือ `$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')`) แล้ว `cd media\video-series\remotion` ก่อน |
| ซับ "…แอปมือถือ" ขึ้นบรรทัดใหม่เป็น "มือ / ถือ" | Chrome ตัดบรรทัดภาษาไทยตามพจนานุกรมคำ — "มือถือ" ถูกมองเป็น 2 คำ เมื่อซับยาวเกินกล่อง | ย่อซับให้อยู่บรรทัดเดียว (≤ ~28 ตัวอักษรที่ 46 px, รวมป้าย "ผม:" / "Jarvis:") · ข้อความในกล่อง/บับเบิล (CORE-03 "ทองคำให้ / หน่อย") ใส่ `\n` ตรงจุดที่ตัดได้ + `whiteSpace: "pre-line"` · ตรวจทุกตอนด้วย contact sheet |
| หุ่นจาก `tools/p4_avatar/render_frames.gd` ใช้ในคลิปไม่ได้ตรงๆ | เฟรมของบอร์ดไม่มีดวงตา (บอร์ดวาดตาเอง) และหุ่นเล็ก ~40 % ของเฟรม | สคริปต์ใหม่ `media/video-series/tools/avatar_frames.gd` (เปิดตา, ปากขยับเองตอนพูด, `fov` 24 → หุ่น ~60 % ของเฟรม, ท่าชี้ด้วย `pet.present("R")`) · `make_avatar.py` แปลงเป็น webp + `avatarClips.gen.ts` |

**ผล:** หุ่น 10 ท่า (idle talk happy wave love surprised sad sleepy point point_talk) 600×700 30 fps ~20 MB (git-ignore) · EP00 render ใหม่ → `media/video-series/episodes/EP00-trailer/EP00.mp4` (คัดลอกเองจาก `build-audio.mjs`)

---

## T171: ชุดสร้างคลิป (Remotion + claude-animation) ใส่เสียงไม่ได้บน Windows — ไม่มี ffprobe / ffmpeg ของ Remotion ไม่มี `alimiter`

**วันที่:** 2026-11-06 · **งาน:** render EP00 ของซีรีส์วิดีโอ ([[23-Video-Series-Plan]], `media/video-series/remotion/`)

| อาการ | ต้นเหตุ | แก้ |
|---|---|---|
| `claude plugin …` ใน PowerShell: "not recognized" | CLI ของแอป desktop ไม่อยู่บน PATH | เรียก `claude.exe` เต็ม path ใน `%LOCALAPPDATA%\Claude-Data\…\claude-code\<ver>\` |
| `sound.mjs`: `spawnSync ffprobe ENOENT` | `pip install imageio-ffmpeg` ให้แค่ ffmpeg ไม่มี ffprobe | `scripts/build-audio.mjs` ใช้ ffprobe ที่มากับ `@remotion/compositor-win32-x64-msvc` |
| `No such filter: 'alimiter'` | ffmpeg ของ Remotion เป็นรุ่นตัดฟิลเตอร์ (ใช้ render อย่างเดียว) — และถูกเลือกก่อนเพราะโฟลเดอร์เดียวกับ ffprobe อยู่บน PATH | เช็ค ffmpeg **ก่อน** เพิ่มโฟลเดอร์ของ Remotion · ใช้ ffmpeg ตัวเต็มของ imageio คัดลอกเป็น `.tools/ffmpeg.exe` ไว้หน้าสุด |
| `sound.mjs` เรียก `sh -c ffmpeg …` | สคริปต์ของ skill เขียนสำหรับ POSIX | เพิ่ม `C:\Program Files\Git\usr\bin` (sh ของ Git for Windows) ท้าย PATH |

**ผล:** `npm run render:ep00` → `out/EP00.mp4` 1080×1920 50 วิ, −16.1 LUFS, true peak −2.9 dBTP (render ภาพ ~2 นาที)

---

## T170: % แบตกระโดด (S3: ถอด USB 100→90 % ใน 1 นาที, เสียบกลับ 90→100 % ในไม่กี่วินาที) + P4 ขึ้น "USB" ตลอดหลังถอดสาย

**วันที่:** 2026-11-06 · **ผู้ใช้:** ต่อแบต LiPo 3.7 V 2000 mAh ทั้งสองบอร์ด ตั้งการแสดงแบตเป็น "อัตโนมัติ (USB / แบต)" ·
S3: ถอด USB แล้ว % ลดทีละ 1 จาก 100 → 90 ในไม่ถึงนาที แล้วช้าลง เสียบกลับ 90 → 100 ในไม่กี่วินาที · P4: ถอดสายแล้วยังขึ้น `USB`

**สาเหตุ (บอร์ดวัดได้อย่างเดียวคือแรงดันขั้วแบต — ไม่มีชิปวัดพลังงาน):**
1. **% = แรงดันดิบผ่านตัวกรอง ~6 วิ** แรงดันโกหกทั้งสองทาง: ตอนเสียบ ไอซีชาร์จดันขั้วแบตขึ้นไป 4.20 V (CV) = "100 %" ทันที ·
   ตอนถอด กระแสของบอร์ดเองทำให้แรงดันตก (sag + surface charge หาย) ~60–100 mV = "90 %" ทั้งที่แบตยังเต็ม → อาการของ S3 ตรงตัว
2. **โหมดอัตโนมัติเชื่อว่ามีแบตเมื่อแรงดัน < 4.02 V (~80 %) 5 วิเท่านั้น** (ออกแบบไว้แยก "USB ไม่ต่อแบต" ที่ไอซีชาร์จลอยแรงดัน ~4.16 V) →
   แบตที่เพิ่งชาร์จเต็มอยู่เหนือ 4.02 V นานเป็นชั่วโมง = P4 ขึ้น `USB` ตลอด (S3 แสดง % ได้เพราะบูตนั้นเคยเห็นแรงดันต่ำกว่า 4.02 V มาก่อน)
3. วัดบน P4 (คำสั่งใหม่ `bat`): เสียบ PC แบตเต็ม อ่านได้ **4161 mV** (ADC ขา 53 วัดขั้วแบตจริง ไม่ใช่ไฟ 5V ของ IP5306 — แต่ต่ำกว่า 4.20 V ~40 mV)
   → เกณฑ์ "≥ 4.17 V = เต็ม" ใช้กับ P4 ไม่ได้ · S3 อ่านได้ ~4210 mV

**แก้ (`src/util/BatteryGauge.h` = `firmware-p4/src/util/BatteryGauge.h`, host test `test_battery.cpp` 9 ชุด):**
- **แยก USB / แบตจากการกระโดดของแรงดัน:** ตกต่ำกว่าระดับช้า ≥ 40 mV 3 วิ = ถอดสาย (บอร์ดที่ไม่มีแบตจะดับ ไม่มีทางเห็นการถอด → ถอดได้ = มีแบตแน่นอน) ·
  ขึ้นเหนือระดับช้าทุกตัว ≥ 60 mV 3 วิ = เสียบสาย · **สัญญาณ USB จาก PC** (`HWCDC::isPlugged()` = SOF ของ host บน USB-Serial-JTAG) ตัดสินทันทีเมื่อเสียบคอม ·
  ตาข่ายกันพลาด: "แบต" แต่ ≥ 4.19 V 30 วิ = เสียบ, "USB" แต่แรงดันลดต่อเนื่อง 5 นาที (≥ 20 mV) = ถอด
- **% เดินช้าและทางเดียว:** บน USB ขึ้นอย่างเดียว ≤ 1 %/นาที · บนแบตลงอย่างเดียว ≤ 1 %/นาที (เร็วขึ้น 1 %/10 วิ เมื่อ ≤ 20 % หรือห่างเป้า > 15 %) ·
  บนแบตใช้ "ระดับพัก" (ขึ้นตาม ~20 วิ ลงตาม ~10 นาที, ต่ำกว่า 3.7 V ~2 นาที) + ชดเชย sag (S3 50 mV, P4 80 mV) — เสียง AI/Wi-Fi ที่ดึงกระแสเป็นวินาทีไม่ทำให้ % ร่วง ·
  บน USB เป้า 100 % เมื่อ ≥ 4.17 V หรือแรงดันนิ่ง (≤ 6 mV) 5 นาทีที่ ≥ 4.10 V (= ไอซีชาร์จถือแรงดันปลาย ใช้ได้กับ ADC ที่อ่านต่ำแบบ P4)
- **เสียบ USB + มีแบต = `% ⚡`** (สายฟ้าบนไอคอนแบต, `UiStatus.charging`) · ไม่มีแบต/ยังไม่รู้ = `USB` เหมือนเดิม · `status` / `diag`: `battery_charging`
- คำสั่ง console **`bat`** → `BAT raw … fast/slow/avg/rest … source … host … present … charging … target/shown/display … rise … full …`
- ADC เฉลี่ย 16 ครั้ง (เดิม 4) + median 5 วินาที

**ทดสอบโดยผู้ใช้ (แบต 2000 mAh):** S3 ถอด/เสียบไม่มีอาการ % ปกติ · P4 เสียบ = `% ⚡` ทันที, บูตบนแบต 99 % ไม่ลดเร็ว ·
**P4 รีเซ็ต 1 ครั้งทุกครั้งที่ถอดสาย USB (เสียบไม่รีเซ็ต):** เพิ่ม `reset_reason` ใน `diag` (Studio: "สาเหตุที่บูตครั้งนี้") → ถอดแล้วเสียบกลับ
อ่านได้ **`power on`** = ไฟดับทั้งบอร์ด ไม่ใช่ brownout / panic / watchdog → **ฮาร์ดแวร์** แก้ในเฟิร์มแวร์ไม่ได้: ตอนถอด USB ชิป IP5306 ต้องสลับจากส่งไฟ USB ผ่าน
ไปเป็น boost จากแบต ช่วงสลับ VOUT (5V ที่เลี้ยงทั้ง TLV62569 3V3 + NS4150) ขาดชั่วขณะ — โหลดของ P4 (จอ MIPI + backlight, C6, PSRAM) มากเกินกว่า
ตัวเก็บประจุบนบอร์ดจะประคองไว้ได้ (อาการเดียวกับบอร์ด IP5306 รุ่นอื่น) · แนวทาง: ตัวเก็บประจุ low-ESR 470–1000 µF ≥ 10 V คร่อม VOUT–GND ใกล้ IP5306,
หรือใช้ไฟ 5V ภายนอกเข้า CN2 · บันทึก: บอร์ดบูตกลับเองบนแบต ความจำ/การตั้งค่าไม่หาย, ตัววัดแบตบูตบนแบตแล้วถูกต้อง (source battery ทันที)

**ข้อจำกัดที่เหลือ:** บูตขณะเสียบ USB อยู่ ด้วยแบตที่เต็ม แยกไม่ออกจาก "ไม่มีแบต" → ขึ้น `USB` จนกว่าจะถอดสายครั้งแรก (แล้วจำได้จนรีบูต) ·
ค่า sag ต่อบอร์ดเป็นค่าประมาณ (ยังไม่ได้วัดตอนใช้แบตจริง — ดูจาก `bat`: `rest` ตอนพักกับตอนใช้งาน) · บอร์ดจิ๋วไม่ได้แก้ (ค่าเริ่มต้นไม่มีขาวัดแบต)

---

## T169: บอร์ดจิ๋ว (XH-S3E-AI / Xmini-C3) จะอัปเดตผ่าน Wi-Fi ด้วยไฟล์ของ ES3C28P + ช่อง SSID ใน Studio เปลี่ยนเครือข่ายหลักโดยไม่ตั้งใจ

**วันที่:** 2026-11-05 · เจอจากการตรวจโค้ด commit `2a01cc2` → `9cc4872` (ยังไม่เกิดจริง: ยังไม่มี release ใหม่หลังเพิ่มบอร์ดจิ๋ว)

**อาการ / ความเสี่ยง:**
1. `firmware-s3-mini/` และ `firmware-c3-mini/` คัดลอก `OtaUpdater` ของ S3 มาโดยไม่มี `OTA_ASSET_VARIANT` → `ota::parseRelease()` หา `*-app.bin`
   ซึ่งเป็นไฟล์ของ ES3C28P · Xmini-C3 จะถูกปฏิเสธด้วย chip id ในหัว image (ไม่พัง แต่อัปเดตไม่ได้) ·
   **XH-S3E-AI เป็น ESP32-S3 เหมือนกัน → ติดตั้งผ่านและบูตเป็นเฟิร์มแวร์ของบอร์ดอื่น** (ขา/จอผิด ต้องแฟลชใหม่ผ่าน USB)
   และ `make_release.py` / `publish_release.py` ก็ยังไม่สร้างไฟล์ของบอร์ดจิ๋ว
2. ESP32-AI Studio (ส่วนที่ยังไม่ commit หลัง `9cc4872`) ตั้งช่อง SSID ในแท็บตั้งค่าเป็น **เครือข่ายที่บอร์ดต่ออยู่** ซึ่งอาจเป็นเครือข่ายสำรองที่จำไว้
   → ผู้ใช้จะเปลี่ยนรหัสของเครือข่ายหลักแล้วกด "บันทึก Wi-Fi" = `set ssid <เครือข่ายสำรอง>` เครือข่ายหลักย้ายไปโดยไม่ตั้งใจ

**วิธีแก้ไข:**
- `OTA_ASSET_VARIANT` = `"-xh-s3e-ai"` / `"-xmini-c3"` ใน `src/app/AppConfig.h` ของแต่ละบอร์ด + ส่งให้ `parseRelease()` (เหมือน P4 `"-p4"`)
- `make_release.py` เพิ่มบอร์ด `xh-s3e-ai` / `xmini-c3` (`--board`, ค่าปกติ all) → `-factory-xh-s3e-ai.bin` / `-app-xh-s3e-ai.bin`,
  `-factory-xmini-c3.bin` / `-app-xmini-c3.bin` · `publish_release.py` อัปโหลดทุกบอร์ดใน `make_release.BOARDS` และเช็ค `FIRMWARE_VERSION` ครบทั้ง 4 โปรเจกต์
- host test `ota_release_parse`: ทั้งสองบอร์ดไม่หยิบ `-app.bin` และ ES3C28P ไม่หยิบไฟล์ของบอร์ดจิ๋ว
- Studio `_update_wifi_ui`: ช่อง SSID = เครือข่ายหลักที่ตั้งไว้เสมอ (เครือข่ายที่ต่ออยู่แสดงในบรรทัดสถานะ) · เติมจากเครือข่ายที่ต่ออยู่เฉพาะเมื่อยังไม่มีเครือข่ายหลักและช่องว่าง

**ยังไม่ได้ทำ:** แอปมือถือ (`FlashPlan.kt`) รู้จักแค่ S3 / P4 จาก chip id — XH-S3E-AI จะถูกมองเป็น S3 และเสนอไฟล์ของ ES3C28P

**เอกสารที่เกี่ยวข้อง:** [[13-OTA-Update]] | [[22-Mini-OLED-Boards-XHS3E-XminiC3]] | [[10-PC-Studio-App]]

---

## T168: ดึงข้อมูลฝน ThaiWater ทั้งประเทศแล้วบอร์ดค้างถาวร (`stage "water: parse stations" for 45..150 s`)

**วันที่:** 2026-11-02 · เจอบนบอร์ด ESP32-P4 ขณะต่อ hotspot มือถือ `HONOR X9d` และถาม *"ปริมาณน้ำฝนสะสมสูงสุดจังหวัดไหน"* (`water {"action":"rain"}` → `public/rain_24h` ทั้งประเทศ ~630 KB gzip / 4.85 MB JSON) — โค้ดชุดเดียวกันบนทั้ง `firmware-p4/` และ `src/` (ESP32-S3) จึงแก้ทั้งสองบอร์ดพร้อมกัน (ดู [[19-ESP32-P4-JC4880P443C#T168]])
- **อาการจาก log:**
  - `09:23:42` รอบแรกโหลดได้ `88,976 B on the wire` (แตกได้ `556,625 B JSON`) แล้วเน็ตสะดุด 6 วิ → `stalled - trying again`
  - `09:23:43` ขึ้นเตือนหลอก `[Mic] ⚠ ส่งเสียงพูดแล้วแต่ AI ไม่ได้ยิน/ไม่ตอบใน 8 วิ` ทั้งที่บอร์ดกำลังดึงข้อมูล tool อยู่
  - `09:24:18` ผู้ใช้พูดแทรก → `[Tool] 1 call(s) cancelled by the server` และสั่ง `water {"days":1,"action":"rain"}` ใหม่ แต่ task `webTools` ยังติดค้างอยู่ในงานแรก (`09:24:28 [Web] job stuck? stage "water: parse stations" for 45 s ... 150 s`) หน้าจอและทัชค้างสนิท และ `09:25:22` บอร์ดตัดเข้า `[Agent] Sleeping` ทั้งที่งานยังค้าง
- **ต้นเหตุหลัก (Infinite Zero-Padding Loop ใน ROM `tinfl` ที่ Priority 4):**
  1. ใน `GzipHttpStream::fill()` โค้ดเดิมส่งแฟล็ก `more ? TINFL_FLAG_HAS_MORE_INPUT : 0` ให้ `tinfl_decompress` ใน ROM ของ ESP32 เมื่อ `bodyRead()` สะดุด/หมดข้อมูลกลางคัน (`more == false`, `inSize == 0`) การล้างแฟล็ก `TINFL_FLAG_HAS_MORE_INPUT` บอก `miniz` (`TINFL_GET_BYTE`) ว่าห้ามคืน `NEEDS_MORE_INPUT` แต่ให้**สังเคราะห์ไบต์ `0x00` ป้อนเข้าตัวถอดรหัสไม่จำกัด**
  2. เมื่อสตรีมขาดกลางบล็อก Huffman ที่รหัส `000...` ตรงกับตัวอักษร/ตัวเลขทั่วไป (ไม่ใช่รหัสจบบล็อก EOB 256) `tinfl` จะพ่นอักขระปลอมเต็มบัฟเฟอร์ 32 KB คืน `TINFL_STATUS_HAS_MORE_OUTPUT` ตลอดกาล ส่วน `ArduinoJson` ก็อ่านข้ามสตริง/ตัวเลขปลอมวนไม่รู้จบ โดยไม่แตะเน็ต (`delay(2)`) อีกเลยเพราะ `_eof == true`
  3. task `webTools` รันบน **Core 1 ที่ priority 4** จึงกิน CPU 100 % บล็อก `ui` (จอ + ทัช, priority 3), `wakeword` (priority 3) และ `loopTask` (serial console, priority 1) ค้างถาวร ขณะที่ `agent` (priority 5) ยังพิมพ์ `job stuck?` ทุก 15 วิได้
- **บั๊กร่วมที่พบและแก้ไขพร้อมกัน:**
  - **ข้อมูลแหว่งเงียบ (`WaterTools.cpp` & header gzip):** `while (s->findUntil(",", "]"))` คืน `false` ทั้งตอนเจอ `"]"` และตอน EOF/stall — หากเน็ตตัดหลัง `}` พอดีจะเผลอแคชอันดับจังหวัดที่โหลดมาครึ่งเดียวไว้ 10 นาที, และ `skipGzipHeader()` เดิมไม่เช็ค EOF (`< 0`)
  - **พูดแทรกแล้วงานเก่าไม่หยุด (`onToolCallCancellation`):** เดิมแค่พิมพ์ log แต่ไม่ยกเลิกงานใน `WebTools`
  - **เตือน "AI ไม่ตอบใน 8 วิ" หลอก + ตัดหลับระหว่างรอ tool:** `endUtterance` ตั้ง `_replyWatchAt` ทับหลัง Server VAD เรียก tool ไปแล้ว และ `handleSleepAndRestarts` ไม่ได้เช็ค `!_webPending`
- **การแก้ไข:**
  1. แยก `util/GzipInflate.h` บังคับส่ง `TINFL_FLAG_HAS_MORE_INPUT` ให้ `tinfl_decompress` **เสมอ** (เมื่อข้อมูลหมดจะคืน `TINFL_STATUS_NEEDS_MORE_INPUT` แล้วออกจากลูปทันทีพร้อมตั้ง `_truncated = true`) + เช็ค EOF ใน `gzip::skipHeader()` + เช็ค `_deadline` / `gAbortCurrentJob` ใน `GzipHttpStream` + เรียก `delay(1)` ทุก 15 ms (`yieldIfBusy()`) ไม่ให้บล็อก UI
  2. เพิ่ม `thaiwater::parseJsonArrayItems()` บังคับตรวจ `,` หรือ `]` จริงหลังทุกสถานี รองรับ `"data":[]` และรีเซ็ตวันที่เมื่อลองใหม่
  3. เพิ่ม `WebTools::cancelId()` / `cancelTag()` ยกเลิกดาวน์โหลดทันที (~1 ms) เมื่อผู้ใช้พูดแทรกหรือเข้าโหมดหลับ และไม่ส่ง `toolResponse` ของ ID ที่ถูกยกเลิกแล้ว
  4. แก้ `AgentMic.cpp` และ `AgentRoutines.cpp` ไม่ให้เตือนไม่มีคำตอบหลอกและไม่ให้ตัดหลับขณะ `_webPending > 0`
  5. เพิ่ม host unit tests `thaiwater_stream_stall_and_truncation` จำลองครบทั้ง 3 กรณี (`3,480 checks, 0 failures`)

---

## T167: ESP32-P4: Wi-Fi ด้านหน้าจอรับสัญญาณอ่อนกว่า S3 (-70 vs -45 dBm) + review เชิงลึกแก้ 6 จุด (High–Medium)

**วันที่:** 2026-11-02 · ตรวจวิเคราะห์ RF ฮาร์ดแวร์ + code review เชิงลึกทั้งโปรเจกต์ `firmware-p4` — รายละเอียดครบที่ [[19-ESP32-P4-JC4880P443C#T167]]
- **Wi-Fi ด้านหน้าจอรับสัญญาณอ่อน (`-60…-75 dBm` เทียบ S3 `-45…-50 dBm` ที่ระยะเท่ากัน):**
  - **สาเหตุ:** โมดูล `JC-ESP32P4-M3` ใช้เสาอากาศเซรามิก SMD รุ่น **`CA-C03`** วางซ้อนอยู่ด้านหลังแผ่นเหล็กชิลด์ของจอ 4.3" MIPI-DSI เต็มพื้นที่ (ต่างจาก ES3C28P ที่เสา PCB Meander ยื่นพ้นขอบจอ) ทำให้แผ่นเหล็กบังคลื่นด้านหน้า 15–20 dB และ detune ความถี่ (ฝั่งเฟิร์มแวร์ตั้ง TX power สูงสุด 20 dBm และปิด power-save อยู่แล้ว)
  - **ยืนยันบนบอร์ดจริง:** ผู้ใช้หมุนบอร์ดจากหันหน้าจอ (`-60 dBm`) เป็นหันด้านหลัง PCB เข้าหา Hotspot → สัญญาณดีขึ้นเป็น **`-45 dBm`** เท่าบอร์ด S3 ทันที (บอร์ดมีขั้ว **`F3` IPEX** บนโมดูลสำหรับย้าย R 0 Ω ต่อเสานอกได้หากใส่กล่องทึบ)
- **แก้จุดบกพร่องและความเสี่ยงทางเทคนิค `firmware-p4` ครบ 6 จุด (High / Medium-High + Medium):**
  1. **`describeBoard()` (`about_me`) & `control_led`:** แก้ข้อมูลบอร์ดจาก `ES3C28P (ESP32-S3)` เป็น `Guition JC4880P443C (ESP32-P4 + ESP32-C6 Wi-Fi 6, 4.3" 480x800, OV02C10, RS485)` เพิ่มสถานะ `camera` / `modbus_rs485` และไม่ประกาศ tool `control_led` เมื่อบอร์ดไม่มีไฟ LED (`hasLed() == false`)
  2. **Cache Coherency (`RobotAvatar::draw`):** เรียก `esp_cache_msync(..., ESP_CACHE_MSYNC_FLAG_DIR_C2M)` ก่อนให้ Hardware JPEG DMA ถอดรหัสลงบัฟเฟอร์ PSRAM เดิมที่ CPU เพิ่งวาดตา (`drawEyes`) กัน dirty cache line เขียนทับภาพเฟรมใหม่
  3. **Hardware JPEG Decoder ชนกัน (`ui open splash`):** ให้ `SplashScreen::begin(sharedDecoder)` ยืม JPEG decoder ของ `RobotAvatar` เมื่อเปิดซ้ำขณะรันอยู่ แทนการจอง engine ตัวที่ 2 ซึ่งฮาร์ดแวร์ P4 มีเพียงชุดเดียว
  4. **`TextModelClient::_busy` Race & `handleConsolidation` ชน `BgJob`:** เปลี่ยน `_busy` เป็น atomic counter `_pending` คลุมตลอดอายุงานในคิว แยก `_bgModel` จาก `_consolidateModel` และเช็ค `bgActive()` ไม่ให้สรุปความจำแทรกระหว่างที่ `BgJob` กำลังค้นข้อมูล
  5. **`Camera::capture` `MAP_FAILED` & Resource Leak ตอน init ล้มเหลว:** เช็ค `mmap() == MAP_FAILED` อย่างถูกต้อง และคืนทรัพยากรครบทุกกิ่ง error ใน `Camera::begin()` และ `WakeWord::begin()`
  6. **ล็อกบัส I2C ร่วม (`GPIO 7/8` — GT911 + ES8311 + OV02C10 SCCB):** เปลี่ยน `I2cBus` เป็น Recursive Mutex + RAII `scopedLock()` ครอบคลุมทั้งลำดับอ่านทัช `TouchGT911::read()` และคำสั่ง SCCB ของ `Camera` (ปลดล็อกระหว่างรอ `VIDIOC_DQBUF` ไม่ให้ทัชสะดุด)

---

## T165: ESP32-P4: เส้น EMA บนการ์ดแท่งเทียนล้นขอบล่างทับวันที่

**วันที่:** 2026-11-01 · เจอตอนถ่ายภาพการ์ด [[19-ESP32-P4-JC4880P443C#T165]]
- **อาการ:** การ์ด BTC รายวัน เส้น EMA50 (สีส้ม) ด้านซ้ายลากลงต่ำกว่ากรอบกราฟ ทับป้ายวันที่ "3/9/26"
- **สาเหตุ:** ช่วงราคาของกราฟคิดจากแท่งเทียน (+ แนวรับ/ต้านที่ใกล้) แต่ EMA50 ช่วงต้นหน้าต่างต่ำกว่านั้นมาก ·
  ลองครอบด้วย `setClipRect` แล้ว **ไม่มีผล** กับ `drawWideLine` บน sprite
- **แก้:** ตัดแต่ละช่วงของเส้น EMA ที่ขอบบน/ล่างของกราฟเอง (หาจุดตัดแบบเส้นตรง ช่วงที่อยู่นอกทั้งเส้นไม่วาด) · **ผล:** เส้นหยุดที่ขอบล่างพอดี

---

## T164: ESP32-P4: review — งานเบื้องหลังค้างถาวร / แย่งคิว / หมดเวลา, สัญญาณบันทึกซ้ำ และอีก 7 จุด

**วันที่:** 2026-11-01 · code review ของผู้ใช้ — ตารางครบอยู่ที่ [[19-ESP32-P4-JC4880P443C#T164]]
- **งานเบื้องหลังค้างถาวร:** `bgPump` คืนค่าเมื่อ "ยังรอผล" ก่อนถึงการเช็คเวลา 5 นาที — ผลที่ TextModelClient (คิวเต็ม 1 วิ) หรือ
  webTools (2 วิ) ทิ้งไปทำให้รอตลอด, 2 งานค้าง = สั่งงานใหม่ไม่ได้ · **แก้:** เช็คเวลาก่อน, นับจาก `millis()`
- **แย่งคิว:** ทุกคำค้นของรอบเข้าคิว 4 ช่องทีเดียว → `get_weather` ของผู้ใช้ได้ "busy" · **แก้:** ส่งทีละตัว
- **หมดเวลา (เจอตอนทดสอบ):** รอบ function calling ~13 KB ได้ `-11` หลัง 25 วิ (และครั้งหนึ่งรอ 60.9 วิ บนเน็ต hotspot ที่ไม่นิ่ง) ·
  **แก้:** คำขอ raw รอ 60 วิ + ลองรอบเดิมใหม่ 2 ครั้งเมื่อไม่มี HTTP status · **ผล:** ลองใหม่แล้วเสร็จ
- **สัญญาณซ้ำ:** ทุกครั้งที่ถาม view signals บันทึกใหม่ (multi = 4 แถว) · **แก้:** ข้ามเมื่อซ้ำภายใน 1 แท่ง · **ผล:** ถาม 2 ครั้ง = 1 แถว

---

## T163: ESP32-P4: get_weather ต่างประเทศใช้เวลาไทย / หลังพระอาทิตย์ตกแสดงเวลาขึ้นของเช้าวันนี้

**วันที่:** 2026-11-01 · เจอระหว่างปรับ tool สภาพอากาศ [[19-ESP32-P4-JC4880P443C#T163]]
- **อาการ 1:** ถามอากาศเมืองต่างประเทศ วัน "วันนี้" และเวลาในข้อมูลเป็นเวลาไทย
  - **สาเหตุ:** คำขอ Open-Meteo ตั้ง `timezone=Asia/Bangkok` ตายตัว · **แก้:** `timezone=auto` + ส่ง `local_time_zone` ให้ AI + หัวการ์ดบอก "GMT+9"
- **อาการ 2:** โตเกียว 21:00 การ์ดขึ้น "ขึ้น 06:02" = เวลาขึ้นของเช้าที่ผ่านมาแล้ว
  - **สาเหตุ:** ใช้ `daily.sunrise[0]` เสมอ · **แก้:** หลังเวลาตกของวันนี้ใช้ `sunrise[1]` (เทียบสตริง ISO เวลาท้องถิ่น) + `today.next_sunrise`
- **ผล:** โตเกียว: ตก 16:46, ขึ้นถัดไป 06:03, หัวการ์ด GMT+9

---

## T162: ESP32-P4: stack ของ task webTools ไม่พอสำหรับ tool การเงินชุดใหม่

**วันที่:** 2026-11-01 · เจอตอนผู้ใช้ถามว่า RAM เหลือเท่าไร (console `mem`)
- **อาการ:** RAM โดยรวมเหลือเยอะ (ภายใน 284 KB, PSRAM 10.5 MB) แต่ stack ของ `webTools` เหลือแค่ 1,372 ไบต์จาก 12 KB หลังใช้งานปกติ
- **สาเหตุ:** tool การเงินของ T160 (combined, patterns, smc, signals หลายกรอบ) คำนวณบน stack ของ task เดียวกัน —
  วัดหลังขยายแล้ว ใช้สูงสุด **13.0 KB** (เกิน 12 KB เดิม: stack อยู่ใน PSRAM จึงอาจทับหน่วยความจำข้างเคียงเงียบๆ แทนที่จะล้มทันที)
- **แก้:** `WebTools::begin` สร้าง task ด้วย 16 KB (`kStack`) · **ผล:** รัน tool หนัก 8 ตัวต่อกัน เหลือ 3.3 KB ไม่มีปัญหา

---

## T161: ESP32-P4: หน้าโหลดตอนบูตทำบอร์ดรีเซ็ตวน (task watchdog) / อ่าน robot.pak ช้า

**วันที่:** 2026-11-01 · เจอระหว่างทำหน้าโหลด [[19-ESP32-P4-JC4880P443C#T161]]
- **อาการ 1:** บูตแล้วรีเซ็ตวนที่ ~12 วิ — `task_wdt: IDLE0 (CPU 0)` ไม่ได้ทำงาน, CPU 0 = splash
  - **สาเหตุ:** task หน้าโหลด (core 0, priority 2) ใช้ CPU ~85 % → task วาดไอคอนแบบรูป (priority 1, ~2 วิ ไม่มีจังหวะพัก) ได้เวลาน้อยจนยืดเกิน 5 วิ
    และตลอดนั้น IDLE0 (priority 0) ไม่ได้ทำงานเลย
- **อาการ 2:** ย้ายไป core 1 priority เดียวกับ `setup()` → ไม่รีเซ็ต แต่อ่าน robot.pak 12 MB ที่ **370 KB/s (22 วิ)**
  - **สาเหตุ:** SD อ่านทีละ sector ผ่าน bounce buffer — ทุกครั้งที่ interrupt ของ SD ปลุก `setup()` ต้องรอ tick ถัดไปเพราะ task priority เท่ากันกำลังทำงาน
  - ลด priority ต่ำกว่า setup (core 1) → อ่าน 7.4 วิ แต่หน้าโหลดได้แค่ 7 fps
  - ลองอ่านแบบ DMA ตรงเข้า PSRAM (บัฟเฟอร์จัด 64 ไบต์ + `_IONBF`) → **ช้าลงเป็น 59 วิ** จึงคืนเป็นแบบเดิม
- **แก้:**
  - task หน้าโหลดอยู่ **core 0 priority 0** (แบ่งเวลากับ IDLE0) → core 1 เป็นของ setup เต็มๆ (robot.pak 7.5 วิ เท่าเดิม)
  - ไอคอนวาดที่ priority 0 + พักระหว่างไอคอน และเริ่มหลังหน้าโหลดจบ
  - คัดลอกคืนเฉพาะส่วนที่แสงแตะแทนทั้งจอ
- **ผล:** บูต 8.5 วิ ไม่มี watchdog, หน้าโหลด 20.6 fps ระหว่าง setup

---

## T160: ESP32-P4: `BTCUSDT` หาไม่เจอ + Wi-Fi สลับไป hotspot ที่ต่อไม่ได้ระหว่างทดสอบ

**วันที่:** 2026-11-01 · เจอระหว่างทดสอบ tool การเงินใหม่ [[19-ESP32-P4-JC4880P443C#T160]]
- **อาการ 1:** `market_chart {"symbol":"BTCUSDT"}` ตอบ "not found"
  - **สาเหตุ:** `tickerCandidates` ของ P4 ลองแค่ชื่อเปล่าและตลาดหุ้น — TradingView websocket ต้องมี exchange นำหน้าคู่คริปโต
  - **แก้:** ชื่อเปล่าที่ลงท้าย USDT / USDC / FDUSD ลอง `BINANCE:` แล้ว `BYBIT:` · **ผล:** ได้ 300 แท่ง
- **อาการ 2 (ยังไม่แก้):** ระหว่างทดสอบ Wi-Fi หลุดเป็นช่วงๆ — log เห็นบอร์ดสลับไป hotspot "HONOR X9d" แล้วต่อไม่สำเร็จ (reason 201) ซ้ำๆ
  - **สาเหตุที่คาด:** การสแกนหาเครือข่ายที่แรงกว่าทุก 2 นาทีตอนพักจอ (T099 / T103) เลือก hotspot ที่สัญญาณแรงแต่ใช้งานไม่ได้
    โดยไม่จำว่าเพิ่งล้มเหลว — เป็นพฤติกรรมเดิม ไม่ได้มาจาก T160
  - **ผลกระทบ:** view patterns / smc และ watch ที่เกิดสัญญาณจริงยังไม่ได้ทดสอบบนบอร์ด

---

## T157: ESP32-P4: นาฬิกาพักหน้าจอแสดงเวลา UTC หลังรีสตาร์ต

**วันที่:** 2026-11-01 · เจอระหว่างทดสอบการแตะนาฬิกา [[19-ESP32-P4-JC4880P443C#T157]]
- **อาการ:** ภาพจอหลังรีสตาร์ตขึ้น 05:44 ทั้งที่เป็นเวลา 12:44 (ห่าง 7 ชม. = UTC)
- **สาเหตุ:** นาฬิกาของชิปวิ่งต่อข้ามการรีเซ็ต (เวลา "synced" แล้ว จึงแสดงทันที) แต่ `TZ` ตั้งใน `configTzTime` ตอน Wi-Fi ต่อเท่านั้น
  (เปิดพอร์ต serial ด้วย pyserial ก็รีเซ็ตบอร์ด — เห็นบ่อยตอนทดสอบ)
- **แก้:** `setup()` ตั้ง `setenv("TZ", TIME_TZ)` + `tzset()` ก่อนวาดอะไร · **ผล:** 10 วิหลังบูตแสดง 12:48 ตรงกับ PC

---

## T155: Studio + แอปมือถือ ใช้กับ ESP32-P4 ไม่ได้ (จอ, build, แฟลช, OTA)

**วันที่:** 2026-11-01 · รายละเอียด: [[19-ESP32-P4-JC4880P443C#T155]]
- **อาการ (ตรวจโค้ด):** Studio แท็บหน้าจอล็อก 320×240 + Build/Upload เป็นโปรเจค S3 เท่านั้น · แอปมือถือแฟลชได้แต่ ESP32-S3 ·
  release ไม่มีไฟล์ P4 และ OTA ของ P4 หยิบ `-app.bin` ของ S3 (ถูกปฏิเสธด้วย chip id) · แอปส่งคำสั่งจับคู่นำทางให้ P4 ที่ไม่มีระบบนี้
- **สาเหตุ:** ทุกส่วนเขียนไว้ตอนมีบอร์ดเดียว และเฟิร์มแวร์ไม่บอกว่าเป็นบอร์ดไหน
- **แก้:** `config` มี `chip` / `board` · release มีไฟล์ `-p4` แยก (ชื่อที่ S3 / แอปรุ่นเก่าไม่หยิบ) · Studio เลือกบอร์ด + จอตามขนาด ·
  แอปมือถือรู้จัก chip id 18 + layout ของ P4 และเลือกไฟล์ตามชิปที่ ROM ตอบ
- **ผล:** host 3,388 ✓ · mobile 64 ✓ · Studio บน P4 จริงถูกต้อง · ไฟล์ release P4 จริงผ่านการตรวจของแอป

---

## T154: ESP32-P4: เรียก "Hi ESP" แล้วรอ 3 วิ AI ขานรับ / ปลุกพลาดแล้ว AI พูดเอง

**วันที่:** 2026-11-01 · รายละเอียด: [[19-ESP32-P4-JC4880P443C#T154]]
- **อาการ:** log ผู้ใช้ — คำปลุกตอน 09:36:41, AI พูด "คะ ว่าอย่างไรบ้างคะ" ตอน 09:36:46 · คำพ้องเสียงในทีวีปลุกได้ = AI พูดเอง
- **สาเหตุ:** T124 ส่งข้อความระบบให้ขานรับเมื่อ session พร้อม (กันกฎวิทยุปิด session ก่อนผู้ใช้พูด)
- **แก้:** เสียงตื่นสองโน้ตทันทีที่ได้ยินคำปลุก, ไม่ขานรับ · พร้อมแล้ว = ช่วงฟังต่อ 6 วิ + เริ่มนับเวลาว่างใหม่ · ระหว่างเสียงตื่นยังนับเสียงพูด
  (คำสั่งรวดเดียว) · เสียงที่ได้ระหว่างเชื่อมต่อต้องผ่านกติกาคำพูด T153 (เสียงห้อง 0.2 วิเคยถูกส่ง ถอดเป็น "Ignacio" แล้ว AI ตอบ)
- **ผล:** คำปลุก + เงียบ 2/2 AI ไม่พูด · คำปลุก + คำสั่งรวดเดียว 4/4 · รอแล้วค่อยสั่ง 2/2

---

## T153: ESP32-P4: AI "ได้ยินเสียงสะท้อน มักพูดเอง"

**วันที่:** 2026-11-01 · รายละเอียดการวัดและค่าทั้งหมด: [[19-ESP32-P4-JC4880P443C#T153]]
- **อาการ:** AI พูดขึ้นมาเองบ่อยๆ ทั้งที่ไม่มีใครพูดกับมัน
- **สาเหตุ (วัดบนบอร์ด):** ไม่ใช่ AEC (ตัดได้ 20–36 dB) แต่ (1) VAD เปิดที่เสียงพัดลม/PC 0.005, (2) ช่วงฟังต่อ 6 วิส่งทุกเสียง → Gemini
  แปลงเสียงรบกวนเป็นคำภาษาอื่น ("anche a te, buon anno"), (3) prompt สั่งให้ขอให้พูดใหม่เมื่อได้ยินภาษาอื่น, (4) ทีวีไกลๆ ถูกส่งและตอบ,
  (5) T109 บังคับตอบทุก transcript ≥ 2 ตัวอักษร
- **แก้:** เกณฑ์ VAD สูงขึ้น, พักเสียงไว้จนมีเสียงพูด ≥ 0.24 วิ และดัง ≥ 0.012 จึงส่ง, ฟังต่อต้องมีเสียง, T109 ถามซ้ำเฉพาะเสียงพูดจริงที่ไม่ใช่เสียงสะท้อน
  (`util/EchoText.h`), prompt ให้เงียบกับภาษาอื่น/ทีวี/เสียงตัวเอง
- **ผล:** ทีวีเบา 3/3 ไม่ส่ง AI เงียบ · คำถามปกติยังตอบ

---

## T151: ESP32-P4: หัวข้อการ์ดภาษาไทยขาดตัวสุดท้าย ("ทะลุกรอบขึ้นแล้" / "เอียงไปทางจุดตั")

**วันที่:** 2026-11-01 · การ์ด `day_trade` ใหม่
- **อาการ:** ข้อความตัวใหญ่ของการ์ดขาดท้าย ไม่มี "..." (ไม่ใช่ `drawFitted` ตัด) · หัวรองของการ์ด setups ก็ขาดเหมือนกัน
- **สาเหตุ:** `CardData::big` มีแค่ 48 ไบต์ = ภาษาไทย 15 ตัว (ตัวละ 3 ไบต์ UTF-8) — `copyStr` ตัดที่ขอบตัวอักษรอย่างปลอดภัยแต่เงียบ; `subtitle` 96 ไบต์ก็เต็ม
- **แก้:** `big` 96 ไบต์ · หัวรองสั้นลง · ชื่อการ์ดใช้ชื่อย่อหุ้น (PTT, AAPL) แทนชื่อบริษัทเต็ม (`title` 72 ไบต์) · ข้อความยาวเกิน 44 px ลดเป็น 34 px

---

## T150: ESP32-P4: รีวิวโค้ด T149 — ปรับการแตะไม่มีผล, `robot load` ไม่โหลดแพ็กใหม่, แพ็กเสียทำบอร์ดล้ม, ฝนกะพริบบนหุ่น

**วันที่:** 2026-11-01 · ผู้ใช้สั่ง "review firmware-p4" แล้ว "ปรับปรุงทั้งหมดได้" — ทุกข้อแก้แล้ว build + แฟลชบนบอร์ดจริง (COM5)

| ปัญหา | สาเหตุ | แก้ |
|---|---|---|
| ปรับการแตะหน้าจอแล้วไม่มีผล (เมนูขึ้น "ปรับแล้ว") | หน้าปรับการแตะบันทึก rotation ของ settings (1 / 3 เสมอ) แต่ `UiManager::mapTouch` ใช้เฉพาะค่าที่บันทึกตอนแนวตั้ง (0 / 2) | บันทึก `gUi.rotation()` (0 / 2) — **ต้องปรับการแตะใหม่ 1 ครั้ง** |
| `upload_pack.py` → `robot load` ตอบ OK แต่หุ่นยังเป็นท่าเดิมจนรีบูต | `RobotAvatar::begin` คืน true ทันทีถ้ามีแพ็กอยู่แล้ว; ไม่มีแพ็กตอนบูต = ตั้งค่าแข่งกับ UI task | อ่านแพ็กบน task ที่เรียก (Staged) → UI task สลับเข้าเองที่ `update()` ถัดไป (`std::atomic`), แพ็กเสีย = คงแพ็กเดิม |
| แพ็กที่สร้างผิดทำให้อ่านเลยหน่วยความจำ | ไม่ตรวจ first/count ของคลิป (count 0 บน RISC-V `% 0` ไม่ trap), `offset + size` ล้น uint32 | ตรวจช่วงเฟรมทุกคลิป + `offset ≤ size && size ≤ size_total - offset` |
| ฉากการ์ดฝนตก: ฝน/ขอบเรืองแสงบนตัวหุ่นกะพริบ, แถบภาพเฟรมเก่า | CPU วาดลงแถวที่ PPA กำลังคัดลอกหุ่นแบบ async (cache line สกปรกเขียนทับ / ถูก invalidate) | ระหว่าง PPA ตัดการวาดไว้เหนือ `kSplit` (466, เลขคู่ = ต้น cache line) แล้ววาดส่วนล่าง (ขอบเรืองแสง ฝน) หลัง PPA เสร็จ |
| ไอคอนอากาศหยุดลอย, จุดล่าสุดของกราฟหยุดกะพริบหลัง 2.3 วิ | หน้าต่างถูกเก็บเป็นภาพ (`_winCache`) แล้วไม่วาดเนื้อหาอีก | เก็บภาพโดยไม่มีส่วนที่ขยับ (`_noAnim`) แล้ววาดส่วนนั้นทับทุกเฟรม (`_animOnly`); การ์ดกราฟไม่เก็บเป็นภาพ |
| คิวการ์ดอ่านขณะ agent task กำลังเขียน | `tick()` อ่าน `_queue` / `_qn` โดยไม่ล็อก | อ่านภายใต้ `_lock` (`switchTo` ถือว่าล็อกอยู่แล้ว) |
| PPA ช้ากว่า 40 ms = ภาพฉีก แล้วเฟรมถัดไปหุ่นหาย | `drawAtEnd` รอ 40 ms แล้วทำต่อเหมือนเสร็จ | `ppaIdle()` รอได้ 200 ms ไม่ทันก็ข้ามหุ่นเฟรมนั้น + log; ทุกจุดที่จะใช้ buffer รอก่อน |
| `uistat 600` ค้าง console 10 นาที | `delay(sec * 1000)` ไม่จำกัด | 1–10 วิ + ตัวนับสถิติล็อกด้วย `portMUX` |
| อื่นๆ | — | `FileUpload` เก็บ context sha256 ในตัว + `sha256::toHex` (ร่วมกับ MusicLibrary), ลบโค้ดย่อขยายหุ่นที่ไม่ได้ใช้ (`kGlideScale`) |

---

## T149: ESP32-P4: ไฟล์ใหญ่เขียนลง SD ไม่ได้ (ค้าง 5 วิ, CRC 0x109 / timeout 0x107) + ช่วงสีของ JPEG ฮาร์ดแวร์

**วันที่:** 2026-10-31 · งานยกระดับ P4 (หน้าจอแนวตั้ง + หุ่นยนต์จากแอปมือถือ, wiki 19 หัวข้อ T149) ต้องส่งแพ็กเฟรมหุ่น 6 MB ลง SD ผ่าน USB

- **อาการ:** ไฟล์ 110 / 400 KB ผ่าน แต่ไฟล์ 1.5 MB ล้มที่ 156 KB และแพ็ก 6.4 MB ล้มที่ 188 KB **ทุกครั้ง** · log: `sdmmc_req: handle_idle_state_events
  unhandled: 00000100` → เขียนค้าง 5 วิ → `sdmmc_write_blocks failed (0x109)` แล้ว `0x107` ต่อเนื่อง จนต้อง `sdremount`
- **ที่ตัดออก:** ไม่ใช่ sector เสีย (ไฟล์เล็กที่ครอบช่วงเดียวกันผ่าน), ไม่ใช่ข้อมูล (ชิ้นที่ 150–260 KB ของแพ็กผ่าน), ไม่ใช่บัฟเฟอร์ใน PSRAM (เปลี่ยนเป็น
  internal DMA ก็ยังล้ม), **ไม่ใช่ Wi-Fi / C6 ที่ใช้ตัวควบคุม SDMMC ร่วม** (ปิด Wi-Fi ระหว่างอัปโหลดก็ยังล้มที่ 156 KB)
- **แก้:** สัญญาณ SD ที่ 20 MHz ไม่พอสำหรับการ์ดนี้ (64 GB เคยใช้กับกล้องติดรถ) → `Storage::mountSd()` 10 MHz (`kSdKhz`, 4-bit ยัง ~5 MB/s) → 1.5 MB และแพ็ก
  6.4 MB ผ่าน (46–86 KB/s ผ่าน USB) · บัฟเฟอร์ของ `FileUpload` เป็น internal DMA ไว้
- **สีเพี้ยนของเฟรมหุ่น:** ถอด JPEG ฮาร์ดแวร์ของ P4 (`jpeg_decoder_process`, BT601) ขยายช่วง 16–235 → พื้นหลังน้ำเงินเข้มกลายเป็นดำ ขอบเป็นแถบ ·
  แก้ที่ `build_pack.py`: บีบ RGB เป็น 16–235 ก่อนเข้ารหัส → พื้นหลังต่อเนื่องกับแถบสถานะ/คำบรรยายพอดี
- **จอจริงสีกลับด้าน (ผู้ใช้ถ่ายรูปจอมา: พื้นดำเป็นขาว ฟ้าเป็นส้ม)** ทั้งที่ภาพจาก `screenshot` (framebuffer) สีถูก → การตั้งค่า `invert` (INVON) เป็น true —
  ค่าเริ่มต้นที่ติดมาจากจอ IPS ของ S3 (ILI9341V ต้องกลับสี) และถูกบันทึกใน NVS "inv" แล้ว · ST7701S ของ P4 ไม่ต้องกลับ → ค่าเริ่มต้น false + key ใหม่
  "invp4" (ค่าเก่าใน "inv" ถูกข้าม) · บทเรียน: ภาพจาก framebuffer ไม่บอกการกลับสีของตัวจอ ต้องดูจอจริง
- **หุ่นกระตุก (12 fps):** ไม่ใช่แรมหรือเฟรม — การส่งภาพของ LovyanGFX (CPU 35 ms/เฟรม) + จังหวะไม่ตรงคลิป · แก้ด้วย PPA + double buffer + vsync 30 fps +
  คลิป 30 fps (รายละเอียด wiki 19 หัวข้อ T149) · วัดด้วย `uistat`
- ระหว่างทาง: `--fixed-fps 20` ของ Godot ให้เฟรมห่างเท่ากันทุกเฟรม · Git Bash แปลง `/sdcard/...` เป็น path Windows (ใช้ `MSYS_NO_PATHCONV=1`)

---

## T148: ESP32-P4: ความดังเกิน 70 % เสียงแตก + บอร์ดดับ — 100 % เดิมเร่ง DAC ถึง +32 dB

**วันที่:** 2026-10-31 · **ผู้ใช้:** "ลบ COOL 93 ออก แล้วตั้ง 70 % ให้เป็น 100 % ... คุ้นๆ เหมือนจะขยายความดังเพิ่มขึ้น"

- **สาเหตุ (จำถูก):** `ES8311.cpp` `volumeReg()` = `volume × 256 / 100 − 1` → 100 % = REG32 0xFF = **+32 dB** (0 dB = 0xBF อยู่ที่ ~75 %)
  เกิน 75 % คือการเร่งสัญญาณดิจิทัลจนตัดยอด (เสียงแตก — ไม่ใช่แค่ลำโพงเล็ก) และคลื่นที่ถูกตัดยอดเป็นสี่เหลี่ยมทำให้แอมป์ดึงกระแสสูง → บอร์ดดับบนไฟ PC (T147)
- **แก้ (เฉพาะ firmware-p4):** 1 % = 1 step (0.5 dB): `volume + 78` → 100 % = 0xB2 = −6.5 dB (= 70 % เดิม), 50 % = −31.5 dB (เดิม −32 dB = ครึ่งล่างแทบเท่าเดิม)
  · วิทยุใช้ `volumeDb()` เดียวกันจึงตามไปเอง · บนบอร์ด: `vol 70` → `reg 0x32` = 0x94 ✓ · ค่าที่บันทึกไว้ (เช่น 70) จะเบาลง ~15 dB — ปรับขึ้นใหม่
- **COOL Fahrenheit 93:** ตัดออกจากรายการเริ่มต้นของ P4 + `radiodel 1` บนบอร์ด (เหลือ 15 สถานี)
- เฟิร์มแวร์ S3 (`src/audio/ES8311.cpp`) ยังใช้สูตรเดิม — พักบอร์ด S3 ไว้ ยังไม่แก้
- **ผู้ใช้: "ตั้งในบอร์ด 100 % เสียงเบา แต่ตั้งผ่าน Studio 100 % ดังขึ้น"** — ไม่ใช่สองที่ไม่ตรงกัน: มีสองค่า (เสียง AI = ระดับ codec, วิทยุ = ลดในการมิกซ์
  **ห้ามดังกว่าเสียง AI**) → วิทยุ 100 % ตอนเสียง AI 70 % ยังดังแค่ 70 % · **แก้:** codec ตั้งตามค่าที่ดังกว่า อีกค่าลดแบบดิจิทัลเท่าส่วนต่าง
  (`AudioManager::applyLevels()`, voice gain ในการมิกซ์) · บนบอร์ด: AI 60 / วิทยุ 100 → REG32 0xB2, ทั้งคู่ 60 → 0x8A ✓ ·
  ตัวกรองเสียงสะท้อนยังตามได้ (reference = DAC loopback หลังการมิกซ์, `volume()` = ระดับ codec)
- **ฟอร์แมต SD card:** ผู้ใช้เสียบการ์ด 64 GB (เคยใช้กับกล้องติดรถ: `DVRWorkDirectory`, ใช้ไป 56 GB) · console ใหม่ `sdformat` (บอกขนาด/ที่ใช้) →
  `sdformat confirm` = ตั้งธงใน NVS แล้วรีสตาร์ท → ตอนบูต `Storage::formatIfRequested()` ฟอร์แมตก่อนมีใครเปิดไฟล์
  (`esp_vfs_fat_sdcard_format_cfg`, allocation unit 32 KB — ค่าของ SD_MMC คือ 512 B = FAT ~500 MB บนการ์ด 64 GB) แล้วเขียน
  `agent/secrets.json` + `agent/wifi_known.json` กลับ (Wi-Fi / API key ไม่หาย) · การลบข้อมูลถาวรผู้ใช้สั่งเอง · ✅ ผู้ใช้สั่งแล้ว: การ์ด 59,630 MB ใช้ 0 MB, มี `agent/` (secrets.json, wifi_known.json, radio_stations.json ใหม่ 15 สถานี, episodes, obdlog) + `music/`, Wi-Fi ต่อเอง, เซสชัน AI ขึ้น (state 2)

---

## T147: บอร์ด ESP32-P4 ตัวจริง: ชิป v3.2, Wi-Fi ใช้ไม่ได้ (C6 เฟิร์มแวร์เก่า), เสียงดังแล้วบอร์ดดับ

**วันที่:** 2026-10-31 · **ผู้ใช้:** ได้บอร์ด JC4880P443C มาแล้ว พัก ESP32-S3 ไว้ก่อน → build, แฟลช, ทดสอบ (`firmware-p4`, ครั้งแรกบนบอร์ดจริง)

1. **รุ่นชิป:** `esptool chip_id` (COM5, USB Serial/JTAG) = **ESP32-P4 revision v3.2** 400 MHz → ต้องใช้ env **`esp32p4-r3`**
   (เดิม default `esp32p4` ตามบอร์ด v1.3 ของโปรเจคอื่น — image ผิดรุ่นบูตไม่ขึ้น) → เปลี่ยน `default_envs` เป็น `esp32p4-r3`
2. **ผ่านตั้งแต่ครั้งแรก:** บูต, จอ, ทัช GT911 (calibrate 3 จุด), ES8311 (chip id 0x83), คำปลุก wn9_hiesp โหลดได้, กล้อง OV02C10 เจอที่ 0x36 +
   `camera` ได้ JPEG 640×360 (~6 KB — ภาพน่าจะมืดเพราะยังไม่มี IPA; ยังไม่ได้ดูภาพ: ไม่มี SD), I2C 0x14/0x18/0x36/0x5D
3. **Wi-Fi สแกนไม่เจอ (`WiFi.scanNetworks` = −2):** ชิป C6 มาจากโรงงานด้วย ESP-Hosted **2.3.2** แต่ Arduino-ESP32 3.3.12 เป็น host **2.12.13**
   → คำสั่งใหม่ `hosted` (HOSTED json: เวอร์ชันทั้งสองฝั่ง + URL ไฟล์ที่ตรงรุ่น) · **แก้:** `hostedput` / `hosteddata` / `hostedend`
   (รับไฟล์จาก PC ทีละ 1 KB base64 ตามลำดับ → `hostedWriteUpdate` ผ่าน SDIO → activate → รีสตาร์ท) + สคริปต์ `tools/p4_c6_update.py`
   · ไฟล์ `esp32c6-v2.12.13.bin` (1,226,976 B) จาก espressif.github.io/arduino-esp32/hosted/ (ผู้ใช้อนุญาตให้ดาวน์โหลด) ใช้ 155 วินาที
   → C6 = 2.12.13 ✅ สแกนเจอ 4 เครือข่าย, ต่อ Wi-Fi ได้, NTP + web tools ทำงาน
4. **เสียงดังแล้วบอร์ดดับ:** `tone 1000 800` แอมพลิจูด 300 / 1500 / 3000 ✅, **6000 (−15 dBFS) → บอร์ดรีเซ็ต** สาเหตุ `power on`
   (ไม่ใช่ panic/brownout — ไฟตกจนดับทั้งบอร์ด, พอร์ต USB หลุด) = แอมป์ NS4150B ดึงกระแสเกินที่แหล่งไฟให้ได้ · เพิ่ม `[Boot] reset reason` ใน log ตอนบูต
   · ผู้ใช้: เสียบพอร์ต USB ของ PC (USB 2.0 จ่าย 500 mA, USB 3 จ่าย 900 mA) · ผังวงจรหน้า 1 (PWR): USB 5V → IP5306 (ชิปชาร์จ/power bank) → VOUT-BAT
     เลี้ยงทั้ง NS4150 (แอมป์ลำโพง) และตัวแปลง 3V3 (TLV62569) ร่วมกัน = แอมป์ดึงกระแสพุ่ง ไฟ 5V ตกทั้งบอร์ด · ขั้วแบตเตอรี่ CN4 (BAT+/BAT−) ·
     ขั้ว CN2 (MX1.25 4P) รับ VIN 5V ผ่าน AO3401
   · **ผลทดสอบของผู้ใช้:** PC ช่อง Full-Speed หรือ High-Speed เหมือนกัน — วิทยุ 100 % ได้ทุกสถานี ยกเว้น COOL Fahrenheit 93 (เกิน 70 % รีเซ็ต ทั้งที่ฟังเบากว่า
     สถานีอื่นที่ 100 %), เสียง AI เกิน 70 % รีเซ็ต · **adapter 5V 3A (ช่องไหนก็ได้): 100 % ทั้งวิทยุและ AI ไม่รีเซ็ต** = ยืนยันว่าเป็นไฟจากพอร์ต PC
     · ความดังที่หูได้ยิน ≠ กระแสที่แอมป์ดึง: สถานี/เสียงที่มีเบสหนักหรือถูกบีบให้ดังใกล้ full scale ตลอด (crest factor ต่ำ) ดึงกระแสเฉลี่ยสูงกว่า
     · ใช้งานปกติไม่เกิน 70 % อยู่แล้ว (ลำโพง ~2–3 W เกินนี้เสียงแตก) → ผู้ใช้เลือกใช้ PC ช่อง Full-Speed (COM5) ต่อไป
5. **คำปลุกจากลำโพง PC:** เสียงสังเคราะห์ "Hi ESP" 0/6 — ไมค์ได้ยินแค่ ~0.02 (พื้น 0.005) บอร์ดน่าจะอยู่ไกลลำโพง PC · ยังสรุปไม่ได้

---

## T146: คำปลุกปลุกติดบ้างไม่ติดบ้าง (ระยะเดียวกัน เสียงเดียวกัน) — log ทุกเสียงที่ไม่ใช่คำปลุก

**วันที่:** 2026-10-31 · **ผู้ใช้:** อัดเสียงปลุก (Jarvis) แล้วเล่นซ้ำที่ระยะต่างๆ ในห้องเงียบ ความดังเท่ากัน → ผลไม่แน่นอน: บางครั้ง 1 ม. ติด 1 ซม. ไม่ติด,
ส่วนใหญ่ใกล้มากๆ ไม่ติด, กระซิบบางครั้งติด, ปรับความไวแล้วยังเหมือนสุ่ม · log มีแต่ครั้งที่ติด (−59 ถึง −62 dBFS) ครั้งที่ไม่ติดไม่มีอะไรเลย

**ตรวจบนบอร์ด (ลำโพง PC, TTS Zira "Jarvis", บอร์ดหลับ):**
- ความดัง 100/50/25/12/6 × 4 ครั้ง = **20/20** ทุกระดับ, ไม่มีเสียงหล่น (`dropped` 0), ระดับที่ WakeNet ได้ยิน −33 ถึง −55 dBFS
- `recref` ตอนหลับ: สัญญาณอ้างอิง (DAC loopback) เป็น 0 ทุกเฟรม (0/150) → AEC ส่งไมค์ผ่านตรง ไม่ได้กรอง/สลับกลางคำ · DC 0.1 · ห้องเงียบ ~−55 dBFS
- ลำโพง PC ดังสุดได้แค่ peak −24 dBFS (ไม่ clip) → ยังสร้างอาการของผู้ใช้ไม่ได้

**สมมติฐาน (ยังไม่ยืนยัน):** (1) ใกล้มาก (1 ซม., micgain 5 = +30 dB) ADC เต็มสเกล → เสียงแตก WakeNet ไม่รู้จัก ·
(2) "Jarvis" เป็นโมเดลฝึกจาก TTS — คะแนนเสียงจริงของผู้ใช้อาจอยู่ใกล้เกณฑ์ เสียงสะท้อนต่างนิดเดียวก็พลิก

**ทำ:** `WakeWord::trackSound()` (ตอนหลับเท่านั้น ไม่นับเสียง AI ตอนพูดแทรก): ทุกเสียงที่ดังกว่า −48 dBFS นานกว่า 150 ms แล้วเงียบ 1.2 วิ
โดยไม่ปลุก → `[Wake] ได้ยินเสียง 1400 ms (ดังสุด -26 dBFS, เสียงแตก N sample) - ไม่ใช่คำปลุก <model>` · บรรทัด `heard` บอกดังสุด + เสียงแตกใน 2.5 วิล่าสุด
**ทดสอบ:** "Hello there…" → บรรทัด "ไม่ใช่คำปลุก" 1400 ms −26 dBFS · Jarvis ดัง/เบา → heard −27 / −46 dBFS เสียงแตก 0

**ผลจากผู้ใช้ (log ใหม่, เสียงอัดของผู้ใช้ "Jarvis", ความดังเดิม, 10–70 ซม.):** เสียงแตก 0 ทุกครั้ง · ดังสุด −31 ถึง −36 dBFS ทั้งครั้งที่ติดและไม่ติด
(รอบ 4 ที่ 10 ซม.: ไม่ติด −33/−32/−31 แล้วติด −32) → **ไม่ใช่ไมค์อิ่มตัว**: เสียงเข้าไมค์ครบเท่ากันทุกครั้ง แต่คะแนน WakeNet ของเสียงจริงอยู่ตรงเกณฑ์
(โมเดล Jarvis ฝึกจาก TTS — เสียง TTS จาก PC ได้ 20/20) · เมนูความไวมีแค่ 0.50–0.70 ขณะที่บอร์ดตั้ง 0.50 = ปรับได้แต่ทางยากขึ้น → "ปรับแล้วเหมือนเดิม"
**แก้:** ขั้นความไวเพิ่ม 0.40 / 0.45 (ESP-SR รับ ≥ 0.40) ในเมนู, Studio, แอป · ⏳ ให้ผู้ใช้ลอง 0.45/0.40 กับเสียงจริง และลองคำที่ฝึกจากเสียงคน (Alexa / Hi ESP) —
ต่ำลง = ตื่นเองจากเสียงรอบข้างได้ง่ายขึ้น

**เล่นไฟล์เสียงอัดของผู้ใช้ ("Jarvis", 4.4 วิ, peak −12 dBFS) จากลำโพง PC × 8 ครั้งต่อค่า:** 0.50 = **0/8**, 0.45 = 3/8, 0.40 = 1/8, 0.55 = 1/8
(รวม 5/32, ไม่มีเสียงแตก; ติดและไม่ติดที่ระดับเดียวกัน เช่น −26 dBFS) → ลดเกณฑ์ไม่ช่วย: **โมเดล Jarvis (TTS) ไม่รู้จักเสียงจริงของผู้ใช้** —
เสียง TTS ของ PC ได้ 20/20 · ระหว่างทดสอบระดับที่ไมค์ได้ยินเปลี่ยนจาก −27 เป็น −8 dBFS ทั้งที่ไฟล์/ความดังเดิม (คอนโทรล ALC ของ ES8311 ไม่ได้เปิด — น่าจะเป็นฝั่งลำโพง/ตำแหน่ง)
· ⏳ ต่อไป: อัดเสียงผู้ใช้พูด Alexa / Hi ESP / Hi M Five (ฝึกจากเสียงคน) แล้วทดสอบแบบเดียวกัน

## T145: เลือกคำปลุกได้ 1 จาก 9 คำ สลับทันที + ความไวคำปลุก ("Jarvis" ตื่นเองจากเสียงรอบข้าง)

**วันที่:** 2026-10-31 · **ผู้ใช้:** "ถ้าเพิ่ม Hi ESP กลับมาเป็น 2 คำจะไหวไหม" → "ถ้าคำปลุกเลือกใช้ได้แค่ 1 อย่าง แต่สลับไปมาได้ เลือกคำได้จากตั้งค่า
ปัญหาที่เจอบ่อยกับ Jarvis คือบอร์ดตื่นเองจากเสียงสภาพแวดล้อม" (+ ลิงก์ esp-sr)

**ตรวจก่อน (2 คำ):** บอร์ดผู้ใช้ตั้งแหล่งหน้าปัด `obd_ble` → T113 บังคับ "Jarvis" คำเดียว · วัดใช้งานหนัก (หน้าปัด + วิทยุ + Live + tool การเงิน):
`obd_ble` คำเดียว ต่ำสุด 14 KB / ก้อนใหญ่สุด 16 KB · แหล่ง `sim` 2 คำ ต่ำสุด 24 KB → 2 คำกับบลูทูธไม่ไหว (รายละเอียด wiki 14)

**ทำ:**
- `models/srmodels.bin` 2 → **9 คำ** WakeNet9 จาก esp-sr (2.6 MB ใน partition `model` 3.25 MB): Jarvis, Hi ESP, Alexa, Hi M Five, Hey Gigi,
  Computer, Sophia, Mycroft, Hey Willow — ทุกตัว ~285 KB / RAM ภายใน ~24 KB เท่ากัน (WakeNet10 ใหญ่ 0.8–1.6 MB ไม่ใช้)
- `audio/WakeWordCatalog.h` (ใหม่): ตารางคำ (key, model, ชื่อ, คำที่ Live อาจถอด, ฝึกจาก TTS ไหม) + ขั้นความไว 0.50–0.70
- `WakeWord`: ฟัง**ทีละ 1 คำ** (เอา "2 คำ" + กฎบลูทูธบังคับ Jarvis ออก) · **`select()` สลับคำขณะทำงาน** — task feed/fetch ถือ lock ของตัวเองรอบทุกการเรียก AFE,
  select() จองทั้งสอง → ทำลาย AFE เดิม → สร้างใหม่ด้วยโมเดลอื่น (ขนาดเท่ากัน ลงที่เดิม) · `has()` = โมเดลอยู่ใน partition ไหม
- Settings: NVS `wakeid` = index ในตาราง (ค่าเก่า `wakeword` 0→Jarvis, 1/2→Hi ESP) · เปลี่ยนคำ = agent เรียก `select()` ทันที + เริ่มเซสชันใหม่ (prompt บอกคำปลุก)
- เมนู ⚙ "เสียง & ไมโครโฟน": **คำปลุก** (รายการเฉพาะคำที่บอร์ดมี) + **ความไวคำปลุก** (แตะวน 0.50→0.55→0.60→0.65→0.70) ·
  Studio + แอปมือถือ: ช่องคำปลุก (จาก `options` → `wakeWords`) + ความไว · console `set wakeword alexa`, `wakeword` แสดง `available`
- prompt / `about_me` ใช้ชื่อคำที่ฟังอยู่จริง · พูดแทรก (barge-in) ใช้คำเดียวที่เลือก + เกณฑ์ −50 dBFS เดิม

**บั๊กที่เจอระหว่างทดสอบ (แก้แล้ว):** `wakeword threshold` ตอนบอร์ดหลับ → **console ค้างถาวร** (log ยังออก แต่ไม่รับคำสั่ง ต้องแฟลชใหม่) —
task fetch (priority 3) ถือ lock ขณะรอเสียงแล้วจองคืนทันทีที่ปล่อย loop task (priority 1) จึงไม่เคยได้ lock →
`setThreshold()` แค่ตั้งค่าไว้ ให้ task fetch ใส่เองระหว่างสองเฟรม + `vTaskDelay(1)` หลังปล่อย lock

**ทดสอบบนบอร์ด (esp32s3-ble, แหล่ง `obd_ble`):** host tests 3,297 ✓ (ตารางคำ, ความไว, แพ็กมีครบทุกคำ) · แอปมือถือ 59 ✓ ·
- สลับครบ 9 คำ × 12 รอบ: ครั้งละ 49–63 ms, RAM ภายในต่าง 0 ±1 KB, heap คงที่ · คำที่ไม่มี (`set wakeword nobody`) = ERR
- **เสียงจริงจากลำโพง PC (Windows TTS Zira + David) ที่บอร์ด:** ทุกคำปลุกติด **18/18** (−35 ถึง −60 dBFS)
- **ตื่นเองไหม:** ข่าวภาษาอังกฤษ ~1 นาที (David + Zira) กับ 6 แบบ (Jarvis 0.50/0.60, Hi ESP, Alexa, Hi M Five, Computer) และข่าวภาษาไทย 48 วิ
  (Pattara) กับทั้ง 9 คำ + Jarvis 0.60 = **0 ครั้งทุกแบบ** — เสียงพูดสะอาดสั้นๆ ไม่ทำให้ตื่นเอง: ที่ผู้ใช้เจอน่าจะเป็นเสียงอื่น (ทีวี/เพลง/เสียงกระแทก) นานหลายชั่วโมง
  ซึ่งทดสอบนี้ไม่ครอบคลุม · คำที่ทดสอบด้วย TTS ได้เปรียบ (โมเดล `_tts` ฝึกจากเสียงสังเคราะห์) — ยังต้องลองเสียงคนจริง
- คืนค่า: คำปลุก Jarvis, ความไว 0.50 (ค่าเดิมของผู้ใช้) · ไมค์ = ผู้ใช้กดเอง (ไม่แตะ)

**ข้อควรรู้:** บอร์ดที่อัปเดตผ่าน Wi-Fi (OTA) ยังมีแพ็กเดิม 2 คำ — เมนูแสดงเฉพาะคำที่มี; ต้องแฟลชทางสาย (factory) จึงได้ 9 คำ ·
ค่าเริ่มต้นของโมเดล ~0.59–0.65 แต่บอร์ดใช้ 0.50 (T064: สำเนียงไทยปลุก Hi ESP ที่ 0.63 ไม่ติด) — ตื่นเองบ่อยให้เพิ่มเป็น 0.55–0.60

## T144: พักหน้าจอแล้วปลุกด้วยเสียงไม่ได้ — คำปลุกทำงานทุกโหมด + สำรองไป Extended Thinking แล้วไม่เรียก tool

**วันที่:** 2026-10-30 · **ผู้ใช้:** "เมื่อพักหน้าจอ ระบบปลุก ai หายไปเลย ไม่มีจับเสียงอะไรเลย" (สั่ง `go_to_sleep` แล้วปลุกด้วยเสียงได้) →
"เมื่อเปิดวิทยุและพักหน้าจอ ใช้คำปลุกได้ แต่พักหน้าจอโดยไม่เปิดวิทยุ ใช้คำปลุกไม่ได้" → "ต้องการให้ใช้คำปลุกได้ตลอดเวลา ไม่ว่าจะอยู่ในโหมดไหน"
**สาเหตุ:** ไม่เกี่ยวกับ T143 — บอร์ดตั้ง `wakeMode 0` (ระดับเสียง; เมนู "ปลุกด้วยเสียง" แตะทีละครั้งวนค่า 0→1→2 เปลี่ยนโดยไม่ตั้งใจได้ง่าย) ซึ่ง**ไม่โหลดคำปลุก**
และ**ปิดไมค์ที่หน้านาฬิกา** (ออกแบบไว้ T051/T120) → พักหน้าจอแล้วมีแต่การแตะที่ปลุกได้ ส่วนหลับธรรมดาเสียงดังยังปลุกได้ · ตอนที่ใช้คำปลุกกับวิทยุได้ โหมดถูกเปลี่ยนเป็น 1 แล้ว
(diag: `wake_mode 0, wake_word ""` → ต่อมา `wake_mode 1, wake_word wn9_jarvis_tts`) · และ `rest_screen` บอกโมเดลเสมอว่า "speaking wakes you" — AI จึงบอกผู้ใช้ว่า "แค่พูดก็ตื่น" ทั้งที่ไม่จริง
**แก้:** คำปลุกเริ่มตอนบูตทุกโหมด + ป้อนเสียงตอนหลับ / หน้านาฬิกา / barge-in โดยไม่ดู `wakeMode` · `wakeMode` เหลือหน้าที่เลือกว่าเสียงดังปลุกได้ที่ไหน
(0 ทุกที่รวมหน้านาฬิกา, 1 ไม่ปลุก, 2 ไม่ปลุกที่หน้านาฬิกา) · ป้ายในเมนู / Studio / แอปมือถือเปลี่ยนตาม · `rest_screen` บอกโมเดลตามจริง (`clockHearsVoice()`: ไม่มีโมเดล = "ONLY A TAP")
· prompt + `describe` บอกคำปลุกเมื่อโมเดลพร้อม (ไม่ดูโหมด)
**ต่อ — "ช่วงแรกสั่งงานได้ สักพักไม่ทำงาน":** log ผู้ใช้ `Setup: gemini-3.8-live-extended-thinking ... (FALLBACK)` (3.8 Live ล้ม transient 3 ครั้ง → สำรอง)
แล้วทุกคำถาม AI ตอบ "ขอตรวจสอบ…" `turn complete - still reasoning` แต่**ไม่มี toolCall เลย** ("ยังตรวจสอบข้อมูลชุดก่อนหน้าอยู่") · ทำซ้ำบนบอร์ด (`set model 1`):
"ราคาบิทคอยน์" → toolCall มาถึง**หลัง 60 วิ** ตอนถามคำถามถัดไปแล้ว (`still no IDLE 60 s after IN_PROGRESS`) · 3.8 Live ตัวเดิมเรียก tool ใน 1 วิ ·
**แก้:** ลำดับสำรองของ Live เป็น 3.8 Live → **3.1 Flash Live → Extended Thinking สุดท้าย** (`ModelSelector::setOrder`, host test `model_fallback_order`) —
ผู้ใช้ที่เลือก Extended Thinking เองยังได้ตัวนั้น · ยังไม่รู้ว่า Extended Thinking ช้าเพราะคิดนานเอง หรือเพราะชุด tool ใหญ่ขึ้น (ทดสอบปิดชุดการเงินแล้วสลับ session กลางคำถาม สรุปไม่ได้)
**ทดสอบ:** host tests 3,214 ✓ (rest_screen ทั้ง 2 กรณี) · บอร์ด (COM3): บูตแล้ว `wake_word wn9_jarvis_tts` · `set wake 0/2/1` + `powersave` → ทุกโหมด AFE ได้ยินเสียงที่หน้านาฬิกา
(`wake_word_dbfs` ขยับ) · RAM ภายใน 77 KB (ต่ำสุด 70) · คืนค่าผู้ใช้ `wake 1` แล้ว · ⏳ ผู้ใช้ลองพูด "Jarvis" ที่หน้านาฬิกาโดยไม่เปิดวิทยุ

## T143: SMC + สัญญาณกลยุทธ์ + sentiment / เศรษฐกิจ + แจ้งเตือนตาม indicator (พอร์ตจากแอปมือถือ เฟส 2)

**วันที่:** 2026-10-30 · **ผู้ใช้:** "เริ่มทั้งหมดได้เลย" (ต่อจาก T142: SMC ที่ผู้ใช้เขียนเอง, strategy signals, sentiment, FRED, แจ้งเตือนตาม indicator — ไม่เอา backtest / Harmonic / Elliott)
**ทำ:** `util/SmcMath.h` (พอร์ต `automation/smc` ทั้งชุด: structure + IDM, FVG, OB, liquidity + ดาว, sweeps, attack force, walls + confluence) ·
`util/MarketSignals.h` (ADX, 5 กลยุทธ์ + gate แท่งยืนยัน + น้ำหนักตาม regime, fear & greed) · `util/IndicatorAlert.h` · `agent/MarketViews.cpp`
(`market_chart` view smc / signals) · `agent/MarketSentiment.cpp` (`market_sentiment` tool ใหม่) · `price_alert condition/timeframe` · การ์ดกราฟมีกล่อง OB/FVG ·
แถบ (Bars) ตั้งสเกลเต็มได้ (`g.ref[1]`) · จอกระดิ่งแสดงเงื่อนไข + แก้ระดับ RSI · `Wanted`/`loadAll` ย้ายเข้า `MarketHistory.h` (timeframe ต่อรายการ, `exact`)
**ตรวจความตรงกับแอป:** เขียน unit test ชั่วคราวใน `composeApp` ให้ Kotlin `SmcEngine` dump ผลบนแท่งจริง 5 ชุด (BTC 1h, ทอง 4h, PTT 1d, AAPL 1d, ETH 15m) แล้วเทียบกับ C++ →
**ตรงทุกค่า** (ต่างแค่หลักสุดท้ายของการพิมพ์ `%.6g`) — ลบเทสต์ชั่วคราวแล้ว; ทอง 4h + PTT 1d เก็บไว้เป็น fixture (`host_tests/data/`) ใน `smc_matches_the_app`
**เจอระหว่างทำ:**
- **CNN Fear & Greed** API ตอบ 418 "I'm a teapot. You're a bot." กับทุกอย่างที่ไม่ใช่เบราว์เซอร์ (แอปมือถือใส่ header ปลอมเป็น Chrome) — บอร์ดไม่ปลอมตัว →
  คำนวณดัชนีเองจากองค์ประกอบเดียวกันบน TradingView (`SP:SPX`, `TVC:VIX`, `USI:PCC`, `NASDAQ:TLT`, `AMEX:HYG`, `NASDAQ:IEF`)
- **FRED** `fredgraph.csv` ค้าง 15-20 วิ กับ User-Agent ที่ไม่ใช่ curl (แอปใส่ `curl/8.0`) → TradingView มีชุด `FRED:CPIAUCSL` / `ECONOMICS:USIRYY` … ผ่าน websocket เดิม (10 ชุดใน 1.7 วิ ไม่ต้องมี key ไม่ต้องเพิ่ม CA)
- `smc::atr` ชนกับ `mkt::atr` (ADL หาเจอทั้งสองเพราะ `Bars` อยู่ใน namespace `mkt`) → `smc::atrOf`
- แอปนับ OB เดียวกันซ้ำ (หลาย swing ที่ถูกทะลุชี้แท่ง OB เดียวกัน) — คงไว้เพื่อให้คะแนนตรงกับ indicator แต่ผลที่ส่งโมเดลรวม OB ที่แท่งซ้ำกันเป็นอันเดียว
- **บั๊กในแอป (Kotlin):** `SmcWallBuilder` เขียน `if (near) 1 else 0 + if (event) 2 else 0` → เมื่อราคาอยู่ที่โซน คะแนน sweep/run 2 แต้มหายไป (operator precedence) —
  บอร์ดนับทั้งสองตามที่ indicator ตั้งใจ (บนข้อมูลทดสอบยังไม่เจอกรณีนี้ คะแนนจึงตรงกัน) · แอปยังไม่ได้แก้
- SMC ตอนราคาหลุดกรอบ structure แต่ยังไม่นับเป็น BOS (ยังไม่กวาด inducement) ได้ `position_pct` -152 % → ผลบอกเป็นข้อความ + subtitle "ใต้ structure low"
- `AgentDevice.cpp` มี**ไบต์ NUL จริง**ใน `dst[n] = '<NUL>';` ตั้งแต่ T141 (สคริปต์ Python แปลง `\0`) — คอมไพล์ผ่านแต่ grep มองเป็นไฟล์ binary → แก้เป็น `'\0'`
- คำอธิบาย tool +1,036 ไบต์ (15,882 → 16,918) → เพดานเทส 16,000 → 17,000 (+ vehicle 17,600) · ชุดการเงินปิดได้ด้วย `set finance 0`
- log `[Chart]` บอกเวลาที่แต่ละสัญลักษณ์เสร็จ (`@3.2s`), เวลา connect และเวลา parse JSON — stocks 5.4 วิ เป็นเวลาที่ TradingView ส่ง (JSON บนบอร์ดแค่ 0.2 วิ)
**ทดสอบบนบอร์ด (COM3):** SMC BTC 15m 1.6 วิ / ทอง 4h · signals BTC 4 กรอบ 3.9 วิ / PTT 1d · stocks F&G 18 (กลัวสุดขีด) · crypto ETH (L/S รายย่อย 2.94, รายใหญ่ 1.66) ·
economy 10 ชุด + ย้อนหลังเงินเฟ้อสหรัฐ · ตั้งแจ้งเตือน RSI / MACD / CHoCH + condition ผิด → error · จอกระดิ่งแสดงเงื่อนไข · แก้ RSI จากจอ → รอบตรวจถัดไปพูดแจ้งเตือน ·
`ask` ผ่าน AI 5 คำถามตอบถูกจากข้อมูล · ลบแจ้งเตือนทดสอบออกหมดแล้ว · host tests 3,209 ✓ · build 2 env ✓

## T142: กราฟแท่งเทียน + วิเคราะห์จากแท่งเทียนย้อนหลัง (`market_chart`) — พอร์ตจากแอปมือถือ

**วันที่:** 2026-10-30 · **ผู้ใช้:** "ต้องการเพิ่ม tool ด้านวิเคราะห์การเงิน ซึ่งจะมีการดึงข้อมูลแท่งเทียนย้อนหลัง" → ตรวจ tool การเงิน 45 ตัวของแอปมือถือ
(`composeApp/tools/trading`) → ผู้ใช้เลือก: ไม่เอา backtest / Harmonic / Elliott · SMC เป็น indicator ที่ผู้ใช้เขียนเอง (ย้ายมาได้ในเฟสถัดไป)
**ทำ (เฟส 1):** `agent/MarketHistory.*` websocket client เอง (WiFiClientSecure + เฟรม RFC 6455 แบบ mask, ping/pong, ต่อ continuation) ต่อ TradingView
แบบเดียวกับ `TvHistoryBridge` ของแอป · **หลายสัญลักษณ์ใน connection เดียว** (1 chart session ต่อสัญลักษณ์) · Yahoo `v8/finance/chart` สำรอง ·
`util/MarketMath.h` (host tested): เฟรม `~m~<len>~m~` (len = หน่วย UTF-16), ตาราง timeframe, TradingView → Yahoo, EMA, RSI, MACD, ATR, Bollinger + squeeze,
แนวรับ/ต้านจาก swing, แนวโน้ม, รูปแท่ง, correlation · `agent/MarketChart.cpp` tool `market_chart` · การ์ด `CardData::Candles` (60 แท่ง, EMA, เส้นแนวรับ/ต้าน
พร้อมราคาที่ขยับไม่ให้ทับกัน) · prompt การเงินบอกว่าใช้ `market_chart` เมื่อไหร่
**เจอระหว่างทำ:**
- `card = CardData()` สร้างก้อนชั่วคราวบน stack ของ task webTools (12 KB) — การ์ดใหญ่ขึ้นเป็น ~5 KB → `resetCard()` สร้างใหม่ในที่เดิม
- MACD: เส้นราบ histogram แกว่ง ±1e-15 จนนับว่า "ตัดกัน" → นับเฉพาะเครื่องหมายที่ชัด
- correlation รายวันได้ 0 แท่ง: แท่งรายวันของแต่ละตลาดเริ่มคนละเวลา (ทอง 22:00 UTC, BTC 00:00, SET 02:55) → จับคู่ตาม**วันที่เวลาไทย**
- compare 4 ตัวทีละ connection ~9 วิ (TLS 1.2 วิ/ครั้ง) → connection เดียว 3.1 วิ (PC: 6 สัญลักษณ์ 0.9 วิ)
- ราคาแนวต้าน 2 ระดับที่ใกล้กันเขียนทับกันบนแกน → เลื่อนป้ายห่างกัน 9 px และซ่อนป้ายเส้นกริดที่ชน
- คำอธิบาย tool +485 ไบต์ (15,397 → 15,882) → เพดานเทส 15,800 → 16,000 (ชุดการเงินปิดได้ด้วย `set finance 0`)
**ทดสอบบนบอร์ด (COM3):** BTC 1h 300 แท่ง 1.1 วิ · PTT รายวัน (SET ช้า 15 นาที) · ทองคำ 4h · AAPL รายสัปดาห์ (SET:/NYSE: = unknown, NASDAQ: = 260 แท่ง) ·
สัญลักษณ์ไม่มีจริง → "ไม่พบสัญลักษณ์นี้" 1 วิ · ทอง vs BTC/USDTHB/SET/AAPL: +0.53 / −0.65 / +0.06 / +0.09 · `ask` ผ่าน AI 2 คำถาม (กราฟทอง 4h, BTC กับทอง) ตอบถูกจากข้อมูล ·
RAM ภายในว่าง 101 KB (ต่ำสุด 92) · stack webTools เหลือ 5 KB · host tests 3,145 ✓ · build 2 env ✓

## T141: หน้าการแจ้งเตือน — กระดิ่งบนจอ ดู / แก้ไข / ลบ ได้เอง (ไม่ต้องสั่งผ่าน AI)

**วันที่:** 2026-10-30 · **ผู้ใช้:** "สั่ง AI ตั้งแจ้งเตือนแล้ว อยากให้มีกระดิ่งขึ้นข้างไอคอน Wi-Fi กดแล้วแสดงการแจ้งเตือนทั้งหมด กดลบและแก้ไขได้"
**ทำ:** กระดิ่ง (AA icon) ที่ (50, 15) เมื่อ reminders + price alerts > 0 · `settingsui::openAlerts()` รายการ + รายละเอียด (ข้อความ / วัน / เวลา / ทำซ้ำ / ราคาเป้าหมาย / ลบ) ·
`UiAlert` / `UiAlertEdit` + `UiHost::uiAlerts / uiAlertsVersion / uiAlertEdit` · agent: `refreshAlerts()` (ทุก 1 วิ เมื่อ scheduler/alerts.json เปลี่ยน) + `applyAlertEdits()` ·
`Scheduler::update()` · webtools: `listPriceAlerts / removePriceAlert / setPriceAlertTarget` + `AlertsLock` (การ add ค้นสัญลักษณ์ก่อนแล้วค่อยล็อก, การตรวจทุก 2 นาที
ปล่อย lock ระหว่างถาม TradingView แล้วโหลดใหม่ก่อนลบรายการที่ถึงเป้า)
**เจอตอนดูภาพจริง:** ฟอนต์ไทยไม่มี "≥ / ≤" (ขึ้นเป็นกล่อง) → "ขึ้นถึง / ลงถึง" · ป้ายชั่วโมง "06:xx" → "06 น."
**ทดสอบบนบอร์ด (COM3):** ตั้ง reminder + timer + แจ้งเตือนราคา BITSTAMP:BTCUSD ผ่าน console `tool` → กระดิ่งขึ้น · รายการ 3 แบบ · ลบตัวจับเวลาผ่านหน้ายืนยัน
(`[Alerts] remove reminder #6 -> ok`) · แก้ราคา 90,000 → 95,000 ด้วยคีย์บอร์ด · แก้เวลา 07:30 → 06:25 (`list_reminders` ยืนยัน) · ลบรายการทดสอบทั้งหมด → กระดิ่งหาย ·
host tests 3,084 ✓ (`scheduler_fire_and_persist` + update) · build 2 env ✓

## T140: AI ยังหลุด "พูด" set_expression ออกเสียง — เลิกให้โมเดลคุมดวงตา บอร์ดเลือกอารมณ์เอง

**วันที่:** 2026-10-30 · **ผู้ใช้:** "ไม่มีซับไตเติลขึ้นแล้ว แต่ AI หลุดพูดประโยคนี้ออกมาด้วย 1 ครั้ง" → เลือก "บอร์ดคุมดวงตาเอง"
**ทำไมตัดเสียงไม่ได้:** เสียงมาก่อน transcript (ข้อความรู้ทีหลังว่าพูดอะไร) และเสียงอยู่ในบัฟเฟอร์/เล่นไปแล้ว — กรองได้แค่ข้อความ (T138)
**แก้ที่ต้นเหตุ:** ไม่ declare `set_expression` ให้โมเดลอีก (ทุกโมเดล; handler ยังอยู่ให้ console `expr`) · prompt: "ดวงตาแสดงอารมณ์ตามคำที่คุณพูดเอง
ไม่ต้องเรียก tool" · `util/EmotionCue.h`: บอร์ดเลือกอารมณ์จากคำในคำตอบ (ขอบคุณ/ยินดี = ยิ้ม, ขอเช็ค/แป๊บนึง = คิด, ขอโทษ/ไม่สำเร็จ = กังวล, เสียใจ = เศร้า,
ว้าว = ตกใจ, สุดยอด = ตื่นเต้น, ฝันดี = ง่วง ...) กลุ่มที่เจาะจงกว่ามาก่อน ("ราตรีสวัสดิ์" ไม่ใช่ "สวัสดี") · `AgentController::autoExpression()` อ่านคำใหม่
ทุก chunk ของ output transcript (+36 ไบต์ก่อนหน้า กันคำขาดกลาง) ค้างอารมณ์ `AGENT_EXPRESSION_HOLD_MS` · ไม่มีคำที่ตรง = ดวงตาตามสถานะเดิม (พูด/ฟัง/คิด)
· ได้ผลพลอยได้: declarations เล็กลง (ประหยัด token ทุก turn) และ turn ที่มีแค่ set_expression (T111) ไม่เกิดอีก
**ทดสอบ:** host test `emotion_cue_from_reply` + นับ tool ใหม่ (43) · 3,078 ✓ · build 2 env ✓ · แฟลช COM3 ✓ (บูต + session พร้อม) · ⏳ ดูดวงตาตอนคุยจริง

## T139: คำตอบการเงินลงท้าย "อย่างไรก็ตาม ข้อมูลนี้ไม่ใช่คำแนะนำการลงทุนนะคะ" ทุกครั้ง

**วันที่:** 2026-10-30 · **ผู้ใช้:** "ไม่ต้องการให้ AI ลงท้ายแบบนี้ เปลี่ยนเป็นให้คำแนะนำหรือข้อมูลเพิ่ม เช่น ต้องการให้ตั้งแจ้งเตือนไหม ตรวจสอบอย่างอื่นต่อไหม หรือเสนอการวิเคราะห์อื่นๆ"
**สาเหตุ:** สั่งไว้ 3 ชั้น — prompt หลัก "(บอกเสมอว่าไม่ใช่คำแนะนำการลงทุน)", `note` ในผลของ get_market_quote / market_analysis (2 แบบ) / market_scan,
และคำอธิบาย tool `market_analysis` ("Say it is not investment advice.")
**แก้:** prompt: ห้ามปิดท้ายด้วยคำเตือนนี้ → ปิดด้วยข้อเสนอที่ช่วยต่อได้ 1 อย่างที่เข้ากับคำถาม (ตั้งแจ้งเตือนที่ระดับสำคัญ, วิเคราะห์เทคนิค/หลายกรอบเวลา,
เทียบสินทรัพย์ที่เกี่ยวข้อง, ข่าวเศรษฐกิจที่กระทบ, คำนวณ lot) สลับไม่ซ้ำ · ถามว่าควรซื้อ/ขายไหม = วิเคราะห์จากข้อมูลจริงแล้วสรุปมุมมองตรงๆ ·
`note` ของ tool ทั้ง 4 จุดเปลี่ยนเป็น "ชวนต่อด้วยข้อเสนอ 1 อย่าง" · group ใน about_me "finance (TradingView data)" · คำอธิบาย market_analysis สั้นลง
(ขนาด declarations ต้องไม่เกินเพดานใน host test)
**ทดสอบ:** host tests 3,075 ✓ · build 2 env ✓ · แฟลช COM3 ✓ (บูต + Live session พร้อม) · ⏳ ฟังคำตอบการเงินจริง

## T138: "[Chat] ai: set_expression{emotion:thinking}<div>..." — tool call + tag HTML หลุดเข้า log/ความจำ

**วันที่:** 2026-10-30 · **ผู้ใช้:** "เห็นข้อผิดพลาด [Chat] ai: set_expression{emotion:thinking}<div> ขึ้นแบบนี้บ่อย"
**สาเหตุ:** 3.8 Live เขียน tool call ไว้ใน output transcription แบบใหม่ — วงเล็บปีกกา `ชื่อ{...}` และครอบคำตอบด้วย `<div>...</div>` · ตัวกรอง T109
(`transcript::stripToolCallText`) จับได้แค่ `ชื่อ_tool(...)` → ข้อความหลุดไปทั้งซับไตเติล, log และ episodic memory (แล้วถูกป้อนกลับใน prompt ครั้งถัดไป)
**แก้:** `stripToolCallText` รับ `{...}` ด้วย + ตัด tag แบบ HTML (`<` + `/` ถ้ามี + ตัวอักษร ... `>` ภายใน 40 ไบต์ บรรทัดเดียว — "a < b", "3<5" ไม่โดน) ·
ใช้ทั้งตอนแสดงซับ, ตอนบันทึก turn และตอนอ่านบทสนทนาเก่าเข้า prompt (ของเก่าบน SD ที่ติดมาแล้วจึงถูกกรองด้วย) · prompt: ห้าม `ชื่อ{...}` และห้าม tag HTML/markdown
**ทดสอบ:** host test `transcript_tool_call_text` +4 กรณี (3,075 ✓) · build 2 env ✓ · แฟลช COM3 ✓ · ⏳ รอดู log จริงว่าไม่ขึ้นอีก (ทำซ้ำเองไม่ได้: ขึ้นกับโมเดล)

## T137: หน้าดวงตา — status bar ขนาดเท่ากัน, ปุ่มไมค์ย้ายไปซ้ายล่าง, ไอคอนคมชัด

**วันที่:** 2026-10-30 · **ผู้ใช้:** "Status Bar ด้านบนปรับให้มีขนาดเท่าๆ กัน สวยงาม คมชัด · ย้ายปุ่มเปิด/ปิดไมค์มาไว้มุมซ้ายล่าง · ปุ่มไมค์ ปุ่มเพลง ปุ่มหน้าปัด ดูไม่คมชัด แตกๆ"
**สาเหตุที่แตก:** `fillArc` / `fillCircle` / `fillRect` ของ LovyanGFX ไม่มี anti-aliasing (มีแค่ `fillSmoothCircle` / `drawWideLine`) → ส่วนโค้งของที่วางไมค์, หน้าปัด, Wi-Fi เป็นขั้นบันได
**ทำ:** `ui/AaIcon.{h,cpp}` — ไอคอนจาก signed distance (coverage = 0.5 − d) วาดครั้งเดียวต่อสถานะลง buffer PSRAM แล้ว `pushImage` ·
status bar สูงเท่ากัน ~20 px: Wi-Fi แบบพัด, เวลา Oswald 28 (ตัวเลขกว้างเท่ากัน), "USB"/"85%" Oswald 20 + แบตมุมมนมีสายฟ้า, เฟือง 8 ฟัน ·
ปุ่มไมค์ → ซ้ายล่าง (23, 216) แถวเดียวกับ ♫ / หน้าปัด, ซ่อนตอนมีซับไตเติลเหมือนปุ่มอื่น · บรรทัด "กำลังเล่น" ของวิทยุเริ่มหลังปุ่มไมค์
**ทดสอบ:** แฟลช COM3 + `screenshot` (ไมค์ปิด/เปิด, ขยายดูขอบ) · build 2 env ✓ · host tests 3,071 ✓ · ⏳ บรรทัด "กำลังเล่น" ตอนเปิดวิทยุยังไม่ได้ดูภาพจริง (ไม่เปิดเสียงตอนดึก)

## T136: นาฬิกาพักหน้าจอทุกธีม — ใหญ่เต็มจอ, ไม่มีคำใบ้, สีนีออนเลือกได้

**วันที่:** 2026-10-30 · **ผู้ใช้:** "ธีมอื่นๆ เอาข้อความ 'พูดหรือแตะเพื่อปลุก' ออก ปรับขนาดให้เต็มพื้นที่ เน้นนาฬิกาใหญ่ชัด และอยากให้ปรับสีได้ เป็นเซ็ตสีนีออนที่เห็นชัดตอนปิดไฟ เหมือนธีมล่าสุด"
**ทำ:** setting `clockColor` (NVS `clkcolor`, console `set clockcolor 0-8`, เมนู ⚙ → จอ & พักหน้าจอ → "สีนาฬิกา (นีออน)" มีวงสีตัวอย่าง) ·
`drawClock` เขียนใหม่ทั้ง 7 ธีม (รายละเอียด [[06-Avatar-and-Thai-UI]]) · `seg7::hhmm` 7-segment วาดเองแทน Font7 ขยาย · ฟอนต์ Oswald เพิ่ม `ClockDigits64`, `ClockText28`, `:` ใน `ClockText42` ·
ไม่ขยับพิกเซล / ไม่มีบรรทัดล่าง (ชื่อสถานีวิทยุก็ไม่แสดงบนนาฬิกาแล้ว)
**เจอตอนดูภาพจริง:** ฟลิปการ์ด — จุด `:` ถูกการ์ดบัง (ช่องห่าง 12 → 20 px) · ดวงอาทิตย์ — ป้าย 18:00/06:00 ล้นขอบ/ทับเส้นขอบฟ้า → เอาออก (มีบรรทัด "อีก X ชม.")
**ทดสอบ:** แฟลช COM3 + `screenshot` ทุกธีม (ฟ้า) + ชมพู/เขียว/ส้มบางธีม + เมนูเลือกสี · build `esp32s3-ble` / `esp32s3` ✓ · host tests 3,071 ✓ · บอร์ดตั้งกลับเป็นสีฟ้า + เวลาจริง

## T135: หน้าปัดนาฬิกาพักหน้าจอเพิ่ม 3 ธีม (อนาล็อก / ตัวเลขใหญ่ ตั้งโต๊ะ / ดวงอาทิตย์ & ดวงจันทร์)

**วันที่:** 2026-10-29 · **ผู้ใช้:** "ออกแบบหน้าปัดนาฬิกาตอนพักหน้าจอเพิ่มให้ฉันหน่อย"
**ทำ:** ธีม 4–6 ใน `FaceScreen::drawClock` (รายละเอียด [[06-Avatar-and-Thai-UI]]) · `kClockThemeCount` 4 → 7 (เมนู ⚙ / console ใช้ได้เลย)
**ธีม 5 เปลี่ยนแบบ:** รอบแรกเป็น "บอกเวลาภาษาไทย" (บ่ายสามโมง / ยี่สิบแปดนาที) — ผู้ใช้: อ่านยาก ให้ทำแบบรูปนาฬิกาตั้งโต๊ะ (วันที่ / ตัวเลขใหญ่ / วัน + อากาศ สีฟ้า)
→ เปลี่ยนเป็น **ตัวเลขใหญ่ ตั้งโต๊ะ** (ลบ `util/ThaiClock.h` + test ออก) · ฟอนต์ตัวเลขรอบแรก Bahnschrift (มากับ Windows แจกต่อไม่ได้) → **Oswald** (SIL OFL)
· ผู้ใช้: "ฟอนต์ตอนพักหน้าจอบางธีมไม่จำเป็นต้องรองรับภาษาไทย เน้นความสวยงาม คมชัด" → วันที่/วันเป็นอังกฤษ Oswald ทั้งจอ ("OCT 29, 2026" / "THU") ไม่ต้องใช้ฟอนต์ไทย 44 px · `gen_thai_font.py` เพิ่ม `--chars` (เฉพาะตัวที่ใช้) + `--variation` (instance ของ variable font)
**ปัญหาที่เจอตอนดูภาพจริงจากบอร์ด (console `screenshot`):** (1) ฟอนต์ไทย 26 px ขยาย 1.7 เท่า ขอบแตก (ไม่ขยายฟอนต์อีก: สร้างฟอนต์ขนาดที่ใช้จริงแทน) ·
(1a) **ธีมตัวเลขใหญ่ไม่อยู่กลางจอ และตัวหนังสือบน/ล่างขยับเมื่อนาทีเปลี่ยน** (ผู้ใช้): ตัวเลข Oswald กว้างไม่เท่ากัน ("1" แคบ) + การขยับพิกเซลกันภาพค้าง
(dx/dy เปลี่ยนทุกนาที) → `bigfont::draw(..., tabular)` ให้ตัวเลขทุกตัวกว้างเท่าตัวที่กว้างสุด (glyph อยู่กลางช่อง) + ธีมนี้ไม่ขยับพิกเซล ·
ผู้ใช้ขอ 24 ชม. ทุกธีม: เป็นอยู่แล้ว (`%02d` ของ `tm_hour`) — ยืนยันด้วยภาพทุกธีมตอน 21:05 ·
(1b) **ตัวเลขใหญ่ทำบอร์ด panic** ("Stack canary watchpoint triggered (ui)"): `VLWfont::drawChar` ทำ `alloca(w*h)` ≈ 7 KB บน stack 6 KB ของ task UI →
ไม่ขยาย stack (RAM ภายในตึง) แต่วาด glyph เองจาก flash (`bigfont::draw` ใน FaceScreen.cpp) ·
(2) **หลังรีเซ็ต นาฬิกาแสดงเวลา UTC** (15:28 แทน 22:28) จนกว่า Wi-Fi จะต่อได้ — เวลาใน RTC อยู่รอดการรีเซ็ต แต่ timezone ตั้งตอน `configTzTime` หลังต่อ Wi-Fi
→ `setenv("TZ") + tzset()` ตั้งแต่ต้น `setup()` (มีมาก่อน T135 ทุกธีมโดน) · (3) ครั้งหนึ่งการ์ดอากาศค้าง "กำลังซิงค์" ทั้งที่ log มี open-meteo 200
— ทำซ้ำไม่ได้ → เพิ่ม log `[Weather] clock face: <เมือง> <อุณหภูมิ>` / `refresh failed (<เหตุ>)` ไว้ดูครั้งหน้า
**ทดสอบ:** แฟลช COM3 + `set clocktheme N` + `powersave` + `screenshot` ทุกธีม (ตอน 11:47 ด้วย `time <epoch>`) · ธีม 5 วาดค้าง 30 วิ ไม่ panic ·
อากาศขึ้นครบ (ปัตตานี 24.4 °C PM2.5 6) · build `esp32s3-ble` 77.3 % / `esp32s3` ✓ · host tests 3,071 ✓

## T134: ESP32-S3 — ตรวจความถูกต้อง/ความสมบูรณ์ของเฟิร์มแวร์ (T124–T129)

**วันที่:** 2026-10-29 · **ผู้ใช้:** "กลับมาที่ตัว ESP32-S3 ตรวจสอบความถูกต้อง ความสมบูรณ์ของ firmware"
**ตรวจ:** build `esp32s3-ble` + `esp32s3` (compile ไฟล์ src ใหม่ทั้งหมดเพื่อดู warning) · host tests 3,071 ✓ · อ่าน diff T124–T129
(flow-control เสียง, SD remount, เมนูตั้งค่า, หน้าปัดนาฬิกา 4 แบบ + อากาศ, ตรวจไฟ USB/แบต)
**พบ + แก้:** (1) T128 backpressure — ตอนคำตอบยาวจน inbox เต็ม ข้อความ Connected / Disconnected / Closed รอคิวแค่ 100 ms แล้วถูกทิ้ง →
ถ้าเน็ตหลุดช่วงนั้น เซสชันค้างสถานะ Ready / ไม่ส่ง setup หลังต่อใหม่ → ข้อความควบคุมรอได้ 3 s (`GeminiLiveClient::pushMessage`) ·
(2) `MusicLibrary` ตรวจชื่อไฟล์ด้วยสตริง `"/\:*?..."` (ต้องเป็น `"/\\:*?..."`) → ไม่กันตัว `\` (compiler เตือน unknown escape; Studio กันไว้แล้วฝั่ง PC)
**ไม่ใช่บั๊ก:** warning `-Wvolatile` (C++20 deprecation) · ฟอนต์ไทยมี `°` `•` ครบ · ⏳ ยังไม่ได้แฟลชลองบนบอร์ด

## T133: ESP32-P4 — กล้อง OV02C10 + AI มองเห็นภาพ (tool `camera`)

**วันที่:** 2026-10-29 · **ผู้ใช้:** "Commit + ทำกล้องต่อ"
**ปัญหาที่ต้องแก้:** (1) OV02C10 ไม่มีใน SDK → ใช้ไดรเวอร์ Espressif (Apache-2.0) จากแพ็กผู้ผลิต (`firmware-p4/lib/ov02c10/`, แก้ prototype
`sc2336_detect` → `ov02c10_detect` ที่ผู้ผลิตพิมพ์ผิด) · (2) `esp_cam_sensor` 2.4.0 ใน SDK ใช้ detect array แบบฝังตอน build → `esp_video_init` หา
OV02C10 ไม่เจอ → เรียก `ov02c10_detect()` เอง + `esp_video_create_csi_video_device()` (API ภายในที่ export) · (3) header SCCB ไม่มี `extern "C"`
· (4) IPA (AE/AWB) ไม่มีค่าของ OV02C10 → hook แบบ weak รอไฟล์ที่สร้างจาก JSON ผู้ผลิต
**ทำ:** `camera/Camera` (V4L2 RGB565 → PPA ตัด/ย่อ/กลับด้าน → JPEG ฮาร์ดแวร์ 640×360) · `GeminiLiveClient::sendImage()` (`realtimeInput.video`) ·
tool `camera` (declare เมื่อเจอกล้องตอนบูต) · console `camera` / `camera save` · build flags `CONFIG_CAMERA_OV02C10*`
**ทดสอบ:** `pio run -d firmware-p4` ✓ (esp32p4 83.3 %, esp32p4-r3 85.3 %) · host tests 3,069 ✓ · ⏳ ไม่มีบอร์ด · ⏳ IPA

## T132: ESP32-P4 — ยืนยันขาจากผังวงจร + แพ็กผู้ผลิต (UART/RS485 = 26/27, ไม่มี LED, JP1, กล้อง)

**วันที่:** 2026-10-29 · **ผู้ใช้:** "ไฟล์ JC4880P443C_I_W อยู่ที่ E:\APP-JARVIS\ESP32-AI\JC4880P443C_I_W" + ลิงก์
seobaeksol/JC4880P443C_I_W `05_camera_csi.md`
**พบ (ผังวงจร JC4880P443_V1.0):** GPIO 26/27 = TX1/RX1 → UART J5 **และ** MAX485 (สลับทิศเอง) · ไม่มี LED (ที่ T131 เปิด LED 26 ตาม `config.h` ของผู้ผลิต
= ผิด: 26 คือ TX1) · JP1 มีแค่ GPIO 28–34, 49–52 (รายการขาว่างเดิมมี 1–4, 20, 36, 46, 47 ที่ไม่ได้ออกมาที่ JP1) · ไมค์ analog เข้า ES8311 ✓ ·
กล้อง: SCCB บน I2C 7/8, ไม่มี reset/pwdn/XCLK · ไดรเวอร์ OV02C10 (Espressif Apache-2.0) อยู่ในแพ็ก
**แก้:** `VEHICLE_UART` 26/27 + `RS485_TX/RX` 26/27, `BUILTIN_LED_PIN -1`, `CAM_*` · `DeviceConfig` = ขา JP1 จริง · `rs485 set <baud>` ใช้ขาของบอร์ด,
โหมด `RS485_HALF_DUPLEX` (ตามตัวอย่างผู้ผลิต) · แหล่งหน้าปัดรถแบบสายถูกปฏิเสธเมื่อ RS485 เปิดอยู่ (ขาเดียวกัน) · แพ็กผู้ผลิต git-ignore
**ทดสอบ:** `pio run -d firmware-p4` ✓ · host tests ✓ · ⏳ บอร์ด

## T131: ESP32-P4 — RS485 Modbus RTU + ข้อมูลบอร์ดจริงจาก BSP ผู้ผลิต (LED, env ชิป, UART)

**วันที่:** 2026-10-29 · **ผู้ใช้:** "ยังไม่มีบอร์ด P4 ค่อยทดสอบภายหลัง ดำเนินการเฟสต่อไปได้เลย" + "ลองค้นข้อมูล ESP32-P4 จาก repo
github.com/Coke1120/codex-pet-dev-board ใช้บอร์ด GUITION JC4880P443C"
**กล้อง (เฟส 2) ทำไม่ได้ตอนนี้:** OV02C10 ไม่มีใน `esp_cam_sensor` (SDK / 2.6.0) และไม่มีไดรเวอร์เปิดเผย — ต้องใช้แพ็กผู้ผลิต (ดู [[19-ESP32-P4-JC4880P443C]])
**ทำแทน (เฟส 3):** `util/ModbusRtu.h` (portable + host test) · `system/Rs485` (UART2, ขาตั้งเอง `agent/rs485.json`) · tool `modbus` · console `rs485` / `modbus`
**จาก BSP ผู้ผลิต (repo ที่ผู้ใช้ให้มา):** ขาเสียง/จอ/ทัช/ปุ่ม ตรงทุกขา, init + timing ของ ST7701S ตรงทุกค่า · **LED = GPIO 26** จริง → เปิด LED คืน,
ขา UART ของรถ (เดิม 26/27 = เดา) → `-1` จนวัดขาได้ (แหล่ง UART ตอบว่าใช้ไม่ได้, BLE ใช้ได้) · บอร์ดที่ตรวจแล้วเป็น **P4 v1.3** → env เริ่มต้น `esp32p4`
**ทดสอบ:** host tests 3,069 ✓ (`modbus_rtu_frames` +34) · `pio run -d firmware-p4` (esp32p4) ✓ flash 74.7 % · ⏳ ไม่มีบอร์ด P4 / อุปกรณ์ Modbus ให้ทดสอบ

## T130: เฟิร์มแวร์ ESP32-P4 แยกโปรเจค (`firmware-p4/`) — ตรวจงานรองรับ P4 ที่ใส่รวมกับ S3

**วันที่:** 2026-10-29 · **ผู้ใช้:** "เพิ่มให้โปรเจครองรับบอร์ด ESP32-P4 ตรวจสอบความถูกต้องให้ฉัน" → "ไม่จำเป็นต้องทำร่วมกับตัว ESP32-S3 ... ทำ FIRMWARE แยกออกมาได้เลย"
**ตรวจงานเดิม (ใส่ `#if BOARD_JC4880P443C` ในโค้ด S3):** build ผ่านทั้ง 4 env แต่พบ —
1. `OtaUpdater` ฝัง `ESP_CHIP_ID_ESP32S3` → บอร์ด P4 ปฏิเสธไฟล์อัปเดตทุกไฟล์ (แม้ของ P4) → `CONFIG_IDF_FIRMWARE_CHIP_ID` (แก้ทั้งสองเฟิร์มแวร์)
2. `DeviceConfig` ให้ใช้ GPIO 16–19 เป็นขาว่าง แต่เป็น SDIO ของ ESP32-C6 (variant `esp32p4`: CLK 18, CMD 19, D0–D3 14–17, reset 54) → Wi-Fi หลุด
3. GPIO 26 = ทั้ง LED และ UART TX (J5) → task LED เขียนขาทุก 50 ms ขณะใช้ OBD UART · wiki บอก "ขาว่าง 46..52" รวม 48 (I2S DIN)
4. UI 320×240 ยืดเต็มจอ 800×480 = 2.5× / 2× (ภาพกว้างเกิน 25 %) · app partition 5 MB ใช้ไป 89.4 %
5. ชุดโมเดลคำปลุกของ SDK P4 ไม่มี "Jarvis"
**ทำ:** ย้ายงาน P4 ทั้งหมดไป `firmware-p4/` (โปรเจคของตัวเอง, `pins_config.h` เฉพาะบอร์ด, ลบไดรเวอร์จอ/ทัชของ S3) แล้วคืนโค้ด S3 เป็น commit ล่าสุด
(เหลือแค่ข้อ 1) · ข้อ 2 แก้ใน P4 · LED ปิดไว้ (`-1`) จนยืนยันขา · UI ×2 เท่ากันกลางจอ + `TouchGT911` แปลงพิกัดกลับเป็น 240×320 ·
partition `partitions_p4.csv` app 2 × 6 MB · `tools/pio_sr_model.py` ใช้ `../models/srmodels.bin` เมื่อโปรเจคไม่มีของตัวเอง
**ทดสอบ:** `pio run -d firmware-p4 -e esp32p4-r3` / `-e esp32p4` ✓ (flash 74.5 %, โมเดล Jarvis 568 KB) · `pio run -e esp32s3-ble` ✓ · host tests 3,035 ✓
· ⏳ **ยังไม่ได้ลองบนบอร์ด P4 จริง** — ดูรายการที่ต้องยืนยันใน [[19-ESP32-P4-JC4880P443C]]

## T128: สั่งรีวิวตัวเอง (about_me) แล้วพูดไม่จบ ข้ามช่วงกลางไปพูดท่อนจบ

**วันที่:** 2026-10-29 · **รายงานโดยผู้ใช้:** สั่งให้บอร์ดรีวิวตัวเอง (`about_me`) ทั้งโมเดล `gemini-3.8-live` และ `gemini-3.1-flash-live-preview` มีอาการเหมือนกันคือพูดช่วงต้น แล้วข้ามช่วงกลางไปพูดท่อนจบเลย (ในขณะที่เวอร์ชันมือถือพูดจบครบเกือบ 2 นาที)

**วิเคราะห์จาก Log จริง:**
- รอบ `gemini-3.8-live` (`23:37:23` → `23:38:17`, เวลาจริง 53 วินาที): `เน็ตส่งเสียงทัน 153% ของเวลาจริง` → Gemini ส่งเสียง PCM 24 kHz มาทั้งหมด **81 วินาที (~3.88 MB)** ในเวลาจริง 53 วินาที
- รอบ `gemini-3.1-flash-live-preview` (`23:39:07` → `23:39:56`, เวลาจริง 49 วินาที): `เน็ตส่งเสียงทัน 151% ของเวลาจริง` → Gemini ส่งเสียงมาทั้งหมด **74 วินาที (~3.55 MB)** ในเวลาจริง 49 วินาที

**สาเหตุ:**
1. **บัฟเฟอร์เล่นเสียง (`AUDIO_PLAYBACK_BUFFER`) เดิมมีขนาด 1 MB (เก็บเสียง PCM 24 kHz ได้ 21.8 วินาที):**
   เนื่องจาก Gemini Live ส่งเสียงเร็วกว่าที่ลำโพงพูดจริง ~1.52 เท่า เสียงส่วนเกินจึงสะสมในบัฟเฟอร์ด้วยอัตรา ~0.52 วินาทีต่อวินาทีจริง พอพูดไปได้ราว 40 วินาที เสียงที่รอพูดค้างอยู่ในบัฟเฟอร์ก็เต็มเพดาน 21.8 วินาที (1 MB) ทำให้ `AudioManager::writePlayback()` **ทิ้งข้อมูลเสียงช่วงกลางที่ส่งตามมา (~24–28 วินาที หรือ 1.15–1.34 MB)** จนกระทั่งช่วงท้ายสุดที่ลำโพงทยอยพูดจนมีพื้นที่ว่างในบัฟเฟอร์ ประโยคจบจึงถูกเขียนลงบัฟเฟอร์ได้พอดี ลำโพงจึงพูดช่วงต้น ข้ามช่วงกลาง แล้วกระโดดไปพูดประโยคจบ!
2. **ไมค์ฟังต่อ (`armFollowUp`) นับเวลาผิดเมื่อมีเสียงค้างในบัฟเฟอร์ยาว:**
   เดิม `_lastAgentAudio` อัปเดตเฉพาะตอนรับแพ็กเก็ตเสียงจากเน็ต (`onAudio`) เมื่อ `turnComplete` มาถึงก่อนที่ลำโพงจะพูดเสียงในบัฟเฟอร์จบอีก 25+ วินาที พอพูดจบจริง `sinceMs(now, _lastAgentAudio) < 3000` จึงเป็นเท็จ ทำให้บอร์ดไม่เปิดไมค์ฟังต่อ 6 วินาทีหลังพูดจบ

**วิธีแก้ไข:**
1. **ขยาย `AUDIO_PLAYBACK_BUFFER` ใน PSRAM จาก `1 MB` เป็น `3.5 MB` (`src/app/AppConfig.h`):**
   เก็บเสียงส่วนเกินใน PSRAM ได้ถึง **76.5 วินาที** (รองรับคำตอบยาวต่อเนื่อง **2.5–3.5 นาที** ที่ความเร็วส่ง 1.5×–2×) โดยไม่กระทบ Internal SRAM เลย และยังเหลือ PSRAM ว่างอีก ~2.9 MB
2. **เพิ่มกลไก Flow-Control Backpressure (`GeminiLiveClient` + `AgentController`):**
   - เมื่อบัฟเฟอร์เล่นเสียงเหลือพื้นที่ว่างน้อยกว่า 32 KB `canAcceptAudio()` จะชะลอการดึง `MsgKind::Data` ออกจากคิว `_inbox` (ขนาด 96 เฟรมใน PSRAM)
   - เมื่อคิว `_inbox` เต็ม `GeminiLiveClient::ioLoop()` จะหยุดอ่านจาก TLS socket ชั่วคราว (`vTaskDelay(10 ms)` พร้อมรีเฟรช `_lastRx` ไม่ให้โดน timeout) เพื่อให้ TCP window ของ ESP-IDF ชะลอการส่งของเซิร์ฟเวอร์ Google โดยอัตโนมัติ ไม่มีการทิ้งเฟรมเสียงกลางทาง
3. **อัปเดต `_lastAgentAudio` ตลอดเวลาที่ลำโพงยังพูดอยู่ (`AgentDevice.cpp`):**
   ตราบใดที่ `_audio->isPlaying()` เป็นจริง จะรีเฟรช `_lastAgentAudio = now` และ `noteActivity()` เสมอ ทำให้เมื่อลำโพงพูดจบจริง บอร์ดจะเปิดไมค์ฟังต่อ 6 วินาที (`[Mic] ฟังต่อ 6 วิ หลัง AI ตอบ`) อย่างแม่นยำ และเพิ่มการแสดง `เสียงล้นบัฟเฟอร์ X KB` ใน log `[Audio]` หากเคยเกิดกรณีบัฟเฟอร์เต็ม
4. **ล็อกความเร็วและจังหวะการพูด (`PACE LOCK` ใน `AgentTools.cpp` และ `AgentSession.cpp`):**
   เมื่อ `gemini-3.8-live` ต้องพูดเนื้อหายาวครบทั้ง 8 หมวด (43 tools) แล้วถูกสั่งให้พูดหมวดละ 2–3 ประโยคยาว โมเดลมักเร่งความเร็วการพูดรัวขึ้นในช่วงครึ่งหลังเพื่อให้ทันจบภายในเทิร์น → ปรับ `how_to_present` ของ `about_me` เป็นภาษาไทยที่สั่งให้เล่าหมวดละ 1–2 ประโยคที่กระชับเป็นธรรมชาติ พร้อมกฎ `PACE LOCK` ในทั้ง `how_to_present` และ `VOICE LOCK` บังคับให้รักษาจังหวะความเร็วการพูดให้สบายๆ สม่ำเสมอเท่ากันตั้งแต่ประโยคแรกจนถึงประโยคสุดท้าย และเว้นจังหวะหายใจระหว่างหมวด ห้ามเร่งสปีดช่วงท้ายเด็ดขาด

---

## T027: สลับโมเดลวนไปมาไม่หยุด - ทุกโมเดลติด quota

**วันที่:** 2026-10-14 · **รายงานโดยผู้ใช้:** ตั้ง API key แล้วจอขึ้น "สลับไปใช้ ..." วนไปมา
**Log:** ทุกโมเดลถูกปิดด้วย `1011: You exceeded your current quota, please check your plan and billing details`
**สาเหตุ (2 บั๊กใน fallback):**
1. เมื่อ**ทุกโมเดล**อยู่ใน cool-down `ModelSelector::active()` คืนตัวที่ใกล้หายก่อน แล้วเชื่อมต่อทันที → วนไม่จบ (~20 setup/นาที ยิ่งเปลืองโทเคน)
2. หลัง close frame จะมี `onDisconnected()` ตามมาและถูกนับเป็น Transient ซ้ำกับโมเดลเดิม → ครบ 3 ครั้งได้ cool-down 2 นาที **ทับ** cool-down quota 10 นาที → โมเดลที่เพิ่งล้มถูกเลือกซ้ำ ("keeps failing -> ตัวเดิม")

**แก้:** `allCoolingDown()` / `nextRecoveryIn()` → agent **หยุดพัก** (`enterHold`) จนโมเดลแรกพ้น cool-down พร้อมข้อความบนจอ
"โควตา API key หมดทุกโมเดล • ลองใหม่ HH:MM หรือแตะจอ" · cool-down ไม่ถูกย่อให้สั้นลง · ไม่นับ disconnect ที่ตามหลัง close frame ·
เปลี่ยน key = ล้าง cool-down ทั้งหมด · test `model_fallback_key_wide_quota`

## T028: "You exceeded your current quota" ทั้งที่ยังไม่ถึงลิมิต - โควตา Google Search

**วันที่:** 2026-10-14 · ผู้ใช้: "ขึ้นติดลิมิต ทั้งที่ยังไม่ถึงลิมิต"
**วินิจฉัย (ทีละขั้น บนบอร์ดจริง):**
1. `apitest` (REST, header `x-goog-api-key`): key ยาว 53 ตัว ตรงกับที่ผู้ใช้ให้ • มองเห็นทั้ง 5 โมเดล • `gemini-3.5-flash-lite` เรียกได้ (200) → key/billing ใช้ได้
2. เงียบ >8 นาทีแล้วลองใหม่ยังติด → ไม่ใช่ TPM จากการวนลูป
3. `keymode header` (ส่ง key แบบ SDK) → ติดเหมือนเดิม
4. `setupmode nosearch` → **`gemini-3.8-live` setup complete ✓** · `setupmode min` ✓

→ ที่หมดคือโควตา **Grounding with Google Search** (แยกจากโควตาโมเดล) แต่เซิร์ฟเวอร์ปิด session ทั้งหมดด้วยข้อความ quota เดียวกัน (reason ถูกตัดที่ 123 ไบต์ จึงไม่เห็นรายละเอียด)

**แก้ (auto fallback ระดับ tool):** ถ้าได้ quota ตอนที่ setup มี `googleSearch` → ลองโมเดลเดิมใหม่**โดยไม่มี Search** ทันที (ไม่ลงโทษโมเดล)
ปิด Search 6 ชม. แล้วลองใหม่เอง · system prompt บอก AI ว่า "ตอนนี้ค้นหาเว็บไม่ได้" · ตั้งปิดถาวรได้ที่เมนู "ค้นหาเว็บ (Google Search)" / `set search 0`
ผลจริง: quota → retry without search → **session ready ใน ~2 วิ** บนโมเดลหลัก

**ยืนยันซ้ำ 2026-10-15 (`apitest` v3.1.1):** `gemini-3.5-flash-lite` ไม่มี tool = 200 แต่ใส่ `tools:[{googleSearch:{}}]` = **429 RESOURCE_EXHAUSTED**
→ โมเดลรองรับ Search grounding แต่ **โควตา grounding ของโปรเจกต์หมด** (ไม่มี QuotaFailure detail) — ตรวจหน้า rate limit / billing ใน AI Studio
· ลองเปิดใหม่ทันทีได้ด้วย `searchretry`, `set search 1` หรือปุ่ม "ลองเปิด Search ใหม่" ใน PC app (ไม่ต้องรอ 6 ชม.)

## T029: จอพื้นขาว ตัวอักษรดำ - จอ IPS ต้องเปิด color inversion

**วันที่:** 2026-10-14 · ผู้ใช้: "พื้นหลังยังเป็นสีขาว" (ภาพ screenshot จาก framebuffer เป็นพื้นดำ — ภาพบนจอจริงต่างจาก buffer)
**สาเหตุ:** แผง 2.8" IPS ที่ใช้ ILI9341V ต้องส่งคำสั่ง INVON (0x21) แต่ config ตั้ง `invert = false` → 0x0000 (ดำ) แสดงเป็นขาว
**แก้:** ตั้งค่า `lcdInvert` (NVS, ค่าเริ่มต้น **เปิด**) → `lcd.invertDisplay()` ตอนบูต · เมนู "พื้นจอเป็นสีขาว? แตะเพื่อสลับสี" · `set invert 0|1` · PC app
ถ้าบอร์ดรุ่นอื่นสีเพี้ยนกลับด้าน ให้สลับค่านี้

**อัปเดต 2026-10-15:** พบว่าบนบอร์ดค่า `invert` ถูกปิดจากเมนูภายหลัง (ผู้ใช้อาจกดเพราะชื่อเมนูเดิม "กลับสีจอ (พื้นดำ)" ชวนให้กดเพื่อให้พื้นดำ)
→ เปลี่ยนชื่อเป็น **"พื้นจอเป็นสีขาว? แตะเพื่อสลับสี"** ค่า "แบบ 1/แบบ 2" — ให้ผู้ใช้แตะจนพื้นเป็นสีดำ

**ยืนยัน 2026-10-15:** ผู้ใช้เทียบบอร์ดกับ PC app — ตอน `invert = 0` บอร์ดเป็น **พื้นขาว + ตาน้ำเงิน** ส่วนภาพ framebuffer ใน app เป็น
พื้นดำ + ตาเหลือง (amber) = สีกลับกันพอดี → แผง ES3C28P ตัวนี้ **ต้องเปิด INVON (`invert = 1`, "แบบ 1")** · ตั้งกลับเป็น 1 แล้ว
PC app มีปุ่ม **🌓 สลับสีจอบอร์ด** ในแท็บหน้าจอ ไว้แก้ทันทีถ้าภาพบอร์ดกับ app ไม่ตรงกัน

## T126: จัดการไฟล์ SD card บน PC Studio (File Explorer) — ท่องโฟลเดอร์ ดูเนื้อหา ดาวน์โหลดลง PC ผ่านสาย USB

**วันที่:** 2026-10-28 · **ผู้ใช้:** "ปัญหาข้อแรก ฉันต้องการให้ PC มองเห็นไฟล์ที่อยู่ใน sd card ของ บอร์ด เพราะตอนนี้ เหมือนมีไฟล์ที่เกี่ยวข้องอยู่ในนั้นด้วย"
**ที่ทำ:**
- **เฟิร์มแวร์ ESP32 (`src/main.cpp`):**
  - `sdlist [path]`: ดึงรายชื่อไฟล์ในโฟลเดอร์เป็น JSON (`SDLIST`) พร้อมขนาด ประเภท และพื้นที่ว่าง (free/total MB) จัดสรรบน PSRAM (`JsonPsramAllocator`) ไม่กิน internal SRAM
  - `sdget <path> [offset] [length]`: สตรีมไฟล์ลง PC ก้อนละ 768 ไบต์ (base64) พร้อมตรวจ SHA-256 (`SDGETFILE`, `SDGETDATA`, `SDGETEND`) และ throttle ป้องกัน USB buffer ล้น
  - `sddel <path>`: ลบไฟล์/โฟลเดอร์ว่าง (ป้องกันไม่ให้ลบโฟลเดอร์หลัก `/sdcard`, `/sdcard/agent`, `/sdcard/music`) พร้อมฟังก์ชัน `clearFatReadOnly` ปลดล็อก FAT attribute (Read-Only 0x01, System, Hidden) ด้วย `f_chmod` ก่อนลบ ทำให้ลบไฟล์ที่กล้อง/DVR สร้างไว้ เช่น `Get_started_with_GoPro.url` ได้สำเร็จโดยไม่ติด `errno 13` (EACCES)
  - `sdmkdir <path>`: สร้างโฟลเดอร์ใหม่
  - `normSdPath`: ป้องกันช่องโหว่ Path Traversal (ห้ามมี `..`) และแปลงชื่อพาธให้อัตโนมัติ
- **ESP32-AI Studio (`tools/pc_app/esp32_ai_studio.py`):**
  - เพิ่มแท็บ **📁 ไฟล์ SD Card** ต่อจากแท็บเพลง
  - TreeView แสดงโครงสร้างโฟลเดอร์และไฟล์ พร้อมไอคอนแยกประเภทชัดเจน (📁 โฟลเดอร์, 📄 JSON/ความจำ, 📋 Log, 🎵 เพลง, 📝 ข้อความ)
  - ดับเบิลคลิกที่โฟลเดอร์เพื่อเปิดเข้าไปดู หรือกด `⬆ ขึ้น 1 ระดับ`
  - ดับเบิลคลิกที่ไฟล์ หรือกด `👁 ดูเนื้อหาไฟล์` เพื่อเปิดหน้าต่าง Preview ดูเนื้อหา text/json พร้อมปุ่มคัดลอกและบันทึก
  - ปุ่ม `📥 ดาวน์โหลดลง PC...`: ดึงไฟล์ลงคอมพิวเตอร์พร้อม progress bar และตรวจเช็คผลรวม SHA-256 อัตโนมัติ
  - ปุ่ม `➕ สร้างโฟลเดอร์...` และ `ลบ`

## T125: SD card หยุดตอบกลางเพลง → เล่นเพลง/บันทึกความจำไม่ได้จนรีบูต + AI พูด "เปิดวิทยุไม่ได้" หลังบอกชื่อเพลง

**วันที่:** 2026-10-28 · **ผู้ใช้:** "ai ขานตอบได้ แต่ยังมีขานแปลกๆ ปนมา และเครื่องเล่น mp3 มีปัญหา" (log)
**อาการ:** ระหว่างเล่นเพลง `sdmmc_read_sectors ... 0x107` (timeout) แล้ว**ทุก**การอ่าน/เขียนการ์ดล้ม: `Cannot open` 5 เพลงติดในวินาทีเดียว →
"Stopped: 5 song(s)", `[Memory] write failed: .../episodes/...jsonl` ทุกเทิร์น — ไม่มีอะไรกู้การ์ดจนกว่าจะรีบูต · AI พูด "กำลังเล่นเพลงเช้าวันอาทิตย์"
แล้วตามด้วย "ขออภัยค่ะ เปิดวิทยุไม่ได้" (แจ้งเตือนจากระบบใช้ข้อความของวิทยุ) = "ขานแปลกๆ ปนมา"
**สาเหตุการ์ดหลุด:** ยังไม่ทราบแน่ (การ์ด 59 GB ใช้ไป 57 GB, เกิดตอนเปลี่ยนเพลงขณะ AI พูด + Wi-Fi ส่ง/รับ) — เคยส่ง 85 MB และเล่นหลายเพลงได้ปกติ
**แก้:**
- `Storage::reportError()` (ไฟล์เพลงเปิด/อ่านไม่ได้, memWriter เขียนไม่ได้) → task agent (stack ภายใน เหลือ ~6 KB) เรียก `Storage::poll()`:
  อ่าน sector 0 ของการ์ด — ไม่ตอบ = `SD_MMC.end()` + mount ใหม่ที่ path เดิม (ไฟล์ที่เปิด-เขียน-ปิดทุกครั้งใช้ต่อได้เอง) · ยังไม่ตอบ = ลองใหม่ทุก 5 วิ
  (5 ครั้ง) แล้วทุก 60 วิ · ไฟล์ที่ไม่มีอยู่ (ลบแล้ว) ไม่นับเป็นการ์ดเสีย · `diag` มี `sd_remounts` · console `sdremount` (ทดสอบ)
- `fread` ที่ล้ม (`ferror`) ระหว่างเพลง = error ไม่ใช่จบเพลง
- แจ้งเตือนของเพลง: "เล่นเพลงจาก SD card ไม่ได้ (อ่านไฟล์เพลงใน SD card ไม่ได้)" แทน "เปิดวิทยุไม่ได้ (ไม่พบไฟล์เพลง)"
- `RadioPlayer::copyStr` ตัดชื่อด้วย `strnlen(.., cap - 1)` แล้วค่อยหาขอบตัวอักษร → ชื่อไทยยาวขาดกลางตัว ("ธงไ�") — ดูเกินไป 1 ไบต์ก่อนตัด · console `radio` ชื่อ 128 ไบต์
**ทดสอบบนบอร์ด:** `sdremount` ขณะเพลงเล่น → "SD card back (4-bit, remount 1)" ใน < 1 วิ, เพลงที่ไฟล์ถูกปิดข้ามไปเพลงถัดไปเองและเล่นต่อได้,
ไม่รีบูต, `sd_remounts` 1 · "ถ่านไฟเก่า - เบิร์ด ธงไชย" แสดงครบ · host tests 3,033 ✓ · ⏳ การ์ดหลุดจริงต้องรอเกิดอีก (ดู log `[Storage]`)

## T124: สั่ง "เปลี่ยนเพลง" แล้วเล่นเพลงเดิม + ปลุกด้วย "Jarvis" แล้ว AI สับสน (ตอบเรื่องภาษาอื่น)

**วันที่:** 2026-10-28 · **ผู้ใช้:** "ทดสอบโมเดล 2 ตัว 3.1 จะจับเสียงได้ดีกว่า 3.8 แต่ทั้ง 2 ยังคงเปลี่ยนเพลงถูกบ้าง ไม่ถูกบ้าง ส่วนใหญ่จะเล่นซ้ำเพลงเดิม"
+ "คำปลุกปลุกได้ แต่หลังจากตื่นจะมีสับสน" (log จากบอร์ด, v4.9.0 ก่อน release)
**สาเหตุ 1 — เพลงเดิม:** ทั้ง 3.8 และ 3.1 ส่ง `play_radio {"music":"*"}` ทุกครั้งที่ผู้ใช้พูด "เปลี่ยนเพลง" — `"*"` ออกแบบไว้ว่า "เล่นต่อ"
→ เพลงเดิมเล่นต่อ (ที่ "เปลี่ยนได้บ้าง" = เพลงจบเองพอดีระหว่างนั้น) แล้ว AI ยังพูดชื่อเพลงเดิมว่า "เปลี่ยนให้แล้ว"
**แก้:** `playMusic`: `next` / "เปลี่ยนเพลง" / "ถัดไป" / "เพลงอื่น" / "ข้าม" = เพลงถัดไป · `prev` / "ก่อนหน้า" / "ย้อน" · `random` / "สุ่ม" ·
**`"*"` ขณะเพลงเล่นอยู่ = ขอเพลงอื่น** (เล่นต่อไม่ต้องเรียก tool) · คำอธิบาย `music` + prompt บอก `next` / `prev` / `random` (declaration 15,790 B)
**สาเหตุ 2 — สับสนหลังปลุก:** buffer ตอนเชื่อมต่อเก็บเสียงคำปลุกไว้ด้วยแล้วส่งเป็นคำพูดแรก → Gemini ถอดเป็น "chavés", "¿Sabes?", "Chaviz" →
AI ใช้เทิร์นแรกตอบ "ขอโทษค่ะ ไม่เข้าใจภาษาอื่น" แทนคำสั่งจริง
**แก้:** ตื่นด้วยคำปลุก (`byWord`) → ล้าง preroll + `_wakeHeard` / `_wakeVoiced` — ส่งเฉพาะที่พูดหลังคำปลุก (WakeNet ตรวจเจอตอนคำจบ) ไม่พูดต่อ = เหมือนแตะ
· การปลุกด้วยความดังเสียงยังส่งเสียงนั้นไปเหมือนเดิม (คำสั่งอยู่ในเสียงนั้นเอง)
**ทดสอบ:** host tests 3,033 ✓ · `pio run` ✓ · บอร์ด: `ask เปลี่ยนเพลง` → `{"music":"next"}` เพลง 10 → 11, อีกครั้ง → 12, `ask ย้อนกลับไปเพลงเมื่อกี้` →
`{"music":"prev"}` → 11 ✅

**รอบ 2 (ผู้ใช้ทดสอบด้วยเสียง: "3.8 มักเข้าใจว่าเป็นภาษาอื่น แต่ 3.1 เข้าใจถูกทุกครั้งว่าเป็นภาษาไทย" + log):**
- เปลี่ยนเพลง: `{"music":"next"}` ทุกครั้ง ✅ (ทั้ง 3.8 และ 3.1)
- **ตื่นด้วยคำปลุกแล้วเงียบ → เซสชันปิดเอง 2-3 วิหลังพร้อม:** ผู้ใช้พูด "Jarvis" แล้วรอให้ขานรับ — เมื่อไม่ส่งคำปลุกแล้วก็ไม่มีอะไรตอบ
  และกติกาวิทยุ "ว่าง 6 วิ → หลับ" นับจากตอนตื่น (เชื่อมต่อกินไป 2-3 วิ) → ผู้ใช้เรียกซ้ำดังขึ้น = ปลุกด้วยความดัง ซึ่งส่งเสียงทั้งคำไป
  → **แก้:** ตื่นด้วยคำปลุก + ยังไม่ได้พูดอะไรเมื่อเซสชันพร้อม → ส่งข้อความระบบให้ขานรับสั้นๆ ("ว่าไงคะ") แล้วฟังต่อ (`_wokeByWord`)
- **3.8 vs 3.1:** ทั้งคู่ถอด "Jarvis" ผิดเป็น "¿Ya ves?" / "Chaves" / "Jawez" — 3.1 ขานรับ แต่ 3.8 ทำตามกฎล็อกภาษา T116
  ("ฟังเป็นภาษาอื่น ให้ขอให้พูดใหม่เป็นภาษาไทย") → **แก้ prompt:** ใส่คำที่ถอดผิดบ่อยในกฎ "การเรียกชื่อ" + บอกว่ากฎนี้มาก่อนกฎภาษา
  → บอร์ด (3.8): `ask Chaves` / `¿Ya ves?` / `¿Sabes?` → "ว่าไงคะบอส มีอะไรให้จาวิสคนนี้ช่วยวันนี้คะ" ✅ (ก่อนแก้: "ช่วยพูดเป็นภาษาไทย")
- ✅ ผู้ใช้ทดสอบด้วยเสียง: `[Chat] woken by the wake word, nothing said yet - greeting` → "ว่าไงคะบอส มีอะไรให้ช่วยไหมเอ่ย" แล้วสั่งต่อได้

## T123: ใส่เพลง MP3 ลง SD card ผ่านบอร์ดจาก ESP32-AI Studio

**วันที่:** 2026-10-28 · **ผู้ใช้:** "ฉันใส่ไฟล์ mp3 ไม่ได้ ปรับปรุง esp32 ai studio ให้สามารถใส่ mp3 เข้าไปในการ์ด ผ่านบอร์ด" → "ไฟล์อยู่ที่ E:\music ทดสอบใส่ได้เลย"
→ "ไม่ต้องใส่ทั้งหมด ทดสอบแค่ 10 เพลง"
**ทำ:** console `musicput / musicdata / musicend / musicabort / musicdel / musiclist` (`main.cpp` + `MusicLibrary::upload*`), Studio แท็บ
**🎵 เพลง (SD)** + `tools/pc_app/music_upload.py` — รายละเอียดใน [[12-Internet-Radio#ใส่เพลงจาก PC: ESP32-AI Studio → แท็บ 🎵 เพลง (SD) (T123)]]
**ปัญหาที่เจอระหว่างทำ (วัดบนบอร์ด):**
1. **ช้า 14 KB/s:** `pollConsole` อ่านทีละไบต์ (`Serial.read()` ต่อไบต์ = ล็อกคิวทุกไบต์) → อ่านเป็นก้อน 256 ไบต์
2. **ฝั่ง PC รอ 50 ms ทุก ACK:** `ser.read(8192)` คืนค่าเมื่อครบ timeout → `read(in_waiting or 1)` (Studio ทั้งแอปตอบเร็วขึ้นด้วย) → 41 KB/s
3. **ส่ง 2 บรรทัดติดกันข้อมูลหาย:** คิวรับ 2 KB ของ HWCDC (FreeRTOS queue ทีละไบต์, RAM ภายใน) เต็มแล้ว ISR ทิ้งไบต์ ไม่มี backpressure — บรรทัดที่ขาด
   ไปต่อกับบรรทัดถัดไปแล้ว base64 (ข้ามช่องว่าง) ยังถอดได้ → ใส่ความยาวในทุก `musicdata` + ขยายคิวเป็น 12 KB **เฉพาะตอนรับเพลง**
4. **ACK ที่ต่อกันช้า ~15 ms ต่ออัน** → ACK ทุก 4 KB + ส่งค้างได้ 8 บรรทัด → 48 KB/s (เพดานของคิวทีละไบต์)
**ทดสอบ:** ไฟล์ทดสอบ (สตรีม COOL 93 อัด 30 วิ + ID3 v2.3 UTF-16 ไทย) ส่ง/ตรวจ sha256 ผ่าน, checksum ผิด → ไม่มีไฟล์ค้าง, `../evil.mp3` / `x.txt` ถูกปฏิเสธ,
ชื่อไฟล์ไทย `02 - ลมหนาว.mp3` ใช้ได้ · ✅ **10 เพลงจาก `E:\music` (85 MB) ใน 11 นาที** — เพลงแรก 60 KB/s ที่เหลือ **~140 KB/s** (~1 นาทีต่อเพลง 8 MB;
ตัวเลข 48 KB/s ข้างบนวัดด้วยไฟล์ 0.8 MB ที่จังหวะเริ่ม/จบกินเวลาส่วนใหญ่) · sha256 ตรงทุกไฟล์ · RAM ภายในต่ำสุดระหว่างรับ 43 KB
**บั๊กที่เจอจากเพลงจริง:** ชื่อ "สุชาติ ชวางกูร - เหมันต์ที่ผ่านพ้นไป" ถูกตัดกลางตัวอักษร (`�`) — `titleFromPath` ตัดสำเนาที่ตัดมาแล้ว (ไม่มีไบต์ถัดไปให้ดู)
→ ตัดที่ต้นฉบับ + host test ทุกขนาด 2–19 ไบต์ · ช่องชื่อเพลง 96 → 160 ไบต์, `RadioPlayer::_name` 64 → 128

## T122: เล่นเพลง MP3 จาก SD card สลับกับวิทยุ + หน้าจอแสดงชื่อเพลง

**วันที่:** 2026-10-28 · **ผู้ใช้:** "ถ้าเพิ่มการเล่นไฟล์ mp3 จาก sd card จะกิน ram เพิ่มขึ้นมั้ย" → "ใช่ คือทำแบบให้เลือกสลับกันได้ วิทยุ กับ mp3
ปรับ ui วิทยุ ให้แสดงชื่อเพลง mp3"
**ทำ:** รายละเอียดใน [[12-Internet-Radio#เพลง MP3 จาก SD card (T122)]]
- `MusicLibrary` (ใหม่): สแกน `/sdcard/music` (+ โฟลเดอร์ย่อย 1 ชั้น, ≤ 500 เพลง, PSRAM), ค้น, เล่น/หยุดชั่วคราว/เล่นต่อ/ถัดไป, จบเพลงเล่นเพลงถัดไป
- `RadioPlayer`: `playFile()` + `fileSession()` · ลูปถอดรหัสแยกเป็น `decodeLoop(pull)` ใช้ร่วมกับสตรีม (สตรีมที่จบ/สะดุดเล่นข้อมูลที่ค้างใน buffer จนหมดก่อน)
- `util/Id3.h` (ใหม่): ชื่อเพลง/ศิลปินจาก ID3v2 + ชื่อไฟล์ · `textcodec::` (UTF-8 / TIS-620 / UTF-16) ใช้ร่วมกับชื่อเพลงจาก ICY ของวิทยุ
- `RadioScreen`: แท็บ **[วิทยุ | MP3]**, ชิปเพลง, แผงกลางแสดงชื่อเพลง + ศิลปิน + ลำดับ
- `play_radio` มีพารามิเตอร์ `music` · console `music ...` · prompt บอกจำนวนเพลง
**RAM:** ใช้ตัวถอดรหัสชุดเดิม (PSRAM) · buffer ไฟล์ 8 KB ใน PSRAM · static RAM +104 B · Flash 74.3 → 74.6 %
**ทดสอบ:** host tests 3,015 checks ✓ (`id3_song_names`: v2.2/2.3/2.4, UTF-16 + surrogate, TIS-620, รูปปก 300 KB ก่อนชื่อเพลง, ขนาด frame เสีย,
ชื่อไฟล์; `play_radio` + `music`) · `pio run` ✓ · ✅ **บอร์ดจริง** (13 เพลงหลังส่งด้วย T123):
- เล่น: ID3 ไทย "เหมันต์ที่ผ่านพ้นไป" / "สุชาติ ชวางกูร", MP3 44.1 kHz stereo, buffer 4 วิ · ไฟล์ไม่มี tag = ชื่อไฟล์ · ⏭ ⏮ · จบเพลงเล่นเพลงถัดไปเอง
- ⏸ → ▶ **เล่นต่อจากจุดเดิม** — รอบแรกกลับไปต้นเพลง: `_filePos` อัปเดตตอนจบ session เท่านั้น → อัปเดตทุกครั้งที่อ่านไฟล์
- `ask เปิดเพลงของชาตรีจาก SD card` → `play_radio {"music":"ชาตรี"}` → "รักครั้งแรก" → AI บอกชื่อเพลงแล้วพัก
- วิทยุหลังแยก `decodeLoop`: COOL 93 + ชื่อเพลง ICY ปกติ · stack `radio` เหลือ 7.7 / 16 KB · RAM ภายในต่ำสุด 50 KB

## T121: เช็คอัปเดต (OTA) ต่อ GitHub ไม่ได้ "HTTP -1" ตอนเปิดวิทยุ / AI กำลังพูด — handshake ช้าจน GitHub ตัดทิ้ง

**วันที่:** 2026-10-28 · เจอระหว่างทดสอบ T119 บนบอร์ด (fw 4.7.0, `esp32s3-ble`, แหล่ง OBD-BLE)
**อาการ:** `ota check` / เช็ครายวัน ล้มเหลวแบบสุ่ม: `ssl_starttls_handshake():333: (-29312) SSL - The connection indicated an EOF`
(บางครั้ง `-0x50` connection reset) → `[OTA] Failed: ติดต่อ GitHub ไม่ได้ (HTTP -1)` · ทั้ง Wi-Fi บ้านและ hotspot มือถือ · RAM ภายในปกติ
(ต่ำสุด 52 KB) · open-meteo / news.google.com ผ่าน TLS ได้ · PC เปิด API เดียวกันได้ใน 0.6 วิ
**ตัดทิ้งก่อน:** ClientHello ไม่ใช่ปัญหา — `openssl s_client -tls1_2` แบบ mbedTLS (cipher/curve/sigalg ทั้งชุด, ไม่มี/มี SNI, max fragment)
ผ่านทุกครั้ง, 30/30 handshake จาก PC ผ่าน, GitHub ทั้ง 4 IP ผ่าน, root CA ตรง (Sectigo E46 → USERTrust ECC) · **ไม่ใช่การจอง RAM:**
build ไม่มี BLE (`-e esp32s3`, ออบเจกต์ TLS เล็กอยู่ RAM ภายใน) ล้มแบบเดียวกัน
**สาเหตุ (วัดบนบอร์ดด้วย log ใหม่ `[OTA] <host> (<ip>) -> <code> in <ms>`):** ล้มเฉพาะตอน CPU core 1 ไม่ว่าง — task `ota` priority **1**
ได้แค่เศษเวลาที่เหลือจากดวงตา/คำปลุก (priority 3 บน core 1; ตอนวิทยุเล่น คำปลุกตัดเสียงสะท้อนตลอด) คำนวณ ECDHE + ตรวจ ECDSA ไม่ทัน:
| สถานการณ์ (ก่อนแก้) | ผล |
|---|---|
| หลับ ไม่มีวิทยุ | 18/18 ผ่าน (~1–2 วิ) |
| ตื่น เซสชัน Live ว่าง | 5/5 ผ่าน |
| หลังบูต Live กำลังเชื่อม | ผ่านแต่ใช้ 6.1 วิ |
| **เปิดวิทยุ** (หลับหรือ AI ตอบ) | **0/6 — EOF/reset หลัง 13.5–22.9 วิ** (GitHub ปิด handshake ที่ไม่จบใน ~10 วิ) |

**แก้ (`OtaUpdater.cpp`):** `ConnectPriority` — ช่วง connect + TLS handshake + รอ header (`http.GET()` ใน `openGet`, ทุก hop ของ redirect)
ยก task เป็น **priority 4** แบบเดียวกับ `JobPriority` ของ WebTools (T072) แล้วกลับเป็น 1 ตอนอ่าน body / เขียน flash ·
log หนึ่งบรรทัดต่อ request (host, IP, เวลา, ข้อความ mbedTLS เมื่อไม่มี HTTP status) · ล้าง `error` เก่าเมื่อ GitHub ตอบแล้ว
(เดิม `ota` แสดง `"state":"up_to_date"` คู่กับ error ของครั้งก่อน)
**ทดสอบบนบอร์ด (`esp32s3-ble`):** วิทยุเปิด 9/9 ผ่าน **2.3–2.7 วิ** (หลับ + ตื่น) · ปิดวิทยุ 1.8 วิ · `ota fetch` ไฟล์ `-app.bin` v4.7.0 ขณะวิทยุเล่น:
github.com → 302 (2.4 วิ) → release-assets → 200 (1.2 วิ), 3,976,800 ไบต์ 42 วิ, sha256 ตรงกับ `.sha256` ใน release · ไม่มีเสียงกระตุก/watchdog ·
host tests 2,988 checks ✓ · `pio run` ✓ · ไม่ได้แตะลายเซ็น OTA / กุญแจ release

## T120: หน้านาฬิกา (พักหน้าจอ) เรียก "Jarvis" แล้วไม่ตื่น — ตอนหลับธรรมดาตื่น

**วันที่:** 2026-10-28 · **ผู้ใช้:** "ที่เข้าโหมดพักหน้าจอ (หน้านาฬิกา) จะปลุก ai ด้วยเสียง ไม่ตื่น แต่ถ้า ai หลับอย่างเดียว จะปลุกตื่น"
**สาเหตุ:** `handleAudioInput` (`AgentMic.cpp`) ปิดไมค์ตอน power save เสมอ เว้นแต่โหมดปลุกเป็น "คำปลุกอย่างเดียว" (`wakeMode 1`)
แต่ค่าเริ่มต้นคือ "ทั้งคู่" (`wakeMode 2`) → หน้านาฬิกาไม่มีอะไรปลุกด้วยเสียงได้เลย มีแต่การแตะ
**แก้:** หน้านาฬิกาเปิดไมค์ให้คำปลุกทุกโหมดที่มีคำปลุก (`wakeMode` 1 หรือ 2 + โมเดลพร้อม) · ที่หน้านาฬิกา**เฉพาะคำปลุก**ที่ปลุกได้
(เสียงดังทั่วไป ทีวี ไอ ไม่ปลุก = เจตนาเดิมของการปิดไมค์ตอนพักจอ) · `wakeMode 0` (ความดังอย่างเดียว) หรือไม่มีโมเดล = ไมค์ปิดที่หน้านาฬิกาเหมือนเดิม
**ทดสอบ:** `pio run` ✓ · host tests 2,988 checks ✓ · ✅ บอร์ดจริง 2026-10-28 (`esp32s3-ble`, คำปลุก "Jarvis", `wakeMode 2`): `powersave` → หน้านาฬิกา
ไมค์เปิด (`mic_level` 0.0006, `wake_word_dbfs` −63) → ผู้ใช้พูด "Jarvis" แล้ว AI ตื่น (`wake_word_heard` 3)

## T119: รีวิวการใช้ RAM ภายใน — ให้ AI + วิทยุ + web tools + OTA ทำงานพร้อมกันได้ราบรื่น ไม่ "Failed to allocate"

**วันที่:** 2026-10-27 · **ผู้ใช้:** "review ตัว esp32 ตรวจสอบ และปรับปรุง และเน้นการบริหารจัดการ ram ให้ใช้งานได้อย่าง ราบรื่น เสถียร"
**ตรวจพบ (จากโค้ด + sdkconfig ของ SDK):**
- `CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL=4096` + `RESERVE_INTERNAL=0` → `malloc` ที่เล็กกว่า 4 KB ลง RAM ภายในเสมอ — `JsonDocument` แบบ default
  (pool ~1 KB + ข้อความ) ที่ทำงาน**ระหว่างคุย** จึงกิน RAM ภายในและทำให้แตกกระจาย: บันทึกบทสนทนาทุกเทิร์น (`EpisodicLog`), บันทึกความจำ
  (`MemoryStore`), ข้อความ GPS จากมือถือทุกวินาทีตอนนำทาง (`PhoneProtocol`), งาน/การแจ้งเตือน, ThaiWater filter, ผลจัดความจำ, JSON release ของ OTA
- `tlsCalloc` ย้ายออบเจกต์เล็กของ TLS ไป PSRAM เฉพาะตอนใช้บลูทูธ OBD (T113) — กรณีอื่นที่ RAM ต่ำ (วิทยุ + Live + web tool + OTA check)
  handshake ยังกินก้อนสุดท้ายที่ Wi-Fi / esp-aes (DMA ต้องใช้ RAM ภายใน) ต้องใช้ → ที่มาของ "ต่ำสุด 10 KB" ใน T110 และ "15 KB" ใน T100
- `psramMalloc` / `psramRealloc` ตกไป `malloc` ภายในเมื่อ PSRAM จองไม่ได้ ไม่ว่าก้อนจะใหญ่แค่ไหน → buffer 16 KB ก้อนเดียวพอทำให้ทั้งบอร์ดต่อเน็ตไม่ได้
- คิว FreeRTOS อายุยาว (Gemini inbox 48 / outbox 64, memWriter 64, web tools, text model) = ~4 KB ใน RAM ภายใน (`xQueueCreate` จองภายในเสมอ)
- OTA เช็ครายวันแบบเงียบเริ่ม task stack ภายใน 10 KB + handshake GitHub ได้ทุกเวลา แม้ RAM กำลังตึง
- log `[Health]` ไม่มีขนาดก้อนใหญ่สุด — TLS ล้มเพราะ heap แตกกระจายก่อน "free" จะถึง 0 จึงมองไม่เห็น

**แก้:**
1. `tlsCalloc` (`main.cpp`): RAM ภายในว่าง < 32 KB (`kTlsInternalFloor`) → ทุกออบเจกต์ TLS ไป PSRAM (ขยายกฎ T113 ให้ทุกสถานการณ์) + กัน `n * size` ล้น
2. `PsramAlloc.h`: ตกไป RAM ภายในได้เฉพาะก้อน ≤ 512 B หรือเมื่อยังเหลือ ≥ 24 KB หลังจอง (`kInternalReserve`) — ไม่งั้นคืน `nullptr` ให้ผู้เรียกจัดการเอง
3. `JsonDocument(JsonPsramAllocator::instance())` ในทุกจุดข้างบน (บทเรียน T098 ใช้กับทุกไฟล์ที่ทำงานระหว่าง session)
4. `psramQueue()` (`PsramTask.h`, `xQueueCreateWithCaps` + fallback) สำหรับคิวที่อยู่ตลอดและไม่ใช้จาก ISR → ได้คืน ~4 KB
5. `OtaUpdater::dailyCheck`: รอจน RAM ภายในว่าง ≥ 36 KB และก้อนใหญ่สุด ≥ 12 KB (เช็คใหม่ทุกนาที) — การเช็คที่ผู้ใช้กดเองไม่ถูกกั้น
6. `[Health]` แสดง `largest` + บรรทัด `LOW internal RAM` เมื่อค่าต่ำสุดใหม่ < 16 KB (บอกสถานะ agent / วิทยุ / OTA ตอนนั้น) ·
   `diag` มี `heap_largest_kb` (Studio แสดง "RAM ก้อนใหญ่สุด")

**ทดสอบ:** host tests 2,986 checks ✓ · `pio run` (esp32s3-ble) RAM 25.8 %, Flash 74.3 % ✓ · `pio run -e esp32s3` ✓ ·
✅ **วัดบนบอร์ดจริง 2026-10-28** (build `esp32s3-ble`, แหล่ง OBD-BLE = คำปลุกคำเดียว + TLS ใน PSRAM ทั้งหมด — กรณี RAM ตึงที่สุด):

| สถานการณ์ | RAM ภายใน ว่าง / ต่ำสุดตั้งแต่บูต / ก้อนใหญ่สุด |
|---|---|
| v4.6.0 เดิม (เปิดมานาน, หลับ) | 77 / 57 / 33 KB |
| T119 เซสชัน Live พร้อม (ว่าง) | 79 / 73 / 37–39 KB |
| T119 วิทยุ + Live + `get_weather` + `get_news` + OTA เช็คพร้อมกัน | 58–74 / **50–52** / 30 KB — ไม่มี `LOW internal RAM` |

stack ทุก task เหลือ ≥ 1.2 KB (IDLE0/1 0.2–0.3 KB เป็นของ IDF) · การแฟลชครั้งแรก "ค้างนาน" ไม่ใช่บอร์ด: `pio` พังด้วย `UnicodeEncodeError`
(cp1252) ตอนพิมพ์แถบความคืบหน้าของ esptool v5 ลงไฟล์/pipe แล้ว esptool ค้างรอ → ใช้ `PYTHONUTF8=1 PYTHONIOENCODING=utf-8` (เสร็จใน 78 วิ)

**บั๊กที่เจอระหว่างทดสอบ (แก้แล้ว):** เปิดวิทยุอยู่แล้วถาม "อากาศ + ข่าว" → AI พูด "แป๊บนะคะ" จบ 6 วิ กติกาวิทยุ (`RADIO_RESUME_MS`) ปิดเซสชันกลับไปหลับ
ทั้งที่ web tool ยังทำงาน → `get_news result dropped` ผู้ใช้ไม่ได้คำตอบ · `handleRadio`: รอจน `_webPending == 0` และรอคำตอบหลังส่งผล
(`_awaitToolAnswer`, สูงสุด 15 วิ) → บนบอร์ด: ทั้งสองผลกลับมา AI ตอบอากาศ + ข่าวแล้วจึงหลับ ✅

**ยังเปิดอยู่ (ไม่เกี่ยวกับ RAM):** OTA เช็ค GitHub ล้ม `-29312 SSL connection indicated an EOF` / `-0x50 conn reset` ทั้ง Wi-Fi บ้านและฮอตสปอตมือถือ
(RAM ต่ำสุดตอนนั้น 52 KB; PC ต่อ api.github.com ได้ 0.6 วิ) · log `NetworkClient connect() errno 104` ทุก ~8 วิจาก PhoneLink ตอนมือถือไม่อยู่ในเครือข่าย

## T118: release มีบลูทูธ OBD (build `esp32s3-ble` เป็นหลัก)

**วันที่:** 2026-10-27 · **ผู้ใช้:** v4.6.0 ไม่มีบลูทูธในตั้งค่า ("ใส่บลูทูธในไฟล์แฟลชของ release ได้ไหม") → เลือกแบบไฟล์เดียวมี BLE ("ปิดบลูทูธได้ตอนแชทกับ AI อย่างเดียว")
**ทำ:** `default_envs = esp32s3-ble`, `tools/make_release.py` ENV = `esp32s3-ble` (factory + `-app.bin` OTA) · `run_tests.bat/.sh` หา ArduinoJson
จาก `.pio/libdeps/esp32s3` หรือ `esp32s3-ble` · `esp32s3` ยังมีไว้สำหรับคนไม่ใช้บลูทูธ
**ข้อแลก:** บลูทูธเปิดเฉพาะแหล่ง `obd_ble` + ตอนหน้าปัดแสดง (หน่วยความจำ controller คืนตอนบูตเมื่อไม่ใช่แหล่งนี้) แต่โค้ด BLE ใน IRAM ~20 KB
ใช้ตลอด: RAM ภายในตอนคุยกับ AI ~49 KB (build ปกติ 69 KB) — วัดใน T113 ว่า Live + web tools ใช้ได้
**ทดสอบ:** `python tools/make_release.py` (build `esp32s3-ble`) + host tests · ⏳ ยังไม่ได้ออก release ใหม่

## T117: ตรวจ log OBD จากรถจริง (BLE) — VIN หายเพราะ "7F 09 78" (response pending)

**วันที่:** 2026-10-27 · ผู้ใช้ขับรถจริงกับเฟิร์มแวร์ 4.5.0 + BLE แล้วดึง log ด้วย `tools/obd_log.py pull all` (6 ไฟล์ OBD + 1 K-Line)

**สิ่งที่ log บอก (ไฟล์ 18:55, 5.5 นาที, 1,683 คำสั่ง):** ต่อ adapter 1.5 วิ → `ATSPA6` (CAN 11 bit 500k) ครั้งแรก → LIVE ใน 3.6 วิ ·
ทุก PID ตอบ ~200 ms (BLE + ECU), ไม่มี timeout, 5.1 คำสั่ง/วิ · ค่า: รอบ 690–3,247, ความเร็วถึง 44 กม./ชม., น้ำ 67 → 83 °C, แบต 13.6–14.4 V ·
ไม่มีรหัสปัญหา (`4300`, `4700`, freeze `4202000000`) · `0101` = `410100000000` → ECU ไม่รายงาน readiness เลย (0/0 ถูกต้อง) ·
`0131` = FFFF (ล้างรหัสมานานเกิน 65,535 กม.) · `010B` คงที่ 33 kPa (ECU รายงานแบบนี้) · `0A` NO DATA (ไม่มี permanent codes)

**บั๊ก:** `0902` (VIN) → `7F0978` = ECU ขอเวลา (response pending) แต่ adapter clone ส่ง prompt ทันที คำตอบจริงหาย
และ 2 คำสั่งถัดไป (`010C`, `0101`) ได้ NO DATA เพราะ ECU ยังยุ่ง → ตัวคุยถือว่า "ไม่รองรับ" → VIN ว่างทุกครั้ง
**แก้:** คำตอบที่มีแต่ `7F xx 78` = รอ 1.5 วิแล้วถามคำสั่งเดิมซ้ำ (สูงสุด 3 ครั้ง, งาน/PID เดิม) · test `vehicle_elm327_response_pending`
**อื่นๆ:** ไฟล์ 19:48 รถดับ: ต่อ adapter ที่จำไว้ใช้เวลา 30 วิ (ค่าที่ให้ 8 วิ ไลบรารีไม่ทำตาม) แล้วสแกนไม่เจอ (ยังไม่แก้) ·
ไฟล์ K-Line 21:22 (v4.6.0 ไม่มี BLE ผู้ใช้เลยลองแหล่งอื่น) วน K INIT/K WAKE = ไม่มีสาย K-Line ต่ออยู่ (ปกติ) ·
**release ใช้ build ปกติ ไม่มีบลูทูธ OBD:** ใช้ BLE ต้องแฟลช `pio run -e esp32s3-ble -t upload` (อัปเดตผ่านเมนูจะได้ build ปกติ)
**ทดสอบ:** host tests 2,988 ผ่าน · `obd_log.py replay` ไฟล์ 18:55 กับตัวคุยใหม่ · แฟลช `esp32s3-ble` ลงบอร์ดแล้ว แหล่ง `obd_ble` · ⏳ ยังไม่ได้ลอง VIN กับรถ

## T116: AI ไม่พูดภาษาไทย และฟังภาษาไทยไม่ออก — ตรวจจากโค้ด (บอร์ดไม่ได้ต่อ PC)

**วันที่:** 2026-10-27 · **ผู้ใช้:** "ai ไม่พูดภาษาไทย และฟังภาษาไทยไม่ออก" (ไม่มี log จากบอร์ด)

**ตรวจ:** Live API ไม่รับ language code (wiki 05) → ภาษามาจาก system prompt อย่างเดียว ซึ่งเขียนว่า "ภาษาเดียวกับที่ผู้ใช้พูด (ปกติภาษาไทย)"
มาตั้งแต่ v3.2 → ถ้าเสียงไมค์ไปถึง server ขาดๆ หายๆ model ฟังไม่ออก แล้วอาจถือว่าเป็นภาษาอื่นและตอบตามภาษานั้น ·
โค้ดเสียงที่ย้ายไป PSRAM ใน T113 (`AudioManager`, `AgentMic`) ตรวจแล้วไม่มี `sizeof` ของ pointer หลงเหลือ ขนาดอ่าน/เขียนเท่าเดิม ·
ทุกรุ่นในเมนูเป็น native audio (ไม่มีรุ่นที่ต้องตั้งภาษา TTS) · **สงสัย:** เฟิร์มแวร์ BLE (บอร์ดใช้อยู่) สแกนหา adapter
`window 99 / interval 100 ms` = วิทยุเป็นของบลูทูธ 99% นาน 6 วิ ทุก ~15 วิ ระหว่างเปิดหน้าปัดแล้วยังไม่เจอ adapter
(ชิปมีวิทยุ 2.4 GHz ตัวเดียวใช้ร่วมกับ Wi-Fi) → เสียงที่ส่งขึ้นไปขาดเป็นช่วง

**แก้:** (1) prompt: พูดภาษาไทยเสมอ ใช้ภาษาอื่นเฉพาะเมื่อผู้ใช้ขอหรือพูดภาษานั้นทั้งประโยคชัดเจน ฟังไม่ชัดให้ขอให้พูดใหม่เป็นภาษาไทย ห้ามเดา
(2) สแกน BLE window 30 / 100 ms (Wi-Fi ได้เวลา 70%; adapter โฆษณาตัวเองทุก ~100 ms ยังเจอใน 6 วิ)
**ตรวจได้จาก serial ครั้งหน้า:** `[Mic] ... kbps` (ส่งเสียงช้า / ทิ้งเสียงค้าง), `[Agent] Setup: ... prompt N bytes`, `[Vehicle] BLE` / `BT SCAN`
**log จากผู้ใช้ (ยืนยัน):** `[Mic] จบประโยค: ส่ง 4.1 วิ (เสียงพูด 0.2 วิ, ดังสุด 0.033, ขยาย x2.2)` → `user: ¿Quién ha llegado?` → AI ตอบภาษาสเปน ·
`เน็ตส่งเสียงทัน 125%`, `ทิ้งเสียงไมค์ค้างส่ง 0 ก้อน` = เน็ตไม่ใช่สาเหตุครั้งนี้: เสียงพูดสั้นและเบา (เป้า AGC 0.08) → model เดาภาษาผิด แล้ว prompt เดิมให้ตอบตาม
**เพิ่ม: ตั้งค่า "ภาษาที่ AI พูด"** (`AiLanguage`, NVS `lang`): **ไทย (ล็อก) = ค่าเริ่มต้น** / English (ล็อก) / ตามภาษาที่ผู้ใช้พูด (แบบเดิม) —
เมนูตั้งค่า, `set language th|en|auto`, Studio แท็บตั้งค่า (combo ซ่อนเมื่อเฟิร์มแวร์เก่าไม่ส่ง `languages`) · เปลี่ยนแล้วเริ่ม session ใหม่
**ทดสอบ:** build ทั้ง `esp32s3` และ `esp32s3-ble` + host tests · ⏳ ยังไม่ได้ลองบนบอร์ด (ไม่ได้ต่อ PC) — ต้องแฟลชใหม่

## T115: log OBD ลง SD card + เล่นย้อนหลัง — ตรวจ/แก้จากการขับจริงโดยไม่ต้องอยู่ในรถด้วยกัน

**วันที่:** 2026-10-27 · **ผู้ใช้:** "อยากให้มีการเก็บ log การทำงานทั้งหมดของ OBD ไว้ใน sd card ... เพื่อนำกลับมาให้คุณตรวจสอบ และแก้ไขได้
และนำข้อมูลที่ได้มา ทำเป็นแบบจำลองการใช้งาน ย้อนหลังได้" · รายละเอียดการใช้: [[16-Vehicle-Dash#Log OBD ลง SD card + เล่นย้อนหลัง (T115)]]

**ที่ทำ:**
- `ObdLog.*` (host tested): รูปแบบบรรทัด `<ms>\t<ชนิด>\t<ข้อความ>` (escape `\\ \t \n \r \|` + `\xHH`), `Replay` (index คำสั่ง → คำตอบตามเวลา, ค่า D, เหตุการณ์),
  `ReplayAdapter` (ELM327 จากการบันทึก: ตอบตามเวลาของการขับ หน่วงเท่าจริง วนรอบ) · `Elm327::Trace` เห็นทุกคำสั่ง/คำตอบ/timeout
- `VehicleLog.*`: buffer PSRAM 2 × 32 KB + task เขียน (stack PSRAM: SD เท่านั้น) + `fsync` ทุก 2 วิ (ดับรถ = ไฟตัด) · 1 ไฟล์ต่อการเปิดหน้าปัด (BLE) /
  ต่อการทำงาน (สาย, ปิดเมื่อไม่มี ECU 10 นาที) · ไฟล์ใหม่ทุก 2 MB · เก็บ 200 ไฟล์ / 256 MB · บันทึก S/E/D/C/H/F/L จาก `Vehicle::publish`/`publishDiag`/BLE
- แหล่ง `replay` (ต่อท้าย `SourceId`) + `ReplayLink` → `runElm(..., ElmKind::Replay)` (ไม่ log ซ้ำ ไม่เรียนรู้โปรโตคอล) · ไม่มี trace = เล่นค่า D
- console `obdlog [on|off|list|get|rm|note]`, `dash replay [ไฟล์] [ความเร็ว]` · เมนู: บันทึก log เปิด/ปิด, เล่นย้อนหลัง (เลือกไฟล์) · AI: source `replay` + note
- `tools/obd_log.py`: list / pull (base64 ทีละบรรทัด + sha256, ขอช่วงที่หายซ้ำ, ไม่รีเซ็ตบอร์ด: DTR/RTS ปิด) / summary / csv / replay (`host_tests --replay`)
- task รถ stack PSRAM 6 → 8 KB (record ถูกจัดรูปบน stack ของมัน: เหลือเผื่อ 1.4 KB เดิมไม่พอ)

**บั๊กเดิมที่เจอระหว่างทำ:** เมนู "แหล่งข้อมูลรถ" มีคำอธิบาย 7 อันแต่วน 8 แหล่ง (เพิ่ม GPS มือถือใน T083 แล้วลืม) → อ่านเกินขอบ array (UB, อาจ crash ตอนเปิดเมนู) —
เพิ่มคำอธิบายครบ + `static_assert` จำนวนเท่ากับ `SourceId::Count`
**แก้หลังลองจริง:** (1) replay เริ่มที่ record แรก (ก่อนต่อบลูทูธ 3.8 วิ) → จังหวะคำตอบเลื่อน → เริ่มที่คำสั่งแรก (2) หน่วงสูงสุดของ replay 3 วิทำให้ 0100 ที่จริงใช้
5.9 วิตอบเร็วเกิน → 11 วิ (ใต้ timeout 12 วิของตัวคุย) (3) `C` ซ้ำทุกครั้งที่ต่อใหม่แม้ค่าไม่เปลี่ยน → เทียบ hash

**ทดสอบ:** host tests 2,981 ผ่าน (`vehicle_obdlog_format`, `vehicle_obdlog_record_and_replay`) · บนบอร์ด (`esp32s3-ble`): เปิดหน้าปัด → `20261027-171713-obd_ble.log`
(บลูทูธต่อ `OBDII`, รถดับ) → ปิด → 2.9 KB · `obd_log.py pull` sha256 ตรง · summary: adapter ตอบ `ELM327 v2.1`, 0100 ตอบ 5.9 วิ `UNABLE TO CONNECT`/`CAN ERROR`,
ลอง `ATSP6/8/7/9`, แบต 13.4 V · `host_tests --replay` และ `dash replay latest` บนบอร์ด: สถานะ ECU SEARCH → NO ECU + แบต 13.4 V ตรงกับที่บันทึก, AI ได้ `replay` + note
**ยังไม่ได้ทดสอบ:** บันทึกตอนรถติดเครื่อง (ค่าสด รหัส) และขับนานๆ (ไฟล์ 2 MB หลายไฟล์)

## T114: บลูทูธ OBD เปิด/ปิดตามหน้าปัด — ได้ RAM คืนเมื่อปิด

**วันที่:** 2026-10-27 · **ผู้ใช้:** "บลูทูธไม่มีการตั้งค่าปิด-เปิด อยากให้ปิด/เปิดตามหน้าปัด" + "เปิดบลูทูธแล้วสักพักปิด จะได้ RAM คืนมั้ย"
**ทำ:** `Vehicle::runElm` (แหล่ง `obd_ble`): หน้าปัดไม่อยู่บนจอ 15 วิ → `link.close()` + `vehicleBleShutdown()` (`BLEDevice::deinit(false)` บน task ชั่วคราว
stack ภายใน, สถานะ `BT OFF`) · หน้าปัดกลับมา → `noteDashVisible()` ปลุก task → เปิดใหม่ · เปลี่ยนแหล่งข้อมูล = ปิดบลูทูธ · AI ได้ `note` ตอน `BT OFF`
**คำตอบ:** ได้คืน — บลูทูธเปิด 33–38 KB ว่าง → ปิด 76–78 KB (วัดพร้อม Live session, เปิด/ปิด 4 รอบ ไม่รั่ว); หน่วยความจำ BT ที่จองตอนบูต (~ไม่กี่สิบ KB) ไม่คืน — ต้องเก็บไว้ให้เปิดใหม่ได้
**บั๊กระหว่างทาง:** (1) บลูทูธปิด-เปิดเองทุกไม่กี่วิ — UI ประทับเวลา `now | 1` เร็วกว่า `millis()` ของอีก task 1 ms → `(uint32_t)(millis() - seen)` ≈ 4 พันล้าน →
เทียบแบบ `int32_t` (แก้ใน `focus()` ด้วย) (2) `BLEDevice::deinit` จะลบ client ที่ `BleElmLink::close()` ลบไปแล้ว → สร้าง client ใหม่ก่อน deinit
**ยังไม่ได้ทดสอบ:** กับรถที่ติดเครื่อง

## T113: ELM327 Bluetooth LE + ผู้ช่วยเสียงพร้อมกัน — หา RAM ภายในคืน (PSRAM) + BLE เริ่มไม่ได้แล้ววนรีบูต

**วันที่:** 2026-10-27 · **ผู้ใช้:** ทดสอบ ELM327 กับแอป Car Scanner บนมือถือแล้วอ่านค่าจากรถได้ (adapter `OBDII` เป็น dual-mode: Classic `BC:9A:78:56:34:12`
+ BLE `00:10:CC:XX:XX:XX`) — "หาวิธีปรับ ram ให้ใช้งาน ai และ OBD คู่กันได้ มันใช้ PSRAM ช่วยได้หรือเปล่า"

**วัดก่อนแก้ (บนบอร์ด, `mem` ระหว่าง Live session):** ปกติ 32 KB ว่าง (ต่ำสุด 27, ก้อนใหญ่สุด 19) · build BLE ที่ยังไม่เปิด BLE 11 / 8 / 7 KB →
`esp-aes: Failed to allocate memory` (เหมือน T078: `.iram0.text` 99.7 → 121.3 KB)

**บั๊กที่เจอระหว่างทดสอบ:** ตั้ง `obd_ble` + รีบูต → `BLE_INIT: hci inits failed` / `nimble host init failed` แล้ว `BleElmLink::open` ยัง `getScan()` บน stack
ที่ไม่ได้เริ่ม → **Guru Meditation (LoadProhibited) ทุกครั้งที่บูต** (แหล่งถูกบันทึกใน NVS จึงวนรีบูต, console ไม่ทันใช้) · แก้ทางเครื่อง: แฟลชเฟิร์มแวร์ปกติ
(ปิด `obd_ble` ตอนบูต) · แก้โค้ด: init ล้ม = `BT FAIL` หยุดรอถึงบูตครั้งหน้า ไม่แตะ BLE อีก (ไฟดับกลางการแฟลชครั้งแรก — แฟลชซ้ำได้ปกติ)

**PSRAM ช่วยได้ไหม:** ช่วยได้กับ "ข้อมูล" ที่ CPU คัดลอกเอง — buffer, ออบเจกต์, pool ของ NimBLE host, หน่วยความจำ mbedTLS · ช่วยไม่ได้กับโค้ดใน IRAM
(22 KB ของ controller), หน่วยความจำของ BT controller เอง, stack ของ task ที่เขียน flash/NVS, buffer DMA ของ Wi-Fi/I2S

**ที่ทำ (ทุก build):**
- `gCard` (2 × CardData = 7 KB, `.bss` ภายใน) → ออบเจกต์ใน PSRAM (`CardScreen& gCard`, เช็ก `card_in_psram` ใน `mem`)
- buffer ของ `AudioManager` (13 KB) + ไมค์ของ agent (5 KB) + ตารางคีย์บอร์ด → PSRAM (driver I2S คัดลอกกับ DMA buffer ของตัวเอง)
- `OtaUpdater`: task (stack ภายใน 10 KB) สร้างเฉพาะตอนเช็ก/ติดตั้ง แล้วลบตัวเอง · ยืนยันเวอร์ชันใหม่ / แจ้งตอนบูต / เช็กรายวัน ย้ายไป `gOta.tick()` ใน loop ของ agent
- stack `audioIn` 6 → 3 KB (ใช้จริง 0.9 KB), `ui` 8 → 6 KB (ใช้ ~3 KB) · → static RAM 108,988 → 82,468 bytes, **session ปกติ 69 / 62 / 30 KB**

**เฉพาะ build BLE** (`[env:esp32s3-ble]` ใน `platformio.ini` แทนการแก้ `-DVEHICLE_BLE=1` เอง · `default_envs = esp32s3` ให้ `pio run` ยัง build ตัวปกติตัวเดียว):
- `-Wl,--wrap=nimble_mem_malloc/calloc/free` → pool ของ NimBLE host ไป PSRAM (SDK ตั้ง `CONFIG_BT_NIMBLE_MEM_ALLOC_MODE_INTERNAL`; ตัวเดิมอยู่ใน IRAM จึงทำ wrapper เป็น `IRAM_ATTR`)
- `-Wl,--wrap=esp_bt_controller_init` → `ble_max_act` 6 → 3, รายการกันซ้ำตอนสแกน 100 → 20, `ble_adv_dup_filt_max` 30 → 10
- task รถใช้ stack PSRAM ทุกแหล่ง (`BLEDevice::init` ที่อ่าน NVS รันบน task ชั่วคราว stack ภายใน 5 KB; address ที่สแกนเจอบันทึกโดย `Vehicle::service()`)
- เมื่อแหล่งเป็น `obd_ble` (`Vehicle::bleKeptAtBoot()`): คำปลุก 2 คำ → "Jarvis" คำเดียว (AFE 39 → 24 KB) และ `tlsCalloc` จองทุกอย่างใน PSRAM
  (handshake ของ web tool เคยดึง RAM ภายในลงเหลือ 4–5 KB: object เล็กของใบรับรอง/bignum) — เวลา handshake ไม่เปลี่ยน (0.6–3.5 วิ เท่าเดิม)

**ผล (บนบอร์ด, `esp32s3-ble`, BLE ต่อ adapter อยู่):** Live session พร้อม, `get_weather` (2 HTTPS) + `get_news` + `get_market_quote` สำเร็จ, ว่าง 33–35 KB
**ต่ำสุด 20 KB**, ก้อนใหญ่สุด 22 KB · `ask "สแกนรถ…แบตเป็นยังไง"` → `vehicle scan` + `status` → "แบต 13.3 โวลต์ … ยังไม่ได้เชื่อมกล่อง ECU (ยังไม่เปิดสวิตช์)"
· build BLE ที่ไม่ได้เปิด BLE: 49 / 42 / 30 KB · host tests 2,945 ผ่าน
**ข้อควรรู้:** OTA / release ยังเป็นเฟิร์มแวร์ปกติ (ไม่มี BLE) — อัปเดต OTA แล้ว `obd_ble` จะถูกปิด ต้องแฟลช `esp32s3-ble` ทางสายใหม่
**ยังไม่ได้ทดสอบ:** BLE กับรถที่ติดเครื่อง, คุยด้วยเสียงยาวๆ (เสียง + BLE ใช้คลื่นร่วมกับ Wi-Fi), ใช้งานนานหลายชั่วโมง

## T112: ระบบ OBD2 / หน้าปัดรถ "อัจฉริยะ" — สแกนได้ทุกคัน, ดึงค่าตามที่ใช้, รหัสปัญหา + ความหมาย, วิเคราะห์สุขภาพรถ, AI

**วันที่:** 2026-10-27 · **ผู้ใช้:** "review ตรวจสอบระบบ OBD2 ปรับปรุง ให้เป็นระบบ ระบบอัจฉริยะ, การ scan ที่ครอบคลุมรถทั้งหมด, การดึงข้อมูล, การแสดงผลข้อมูล,
การเชื่อมโยงข้อมูล การ AI" · ตารางรีวิวเต็ม: [[16-Vehicle-Dash#ผลรีวิวระบบเดิม (ก่อน T112)]]

**ที่พบ (ระบบเดิม):** `ATSP0` อย่างเดียว ไม่รู้โปรโตคอล (clone บางตัวหา ISO 9141 / KWP เองไม่เจอ) · baud 38400 ตายตัว · อ่านแค่ 0100 = PID 01–20 → ไม่เห็น
น้ำมันในถัง / แรงดันกล่อง / อากาศภายนอก ฯลฯ · ไม่มี mode 03 / 07 / 0A / 02 / 09 / 04 (ไม่มีรหัสปัญหา ไฟเช็คเครื่อง VIN) · ไม่รองรับ CAN หลายเฟรม ·
วนอ่านเท่ากันทุก PID + ค่าหมดอายุ 2.5 วิตายตัว → บัสช้าค่าขึ้น "--" · PID ที่รถไม่ตอบถูกถามตลอด · CAN ดับเครื่อง = NO DATA ไปเรื่อยๆ สถานะยัง LIVE ·
AI ตอบได้แค่ค่าสด + เตือน 3 เรื่อง

**ที่ทำ:**
1. `src/vehicle/Obd.*` (ใหม่): ตาราง 23 PID + สูตร SAE J1979, readiness (0101), รหัส ↔ ข้อความ, **ความหมายรหัส** (~115 รหัส SAE J2012 ที่พบบ่อย + ช่วงที่คำนวณ:
   misfire สูบ 1–12, หัวฉีด, คอยล์, O2 sensor ทุกตำแหน่ง; รหัสเฉพาะยี่ห้อ = บอกระบบ), รวมคำตอบหลายเฟรม, VIN (CAN + บัสเก่า), รหัส (CAN มีตัวนับ / บัสเก่า 3 ตัวต่อบรรทัด)
2. `Elm327` เขียนใหม่: `ATSPA<p>` (จำโปรโตคอล `veh/proto`), `ATDPN`, auto ล้ม 2 ครั้ง → ลอง `ATSP6 8 7 9 5 4 3 1 2`, 0100→01C0, คิวงานสแกน
   (0151, 0902, 0101, 03, 07, 0A, 020200 + freeze frame) แทรกระหว่างค่าสด, ล้างรหัส (04), **ลำดับตามที่เลยกำหนดมากสุด** + โฟกัสจอ (หน้าปัด / info / ปิดจอ),
   อายุค่า = 3 × เวลาจริงระหว่างอ่าน, NO DATA 3 ครั้ง = เลิกถาม, ว่างติดกัน = NO ECU (+ ATRV ทุก 10 วิตอนจอด), งานสแกนที่ ECU เก่าไม่ตอบ = ข้าม ไม่รีเซ็ต adapter
   · `runElm`: adapter เงียบ → ลอง baud ถัดไป แล้วจำ (`Vehicle::service` บันทึก NVS จาก agent task — task รถใช้ stack PSRAM)
3. `VehicleHealth.*` (ใหม่): สิ่งผิดปกติที่ต้องค้างตามเวลา (ร้อน, ร้อนขึ้นเร็ว, ไดชาร์จ, แบตตอนจอด/สตาร์ท, fuel trim บาง/หนา/รั่วอากาศ, เดินเบาไม่นิ่ง,
   น้ำมันใกล้หมด, วาล์วน้ำ, รหัส) + ทริป + กม./ลิตร (5E / MAF / MAP speed-density) — ทำใน task รถให้ทุกแหล่งข้อมูล
4. `Vehicle`: ค่า + Diag + Health ใน `Shared` (PSRAM: RAM ภายใน `gVehicle` 444 B), `requestScan` / `requestClear` (รถจริงต้องดับเครื่อง), GPS มือถือแทนความเร็ว,
   `takeAlert` จาก Health (เตือนรหัส stored ใหม่ครั้งเดียว — ตัวจำลองไม่เตือน), `describe(full)`
5. จอ: แบบที่ 4 `info` (9 ค่าที่รถมี + แถบรหัส/สิ่งผิดปกติ, แตะ = สแกน, กดค้าง = ทริปใหม่), ไอคอนเครื่องยนต์สีอำพันเมื่อไฟเช็คเครื่องติด, เมนูอ่าน/ล้างรหัส
   · `noteDashVisible` ทุกเฟรม → ปิดจอ 2 วิ = ดึงค่าช้าลง (ทดสอบ: 1000 → 48 คำสั่ง/10 วิ)
6. AI: `vehicle` + `scan` / `explain` (ไม่ต้องมีรถ) / `clear_codes` + `code` (582 bytes, เดิม ~380) · `scan` / `clear_codes` ตอบทีหลังแบบ web tool
   (`deferVehicleCall` → `_toolBatch`) · ตัวจำลองรถยนต์มี P0420 + P0171 (รอยืนยัน) + trim บางนิด → ทดสอบเสียงได้โดยไม่มีรถ
7. ชื่อชนกัน: ค่าคงที่ `kAmbient` ของตัวจำลองชนกับช่องใหม่ `kAmbient` (build error) → `kAirTempC`

**ทดสอบ:** host tests **2,945 checks ผ่าน** (ใหม่ `test_obd.cpp`: PID/รหัส/VIN/หลายเฟรม/โปรโตคอล, รถจำลองหลัง ELM327 — สแกนครบ, ล้างรหัส (ปฏิเสธ/สำเร็จ),
PID เงียบถูกตัด, ปิดจอ, ดับเครื่อง → NO ECU → กลับมา, ลองทีละโปรโตคอล, baud, ECU เก่าไม่ตอบ VIN; สุขภาพรถ 7 สถานการณ์; ตัวจำลองผ่านการวิเคราะห์;
`test_assistant`: ขนาด tool + explain) · `pio run` ผ่าน (RAM 33.3 %, Flash 68.8 %)
**ยังไม่ได้ทดสอบ:** บนบอร์ด (หน้า info, เสียง) และกับรถจริง (ต้องมี ELM327 ต่อ UART GPIO 43/44)

## T111: ตอบแบบเสียงเป็นหลัก (ละเอียด ตัวเลขตรง) + บีบ context จนคำถามหาย + ต่อใหม่ช้า 13 วิ (1008) + ตัวกระตุ้นรอ 2 วิ

**วันที่:** 2026-10-27 · **ผู้ใช้:** ทดสอบ T110 ด้วยเสียง "มีชีวิตชีวาเพิ่มขึ้น" · ไม่เห็นด้วยกับการปัดตัวเลข: "AI พูดละเอียดได้ ทศนิยม 2 หลักได้
เพื่อให้ได้ข้อมูลที่ถูกต้อง จุดประสงค์ของ AI Voice คือ user ไม่ต้องนั่งอ่านข้อมูลที่หน้าจอ … ควรตอบแบบละเอียด ถูกต้อง เข้าใจง่าย ชัดเจน บางเรื่องต้องตอบยาว"

**1. เสียงเป็นหลัก (แทนกฎความยาวของ T110):** prompt "เสียงของคุณคือช่องทางหลัก ผู้ใช้ไม่ต้องอ่านจอ (จอแสดงประกอบเท่านั้น)" · ตัวเลขตรงตามผล tool
(ทศนิยมได้ 2 หลัก หน่วยเป็นคำไทย) ไม่ปัดจนคลาดเคลื่อน · ตอบข้อมูลให้ครบทุกส่วน + แปลว่าอะไร · เรื่องรายละเอียดมากตอบยาวได้ · แปลงตาราง/รายการเป็นประโยคพูด
· note ในผล tool ที่สั่ง "พูดสรุปสั้นๆ / เล่า 2-3 อย่าง" (อากาศ ราคา ข่าว Wikipedia ภาพรวมตลาด วิเคราะห์ สแกน ปฏิทินเศรษฐกิจ) → "จอแสดงประกอบ เล่าให้ครบ"
· `get_news` ได้แค่หัวข่าว: "ขอรายละเอียดข่าวแรก" เคยตอบรายละเอียดที่ไม่มีในหัวข่าว → note สั่งให้เรียก `get_news` อีกครั้งด้วย topic ของข่าวนั้นแล้วเล่ารวม ห้ามแต่ง
· ราคาทอง: ครั้งหนึ่งไม่พูดราคาทองไทยโดยประมาณ → note "เล่าราคานี้ด้วยทุกครั้ง"

**2. context ถูกบีบจนคำถามล่าสุดหาย (บั๊กจาก T110):** "ค่าเงินบาทวันนี้" → พูดรับคำ → ผลมาถึง → AI ตอบ "สวัสดีค่ะบอส วันนี้มีอะไรให้ฉันช่วยดูแลไหมคะ?"
· usage: context 14,520 → **7,910** — prompt ยาวขึ้นใน T110/T111 ทำให้ setup ~7.6k token ใกล้ target 8000 → sliding window เหลือที่ให้บทสนทนา ~400 token ตัดคำถามทิ้ง
→ `AGENT_CTX_TRIGGER_TOKENS 13000` / `AGENT_CTX_TARGET_TOKENS 10000` (เหลือ ~2.4k) · ทดสอบ 8 คำถามต่อกัน: บีบ 15,080 → 10,640 ตอนถามระดับน้ำ ตอบถูก
และ "เมื่อกี้ค่าเงินบาทเท่าไหร่" ตอบถูก (33.69)
· log `(tool round trip: context counted twice)` เฉพาะ turn ที่ tool แบบ BLOCKING ตอบในตัว (`_blockingReplySinceUsage`) — tool เบื้องหลังเป็น turn แยก ไม่นับซ้ำ

**3. ต่อใหม่ช้า 13 วิ:** หลังปลุก 7 วิ ส่งไม่ออก (`transport_poll_write`, เน็ตขาขึ้นช้า 2–12 KB/s) → ต่อใหม่แบบ resume → `1008 session is already connected to an existing client`
×2 (server ยังถือการเชื่อมต่อเก่า) → สำเร็จครั้งที่ 3 · เดิมจัดเป็น transient (ลองซ้ำ handle เดิม) → `classifyText` จัดเป็น `SessionExpired` = เริ่ม session ใหม่ทันที
(บทสนทนาล่าสุดอยู่ใน prompt ใหม่อยู่แล้ว) · host test ใน `model_fallback` · **ยังไม่ได้เห็นเกิดซ้ำบนบอร์ด**

**4. ตัวกระตุ้นรอ 2 วิ (`kNudgeDelayMs`):** trace: turn เปล่าส่วนใหญ่มีแค่ `toolCall[ set_expression ]` แล้วโมเดลเรียก tool จริงต่อเองใน ~0.8 วิ
→ ตัวกระตุ้นที่ยิงทันที (T107/T109/T110) เกินจำเป็นและเสีย 1 turn (~8k token) · ตอนนี้เก็บไว้ 2 วิ ยกเลิกเมื่อมีเสียง/ข้อความ/tool อื่นที่ไม่ใช่ set_expression/ผู้ใช้พูดใหม่
(`[Chat] the turn went on - no nudge needed`) · ทดสอบ: ราคาทอง turn เปล่าหลังผล → 2 วิไม่มีอะไร → กระตุ้น → ตอบครบ

**ทดสอบบนบอร์ด (พิมพ์):** บิตคอยน์ 79,930 ดอลลาร์ ลด 0.28% ช่วง 79,648–80,388 · น้ำมันครบทุกชนิด (42 บาท 4 สตางค์ …) · ภาพรวมตลาดครบทุกกลุ่ม (1,089 token)
· ข่าว 4–6 เรื่อง · รายละเอียดข่าว → `get_news {"topic":"ดินสไลด์ ภูเก็ต"}` · ทองโลก 4,021.96 + ทองแท่งไทย ~64,120 · ทดสอบด้วยเสียงยังไม่ได้
**ต้นทุน:** คำถามที่ดึงข้อมูล = 2 turn × context 10–13k ≈ 20–26k token (65k/นาที ≈ 2–3 คำถามแบบนี้ต่อนาที) · คำตอบยาวขึ้น = reply token มากขึ้น

**ผล:** host tests 2,741 ผ่าน, แฟลชแล้ว

## T110: AI บนบอร์ด "ไม่มีชีวิตชีวา ขาดความเป็น Agentic" เมื่อเทียบกับ Jarvis ในแอปมือถือ

**วันที่:** 2026-10-27 · **ผู้ใช้:** ทดสอบ T109 ด้วยเสียงแล้วตอบปกติ "แต่ยังขาดความเป็น Agentic AI และการโต้ตอบไม่มีชีวิตชีวา ต่างกับ AI ในแอปมือถือพอสมควร"

**เทียบกับแอปมือถือ** (`tools/mobile_app/composeApp`: `JarvisPersona.kt` LIVE_RULES, `LiveGeminiService.kt` setup):
| | แอปมือถือ | บอร์ด (ก่อนแก้) |
|---|---|---|
| tool บน 3.8 Live | ไม่ใส่ `behavior` = **NON_BLOCKING** (ค่า default): พูดรับคำแล้วคุยต่อระหว่างรอ | **BLOCKING** ทุกตัว (T019) → เงียบ 2–10 วิ ทุกคำถามที่ดึงข้อมูล |
| ความยาว/น้ำเสียง | 3–5 ประโยคต่อหัวข้อ, สรุปแบบนักวิเคราะห์ ≥ 2 ประเด็น | "สั้น" + "พูดสรุปสั้นๆ จากผล tool" → อ่านตัวเลขบรรทัดเดียว |
| กฎเอเจนต์ | ห้ามสัญญาแล้วนิ่ง, ตอบคำถามซ้อนให้ครบ, งานเบื้องหลัง | ไม่มี |
| เรียกชื่อผู้ใช้ | "เรียกผู้ใช้ว่า …" | "ผู้ใช้ชื่อ …" (ไม่เคยใช้) |

**แก้:**
1. **tool ดึงข้อมูลจากเน็ตทำงานเบื้องหลังบน 3.8 Live** — `AgentTools::isBackgroundTool()` (อากาศ น้ำมัน ราคา ค่าเงิน ข่าว ความรู้ ตำแหน่ง การเงิน 4 ตัว น้ำ)
   ประกาศ `NON_BLOCKING` + ตอบผลด้วย `scheduling: "WHEN_IDLE"` (รอพูดรับคำจบก่อน) · ความจำ / ตั้งเวลา / ควบคุมเครื่อง / calculate / notes ยัง BLOCKING
   (คำตอบเรื่องผู้ใช้ต้องรอ `recall_memory` — T019) · Extended Thinking เหมือนเดิม (NON_BLOCKING ทุกตัว ไม่มี scheduling)
2. **ผลจาก tool ที่เรียกพร้อมกันส่งครั้งเดียว** (`_toolBatch`): ส่งทีละผล โมเดลตอบใหม่ทุกครั้ง ("ข่าว + ค่าเงิน" แล้วพูดค่าเงินซ้ำอีกรอบ)
   → เก็บไว้จนตัวที่ยังรันอยู่ครบ (`_webPending == 0`) หรือรอเกิน 30 วิ
3. **ตัวกระตุ้นไม่ทำงานผิดจังหวะ:** turn เปล่าที่เรียก tool ตัวต่อไป (ราคาทอง → ข่าวราคาทองไทย) ไม่ใช่ "ไม่ตอบ" — ตัวกระตุ้น T107 เคยยิงทุกครั้ง
   โมเดลเลยดึงค่าเงินซ้ำ 3 รอบ (tokens/min 69,101 > 65k) → T107/T109 ไม่ยิงขณะ `_webPending > 0` · "ขอเช็คแป๊บนึง" ที่เริ่มก่อนส่งผล ไม่นับเป็นคำตอบของผลนั้น (`_toolAnswerAt`)
4. **ข้อความพิมพ์ / การแจ้งเตือนที่จบ turn เปล่า ถามซ้ำ 1 ครั้งด้วย** (`_textTurn`) — "ระดับน้ำที่อุบลฯ" (พิมพ์) ได้แค่ `set_expression` แล้วเงียบ
   (`[Chat] text turn ended without an answer - asking once`) · ไม่ใช้กับประโยคนำทาง (พูดช้าแย่กว่าไม่พูด)
5. **prompt:** พูดแบบคนจริงมีอารมณ์ร่วม ใช้คำหลากหลาย คุยเล่น 1–2 ประโยค ตอบข้อมูล 2–4 ประโยค (ตัวเลขสำคัญ + แปลว่าอะไร) · หมวด "การทำงานแบบเอเจนต์"
   (ลงมือเรียก tool ทันที, หลาย tool ต่อกันเอง, ตอบให้ครบทุกเรื่อง, tool พังลองทางอื่น, เสนอขั้นต่อไปสั้นๆ บางครั้ง) · "เรียกผู้ใช้ว่า …" · บรรทัด tool เบื้องหลังสำหรับ 3.8 Live ด้วย
6. **ราคาทองไทย:** `get_market_quote` ทองคำ เพิ่ม `thai_gold_estimate.bar_baht_per_baht_weight` = ทองโลก × USDTHB × 15.244 × 0.965 / 31.1035
   (ทองคำแท่ง 96.5% บาทละ โดยประมาณ, `units::thaiGoldPerBahtWeight`, host test `thai_gold_estimate`) — เดิมตอบแค่ดอลลาร์/ออนซ์ หรือ "ยังไม่มีประกาศ คำนวณไม่ได้"

**ทดสอบบนบอร์ด (พิมพ์ผ่านคอนโซล, 3.8 Live):** "ราคาทองวันนี้" → "ขอเช็คราคาทองคำให้สักครู่นะคะ" → ทองแท่งบาทละประมาณ 63,950 ·
"ซื้อที่ 63,000 ขายวันนี้กำไรเท่าไร" → `calculate` เอง → ~950 บาท · "พรุ่งนี้กรุงเทพฝนตกไหม ถ้าตกตั้งเตือนพกร่ม 7 โมง" → อากาศ → `set_reminder` เอง → ตอบรวม
(ลบเตือนที่ทดสอบแล้ว) · "ข่าว + ค่าเงินบาท" → ดึงพร้อมกัน ตอบครั้งเดียว · ทดสอบด้วยเสียงยังไม่ได้
**ข้อสังเกต:** get_weather ครั้งหนึ่ง TLS ล้มเหลว (10 วิ) ตอน OTA เช็ค GitHub พร้อมกันหลังบูต — RAM ภายในต่ำสุดเคยเหลือ 10 KB (diag `heap_min_kb`) ยังไม่ได้แก้

**ผล:** host tests 2,740 ผ่าน, แฟลชแล้ว

## T109: บางครั้งต้องถาม 2 รอบ AI จึงตอบ + AI พูดชื่อ tool ออกเสียง + แก้ข้อสรุป context ของ T108

**วันที่:** 2026-10-27 · **ผู้ใช้:** "บางครั้งต้องถาม 2 รอบ จึงจะตอบ" (log: "ระดับน้ำปัตตานี", "ราคาทองคำปัจจุบันเท่าไหร่" → `turn complete` + reply 12 token ไม่มีเสียง → ถามซ้ำแล้วตอบ)

**1. ถาม 2 รอบ:** โมเดลได้ยิน (มี transcript) แต่จบ turn เปล่า (~12 token ไม่มีเสียง) — proactive audio ตัดสินว่าไม่ต้องตอบ หรือโมเดลรวน
→ turn ที่มีคำพูดผู้ใช้ (≥ 6 ไบต์) จบโดยไม่มีเสียง/ข้อความ = ส่งคำพูดนั้นเป็นข้อความให้ตอบ 1 ครั้ง (`[Chat] heard the user but the turn ended without an answer - asking once`)
· ยกเว้น: วิทยุเล่นอยู่ (เสียงนั้นไม่ได้พูดกับ AI), Extended Thinking ยัง IN_PROGRESS, go_to_sleep / mute ค้างอยู่ · **ทดสอบด้วยเสียงยังไม่ได้** (ผ่านคอนโซลพิมพ์ได้อย่างเดียว)

**2. แก้ข้อสรุป T108 (ผิด):** ทดสอบ 6 turn แบบพิมพ์ context ขึ้นถึง 22,141 โดยไม่บีบอัดเลย → ดูตัวเลขใหม่: **turn ที่เรียก tool รันโมเดล 2 รอบ นับ context 2 เท่า**
(log ผู้ใช้: 6,934 ไม่มี tool → 14,688 มี tool ≈ 2×7.3k → 7,941 ไม่มี tool → 16,891 ≈ 2×8.4k → 9,168 → 18,894) · ที่ "ลดลง" คือ turn ไม่มี tool ไม่ใช่การบีบอัด
· context จริงโตช้า (7k → 9.4k ใน 6 turn) · 16k ของ T108 ทำให้ turn ที่มี tool คิด ~32k (เสี่ยงชน 65k TPM — ทดสอบขึ้นถึง 60,541/นาที)
→ `12000 → 8000`: เพดานเท่าเดิม, target อยู่เหนือ setup (~6.9k) · log `(tool round trip: context counted twice)` แทน "(context compressed)" ที่ผิด

**3. AI พูดชื่อ tool ออกเสียง (เจอระหว่างทดสอบ):** `[Chat] ai: set_expression(emotion=happy)
ยินดีเสมอค่ะ` — อยู่ใน transcript ของเสียง (= พูดออกลำโพง) ไม่มี toolCall
· เริ่ม 02:49 (prompt ไม่ได้เปลี่ยนจาก T108 ที่ทดสอบผ่าน → น่าจะเป็นฝั่งโมเดล) · ถูกบันทึกลงบันทึกบทสนทนา → ใส่กลับใน prompt เซสชันถัดไป → ลอกซ้ำ (วงจรแบบ T054)
→ `transcript::stripToolCallText()` (host test `transcript_tool_call_text`: ชื่อที่มี `_` + `(...)` ปิดในบรรทัดเดียว) ใช้ตอนรับ transcript, ตอนบันทึก (`flushAgentTurn`) และตอนใส่บทสนทนาเก่าใน prompt
+ prompt "ห้ามพูดชื่อ tool หรือคำสั่งแบบ ชื่อ(...) ออกมา" · ทดสอบ: เรียก `set_expression` เป็น toolCall จริงอีกครั้ง คำตอบสะอาด

**ผล:** host tests 2,682 ผ่าน, แฟลชแล้ว

## T108: ตรวจการตั้งค่า Gemini 3.8 Live / Extended Thinking — prompt หลุด, interactionStatus, tool ของ Extended Thinking, context compression

**วันที่:** 2026-10-27 · **ผู้ใช้:** ใช้ 3.8 Live กับ 3.8 Live Extended Thinking เป็นหลัก — ตรวจ Affective Dialogue, Proactive Audio, system prompt ให้มีประสิทธิภาพสูงสุด

**ตรวจกับเอกสาร (หน้าโมเดล 2026-09 + API reference):**
- Affective dialog **ถูกถอดออกจาก API** (3.8) · Proactive audio **เปิดถาวรทั้งสองรุ่น** (ส่ง false = error) → บอร์ดไม่ส่งทั้งคู่ = ถูกแล้ว
- thinking: 3.8 Live ห้ามส่ง / Extended Thinking low-medium-high (ของผู้ใช้ = medium) · ถูกแล้ว · tool: 3.8 Live BLOCKING (+ set_expression NON_BLOCKING SILENT), Extended NON_BLOCKING ไม่มี scheduling = ถูกแล้ว
- VAD `silenceDurationMs` 900 (เอกสารแนะนำ 500–800) — คงไว้: เลือกเพื่อประโยคไทยที่เว้นจังหวะ (T036)

**เจอและแก้:**
1. **system prompt หลุดครึ่งท่อน (บั๊กของ T105):** ใส่ `;` เกินหลัง `"…get_weather, "` → สตริงรายการ tool ที่ตามมา (น้ำมัน หุ้น/ทอง ค่าเงิน ข่าว calculate "ห้ามคิดเลขเอง"
   แปลงหน่วย เวลาโลก search_knowledge notes) กลายเป็น statement เปล่า ไม่เข้า prompt ตั้งแต่ `9994f5f` (คอมไพล์ผ่าน) → แก้ · ทดสอบ: เรียก get_oil_price / calculate ถูก
2. **Extended Thinking: `turnComplete` ≠ จบ** — อ่าน `serverContent.interactionStatus` (`IN_PROGRESS` / `IDLE`) · IN_PROGRESS = ไม่ส่งตัวกระตุ้นของ T107 (ข้อความ turnComplete=true ตัดการคิด)
   และรอต่อ (`_awaitingReply`, สูงสุด 60 วิ) · ทดสอบ: `turn complete … - still reasoning` แล้วตามด้วยคำตอบ
3. **prompt ตามรุ่น:** 3.8 ทั้งสอง (proactive audio ถาวร) = "เสียงผ่านการกรองของอุปกรณ์แล้ว ถ้าผู้ใช้พูดกับคุณให้ตอบเสมอ" · Extended = "tool ทำงานเบื้องหลัง บอกว่ากำลังดู แล้วรอผลก่อนพูดตัวเลข"
4. **Extended Thinking เรียก tool ไม่ได้:** ไม่มี `toolCall` ถึงบอร์ดเลย โมเดลพูด "ระบบคำนวณขัดข้อง" · `setupmode onetool` (ใหม่: prompt เต็ม + tool `calculate` ตัวเดียว)
   ทั้งใส่ NON_BLOCKING และไม่ใส่ behavior ก็เหมือนกัน → **ปัญหาฝั่ง Google** (รายงานเดียวกัน: discuss.ai.google.dev t/185649, GitHub masudl-hub/theoremai#25 — เป็นๆ หายๆ)
   → เมนูโมเดล: "คิดลึก ตอนนี้ใช้ tool ไม่ได้ (Google)" · แนะนำใช้ 3.8 Live เป็นหลัก
5. **context compression:** log ใหม่ `[Gemini] usage: context N + reply M tokens` → ~~`12000→5000` บีบอัดทุก 1–2 turn → `16000→10000`~~
   **ข้อสรุปนี้ผิด (แก้ใน T109):** ตัวเลขที่ "ลดลง" ไม่ใช่การบีบอัด แต่เป็น turn ที่ไม่มีการเรียก tool — turn ที่เรียก tool รันโมเดล 2 รอบ นับ context 2 เท่า

**ผล:** host tests 2,676 ผ่าน, แฟลชแล้ว · ตั้งกลับเป็น 3.8 Live (model 0) ตามเดิม · Extended Thinking ใช้ tool ได้เมื่อ Google แก้ (ไม่ต้องแก้บอร์ด)

## T107: AI เงียบหลังผลของ tool มาช้า + แจ้ง "job stuck" ผิด

**วันที่:** 2026-10-27 · **ผู้ใช้:** พิมพ์ `ask ขยายความ เกี่ยวกับ คดีข่าวปลอม "ค่าน้ำชา 7 ล้าน"` → `get_news` ok (3.9 วิ) → `turn complete` ไม่มีคำตอบ
· ถามซ้ำ ผลมาจากแคช (0.0 วิ) → ตอบปกติ (gemini-3.8-live, web tools = BLOCKING)

**สาเหตุ:** บอร์ดส่ง `toolResponse` ถูกทั้งสองรอบ — โมเดลจบ turn เปล่าเองเมื่อผลมาช้าไม่กี่วิ (พฤติกรรมฝั่งโมเดล ทำซ้ำไม่ได้ตอนทดสอบ)
· log `[Web] job stuck? stage "idle" for 83 s` = ตัวตรวจของ T105 ผิด: `_web.busy()` ตั้งตอน submit แต่ stage ยัง "idle" (เวลาเก่า) จนงานเริ่ม

**แก้:**
- `_awaitToolAnswer`: ส่งผล web tool ให้โมเดลแล้ว → turn ถัดไปจบโดยไม่มีเสียง/ข้อความ = ส่งข้อความระบบ 1 ครั้ง
  "(ระบบ: ผลของเครื่องมือมาถึงแล้ว ตอบคำถามล่าสุดของผู้ใช้จากผลนั้นเลย)" + log `[Chat] empty turn after a tool result - asking for the answer`
  · ล้างเมื่อมีคำตอบ / เริ่มเซสชันใหม่ / หลุด
- ไม่แจ้ง "job stuck" ตอน stage = "idle"

**ผล:** แฟลชแล้ว ถามข่าว 2 ครั้ง (ดึงสด 3.7 วิ) ตอบปกติ · อาการเงียบไม่เกิดตอนทดสอบ — **ยังไม่ได้เห็นการกระตุ้นทำงานจริง** (ดู log บรรทัดข้างบนถ้าเกิดอีก)

## T106: ตรวจความถูกต้องข้อมูลน้ำ + ชื่อสถานีถูกตัด + ฝน 3 / 5 วัน

**วันที่:** 2026-10-26 · **ผู้ใช้:** ดึงได้แล้ว แต่ข้อมูลถูกต้องจริงหรือไม่ · แล้วดึงฝน 1 / 3 / 5 วันได้ไหม

**ตรวจ:** ดึง API ชุดเดียวกันจาก PC แล้วคำนวณอันดับเอง (Python) เทียบกับผลของบอร์ด:
- ฝน 7 วัน: ทั้ง 8 จังหวัดตรง (ปัตตานี 324.5 มม. บ้านตะบิ้ง อ.สายบุรี, ภูเก็ต 290.0, สตูล 279.4, …) — คำตอบของ AI ถูก
- ระดับน้ำ: ตรง (สุพรรณบุรี 123.95 → 124 %, สมุทรปราการ 118.73 → 119, …) · จำนวนสถานี 3,667 จาก 3,670 (3 แห่งในลาว/เมียนมาไม่นับ)
- **ผิด:** ชื่อสถานี / อำเภอถูกตัดกลางคำ ("อ่างเก็บน้ำบางเหนียวด", "อ.เมืองประจวบคีรีขันธ", "วัดนิคมประชาสรรค์ (วัด") — ช่อง 64 ไบต์ = ~21 ตัวอักษรไทย
  → `kStationCap` 128 / `kPlaceCap` 96 · แถวผล 8 แถวย้ายไป PSRAM (`PsRows`) เพราะ stack webTools เหลือ ~1 KB
- "7 วัน" ของ ThaiWater คือ 20–25 ต.ค. (วันที่ 26) → ส่ง `period_from` / `period_to` ให้ AI และแสดงบนการ์ด

**ฝน 3 / 5 วัน:** มี `provinces/rain3d` / `provinces/rain5d` (ฟิลด์ `rain_3d` / `rain_5d`, ทั้งประเทศ ~345 KB gzip) → `water rain days` 1 / 3 / 5 / 7
(`RainSpan`: 2–3 = 3 วัน, 4–5 = 5, 6+ = 7) · ตรวจบนบอร์ดเทียบ PC ตรง: 3 วัน ตรัง 268.0 / กระบี่ 223.5, 5 วัน สตูล 273.2 / ตรัง 268.0 / ภูเก็ต 264.0
· สีแท่ง = ค่าเฉลี่ยต่อวัน · declarations 15.6 KB

## T105: งานดึงข้อมูลค้างไม่จบ (คอนโซลค้าง) + AI แต่งผลเมื่อ tool ไม่ได้ข้อมูล

**วันที่:** 2026-10-26 · **ผู้ใช้:** "ระบบทำงานมั่วๆ และ AI ตอบมั่ว" — `water level` ทั้งประเทศ ค้าง 2 ครั้ง → "trying again" แล้วเงียบไป
· คำขอถัดๆ ไป "fetching..." ค้างคิว → "busy (web tool queue full)" · AI บอก "ดึงเรียบร้อย ดูกราฟบนจอได้เลย" และตอบ "ปัตตานีฝนเยอะที่สุด 324.5 มม."
(ตัวเลขจากบทสนทนาก่อนหน้าที่ถามเฉพาะปัตตานี)

**หาจุดค้าง:** ใส่ `webtools::setStage()` (connect (DNS + TLS) / request + headers / body / water: parse / water: parse stations / close / idle)
+ agent (priority 5 ไม่โดนแย่ง) พิมพ์ `[Web] job stuck? stage "…" for N s` เมื่องานไม่ขยับ 45 วิ → ทดสอบหนักแล้วจับได้: **"water: parse stations"** และ `[Health]` หยุด
→ `NetworkClientSecure::read()` (ไบต์เดียว) คืน **255 โดยไม่ได้อ่านอะไร** เมื่อ `available()` > 0 แต่ `read(&b,1)` ได้ 0 (ปิดแล้ว) — `rawByte()` เชื่อค่านั้น
→ ลูปอ่านบรรทัดขนาด chunk รอ `'
'` ไม่มีวันจบ ไม่มี `delay()` ที่ priority 4 → loopTask (คอนโซล, `[Health]`) อดตาย

**แก้:**
- `rawByte()`: อ่านด้วย `read(&b, 1) == 1` เท่านั้น ไม่งั้นเช็กการเชื่อมต่อ / timeout / ค้าง แล้ว `delay(1)` — ไม่มีทางวนโดยไม่พัก
- `connect` แยกจาก `GET()` (`_tls.connect()` เอง แล้ว HTTPClient ใช้การเชื่อมต่อนั้นต่อ) ให้รู้ว่าค้างที่ครึ่งไหน · ตัวบอกขั้นตอนเก็บไว้ถาวร
- AI: ผล "busy" บอกชัดว่า **ไม่มีข้อมูลใหม่ ห้ามแต่ง ห้ามใช้ตัวเลขเก่า ไม่มีอะไรใหม่บนจอ** · system prompt: สรุปจากผลของ tool เท่านั้น
  ถ้า error / busy / ยังไม่ตอบ ให้บอกตรงๆ

**ผล (บอร์ด, hotspot):** ทดสอบหนัก 14 ครั้งติด — ค้างกลางทางหลายครั้งแต่ทุกครั้งจบ: ได้ข้อมูล 12, ค้าง 3 รอบติดแล้วตอบ error ใน ~20 วิ 2
· `[Health]` ทุก 60 วิ คอนโซลตอบตลอด · PC ยิง 10 ครั้ง (HTTP/1.1) ไม่ค้างเลย — การค้างที่ 7,992 / 16,156 B (8 / 16 KB รวม header) เกิดเฉพาะทางเน็ตของบอร์ด

## T104: `water` ทั้งประเทศดึงไม่ได้ (รายจังหวัดได้) — ดาวน์โหลดค้างกลางทางแบบสุ่ม

**วันที่:** 2026-10-26 · **ผู้ใช้:** "จังหวัดไหนฝนเยอะที่สุด" (`water rain days 7` ไม่ใส่ province) → "unreachable" (18 วิ) แล้ว "too slow" (40 วิ) · ระบุจังหวัด (ปัตตานี) ได้ใน 0.7 วิ

**ตรวจ:**
- PC (curl, gzip): `provinces/rain7d` ทั้งประเทศ 285 KB ใน **0.45 วิ** · `public/rain_24h` 718 KB 0.48 วิ → server ไม่ช้า
- บอร์ด (hotspot มือถือ): คำขอเดียวกัน**บางครั้ง 5–10 วิ บางครั้งค้าง** — ได้ 6–20 KB แล้วไม่มีไบต์มาอีกจนครบ 40 วิ หรือรอ header ไม่มา (`-11`)
  · ~1 ใน 3 ครั้ง · การเชื่อมต่อใหม่ทันทีมักผ่าน · รายจังหวัด (3–12 KB) จบก่อนเจอจังหวะค้าง จึงดูเหมือน "รายจังหวัดได้ ทั้งประเทศไม่ได้"

**แก้:**
- `GzipHttpStream`: `stallMs` (6 วิ) — ไม่มีไบต์มา 6 วิ (body) = `stalled()` · รอ header สูงสุด stallMs + 2 วิ (เดิมรอเท่า timeout ทั้งหมด 40 วิ)
- `WaterTools`: ค้าง / ต่อไม่ได้ = ต่อใหม่ (สูงสุด 2 ครั้ง, `kWaterRetries`) ถ้าใช้เวลาไปไม่เกิน 60% ของ timeout · อันดับทั้งประเทศเริ่ม `ProvinceRanker` ใหม่ทุกครั้ง
- `Stream::find()` ไม่วนรอ 40 วิ หลัง read() คืน -1 (`setTimeout(1)` — read() รอเองอยู่แล้ว)
- `-11` (ส่งแล้วไม่ตอบ) = "ThaiWater did not answer in time" ไม่ใช่ "unreachable - check the Internet"

- **คอนโซล USB ค้าง (เจอระหว่างทดสอบ 2 ครั้ง):** `bodyRead()` — `available()` > 0 แต่ `read()` คืน 0 (ถูกปิด) / < 0 (TLS error) ถูกบวกเข้า `got`
  → 0 = วนไม่จบที่ priority 4 (งาน job) แย่ง CPU loopTask (priority 1: คอนโซล + `[Health]` หยุด, agent priority 5 ยังพิมพ์ log Wi-Fi) · < 0 = `got` (size_t) วนเป็นค่ามหาศาลเกินบัฟเฟอร์
  → `read()` ≤ 0 ไม่นับ ตกไป `rawByte()` ซึ่งเห็นว่าการเชื่อมต่อปิด/เสีย · ทั้งสองครั้งตรงกับการสแกนหา Wi-Fi ที่แรงกว่า (T103) ระหว่างดาวน์โหลด → ไม่สแกนตอน `_web.busy()`
- ที่ค้างตรง 16,156 B ซ้ำๆ (= TLS record แรก 16 KB) เกิดบน hotspot เท่านั้น — PC (HTTP/1.1 แบบเดียวกัน) 0.3–0.5 วิทุกครั้ง: น่าจะเป็นเส้นทางเน็ตของ hotspot ไม่ใช่ server

**ผล (บอร์ด, hotspot):** ก่อนแก้ลูป: 9 ครั้ง ค้าง/ไม่ตอบ 6 ครั้ง → ต่อใหม่ผ่าน 4, ล้ม 1 (ค้าง 3 รอบติด), ค้างไม่จบ 1 (คอนโซลค้าง)
· หลังแก้: 10 ครั้งติด (ระดับน้ำ / ฝน 24 ชม. / ฝน 7 วัน ทั้งประเทศ 4–13 วิ) ผ่านหมด คอนโซลปกติ — ช่วงนั้นเน็ตนิ่ง ไม่ได้เจอการค้างให้ทดสอบการต่อใหม่ซ้ำ

## T103: Wi-Fi ที่จำไว้ — ย้ายไปตัวที่สัญญาณแรงกว่าเอง

**วันที่:** 2026-10-26 · **ผู้ใช้:** จำไว้ 2 ตัว (HONOR X9d แรงกว่า Katebooncho 2) · HONOR ปิด → ย้ายไป Katebooncho 2 ได้แล้ว
แต่พอ HONOR กลับมา อยากให้เช็กแล้วเลือกตัวที่สัญญาณดีที่สุด

**ทำ:**
- `wifiknown::List::stronger(seen, current, currentRssi, marginDb)`: ตัวที่จำไว้ (ไม่ใช่ตัวปัจจุบัน) ที่แรงที่สุดในผลสแกน ถ้าแรงกว่าตัวปัจจุบัน**อย่างน้อย 10 dB**
  (`kWifiSwitchMarginDb` — กันสองตัวที่แรงพอๆ กันสลับไปมา) · host test `wifi_known_networks` (กรณี HONOR −30 vs Katebooncho −62, ต่าง 5 dB = อยู่ที่เดิม)
- ต่ออยู่ + **หลับ** (ไม่ตัดกลางบทสนทนา): สแกนทุก **2 นาที** (`kWifiBetterCheckMs`, เดิม 5 นาทีและเช็กแค่ Wi-Fi หลัก) → เจอตัวที่แรงกว่าชัดเจน = ย้าย
  · ใช้ RSSI ของตัวปัจจุบันจากสแกนเดียวกัน (เทียบกันได้) · ใช้กับทุกตัวรวมทั้งตอนอยู่บน Wi-Fi หลัก (ตัวที่จำไว้แรงกว่ามาก = ย้าย)
  · Wi-Fi หลักที่ยังไม่เคยต่อสำเร็จ (ไม่อยู่ในรายการ) = กลับไปหาเมื่ออยู่ในระยะเหมือนเดิม
- ต่อไม่ติด: เหมือนเดิม (ตัวหลักก่อน ไม่งั้นตัวที่จำไว้ที่แรงที่สุด) · เมนู "Wi-Fi ที่จำไว้" อธิบายกฎใหม่

**ผล (ผู้ใช้ลองบนบอร์ด):** อยู่ Katebooncho 2 (−69 dBm) → สั่งหลับ → 22 วิต่อมาสแกน → `HONOR X9d is 10+ dB stronger ... - switching` → ต่อ HONOR (−45 dBm) ใน 2 วิ
· host tests 2,676 ผ่าน · `connect(): Connection reset by peer` หลังย้ายไป hotspot = `PhoneLink` ลองต่อแอปที่มือถือ (gateway) ซึ่งไม่ได้เปิดรับ — ปกติ, back-off เริ่มใหม่เพราะ gateway เปลี่ยน
· log "No remembered network in range" แสดงรายชื่อที่สแกนเห็นแล้ว (ตอนบูตเคยไม่เห็น Katebooncho 2 ทั้งที่อยู่ในระยะ — ยังไม่รู้สาเหตุ)

## T102: เมนู Wi-Fi ติ๊กเครือข่ายผิด + เปลี่ยน Wi-Fi แล้วตัวเก่ากับตัวใหม่ปนกัน

**วันที่:** 2026-10-26 · **ผู้ใช้:** เมนูตั้งค่าบอกว่าต่อ "HONOR X9d" อยู่ แต่จริงๆ บอร์ดต่อ "Katebooncho 2" (Wi-Fi ที่จำไว้) · สลับ Wi-Fi แล้วเหมือนจำตัวเก่ากับตัวใหม่มั่วกัน

**สาเหตุ:**
1. **เมนูติ๊กตัวที่ตั้งไว้ ไม่ใช่ตัวที่ต่ออยู่จริง** — ตั้งแต่ T099 บอร์ดต่อ Wi-Fi ที่จำไว้แทนได้ แต่เมนูยังติ๊กตาม `wifiSsid` ในค่าตั้ง
2. **เปลี่ยน Wi-Fi แล้ว retry ทันที:** `wifiBegin()` ประทับเวลา `millis()` ซึ่งมากกว่า `now` ที่จับไว้ต้น `handleConnectivity()` ไม่กี่ ms
   → `now - _wifiBeginAt` แบบ unsigned = ~4 พันล้าน → "Retry 1" ในวินาทีเดียวกัน (disconnect + begin ซ้ำ, reason 36 ใน log ผู้ใช้) — บั๊กจาก T099
3. **ตัวเก่าแย่งต่อ:** retry ปลอมทำให้นับล้มเร็ว + สแกนหาตัวที่จำไว้ตั้งแต่ล้มครั้งที่ 2 → แค่ ~3 วิหลังเลือกตัวใหม่ก็อาจกระโดดไปตัวเก่า

**แก้:**
- เทียบเวลาแบบ signed · สแกนหาตัวที่จำไว้ตั้งแต่ล้มครั้งที่ 3 (~21 วิ ตาม back-off) ให้ตัวที่เพิ่งเลือกได้ลองก่อน
- เมนู Wi-Fi: แถวบนสุด "เชื่อมต่ออยู่: X" (Wi-Fi หลัก / Wi-Fi ที่จำไว้ • หลัก "Y" ใช้ไม่ได้ / ยังไม่ได้เชื่อมต่อ + เหตุผล) · ✓ = ตัวที่ต่ออยู่จริง
  · ตัวหลักที่ไม่ได้ต่อ: "หลัก แตะเพื่อต่อ" → ต่อทันที (`gWifiJoinPrimaryNow`, ไม่ต้องรอ retry / เช็ก 5 นาที) · ถ้าล้มเพราะรหัสผ่าน: "รหัสผ่านผิด แตะใส่ใหม่" → คีย์บอร์ด
  · "Wi-Fi ที่จำไว้" แสดง "เชื่อมต่ออยู่" ตามจริงเช่นกัน
- **หน้าตั้งค่าหลัก** แถว Wi-Fi (ผู้ใช้เจอรอบสอง): เดิมแสดง SSID ที่ตั้งไว้ → แสดงตัวที่ต่ออยู่จริง ("Katebooncho 2 (จำไว้)" / "ไม่ได้เชื่อมต่อ" สีเตือน)
  · หน้าตั้งค่าและหน้า Wi-Fi rebuild เองเมื่อการเชื่อมต่อเปลี่ยน (เช็กทุก 1 วิ ใน `onTick`)
- `agent/WifiLink.h` ใหม่: `gWifiReason`, `gWifiPrimaryReason` (เหตุที่ตัวหลักล้มล่าสุด), `gWifiJoinPrimaryNow`, `wifiReasonTh` ใช้ร่วมกันระหว่าง agent กับเมนู

**ผล (แฟลช USB ลองบนบอร์ด):** ผู้ใช้ปิด hotspot HONOR → บอร์ดย้ายไป Katebooncho 2 เองใน ~25 วิ (ล้มครบ 3 ครั้งแล้วสแกน) · หน้าตั้งค่าขึ้น "Katebooncho 2 (จำไว้)" · เมนูติ๊ก HONOR X9d เมื่อต่อ HONOR จริง / Katebooncho 2 เมื่อต่อตัวนั้น · สลับ HONOR → Katebooncho 2 → HONOR
ต่อได้ในครั้งเดียว ไม่มี "Retry 1" แทรก · host tests 2,672 ผ่าน · **ยังไม่ได้ลอง:** "แตะเพื่อต่อ" ตอนตัวหลักหายไปแล้วกลับมา, กรณีรหัสผ่านผิด

## T101: แก้จากรีวิว commit T098–T100 — จังหวัดผิดจากชื่ออำเภอ, ไม่กลับ Wi-Fi หลัก, รหัสเก่าค้าง

**วันที่:** 2026-10-26 · **ที่มา:** รีวิวโค้ด commit `1aaa69b` (10 จุด, แก้ทั้งหมด)

**บั๊ก:**
1. **`water` ตีชื่ออำเภอเป็นจังหวัด:** ไม่ใส่ province แล้วหาชื่อจังหวัดใน `place` ด้วย `strstr` → "อ.ตากใบ" (นราธิวาส) / "ตากฟ้า" (นครสวรรค์) กลายเป็น จ.ตาก
   → `thaiplace::findProvinceInText()` นับเฉพาะ**ทั้งคำ** (ตามด้วยอักษรไทย U+0E00–0E7F = ไม่ใช่) และชื่อยาวสุดชนะ
2. **ต่อ Wi-Fi ที่จำไว้แล้วไม่กลับ Wi-Fi หลัก:** สแกนเฉพาะตอนต่อไม่ติด → ต่อ hotspot ได้แล้วอยู่ตลอด
   → ขณะ**หลับ** (ไม่ตัดกลางบทสนทนา) สแกนทุก 5 นาที (`kWifiPrimaryCheckMs`) เจอตัวหลัก = สลับกลับ, ไม่เจอ = อยู่ที่เดิม
3. **แตะเครือข่ายที่จำไว้ = ใช้รหัสเก่าเสมอ:** เปลี่ยนรหัสเราเตอร์แล้วใส่ใหม่จากรายการไม่ได้
   → แตะเครือข่ายที่ตั้งอยู่แล้ว (ป้าย "แตะเพื่อใส่รหัสใหม่") = เปิดคีย์บอร์ด · เครือข่ายอื่นที่จำไว้ยังต่อเลยเหมือนเดิม
4. **สแกนชนกับเมนู:** การสแกนเบื้องหลัง `scanDelete()` ผลที่เมนูกำลังอ่าน (รายการว่าง) · สแกนค้างเกิน 15 วิ ยังวิ่งอยู่ → สแกนใหม่ไม่ได้อีก
   → ไม่ลบผลเอง (สแกนครั้งถัดไปลบให้) · หมดเวลา = `esp_wifi_scan_stop()`
5b. **เจอตอนลองบนบอร์ด:** `place` = "ตากใบ นราธิวาส" → ได้ จ.นราธิวาสถูกแล้ว แต่ชื่อจังหวัดค้างในคำค้น → หาสถานีไม่เจอ
   → `dropProvinceWord()` ตัดชื่อจังหวัด (และ "จ."/"จังหวัด" ข้างหน้า) ที่เป็นคำแยกออกจากคำค้น ("เมืองเชียงใหม่" ยังเป็นอำเภอเหมือนเดิม)
5. **ถามทั้งลุ่มน้ำได้กราฟสถานีเดียว:** เลือกกราฟด้วย `strstr(ชื่อสถานีแรก, query)` → "ปิง" ตรงกับ "…(ปิง)" = กราฟสถานีเดียว → ต้องตรง**ทั้งชื่อหรือรหัส**

**เก็บกวาด:** `intOf()` อ่าน `province_code` ได้ทั้ง `"50"` และ `50` · `bodyRead()` ของ `GzipHttpStream` วนลูปแทน recursion (เวลา `net` ใน log เคยนับซ้ำ)
· `read()` เรียก `next()` · `thaiwater::insertTop()` แทนโค้ด top-N 3 ชุด · `timefmt::shortStamp()` แทน `cardTime` + `shortTime` (วันที่อย่างเดียวไม่เติม 00:00)
· `Settings::knownWifiCount()` / `isKnownWifi()` ไม่ต้องคัดลอกรายการพร้อมรหัส · `wifiknown::List` ล้างรหัสผ่านในสำเนาเมื่อพ้นขอบเขต

**ผล:** host tests 2,672 checks ผ่าน (เพิ่ม `time_short_stamp`, กรณีตากใบ/ตากฟ้า, รหัสจังหวัดเป็นตัวเลข, `insertTop`) · `pio run` ผ่าน
· **ลองบนบอร์ด (แฟลช USB):** "อ.ตากใบ" ไม่เป็น จ.ตากแล้ว · "ตากใบ จ.นราธิวาส" ฝน 3 สถานีในตากใบ · "แม่น้ำปิง" = แท่ง 45 สถานี · "P.1" = กราฟ
· Wi-Fi: hotspot หลักไม่อยู่ → สลับไป "Katebooncho 2" ที่จำไว้เอง (log จริง) · หลับแล้วครบ 5 นาที: log `[WiFi] On Katebooncho 2 - is HONOR X9d back in range?` → ไม่เจอ = อยู่ต่อ ไม่หลุด · การสลับกลับจริง / แตะใส่รหัสใหม่ ยังไม่ได้ลอง (ต้องเปิด hotspot)
· แฟลชผ่าน pio ที่ redirect output ลงไฟล์บน Windows: ตั้ง `PYTHONIOENCODING=utf-8` (ไม่งั้น pio ล่มตอนพิมพ์แถบความคืบหน้า แต่ esptool ค้างจับ COM3 ไว้)

## T100: ระดับน้ำ / ฝน / พายุ จาก ThaiWater พร้อมกราฟ (เฟส 1)

**วันที่:** 2026-10-25 · **ผู้ใช้:** อยากให้ AI ตรวจระดับน้ำ ปริมาณฝน น้ำขึ้นน้ำลง ฯลฯ จาก thaiwater.net และแสดงเป็นกราฟิก

**สำรวจ (เปิดเว็บใน browser แล้วดู request ที่หน้าเว็บเรียก + ไล่ชื่อ endpoint ในไฟล์ JS ของเว็บ):**
- [standard.thaiwater.net/docs](https://standard.thaiwater.net/docs/) = มาตรฐานแลกเปลี่ยนข้อมูลระหว่างหน่วยงาน **ไม่ใช่ API ที่เรียกได้**
- หน้าเว็บใช้ `api-v3.thaiwater.net/api/v1/thaiwater30/...` ไม่ต้องมี key · ข้อมูลทั้งประเทศ 1.4–6 MB ต่อครั้ง แต่ **`?province_code=` กรองได้**
  (ระดับน้ำ ~80 KB, ฝน ~350 KB) · กราฟรายสถานี ~15 KB/วัน · พายุ ~1 KB
- น้ำขึ้นน้ำลง: หน้า "ระดับน้ำบริเวณปากแม่น้ำ" มีแค่ 2 สถานี (ป้อมพระจุลฯ, บางตะบูน) · ระดับคาดการณ์ (tide/surge) มาจาก `api.hii.or.th`
  ที่ใช้ key ซึ่งฝังอยู่ในโค้ดหน้าเว็บ → **ไม่เอามาใส่เฟิร์มแวร์** (ต้องขอสิทธิ์จาก สสน.)
- เขื่อน `analyst/dam` ~1 MB กรองไม่ได้ · คุณภาพน้ำ 3.6 MB · เว็บกำลังเปลี่ยนเป็น "THAIWATER 5.0" → API อาจเปลี่ยน

**ทำ (เฟส 1):** tool `water` (level / rain / storm) — รายละเอียดใน [[11-Data-Tools-and-Cards#น้ำ ระดับน้ำ / ฝน / พายุ จาก ThaiWater (T100)]]
- `util/ThaiWater.h` parse แบบระวังทุก field (ตัวเลขมาทั้ง number/string/null; % ติดลบได้ = น้อยวิกฤติ) · `agent/WaterTools.cpp`
- การ์ดใหม่: `Graph` (เส้นตามเวลา + เส้นประ ตลิ่ง/เตือนภัย/วิกฤต) และ `Bars` (แท่งแนวนอน + เส้นประที่ 100% = ตลิ่ง)
- `ThaiProvinces` + รหัสจังหวัด 77 จังหวัด (จากรายการของ ThaiWater เอง) · setting `waterTools` (`set water 0/1`, NVS `watertools`, config `water`)
- system prompt: ระดับน้ำ/น้ำท่วม = water level, ฝนตกไปเท่าไร = water rain, พายุ = water storm (ถามจังหวัดถ้าไม่บอก)
- คำประกาศ +470 B (~125 โทเคน/เทิร์น) → งบ host test 15.2 → 15.7 KB

**ผล:** host tests 2,639 checks (`thaiwater_parsing` ด้วยข้อมูลจริงที่ตัดมา, รหัสจังหวัดไม่ซ้ำ), `pio run` ผ่าน (RAM คงที่ +0.6 KB)
· Studio / แอปมือถือยังไม่มีสวิตช์ water (ใช้ `set water 0`)

**ทดสอบบนบอร์ด (แฟลช USB, console `tool water …` + `screenshot`, 2026-10-25):**

| คำสั่ง | ผล | เวลา |
|---|---|---|
| level เชียงใหม่ | 48 สถานี, 78.6 KB, การ์ดแท่ง % (บ้านสบสอย 72% น้ำมาก ...) | 1.1 s (TLS ครั้งแรก 4.3 s) |
| level เชียงใหม่ + `สะพานนวรัฐ` / `P.1` | สถานีเดียว + กราฟ 2 วัน (36 จุดรายชั่วโมง, ขึ้น 6 ซม.), "ต่ำกว่าตลิ่ง 2.41 ม." | 1.8 s |
| rain เชียงใหม่ | 356 สถานี, 354 KB parse แบบกรอง, ฝนตก 47 แห่ง สูงสุด 19.2 มม. | 3.8 s |
| rain กทม. 7 วัน | 111 สถานี, เฉลี่ย 18.1 มม. สูงสุด 74.5 | 1.3 s |
| storm | ไม่มีพายุ (การ์ดข้อความ) | 0.5 s |
| ซ้ำภายใน 10 นาที | `answered from the last 93 s` (แคช) | 0 s |
| `ask` ผ่าน console | AI เรียก `water level/rain/storm` + `province` เองถูก แล้วตอบเป็นเสียง | - |

**แก้จากการทดสอบบนบอร์ด:** `P.1` เดิมเจอ P.13/P.17 ด้วย → ชื่อ/รหัสตรงเป๊ะ = สถานีนั้นเท่านั้น · ThaiWater ให้ชื่อเขตของ กทม. ไม่มี "เขต"
(ได้ "อ.บางขุนเทียน") → `districtLabel(.., bangkok)` · subtitle กราฟยาวเกิน → "น้ำปิง • อ.เมืองเชียงใหม่ • P.1" · ระดับตลิ่งมักอยู่นอกสเกลกราฟ →
บอกเป็นข้อความ "ต่ำกว่า/สูงกว่าตลิ่ง x ม." · แถบฝนตัดชื่ออำเภอออก (ชื่อยาวล้นแถว)

**เพิ่ม: อันดับรายจังหวัดทั้งประเทศ (2026-10-26):** ไม่ใส่ `province` → ฝน 24 ชม./7 วัน สูงสุด 8 จังหวัด / สถานการณ์น้ำสูงสุด 8 จังหวัด
- ข้อมูลทั้งประเทศ 1.3–4.8 MB ต่อครั้ง แต่ API ส่ง **gzip** ได้ (608 / 224 KB) → `GzipHttpStream` (chunked + ROM `tinfl`) อ่านเป็นสตรีมเข้า ArduinoJson
  (ข้อมูล HII `rain_amphoe.json` สรุปรายอำเภอดูแล้ว — วันที่วัดจริงล่าสุดช้า 2 วัน ที่เหลือเป็นคาดการณ์ จึงไม่ใช้)
- วัดบนบอร์ด (เพิ่มตัวนับ net / inflate ใน log `[Web] thaiwater …`): ระดับน้ำทั้งประเทศ 23.4 วิ = เน็ต 1.9 + inflate 0.14 + **parse 21**
  → ArduinoJson 7 กันสตริงซ้ำโดยเทียบกับทุกสตริงในเอกสาร = ช้าแบบกำลังสองเมื่อเอกสารใหญ่ → parse ทีละสถานี (`find("\"data\":[")` +
  `deserializeJson` ต่อ element + `findUntil(",", "]")`) ลงเอกสารเล็ก + `ProvinceRanker` เก็บสำเนาสถานีสูงสุดของแต่ละจังหวัด → **4.4–5.9 วิ**
- ฝนทั้งประเทศ 4.8 MB: parse 12 วิ → **~5 วิ** หลังเปลี่ยนเป็น reader ตรง (`GzipHttpStream::Reader`) แทน `Stream` · รวม 8.8–21 วิ ขึ้นกับเน็ต
  (Wi-Fi มือถือ 38–70 KB/s; จาก PC ไฟล์เดียวกัน 0.5 วิ) · system prompt ให้ AI บอกผู้ใช้ว่ากำลังดึงข้อมูลทั้งประเทศ
- `ask "ตอนนี้จังหวัดไหนน้ำท่วมหรือน้ำล้นตลิ่งหนักที่สุดบ้าง"` → AI เรียก `water level` โดยไม่ใส่ province เอง แล้วตอบ "สุพรรณบุรี… 124% … สตูล พระนครศรีอยุธยา นครปฐม"
- ชื่อลุ่มน้ำยาว ("ลุ่มน้ำภาคใต้ฝั่งตะวันตก" 72 ไบต์) ถูกตัดที่ 48 → ขยายเป็น 96 · host test `thaiwater_province_ranking`
- ทดสอบนี้บอร์ดต่อ Wi-Fi มือถือ "HONOR X9d" ที่ตั้งเป็น Wi-Fi หลักใหม่ และจำไว้คู่กับ "Katebooncho 2" (T099 ทำงานจริง)

**หมายเหตุการทดสอบ:** เปิด COM port ด้วย pyserial ค่าเริ่มต้น = บอร์ดรีเซ็ต (DTR/RTS) → ตั้ง `dtr=False, rts=False` ก่อน `open()` แบบ Studio ·
การ์ดถูกปิดทันทีถ้าบอร์ดอยู่ในโหมดประหยัดพลังงาน → ส่ง `wake` ก่อน · `mem` หลังทดสอบ: internal ว่าง 33 KB (ต่ำสุดตั้งแต่บูต 15 KB — ยังไม่ได้แยกว่ามาจากส่วนไหน), PSRAM ว่าง 5 MB

## T099: บอร์ดจำ Wi-Fi ที่เคยต่อได้หลายเครือข่าย

**วันที่:** 2026-10-25 · **ผู้ใช้:** อยากให้บอร์ดจำ Wi-Fi ที่เคยเชื่อมต่อได้หลายตัว (เดิมจำได้แค่ตัวที่ตั้งไว้ตัวเดียว)

**ทำ:**
- `util/WifiKnown.h` (portable, host test `wifi_known_networks`): รายการสูงสุด **6** · `remember()` ทุกครั้งที่ต่อสำเร็จ (ไม่มีอะไรเปลี่ยน = ไม่เขียน flash)
  · เต็มแล้วลืมตัวที่ไม่ได้ใช้นานที่สุด · `pick()` = สัญญาณแรงที่สุดในระยะ ถ้าห่างกันไม่เกิน 8 dB เลือกตัวที่ใช้ล่าสุด · ลำดับการใช้เป็นตัวนับ (ไม่ต้องรอ NTP)
- `Settings`: `rememberWifi` / `forgetWifi` / `knownWifi` · รหัสผ่านแต่ละตัว**เข้ารหัส SecretBox** (`wk_pass`) · เก็บที่เดียวกับ secrets:
  การ์ด SD = `agent/wifi_known.json`, ไม่มีการ์ด = NVS `cfg/wknown` (มีการ์ดทีหลัง → ย้ายไปการ์ดแล้วลบจาก NVS) · ชื่อ SSID เก็บแบบไม่เข้ารหัส (เหมือน `ssid` เดิม)
  · `migrate()` ล้าง NVS ทั้ง partition → เขียนรายการกลับให้ · รายการจากบอร์ดอื่น (ย้ายการ์ด) = ข้าม
- `AgentController` (AgentSession.cpp): ต่อ Wi-Fi หลักก่อนเสมอ · ล้มทุกครั้งที่ 3 (`_wifiFailures % 3 == 2`) → สแกนแบบ async (ไม่บล็อก loop, ข้ามถ้าเมนูกำลังสแกน)
  → Wi-Fi หลักอยู่ในระยะ = กลับไปตัวหลัก, ไม่งั้นตัวที่จำไว้ที่ดีที่สุด (ยกเว้นตัวที่เพิ่งล้ม) + ข้อความบนจอ "ต่อ "A" ไม่ได้ — ลองใช้ Wi-Fi ที่เคยต่อ "B"", ไม่มีเลย = ตัวหลัก
  · `_wifiTarget` = เครือข่ายที่กำลังต่อ (หน้าข้อมูลระบบแสดงตัวนี้)
- เมนู Wi-Fi: เครือข่ายที่จำไว้มีป้าย "จำไว้" แตะแล้วต่อเลยไม่ต้องพิมพ์รหัส · "Wi-Fi ที่จำไว้" → แตะ = ลืม (มียืนยัน)
- console: `wifi` → `WIFIKNOWN {"connected","known":[{ssid,open,used}]}` · `wifi forget <ssid>` · `config` มี `knownWifi` (ชื่อเท่านั้น ไม่มีรหัส)

**ผล:** host tests 2,504 checks, `pio run` ผ่าน (RAM คงที่ +~0.9 KB) · **ยังไม่ได้ลองบนบอร์ด** · PC Studio / แอปมือถือยังไม่แสดงรายการ (ใช้ console `wifi` ได้)

## T098: about_me — แนะนำตัวสั้นเกินไป + ใช้ SRAM ภายในตอนถูกเรียก

**วันที่:** 2026-10-25 · **ผู้ใช้:** บอร์ด v4.4.2 แนะนำตัวได้ แต่ "พูดสั้นไปหน่อย"

**สาเหตุ:** ทั้ง system prompt ("การพูด: ...สั้น ...ไม่อ่านรายการยาว") และ `how_to_present` ใน v4.4.2 ("Keep it about a minute") ดึงไปทางสั้น
**แก้:** `how_to_present` = โหมดเล่า: ข้อยกเว้นของการตอบสั้น 2–3 นาที ตัวตน (รวมเวอร์ชันเฟิร์มแวร์) → **ทุกหมวด** หมวดละ 2–3 ประโยค + ตัวอย่างประโยคที่ผู้ใช้พูดได้
→ สิ่งที่เชื่อมต่อ → ถามว่าอยากให้อธิบาย/ลองส่วนไหน (คำถาม "ทำ X ได้ไหม" ยังตอบเฉพาะเรื่องนั้น) · system prompt บรรทัด "ตัวตน" บอกว่าเป็นข้อยกเว้นของการตอบสั้น

**พบระหว่างตรวจเรื่อง RAM:** `aboutMe()` สร้างรายการเครื่องมือชั่วคราวด้วย `JsonDocument` แบบ default → ก้อนเล็กของ ArduinoJson ลง **SRAM ภายใน**
(ไม่ใช่ PSRAM) ระหว่างเซสชัน Live ที่ TLS ใช้ SRAM อยู่ → `JsonDocument scratch(JsonPsramAllocator::instance())` (บน host = malloc ตามเดิม)
· ไม่ได้วัดบนบอร์ดว่ากินเท่าไรจริง · รายการเครื่องมือตอน setup อยู่ใน PSRAM อยู่แล้ว และข้อความคำอธิบายอยู่ใน flash

**ผล:** host tests 2,480 checks, `pio run` ผ่าน (RAM คงที่ 32.7% เท่าเดิม) · ยังไม่ได้ลองฟังบนบอร์ด

## T095: ออก release บน Windows ใหม่ — อัปโหลดไฟล์ไม่ผ่าน SSL

**วันที่:** 2026-10-24 · **อาการ:** `publish_release.py` สร้างร่าง v4.4.1 ได้ แต่อัปโหลดไฟล์แรกล้ม
`URLError: [SSL: CERTIFICATE_VERIFY_FAILED] unable to get local issuer certificate` (traceback, ร่างว่างค้างบน GitHub)

**สาเหตุ:** `api.github.com` ผ่าน แต่ `uploads.github.com` ไม่ผ่าน — Windows ที่ลงใหม่ยังไม่มี root certificate ของ host นั้น
(Windows ดึง root มาเมื่อใช้ครั้งแรกผ่าน Schannel/เบราว์เซอร์; Python อ่าน store เฉยๆ ไม่ได้กระตุ้นการดึง) · ใช้ CA bundle ของ certifi = ผ่าน

**แก้ (`tools/publish_release.py`):** ใช้ `certifi` ถ้าติดตั้ง (`pip install certifi` — มากับ PlatformIO/requests อยู่แล้ว) ·
error เครือข่าย/TLS รายงานพร้อม id ร่างแทน traceback · รันใหม่ลบร่าง tag เดียวกันที่ค้างจากรอบที่ล้มก่อนสร้างใหม่ (ร่างยังไม่มี tag จึงไม่ติดการเช็ค tag)

## T094: แอปมือถือพูดราคาทองผิด — Live อ่านหลักพันผิด

**วันที่:** 2026-10-24 · **ผู้ใช้:** ถาม "ราคาทองคำปัจจุบันเท่าไหร่" — ได้ยินราคาผิด

**log:** `trading_price` คืน `Price: 3995.8100 USD` ถูกต้อง แต่ Live พูด "สองพันเก้าร้อยเก้าสิบห้าจุดแปดหนึ่ง" (2,995.81) ·
ราคาปิด `4024.5088` ในผลเดียวกันพูดถูก ("สี่พันยี่สิบสี่จุดห้าศูนย์") → ข้อมูลถูก โมเดลแปลงตัวเลขเป็นคำพูดผิดเอง

**แก้:** `ThaiNumberWords` (commonMain, tools/trading) แปลงตัวเลขเป็นคำอ่านไทย (สิบ/ยี่สิบ/เอ็ด/ล้าน, ทศนิยมอ่านทีละหลัก) ·
`executePrice` แสดงตัวเลขคั่นหลักพัน + ทศนิยมตามขนาดราคา (`3,995.81` แทน `3995.8100`) และต่อท้ายบรรทัด
`คำอ่านตัวเลข (พูดตัวเลขตามคำนี้ทุกตัว ห้ามแปลงเอง): ราคา สามพันเก้าร้อยเก้าสิบห้าจุดแปดหนึ่ง · เปลี่ยนแปลง ลบยี่สิบแปดจุดเจ็ดศูนย์ · …`

**ผล:** tests Jarvis 728 ผ่าน (`ThaiNumberWordsTest` 3 ชุด) · **ยืนยันบนมือถือแล้ว (14:01):** ถามราคาทองอีกครั้ง Live พูด
"สามพันเก้าร้อยเก้าสิบห้าจุดแปดหนึ่ง", "ยี่สิบแปดจุดเจ็ดศูนย์", "สี่พันยี่สิบสี่จุดห้าหนึ่ง" ตรงกับผลทุกตัว ·
tool อื่นที่มีตัวเลข (snapshot, indicator) ยังไม่มีคำอ่าน — ถ้าพูดผิดอีกค่อยเพิ่มที่จุดนั้น

## T093: แก้จาก logcat แอปมือถือ — เลือกเสียงแล้ว key หาย, SQLite error, โหลดซ้ำ, log คำปลุก, ช่องว่างคำไทย

**วันที่:** 2026-10-24 · **ที่มา:** logcat ตอนตั้งค่าแอปครั้งแรก (SM-S908E) — ผู้ใช้ใช้คำปลุก "จาวิส"

| อาการใน log | สาเหตุ | แก้ |
|---|---|---|
| `Voice identity applied` แล้ว `key=BLANK` 4 วิ | `selectVoiceProfile()` เรียก `updateSettings(_apiKey.value, ...)` → บันทึก `api_key` จากหน้า Settings (key ที่ทดสอบแล้วแต่ยังไม่กดบันทึก = ว่าง) + `prefer_free_only` = false ทุกครั้ง | `SettingsController.updateVoice()` บันทึกแค่ `voice_name` + `JarvisOrchestrator.updateVoice()` (ใช้ key ที่ทำงานอยู่) — ใช้ทั้งหน้า Settings และตอน AI เปลี่ยนเสียงเอง · `updateSettings` ค่าเริ่ม `preferFree` = ค่าปัจจุบัน |
| `SQLiteLog E duplicate column name: features_json` ทุกครั้งที่เปิดแอป | `ALTER TABLE ... ADD COLUMN` รันทุกครั้ง | `addColumnIfMissing()` เช็ค `PRAGMA table_info` ก่อน |
| `PetVisionBridge installed` ×2 | `installBridge()` เรียกจาก MainActivity และ AlwaysLiveManager | ติดตั้งครั้งเดียว |
| `Create TextToSpeech` ×2 ตอนเปิดแอป | `LiveVoiceAlertEngine` (บริการแจ้งเตือน เริ่มทุกครั้งที่เปิดแอป ปิดเองหลัง ~4 นาที) สร้าง TTS ตอนเริ่ม | สร้างตอนพูดแจ้งเตือนครั้งแรก (รอ bind สูงสุด 4 วิ) |
| `Initializing AudioTrack (Speaker)` ×2 | `SpecialistSessionController` สร้าง `PcmAudioEngine` ตอนเปิดแอป | `lazy` — สร้างเมื่อเริ่มโหมดประชุม/แปลภาษา |
| `Updated dynamic models from API` 2–5 ครั้งติดกัน | `fetchModels()` ส่งรายชื่อที่กรองเหลือ generateContent ไปทับรายชื่อเต็มที่ `GeminiService.listModels()` ตั้งไว้แล้ว (ทับโมเดล Live ที่มีแค่ bidi) | ลบการเรียกซ้ำ + `ModelConfig` log เฉพาะเมื่อรายชื่อเปลี่ยน |
| `WakeWord listening ...` ทุก 5 วิ แม้ห้องเงียบ · `need 0.40` ในโหมดที่ไม่ใช้โมเดลเดิม | log ทุกช่วง 5 วิ | log เฉพาะช่วงที่ได้ยินเสียงพูด/โมเดลขยับ, โหมด 2 ไม่แสดงคะแนนโมเดลเดิม · `wake word heard by the stock model / own recordings` |
| `jarvis="สวัสดีค่ะบอส พร้อม คุย ตลอด..."` (แชทเว้นวรรคทุกคำ) | ชิ้นคำพูดของโมเดลจาก Live API ขึ้นต้นด้วยช่องว่างทุกชิ้น | `LiveProtocol.mergeTranscript(joinThai = true)` เฉพาะคำพูดโมเดล: ไทยต่อไทยตัดช่องว่างที่รอยต่อ (ข้อความผู้ใช้คงเดิม — guard อ่านอยู่) |

| `SQLiteConnection ... jarvis.db was leaked!` (×3 หลังเปิดแอปซ้ำ) | `JarvisViewModel` (สร้างใหม่ทุกครั้งที่เปิดแอปซ้ำ ขณะบริการยังค้ำ process) และ `JarvisAutomationService` (เริ่มทุกครั้งที่เปิดแอป) ต่างเปิด driver ของตัวเองแล้วไม่ปิด | `JarvisDatabaseHolder.getOrCreate()` — ฐานข้อมูลชุดเดียวทั้ง process (restore รีสตาร์ท process อยู่แล้ว) |

**ตรวจบนมือถือ (SM-S908E, `adb install -r` 13:09):** เปิดแอปแล้ว TTS / PetVisionBridge / AudioTrack / `Updated dynamic models` อย่างละ 1 ครั้ง,
ไม่มี `duplicate column`, `key=AQ.A...` คงอยู่, log คำปลุกรูปแบบใหม่ (`heard (mode 1) in the last 5 s`)

**คำปลุก "จาวิส":** ผู้ใช้ฝึกในโหมด 1 ("+ เสียงฉัน" = ฝึก "Hey Jarvis") ทั้งที่พูด "จาวิส" → โมเดลเดิมให้คะแนน 0.00 ทุกครั้ง ติดเพราะเทียบเสียงที่ฝึกอย่างเดียว
แต่โหมด 1 ยังฟังโมเดล "hey jarvis" ด้วย (คนอื่น/ทีวีพูด "Hey Jarvis" ก็ปลุก) → **ควรใช้โหมด 2 "คำของฉัน"** (ค่าเริ่มของคำ = "จาวิส") ·
หน้าฝึกโหมด 1 เตือนเมื่ออัด ≥ 3 ครั้งแล้วโมเดลเดิมได้ < 0.05 ทุกครั้ง

**ผล:** build ผ่าน, tests Jarvis 725 (ข้าม 17 ที่ต่อเน็ต) ผ่าน, esp32 ผ่าน · ยังไม่ได้ลองบนมือถือ

## T092: build แอปมือถือหลังลง Windows ใหม่ — เก็บ warning deprecated ให้ build สะอาด

**วันที่:** 2026-10-24 · **ผู้ใช้:** ลง Windows ใหม่ แล้ว `:composeApp:assembleDebug` ขึ้น warning เยอะ (build ผ่าน)

**สาเหตุ:** ไม่ใช่ error — cache Gradle หายจึงโหลด/คอมไพล์ใหม่ทั้งหมดและเห็น warning ที่มีอยู่เดิม · `Unable to strip ... .so` = ไลบรารีสำเร็จรูป
(onnxruntime/mediapipe/godot) ไม่มี NDK ไว้ strip — ปกติของ debug build

**แก้ (ทำงานเหมือนเดิมทุกรุ่น Android, minSdk 26):**
- `JarvisAccessibilityService.kt`: `recycle()` → `recycleCompat()` (เรียกเฉพาะ < Android 13 เพราะ 13+ เป็น no-op), `obtain(node)` → `copyCompat()` (13+ ใช้ constructor)
- `LocationProvider.kt`: `requestSingleUpdate` → `LocationManagerCompat.getCurrentLocation` (+ `android.os.CancellationSignal` ตอนยกเลิก/timeout) ·
  `Geocoder.getFromLocation` → Android 13+ ใช้ `GeocodeListener`
- `MainActivity.kt` (esp32): `setDecorFitsSystemWindows(false)` เรียกเฉพาะ Android 11–14 (15+ edge to edge เสมอ)
- `MeetingScreen.kt`: `Icons.AutoMirrored.Filled.Send` · `LiveGeminiService.kt`: ลบ `call.id != null` (`LiveFunctionCall.id` ไม่เป็น null)

**ผล:** build ไม่มี warning Kotlin, esp32 unit tests ผ่าน · ยังไม่ได้ลองบนมือถือจริง (ตำแหน่ง GPS / Accessibility)

**สิ่งที่ต้องตั้งเองหลังลง Windows ใหม่:** ติดตั้ง Python 3 (Studio, `build_mobile_apk.py`, `publish_release.py`) · `JAVA_HOME` ถ้าจะรัน
`gradlew` นอก Android Studio (ใช้ `C:\Program Files\Android\Android Studio\jbr` ได้) · `git config --global --add safe.directory E:/APP-JARVIS/ESP32-AI`
(SID ผู้ใช้ Windows เปลี่ยน → git ขึ้น "dubious ownership") · `include/secrets.h` จาก backup · **debug keystore ใหม่** (`~/.android/debug.keystore`
สร้างใหม่) → APK ที่ build หลังจากนี้ลงทับแอปเดิมบนมือถือไม่ได้ ต้องถอนแอปครั้งเดียว (ข้อมูลในแอปหาย) หรือคัดลอก `debug.keystore` เดิมจาก backup

**ตั้งเครื่องใหม่แล้ว (2026-10-24):**
- **PlatformIO ต้องใช้ Python 3.10–3.14** — pioarduino 55.03.312 ขึ้น `ERROR: Python version must be 3.10 ... 3.14` บน 3.15 → ติดตั้ง 3.14 คู่กัน
  (`py install 3.14`) แล้ว `py -V:3.14 -m pip install platformio pyserial cryptography` · PATH ผู้ใช้ชี้ `pythoncore-3.14-64\Scripts` (`pio`)
  · `python` ยังเป็น 3.15 (Studio/สคริปต์ใช้ได้) · ระวัง Python install manager สร้าง shortcut `pio.exe` ใน `%LOCALAPPDATA%\Python\bin` ชี้ไป 3.15 → ลบทิ้ง
- MSVC: `winget install Microsoft.VisualStudio.2022.BuildTools` (workload VCTools) สำหรับ `host_tests\run_tests.bat`
- `JAVA_HOME` = `C:\Program Files\Android\Android Studio\jbr`, `ANDROID_HOME` = `%LOCALAPPDATA%\Android\Sdk`, PATH เพิ่ม `jbr\bin` (keytool) + `platform-tools` (adb)
- `gh` (ไม่บังคับ — `publish_release.py` ใช้ `git credential`) และ Obsidian ผ่าน winget
- ผล: `pio run` ผ่าน (ครั้งแรก ~13 นาที), host tests 2,369 checks 0 failures, `build_mobile_apk.py` ผ่าน
- **"OpenJDK Platform binary" ค้างใน Task Manager** (2.8 GB + 350 MB): Gradle daemon + Kotlin daemon ที่รอ build ครั้งต่อไป (Gradle ค่าเริ่ม
  อยู่ต่อ 3 ชม.) → `tools/mobile_app/gradle.properties`: `org.gradle.daemon.idletimeout=900000` (15 นาที) · ปิดทันที `gradlew --stop`
  (Kotlin daemon ปิดตามเอง — ตรวจแล้ว java เหลือ 0) · ยังไม่ได้รอดูว่าปิดเองครบ 15 นาที
- `tools/publish_release.py` / `build_mobile_apk.py` ไม่มี `--help` (อาร์กิวเมนต์ที่ไม่รู้จักถูกข้าม → รันจริง) — ห้ามใช้ `--help` ทดสอบ

## T091: คำปลุก "Hey Jarvis" ในแอปมือถือ — openWakeWord, กั้นเสียง (A) และพักเซสชัน (B)

**วันที่:** 2026-10-23 · **ผู้ใช้:** ขอ wake word สำหรับแอปมือถือ (มีแต่บนบอร์ด) — แอปคุยในพื้นหลังตอนพักจอได้อยู่แล้ว → เลือก "ทำทั้งแบบ A และแบบ B ด้วย openWakeWord"

**เดิม:** จอดับ + Live เปิด = Gemini ฟังทุกเสียงตลอด (เปลืองโทเคน/เน็ต, ตอบเสียงทีวี) · Live ปิด = energy VAD + `SpeechRecognizer` (ช้า เปลืองแบต คำแรกหลุด)

**ทำ:**
- โมเดล openWakeWord v0.5.1 (mel + speech embedding + `hey_jarvis_v0.1`) ใน `assets/models/openwakeword` — รันบน ONNX Runtime ที่แอปมีอยู่แล้ว
- `OpenWakeWord.kt` (commonMain): port ของ `utils.py`/`model.py` 0.6 — chunk 80 ms, mel บน chunk + 3 hop ก่อนหน้า, embedding 76 เฟรม, classifier 16 embedding,
  5 ผลแรกเป็น 0 · `OnnxWakeWordModels.kt` (androidMain) · `WakeWordService` โหลดโมเดล + ตัวฟังด้วยไมค์ของตัวเอง (VOICE_RECOGNITION)
- `WakeGate` (commonMain): แบบ A ใน callback ไมค์ของ `VoiceController` — ปิดอยู่ไม่ส่งอะไรเลย (เงียบก็คิดโทเคน), เก็บเสียงย้อนหลัง 1.5 วิ, เปิด 8 วิหลังพูด/AI พูด
- แบบ B: `AlwaysLiveManager` เช็คทุก 10 วิตอนจอดับ — เงียบเกินเวลาที่ตั้ง → `sessionControl.sleep()` แล้วเปิดตัวฟังของ `WakeWordService` → ได้ยิน → `wake()` (จอยังดับ)
  · `VoiceController` จำว่าเป็นการพักโดยคำปลุก (`sleptForWakeWord`) — เซสชันที่ผู้ใช้กดปิดเองจะไม่ถูกปลุก
- ไม่ reset ตัวตรวจหลังได้ยินคำปลุก (reset ใช้ ~0.2 วิบน thread ไมค์ → คำสั่งต่อจาก "Jarvis" หาย) — ใช้ช่วงพัก 2 วิแทน
- `Hub.linkedToBoard` → `WakeGate.suppressed`: เชื่อมบอร์ดอยู่ มือถือไม่ตอบ
- ตั้งค่าใน Settings (`wake_enabled`, `wake_gate`, `wake_sleep_min`, `wake_threshold`)

**แก้ตามที่ผู้ใช้ลอง (2026-10-24):** พูด "Hey Jarvis" ตอนพักจอแล้วไม่มีอะไรเกิดขึ้น — log: ไม่ได้เปิด Always Live และไม่มี Live (กด Back ออกจากแอป)
แต่รอบแรกคำปลุกทำงานเฉพาะในสถานะ BACKGROUND_LISTEN ของ Always Live → ไม่มีอะไรฟังอยู่ · แก้: `WakeWordController` รับ screen off/on ของทั้งแอป
(Always Live ยังจัดการเองผ่าน `enter`/`leave` เดียวกัน) · ไม่มี Live → ตัวฟังของตัวเอง → ได้ยิน → `startFromWake()` เปิด Live ในพื้นหลัง ·
log คะแนนทุก 5 วิ + near miss · ทดสอบบนมือถือจริง: จอดับ → เปิดเสียง "Hey Jarvis" จากลำโพง PC → `wake word heard (score 0.55)` →
Live READY ใน ~1 วิ → AI ทัก "สวัสดีค่ะบอส จาวิสพร้อมคุย…" (จอยังดับ)

**เปลี่ยนตาม flow ที่ผู้ใช้กำหนด (2026-10-24):** ผู้ใช้เห็นใน log ว่าปลุกแล้ว WakeWord ยังตรวจต่อ (ผ่านไมค์ของ Live, แบบ A) และ Live ต่อค้างตลอด
(เวลาพักตั้งไว้ "ไม่พัก") — ต้องการ: *ไม่มี Live = ฟังคำปลุก (จอเปิด/ปิดก็ได้) · Live เปิด = หยุดฟัง · ไม่มีการคุยครบเวลา = Live ปิดเอง แล้วฟังใหม่*
→ ตัดแบบ A (กั้นเสียง) ออก, `WakeGate` เหลือการประสานงาน: `LiveListener.liveStarting/liveStopped(owner)` (Live / โหมดประชุม-แปล) ให้คำปลุกปล่อยไมค์ก่อน,
`touch()` เมื่อ AI พูด / ผู้ใช้พูดจบประโยค / เริ่มเซสชัน, `idleExpired()` (อย่างน้อย 1 นาที — ค่า "ไม่พัก" เดิมกลายเป็น 5) ·
`WakeWordController` เช็คทุก 5 วิ: Live เงียบเกินเวลา → `sleep()` (ปิด Live), ไม่มีใครถือไมค์ → เปิดตัวฟัง · Settings: ตัวเลือก 1/2/5/10 นาที ·
ทดสอบบนมือถือ (จอเปิด, ไม่มี Live): `no Live session - listening` → เสียง "Hey Jarvis" จากลำโพง PC → `wake word heard (score 0.63)` → Live READY 0.8 วิ

**สำเนียง / เสียงเดิมติดบ้างไม่ติดบ้าง (2026-10-24):** ผู้ใช้ต้องพูดโทนต่ำถึงจะติด, เล่นเสียงที่อัดไว้ซ้ำติดบ้างไม่ติดบ้าง · log: คะแนน 0.36–0.49
(เกณฑ์ 0.5) มีครั้งเดียว 0.96 · สาเหตุ: (1) โมเดล hey_jarvis ฝึกจากเสียงสังเคราะห์สำเนียงอังกฤษ (2) chunk 80 ms — วัดบน PC: "Hey Jarvis" เดียวกัน
เลื่อน 0–70 ms คะแนนสูงสุด 0.19…0.98 · แก้: `WakeScorer` 2 เฟสห่าง 40 ms + เฉลี่ย (2 ค่า: 0.47…0.99, เทียบ 3 ค่า 0.32…0.98 จึงเลือก 2) ·
โหมด "+ เสียงฉัน" / "คำของฉัน" (`PersonalWake`, DTW บน speech embedding, เกณฑ์เรียนจากเสียงที่ฝึก) · ทดสอบด้วยโมเดลจริงบน PC (`PersonalWakeTest`):
"Hey Jarvis" พูดเร็ว (โมเดลเดิมให้ 0.29) ไม่ติดโหมดปกติ แต่ติดเมื่อฝึกเสียง, "Hello robot" (แทนคำไทย — PC ไม่มีเสียง TTS ไทย) ติดทั้งในประโยค
และพูดช้า, ประโยคอื่น 5 ประโยค (รวม "Hello Roberta, the robot arm...") ไม่ติด, บันทึก/โหลดโปรไฟล์ได้ค่าเดิม · Jarvis tests 723 ผ่าน

**ฝึกแล้วยังไม่ติด (2026-10-24):** log ตอนฝึก: โมเดลเดิมให้เสียงฝึก 0.00–0.03 · ดึง `wake_enrol/take_*.pcm` มาตรวจ: เสียงครบคำ ~0.5 วิ
ไม่โดนตัด — package openWakeWord ทางการให้ 0.00–0.08 (ขยาย 8 เท่าก็ไม่ขึ้น) → โหมด 1 ที่รอคะแนนเดิม ≥ 0.12 จึงไม่เคยเทียบเสียงที่ฝึกเลย ·
เทียบแบบเว้นทีละไฟล์บน PC: ครั้งที่เว้นไว้ 0.016–0.052 (เกณฑ์ 0.073–0.089), ประโยคอื่น 0.21–0.25 → เอาด่าน 0.12 ออก
(เทียบทุกครั้งที่มีคนพูด) + test `mode1MatchesTheUsersVoiceEvenWhenTheStockModelGivesNothing` · บนมือถือ: เปิดเสียงฝึกของผู้ใช้ผ่านลำโพง PC →
`wake word heard (mode 1, average score 0.00, voice distance 0.076)` · เสียงของผู้ใช้ไม่เก็บใน repo (test ใช้ TTS แทน)

**ตรวจ:** สร้างเสียงทดสอบด้วย Windows TTS (David/Zira: "Hey Jarvis ..." และประโยคอื่น) → package `openwakeword` ทางการ (Python, onnx) ให้คะแนนอ้างอิง →
`OpenWakeWordTest` รันโมเดลจริงบน PC (onnxruntime desktop) ต่างไม่เกิน 0.05 ทุก chunk หลังช่วงเริ่ม, ป้อนทีละขนาดไม่เท่ากันได้ผลเท่ากัน ·
`WakeGateTest` 8 ข้อ · Jarvis tests 722 ผ่าน · ติดตั้งบน SM-S908E: log `openWakeWord ready (hey jarvis)`, ไม่มี crash ·
**ยังไม่ได้ลองพูดใส่มือถือจริงตอนพักจอ** (ต้องเปิด Always Live แล้วดับจอ)

## T090: แก้จากรีวิวทั้งโปรเจค — handshake Wi-Fi v2, การนำทางหลังปิดหน้าบอร์ด, คิวแจ้งเตือน

**วันที่:** 2026-10-23 · **ผู้ใช้:** "แก้ทุกข้อที่รีวิวเจอ ทั้งแอปมือถือและเฟิร์มแวร์ รวมถึงลำดับ handshake Wi-Fi"

| # | อาการ / สาเหตุ | แก้ |
|---|---|---|
| 1 | ปิดหน้าบอร์ด (✕ / back) ตอนต่อ USB → `onDestroy` ปิดพอร์ตแต่ไม่บอก `PhoneHub` → GPS/จุดเลี้ยวถูกส่งเข้าพอร์ตที่ปิดแล้ว ไม่สลับไป Wi-Fi (บอร์ดไม่ได้ข้อมูลนำทางเลย) | `Hub.get(this).usbGone()` ใน `onDestroy` |
| 2 | อยู่หน้า Jarvis แล้วบอร์ดสั่ง "นำทางไป…" → แอปตอบว่าไม่มีสิทธิ์แสดงทับแอปอื่น ทั้งที่แอปอยู่บนจอ (`Hub.uiVisible` ตั้งแค่หน้าบอร์ด) | Jarvis `MainActivity.onResume/onPause` ตั้ง `Hub.uiVisible` ด้วย |
| 3 | handshake v1: แอป (ฝั่งที่ใครก็ต่อเข้ามาได้) ตอบ proof ให้ทุก hello → relay ใน Wi-Fi เดียวกันหลอกบอร์ดได้ แล้วฉีด GPS/การนำทางปลอม (หลัง handshake บรรทัดไม่มีการยืนยัน) | v2: บอร์ดพิสูจน์ก่อน + session key + ตราประทับ `\t<seq>.<mac>` ทุกบรรทัด (wiki 18) — แอปเก่า/บอร์ดเก่าได้ข้อความให้อัปเดต |
| 4 | `_announcements` ไม่มีเพดาน: ออฟไลน์นานๆ แจ้งเตือน (PIR/ออด/รถ/วิทยุ/ราคา) สะสมใน PSRAM แล้วพอต่อได้ AI ไล่พูดของเก่าทีละอัน | `announce()`: เก็บสูงสุด 8 รายการ (ทิ้งเก่าสุด) + อายุ 15 นาที |
| 5 | คำขอใน `_out` ค้างตอน Wi-Fi หลุด → ต่อใหม่ (แม้หลายชั่วโมงต่อมา) แอปได้ "navigate" เก่า | `xQueueReset` ตอนหลุดและตอนยืนยันการเชื่อมต่อใหม่ |
| 6 | บรรทัด Wi-Fi ยาวเกิน 512 ไบต์: ส่วนท้ายถูกอ่านเป็นข้อความใหม่ | ทิ้งจนถึงขึ้นบรรทัด (`skipping`) |
| 7 | คำสั่ง console เกิน 1,500 ตัวอักษรถูกตัดแล้วยังรัน | ตอบ `ERR line too long` ไม่รัน |
| — | stack task `phone` 4 KB ตึงขึ้นจากบัฟเฟอร์ตราประทับ | 6 KB (PSRAM) |
| — | ไฟล์ที่ติดมาจาก PersonalAIBot (`composeApp/log.md`, `docs/`), `installOptions(...)` deprecated, ชื่อเก่า "ESP32-AI-Flasher" ใน User-Agent | ลบ / `installOptions += ...` / `PersonalAIBot-Mobile/` |

**ผล:** `pio run` ผ่าน ไม่มี warning · host tests 2,369 checks ผ่าน (+`phone_wifi_lines_are_sealed`) · esp32 58 ผ่าน (+`sealsMatchTheBoard`,
`oldBoardFirmwareIsToldToUpdate`, ฉีดบรรทัดไม่มีตรา → ตัดการเชื่อมต่อ) · Jarvis unit tests ผ่าน · ติดตั้งบน SM-S908E: ✕ กลับ Jarvis, ไม่มี crash ·
**ยังไม่ได้ลองกับบอร์ดจริง** (ต้องแฟลชเฟิร์มแวร์นี้ — แอปใหม่กับบอร์ด v4.3.3 ต่อ Wi-Fi ไม่ได้ ต้องอัปเดตคู่กัน; USB ใช้ได้เหมือนเดิม)

## T089: หน้าบอร์ด ESP32 ให้หน้าตาเหมือน Jarvis + ถอด MT5 ออกจากแอปมือถือ

**วันที่:** 2026-10-23 · **ผู้ใช้:** "เปลี่ยนหน้าตา ui ของหน้าบอร์ด esp32 ให้เป็นรูปแบบเดียวกับ app และนำส่วนของ mt5 ออกทั้งหมด"

**UI:** หน้าบอร์ดเป็น View (ไม่ใช่ Compose) — เปลี่ยนที่ resource ทั้งหมด ไม่แตะ logic: `Esp32Theme` เป็น `Theme.Material.NoActionBar` (มืด)
+ สีจาก `JarvisTheme` (`colors.xml`), ปุ่ม `JarvisButton` (`drawable/btn.xml`, มุม 12dp + เส้นขอบ), การ์ดมีเส้นขอบ, สี log ปรับให้อ่านบนพื้นมืด,
แถบหัว = ชื่อสีฟ้ากลางจอ + ปุ่ม ✕ (`closeButton` → `onBackPressed()` จึงยังกันออกระหว่างแฟลช), แถบแท็บสี Surface + แท็บที่เลือกสีฟ้า

**MT5:** ลบ `Mt5Controller`, `Mt5TerminalService`, `Mt5ToolHandler`, `Mt5LocalCache`, `Mt5RiskGate`, `BrokerSymbolCache`, `Mt5RiskSnapshotProvider`,
`auto/*` (Auto Trading ผ่าน mt5-core-server), หน้าจอ `TradingTerminalScreen` + `Terminal*Tab`, `AutoTradingScreen`, `SymbolPickerDialog`, `OfflineBanner`
· tool declarations `trading_mt5_*` + `mt5_place_order/close_position`, domain MT5 ใน router, `TradingToolPolicy.mt5Mode` / strict MT5 / `isMt5Prompt`,
การเติม endpoint/token ของ bridge ใน `ToolExecutor` · `TradingSignalMarketDataRouter` = TradingView อย่างเดียว · `trading_deep_analysis_suite` ใช้ engine ในเครื่อง
(เดิมยิง `127.0.0.1:8090/api/mt5/auto/deep-analysis` ก่อน) · prompt/persona ไม่พูดถึง MT5 · ตาราง `Mt5*`, `TradeSyncSnapshot`, `AutoTradeJournal` ออกจาก schema
และ `DROP TABLE IF EXISTS` ตอนเปิดแอป · "Show free models only" ย้ายจาก AutoTrading ไป `SettingsController.preferFreeOnly`
· คงไว้: TradingView/SMC/backtest/Demo broker (เป็นการคำนวณในเครื่อง) และคอมเมนต์ที่บอกว่าอัลกอริทึม SMC port มาจาก mt5-core-server

**ผล:** `:composeApp:testDebugUnitTest` 711 ผ่าน (17 skip) · `:esp32:testDebugUnitTest` 56 ผ่าน · ติดตั้งบน SM-S908E (Android 16): ทุกแท็บของหน้าบอร์ดเป็นธีมมืด,
แถบบน Jarvis ไม่มีปุ่ม MT5, ไม่มี crash · ยังไม่ได้ลองกับบอร์ดจริง

## T088: ใช้แอป Jarvis (PersonalAIBot composeApp) เป็นแอปมือถือของโปรเจค

**วันที่:** 2026-10-23 · **ผู้ใช้:** ต้องการดึงแอปมือถือจากโปรเจค `AndroidStudioProjects\PersonalAIBot\composeApp` มาใช้แทนแอปมือถือของโปรเจคนี้
(เลือกแบบ "ย้ายทั้งแอป + เติม ESP32")

**ปัญหา:** composeApp (Kotlin Multiplatform + Compose, ~430 ไฟล์ .kt, Godot, Firebase, ML Kit/MediaPipe/ONNX) ไม่มีส่วนที่คุยกับบอร์ดเลย —
ถ้าแทนตรงๆ ฟีเจอร์แฟลช / คอนโซลบอร์ด / นำทาง GPS (wiki 17/18) จะหายหมด

**วิธีทำ:** `tools/mobile_app/` = Gradle project ใหม่ (Gradle 8.14.5, AGP 8.8.2, Kotlin 2.1.20 ของ PersonalAIBot)
- `composeApp/` คัดลอกจากไฟล์ที่ git track ของ PersonalAIBot + ปุ่มไอคอนชิปในแถบบน (`App(onOpenBoard)`) → เปิด `pabflasher.MainActivity`
- `esp32/` = แอป ESP32-AI Flasher เดิมแปลงเป็น Android library (namespace เดิม → R/BuildConfig/โค้ด/test ไม่ต้องแก้) ·
  `BuildConfig.VERSION_NAME` ของ library ไม่มีแล้ว → ใส่เป็น buildConfigField จาก `mobileVersionName` ใน `gradle.properties` ·
  ย้ายของระดับแอปออก (ไอคอน, `app_name` → `esp32_title`, data extraction rules) · `usb.host` เป็น `required="false"` (มือถือไม่มี OTG ก็ติดตั้งได้)
- applicationId `com.skyliner2008.jarvis` (ทับแอป Jarvis เดิมได้), versionCode 3 / 2.0.0, minSdk 26 (ตาม esp32), release เซ็นด้วย debug key ถ้าไม่มี keystore เหมือนเดิม
- `google-services.json` / `godot-lib.*.aar` / `godot-assets/` git-ignore — google-services plugin ใช้เฉพาะเมื่อมีไฟล์ (ไม่มีก็ build ได้)
- `rootProject.name` ต้องเป็น `PersonalAIBot` — เป็นชื่อ package ของ compose resources (`personalaibot.composeapp.generated.resources`); เปลี่ยนแล้ว compile ไม่ผ่าน
- `tools/build_flasher_apk.py` → `tools/build_mobile_apk.py` → `dist/PersonalAIBot-Mobile.apk` (~224 MB) · `publish_release.py` แนบไฟล์นี้

**ผล:** `:esp32:testDebugUnitTest` 56/56 ผ่าน · `:composeApp:assembleRelease` ผ่าน (manifest รวม: pabflasher.MainActivity + USB_DEVICE_ATTACHED, NavService, MapsListener)
· **ยังไม่ได้ลองบนมือถือจริง/emulator** (ไม่มีอุปกรณ์ต่อ PC ตอนทำ)

## T087: หน้าปัดจำลองกระตุก + ข้อความสีเหลือง "กำลังรอข้อมูลจากรถ..." กระพริบขึ้นเป็นระยะ

**วันที่:** 2026-10-22 · **ผู้ใช้:** "เมื่อสั่งเปิดหน้าปัดจำลอง มีข้อความสีเหลืองกระพริบขึ้นมาเป็นระยะ และหน้าปัดกระตุก"

**อาการ:** ตัวจำลอง (SIM) ส่งค่าทุก 20 ms แต่บางเฟรมหน้าปัดเห็นว่า "ไม่มีข้อมูล" → กล่องเหลืองโผล่ 1 เฟรม,
จุดสถานะกระพริบเหลือง, เข็ม/ตัวเลขรอบตกเป็น 0 แล้วเด้งกลับ (กระตุก)

**สาเหตุ:** race ระหว่าง 2 core — UI task (core 1) จับ `now = millis()` ตอนต้นลูป แล้วค่อยอ่าน snapshot ทีหลัง
ระหว่างนั้น task รถ (core 0) อาจ publish ค่าที่ประทับเวลา `at` ใหม่กว่า `now` ไม่กี่ ms →
`Snapshot::fresh()` คำนวณ `(uint32_t)(now - at)` ได้ค่าติดลบ = ~4 พันล้าน > `kStaleMs` → ถือว่าข้อมูลเก่า
(`DashModel` จึงตั้ง `_smoothRpm = 0` ด้วย → เข็มกระตุก)

**วิธีแก้:** เปรียบเทียบแบบ signed `(int32_t)(now - at) <= kStaleMs` — ค่าที่ใหม่กว่า `now` นับว่าสด (ยัง wrap-safe)
ใน `src/vehicle/VehicleData.h` และ `phone::Gps/Nav::fresh()` ใน `src/phone/PhoneProtocol.h` (แถบนำทางบนหน้าปัดเสี่ยงแบบเดียวกัน)
+ host test ใน `host_tests/test_vehicle.cpp`

## T086: log ขึ้น `connect(): socket error ... errno: 104, "Connection reset by peer"` ทุก 4 วินาที

**วันที่:** 2026-10-22 · **ผู้ใช้:** "log ใน app บน pc ... แสดง error ตลอด พยายามหามือถือ"

**อาการ:** บอร์ดที่จับคู่มือถือแล้ว แต่ต่อ Wi-Fi บ้าน (ไม่ใช่ hotspot มือถือ) และไม่ได้เปิดแอปมือถือ →
log ขึ้น `[E][NetworkClient.cpp:278] connect(): socket error on fd 50, errno: 104` ทุก 4 วินาทีไม่หยุด

**สาเหตุ:** task Wi-Fi ของ `PhoneLink` ลองต่อ TCP ไป **gateway:47800** ทุก 4 วินาที (สมมติว่า gateway = มือถือที่เปิด hotspot)
บน Wi-Fi บ้าน gateway คือ router ซึ่งตอบ RST → Arduino core พิมพ์ error ทุกครั้ง (ไม่มีผลต่อการทำงาน แต่ log รก)

**วิธีแก้:** `src/phone/PhoneLink.cpp` — ลอง gateway แบบถอยเวลา 4 → 8 → 16 → ... → 256 วินาที เมื่อต่อไม่ติด
เริ่มนับใหม่ทันทีเมื่อ gateway เปลี่ยน (เปลี่ยนไปต่อ hotspot มือถือ) และต่อทันทีเมื่อได้ยิน UDP `PABPHONE` จากแอป
(แอปประกาศทุก 3 วินาทีอยู่แล้ว ทั้งบน Wi-Fi บ้านและ hotspot) — ระหว่างได้ยินแอปยังลองทุก 4 วินาทีเหมือนเดิม

## T085: ปัญหาสิทธิ์ "แอปถูกปฏิเสธไม่ให้เข้าถึง" (Restricted Settings) บน Android 13+

**วันที่:** 2026-10-21 · **ผู้ใช้:** "ตัว app มือถือ ยังทีปัญหาเรื่องสิทธิ์ การอนุญาติ" (แนบภาพหน้าจอเตือน "แอปถูกปฏิเสธไม่ให้เข้าถึง")

**อาการ:**
ในแท็บ **🧭 นำทาง** ของแอป ESP32-AI Flasher เมื่อกดเปิดสิทธิ์ "อ่านการแจ้งเตือน (จุดเลี้ยวจาก Google Maps)" ระบบพาไปหน้าการตั้งค่า "การเข้าถึงการแจ้งเตือน" แต่เมื่อแตะเลือกแอป ระบบ Android ขึ้นป๊อปอัปปฏิเสธ:
> "แอปถูกปฏิเสธไม่ให้เข้าถึง — การให้สิทธิ์นี้อาจทำให้ข้อมูลส่วนบุคคลและข้อมูลทางการเงินของคุณมีความเสี่ยง แอปอาจทำงานได้ไม่ถูกต้องหากไม่มีสิทธิ์ที่จำกัดนี้"

**สาเหตุ:**
นี่คือระบบรักษาความปลอดภัย **Restricted Settings (การตั้งค่าที่ถูกจำกัด)** ที่ Google นำมาใช้ตั้งแต่ Android 13 ขึ้นไป สำหรับแอปที่ติดตั้งจากไฟล์ APK นอก Google Play Store (sideloaded app):
- Android จะบล็อกสิทธิ์ที่มีความเสี่ยงสูงอัตโนมัติ ได้แก่ Notification Listener Service (อ่านการแจ้งเตือน) และ Accessibility Service
- เมนูสำหรับปลดล็อคถูกซ่อนไว้ในหน้า "ข้อมูลแอป (App info)" ที่ปุ่มจุด 3 จุด (⋮) มุมขวาบน และจะปรากฏขึ้นมาก็ต่อเมื่อผู้ใช้เคยกดเข้าไปในหน้าตั้งค่าสิทธิ์แล้วเจอป๊อปอัปเตือนอย่างน้อย 1 ครั้ง
- เดิมในแอป ปุ่ม "ข้อมูลแอป" วางอยู่ล่างสุดใต้ข้อความยาว 4 บรรทัด ทำให้บนมือถือส่วนใหญ่ปุ่มนี้หลุดขอบจอด้านล่าง (below the fold) ผู้ใช้มองไม่เห็นและไม่ทราบขั้นตอนการปลดล็อค

**วิธีแก้ (v4.3.2):**
1. **เพิ่ม Dialog แนะนำขั้นตอนทันที:** เมื่อแตะปุ่ม "เปิด" ข้าง "อ่านการแจ้งเตือน" บน Android 13+ หากสิทธิ์ยังไม่เปิด จะแสดง AlertDialog อธิบายวิธีปลดล็อค ⋮ ทีละขั้น พร้อมปุ่มกดตรงไปยัง "ข้อมูลแอป (ปลดล็อค ⋮)" และ "ไปเปิดสิทธิ์"
2. **ปรับ Layout ปุ่มข้อมูลแอป:** ย้ายปุ่ม `🔓 ข้อมูลแอป (กด ⋮ ขวาบน → อนุญาตการตั้งค่าที่ถูกจำกัด)` ขึ้นมาอยู่ติดกับรายการสิทธิ์ทันที ก่อนข้อความช่วยเหลือ เพื่อให้ผู้ใช้มองเห็นได้ทันทีโดยไม่ต้องเลื่อนหน้าจอ
3. **ขั้นตอนการปลดล็อคสำหรับผู้ใช้:**
   - ในป๊อปอัปเตือน ให้กด "ปิด"
   - ในแอป กดปุ่ม "🔓 ข้อมูลแอป"
   - แตะจุด 3 จุด (⋮) ที่มุมขวาบนของหน้าข้อมูลแอป → เลือก **"อนุญาตการตั้งค่าที่ถูกจำกัด"** (Allow restricted settings) → สแกนลายนิ้วมือหรือใส่รหัสผ่านหน้าจอ
   - กลับมาที่หน้าสิทธิ์ แตะเปิดสวิตช์การแจ้งเตือนได้ทันที

## T084: ออก release แล้วขึ้นเตือนเรื่องกุญแจ — ไม่มีแอปมือถือใน v4.3.0, "-app.bin is NOT signed"

**วันที่:** 2026-10-21 · **ผู้ใช้:** "เรื่องกุญแจ มันซับซ้อนเกินไป ... บอร์ด และ sd-card จะอยู่แต่ละผู้ใช้"

**อาการ:** `build_flasher_apk.py` หยุดเพราะไม่มี release keystore → v4.3.0 ไม่มี `ESP32-AI-Flasher.apk` (release immutable เพิ่มทีหลังไม่ได้)
และ `make_release.py` / `publish_release.py` เตือน `NOT signed` ทุกครั้ง ทั้งที่บอร์ดอัปเดตได้ปกติ

**สาเหตุ:** กุญแจทั้งสองเป็นของฝั่งคนออก release ไม่เกี่ยวกับการเก็บรหัสของผู้ใช้ — รหัส Wi-Fi / API key อยู่ใน `secrets.json`
บน SD แบบ SecretBox (AES-256-GCM, กุญแจจาก MAC + eFuse ของชิป) อยู่แล้ว: การ์ดอื่น/บอร์ดอื่น = ตั้งใหม่, OTA เขียนแค่ช่องโปรแกรม ค่าจึงอยู่ครบ

**แก้ (v4.3.1):**
- `build.gradle.kts`: ไม่มี keystore ของตัวเอง → release ใช้ debug signing ของ SDK · `build_flasher_apk.py` ไม่บังคับ keystore แล้ว
- `publish_release.py` build APK ให้ทุก release เมื่อพบ Android SDK (build ล้ม = ไม่ publish)
- ลายเซ็น OTA เป็นทางเลือก: เอาคำเตือน `NOT signed` ออกจากสองสคริปต์ (โค้ดเซ็น/ตรวจยังอยู่ เปิดได้ด้วย `ota_keygen.py`)
- พบระหว่างทาง: Android Studio อัปเดต `jbr` เป็น **JDK 25** → Gradle 8.11 ล้มทันที (ข้อความมีแค่ `25.0.3`) ·
  `build_flasher_apk.py` หา JDK 17–23 เอง (JAVA_HOME → jbr → `~/.gradle/jdks` → ...) แล้วตั้ง `JAVA_HOME` ให้ Gradle
- ตรวจ: APK release 749 KB เซ็นด้วย `CN=Android Debug` (apksigner) · แอป unit tests ผ่าน

## T083: เชื่อมมือถือ ↔ บอร์ด — GPS + นำทาง Google Maps + AI พูดเตือนก่อนเลี้ยว

**วันที่:** 2026-10-20 · **ผู้ใช้:** "เพิ่มระบบ gps นำทาง ใช้ gps มือถือ ส่งข้อมูลหลายช่องทาง usb, บลูทูธ, wifi สั่งงานด้วยเสียงผ่านบอร์ดควบคุมมือถือ"
→ ประเมินในแผน (wiki 18) แล้วผู้ใช้เลือก: Wi-Fi + USB, Google Maps บนมือถือ, AI พูดเตือนก่อนเลี้ยว, สั่งได้แค่ Google Maps, ทดสอบ HONOR X9d + Samsung S22U
- **ทำไมไม่ทำ BLE:** RAM ภายในตอนคุย AI ว่างแค่ 39 KB (ภาพสถานะจากผู้ใช้) แต่ NimBLE ต้อง ≥ 40 KB + ชนกับ OBD BLE + แชร์วิทยุกับ Wi-Fi (เสียงกระตุก)
- **ทำไมเส้นทางจาก Google Maps:** ฟรี ไม่ต้องมี key; แอปอ่าน "การแจ้งเตือนนำทาง" ของ Maps (NotificationListenerService) — รูปแบบไม่มีเอกสาร จึงจำแนกแต่ละช่อง
  ตามหน้าตา (ระยะ / คำสั่ง / ETA) ไม่ใช่ตามตำแหน่ง และเก็บข้อความดิบให้ผู้ใช้ส่งมาเมื่อผิด
- **ความปลอดภัย Wi-Fi:** ถ้าบอร์ดส่ง token ตรงๆ ใครใน Wi-Fi เดียวกันปลอมเป็นมือถือก็ได้ token ไป → challenge-response HMAC-SHA256 ทั้งสองทิศ (nonce + บทบาท
  "phone|"/"board|" กันสะท้อนกลับ), จับคู่ได้ทางสาย USB เท่านั้น, ทาง Wi-Fi รับแต่ข้อความ `phone` (ไม่ใช่คำสั่ง console)
- **เจอระหว่างทำ:** (1) ArduinoJson 7.4 เก็บทศนิยมสั้นเป็น float (คลาด ~10 ซม. — พอสำหรับรถ, ปรับ test) (2) ข้อความไทยยาวโดนตัดที่ 128 ไบต์ (ไทย 3 ไบต์/ตัว) — เห็นในภาพ preview
  วงเวียน → 192 ไบต์ (3) tool `navigate` แรกยาว 560 ไบต์เกินเกณฑ์ test 450 → ย่อเหลือ 364 (4) แอป: GPS มาบน UI thread แล้วเขียน socket ตรงนั้น =
  `NetworkOnMainThreadException` → เขียนใน thread ของ server (5) test JVM: org.json บน PC ไม่รักษาลำดับ key (Android รักษา) → test ไม่ผูกลำดับ
  (6) "±" ไม่มีในฟอนต์ไทยของบอร์ด → "GPS แม่นยำ (4 ม.)"
- **คำพูดเลี้ยว:** ประกาศปกติรอจน AI เงียบ/ไม่มีคนพูด → คำเลี้ยวลัดคิวก่อนประกาศอื่น, ใหม่แทนเก่าที่ยังไม่ได้พูด, ทิ้งเมื่อช้าเกิน 15 วิ (Maps บนมือถือก็พูดอยู่)
**ทดสอบ:** host tests 2,344 checks ✓ · แอป 56 tests ✓ (handshake Wi-Fi จริงกับบอร์ดจำลอง) · บรรทัดจริงจาก Kotlin 8 แบบ → parser C++ ✓ (รวม proof HMAC) ·
`pio run` ✓ (Flash 71.2 %) · ภาพจอจาก `dash_preview` · **ยังไม่ได้ลองกับบอร์ด/มือถือ/รถจริง**
**รวมกับ main v4.2.0 (ก่อนออก v4.3.0):** main แก้หน้าปัดเป็น T078/T079 (BLE เป็น build flag, ปุ่มลัด) ในช่วงเดียวกัน → เลขงานของ branch นี้เลื่อนเป็น
T080 (แฟลชมือถือ) · T081 (Studio บนมือถือ) · T082 (ล้นจอ) · T083 (นำทาง) · conflict: enum `source` ของ tool `vehicle` = ของ main (`obd_ble` เฉพาะ `VEHICLE_BLE`) + `phone`,
`Vehicle::run` ใส่ `PhoneGps` นอก `#if VEHICLE_BLE` · ตรวจบทเรียน T078 ซ้ำ: `.iram0.text` 99.5 KB เท่ากับ main (PhoneLink ไม่ลิงก์ไลบรารีใหม่เข้า IRAM),
RAM 32.7 %, Flash 66.5 % · host tests 2,350 checks ✓ (รวมเพดาน declaration 15,400 bytes ของ main)

## T082: แอปมือถือล้นจอบน Android 15 — แถบแท็บอยู่ใต้ปุ่มนำทาง กดไม่ได้

**วันที่:** 2026-10-20 · **ผู้ใช้ (หลังลอง T081 กับบอร์ดจริง):** "เชื่อมต่อได้ พิมพ์คุยได้ แต่ app ล้นจอ ปุ่มด้านล่างไปซ้อนอยู่ใต้ปุ่มนำทางของมือถือ กดไม่ได้"
- **สาเหตุ:** แอป `targetSdk 35` → Android 15 **บังคับ edge-to-edge**: หน้าต่างวาดใต้แถบสถานะและแถบนำทาง แอปต้องเว้นที่เอง (insets) แต่ไม่ได้ทำ
  → แถบแท็บอยู่ใต้ปุ่ม ◁ ○ □ และ title bar ของระบบทับด้านบนของหน้า (แถบสถานะการเชื่อมต่อหายไปครึ่งหนึ่งในภาพของผู้ใช้)
- **แก้:** `MainActivity.fitSystemBars()` (Android 11+ ทำแบบเดียวกันทุกเครื่อง: `setDecorFitsSystemWindows(false)` + `OnApplyWindowInsetsListener`)
  — padding ซ้าย/ขวา/ล่างตาม system bars + display cutout + **คีย์บอร์ด** · เลิกใช้ title bar ของระบบ (theme `NoActionBar`) แล้วใช้ title ของเราเอง
  ที่เว้นด้านบนเท่าแถบสถานะ (ลองครั้งแรกเว้นแค่ล่าง → title bar ของระบบยังทับหัวหน้าอยู่ใน emulator) · `adjustResize` สำหรับ Android 8–10
- **ตอนพิมพ์:** ลองแล้วช่องแชทหลุดจอ (การ์ดสถานะ + ปุ่ม + แถบแท็บกินที่หมด) → ตอนคีย์บอร์ดขึ้น ซ่อนแถบแท็บ และแท็บบอร์ดย่อเหลือแชท + ช่องพิมพ์
  (`BoardPage.compact`) — คีย์บอร์ดลงแล้วกลับมาครบ
**ทดสอบ:** emulator Android 11 ที่ตั้งโหมด edge-to-edge แบบเดียวกับ Android 15 (โค้ดเส้นทางเดียวกัน): ก่อนแก้ ล่างทับ/บนทับ, หลังแก้ ครบทั้งตอนปกติและตอนพิมพ์
· unit tests 41 ข้อ ✓ · lint 0 errors
· **มือถือจริง (ผู้ใช้):** "ทดสอบการทำงาน ใช้งานได้" — แถบแท็บอยู่เหนือปุ่มนำทาง, log สดขึ้นครบ (ปลุก → ต่อ Gemini → AI ตอบ)
  · ในภาพเห็นแถบบนยังเป็น "กำลังเชื่อมต่อ" ทั้งที่ session ready แล้ว: ขอ `diag` เฉพาะแท็บบอร์ด → แท็บอื่น (ยกเว้นแฟลช) ขอทุก 10 วิ

## T081: แอปมือถือ — สถานะ, log, ตั้งค่า, แชท แบบ ESP32-AI Studio

**วันที่:** 2026-10-20 · **ผู้ใช้:** "ต้องการเพิ่มฟีเจอร์ให้ app มือถือ คล้ายกับ esp32 ai studio ที่สามารถตั้งค่าต่างๆ แสดง log การทำงานของบอร์ดได้"
- **ไม่แก้เฟิร์มแวร์:** ใช้ serial console ชุดเดียวกับ Studio (`config` / `options` / `diag` / `wifiscan` / `apitest` / `set` / `ask` / `mute` ...) — บอร์ดที่เป็น
  v4.2.0 ใช้ได้เลย
- **ส่วนที่ทำ:** `Console.kt` (`Console` แยก TAG/สี/แชท/ซ่อนความลับ, `LineStream` แยกบรรทัด + ข้ามไบนารี `SCREENSHOT`/`RECORD`/`RECPAIRS` + resync ที่ `\nEND\n`,
  `BoardLink` thread อ่าน + เขียนทีละบรรทัด), `BoardSettings.kt` (`BoardOptions`, `SettingsForm.commands` = กติกา "บันทึกทั้งหมด" ของ Studio),
  `BoardPage` / `LogPage` / `SettingsPage`, ย้ายตัวแฟลชไป `FlashPage` · `MainActivity` เป็นเจ้าของพอร์ต: แท็บ, สิทธิ์ USB, ต่ออัตโนมัติ, ปิด console ก่อนแฟลช
- **ข้อควรระวังที่ออกแบบไว้:** เปิด console ห้ามส่ง `SET_CONTROL_LINE_STATE` (ลำดับ DTR/RTS ของ USB-Serial-JTAG รีเซ็ตชิปได้ — Studio ก็ตั้ง DTR/RTS = off)
  · คำสั่งต้องเป็นบรรทัดเดียว (ชื่อผู้ช่วยที่มีขึ้นบรรทัดใหม่จะกลายเป็น 2 คำสั่ง) · log บน UI รวมการวาดใหม่ทุก 80 ms (log ไหลเร็วตอนบูต)
- **ยังไม่มีบนมือถือ:** จอเสมือน, รัน tool, อัดเสียงไมค์, จัดการวิทยุ, OTA, ส่งออก/นำเข้าไฟล์ตั้งค่า
- **ลองบน emulator กับบอร์ดจำลอง** (build ชั่วคราว ไม่ commit — `SerialPort` ปลอมที่ตอบ config/options/diag/wifiscan/ask/set): ทุกแท็บแสดงข้อมูลถูก,
  แถบเลื่อนส่ง `set volume` ทันที, "บันทึกทั้งหมด" ส่งเฉพาะ `set search 0` ที่เปลี่ยน · ปรับ: "RAM ว่าง KB 82" → "RAM ว่าง 82 KB", ปุ่ม "บทสนทนาใหม่" ตัดบรรทัด → "แชทใหม่"
· รีวิวตัวเอง: connect ที่ค้างอยู่อาจแย่งพอร์ตตอนเริ่มแฟลช → `suspendLink()` รอ connect ที่ค้างให้จบ และ connect ตรวจซ้ำก่อนเก็บพอร์ต
**ทดสอบ:** unit tests 41 ข้อ ✓ (เพิ่ม 17: console 4, LineStream 5, ตั้งค่า/การ์ดสถานะ/ผล apitest 7, BoardLink 1) · lint 0 errors · emulator + บอร์ดจำลอง ✓
· **บอร์ดจริง (ผู้ใช้):** เชื่อมต่อได้, การ์ดสถานะขึ้นครบ (fw 4.2.0, Wi-Fi, โมเดล, RAM, แบต), พิมพ์คุยแล้ว AI ตอบ — เจอปัญหาล้นจอ → T082
· **ยังไม่ได้ลองกับบอร์ดจริง**

## T080: แอปมือถือ Android แฟลชเฟิร์มแวร์ผ่านสาย USB (OTG)

**วันที่:** 2026-10-20 · **ผู้ใช้:** "ต้องการเพิ่ม app มือถือที่ไว้ Flash code ใส่บอร์ด โดยการเสียบสาย usb เชื่อมบอร์ดเข้ากับมือถือ"
- **เลือกแอป native Android ไม่ใช่เว็บ:** ทดสอบแล้ว `release-assets.githubusercontent.com` (ปลายทาง redirect ของไฟล์ release) ไม่ส่ง
  `Access-Control-Allow-Origin` → หน้าเว็บ (esptool-js / Web Serial) ดาวน์โหลด .bin จาก GitHub เองไม่ได้ ต้องฝากไฟล์ที่ hosting อื่นทุก release
  · iOS ทำไม่ได้ทั้งเว็บและแอป (ไม่มี USB serial ให้แอป) → Android เท่านั้น
- **ส่วนที่ทำ:** `tools/android_flasher/` (Kotlin, framework ล้วน ไม่มี AndroidX/ไลบรารี USB) — `UsbCdcPort` (CDC-ACM ผ่าน USB host API),
  `Slip`/`Esp` (เฟรม + คำสั่ง ROM), `EspLoader` (รีเซ็ตเข้าโหมดแฟลช, sync, บีบอัด zlib, เขียนบล็อก 1 KB, ตรวจ MD5, hard reset),
  `FlashPlan` (ตำแหน่งตาม `partitions_sr.csv`, ตรวจไฟล์ก่อนแตะบอร์ด), `FlashJob`, `Releases` (GitHub API, sha256, ลายเซ็น OTA), `MainActivity` (ภาษาไทย)
  · `tools/build_flasher_apk.py` (+ `--create-keystore`, `--debug`) · `publish_release.py` แนบ `ESP32-AI-Flasher.apk` เมื่อมี
- **ค่าที่ตรวจกับ esptool 5.6 (ซอร์สใน cache ของ PlatformIO):** ลำดับ DTR/RTS ของ `usb_jtag_bootloader_reset`, `FLASH_DEFL_BEGIN` ของ ROM S3 มี word ที่ 5
  (encrypted) และ erase ต้องปัดขึ้นทีละ 1 KB, `SPI_ATTACH` ของ ROM ยาว 8 ไบต์, MD5 ของ ROM ตอบเป็นข้อความ hex 32 ตัว, ROM ไม่ต้องส่ง `FLASH_DEFL_END`,
  status อยู่หลังข้อมูลตอบ (ROM เติมอีก 2 ไบต์), chip id จาก `GET_SECURITY_INFO` ที่ offset 12
- **ตรวจกับไฟล์ release v4.2.0 จริง:** header ของ app/bootloader มี chip id 9, factory มี `AA 50` ที่ 0x8000, app ใน factory ตรงกับ -app.bin ทุกไบต์,
  NVS (0x9000–0xE000) ในไฟล์ factory เป็น 0xFF ทั้งหมด (= แฟลช factory ล้างการตั้งค่า), otadata ที่แอปเขียนตอน "อัปเดต" = boot_app0 ในไฟล์ factory ทุกไบต์
- **ปัญหาระหว่างทำ:** lint `UnspecifiedRegisterReceiverFlag` เตือนสาขา API < 33 ที่ไม่มี flag ให้ใช้ (suppress เฉพาะจุด) · mipmap ย้ายจาก `-v26` แล้ว build
  แบบ incremental หา `ic_launcher` ไม่เจอ (ต้อง clean) · ในเครื่อง build ของ Claude, Maven Central ตอบ 429 → ใช้ mirror ของ Google ผ่าน init script
  นอก repo (ไม่กระทบเครื่องผู้ใช้)
- **รีวิวตัวเองก่อน commit:** timeout ของบล็อกเดิมใช้อัตราบีบอัดเฉลี่ยทั้งไฟล์ แต่บล็อก 0xFF ของไฟล์ factory แตกได้ ~1 MB → แก้ให้คิดจากขนาดหลังแตก
  ของบล็อกนั้น (แบบ esptool) + test `blocksOfErasedPaddingGetTimeToWrite` (ROM จำลองใช้เวลาเขียนตามจริง) — ยืนยันว่า test นี้ fail กับโค้ดเดิม
  · อ่านไฟล์ที่ผู้ใช้เลือก (อาจอยู่บน cloud) ย้ายออกจาก UI thread
- **ลองบน Android emulator (API 30, ไม่มี KVM):** หน้าจอภาษาไทย, สถานะ "ยังไม่พบบอร์ด", กล่องยืนยัน factory ทำงาน · พบข้อความ error ภาษา Java ดิบ
  (`CertPathValidatorException ...`) → `Net.friendly()` แปลงเป็นภาษาคน (ไม่มีเน็ต / เน็ตช้า / Wi-Fi ดักการเชื่อมต่อ)
**ทดสอบ:** unit tests 24 ข้อ (JVM) ✓ รวม `FakeRom` จำลอง ROM ทั้งตัว + ไฟล์ release จริง · `lintDebug` 0 errors · APK release เซ็น v2 ตรวจด้วย apksigner ✓

**ทดสอบบนบอร์ดจริง 2026-10-20 (มือถือ Android จริง, debug APK):** โหมด "อัปเดต" → พบบอร์ด 303A:1001, ดึง v4.2.0 จาก GitHub, sha256 ✓, รีเซ็ตเข้าโหมดแฟลชเองได้ (ไม่ต้องกด BOOT), เขียน otadata + app 3,525,840 ไบต์, MD5 ตรง, รีสตาร์ต — ทั้งหมดไม่ถึง 4 นาทีรวมดาวน์โหลด
· ยังไม่ได้ลอง: โหมด "ติดตั้งใหม่ทั้งหมด" (factory 11 MB) และไฟล์ .bin ในเครื่อง

## T079: เปิดหน้าปัดรถไม่เป็น — ไม่มีปุ่ม และสั่ง AI แล้วตอบว่า "ไม่รู้จัก"

**วันที่:** 2026-10-19 · **ผู้ใช้:** "ฉันจะเปิด Smart Gauge บนบอร์ดยังไง ไม่มีปุ่มเปิด สั่งให้ ai เปิด มันบอกไม่รู้จัก"
→ "แก้ให้ AI เปิดหน้าปัดได้ และมีปุ่มทางลัด ด้านล่างมุมขวา"
**สาเหตุ:** tool `vehicle` ถูกประกาศเฉพาะเมื่อเลือกแหล่งข้อมูลแล้ว (ตั้งใจประหยัด token) — แหล่งเป็น `off` → โมเดลไม่มี tool นี้เลย ·
ทางเข้าเดียวคือ เฟือง → หน้าปัดรถ → แหล่งข้อมูล → เปิดหน้าปัด
**แก้:**
- `Vehicle::openDash()` — แหล่งเป็น `off` = เริ่ม `sim` แล้วขอเปิดหน้าปัด (ให้มีภาพทันที) · ใช้ทั้งปุ่มลัดและ AI
- tool `vehicle` ประกาศทุก session (`AgentController::vehicleEnabled()` = true) · คำอธิบายมี "หน้าปัด, Smart Gauge" ·
  `open` ที่เริ่มตัวจำลองตอบ `note` ว่าไม่ใช่รถจริง + บอกทางตั้งค่า · เอาการเริ่ม session ใหม่ตอนเปลี่ยนแหล่งออก (รายการ tool ไม่เปลี่ยนแล้ว)
- งบ declaration: base 14,928 + `vehicle` 384 bytes → เพดาน host test สำหรับชุดที่ส่งจริง 15,400 bytes (ไม่ย่อคำอธิบาย tool อื่นที่จูนไว้แล้ว)
- `FaceScreen`: ปุ่มกลมรูปหน้าปัด (ส่วนโค้ง + โซนแดง + เข็ม) ที่ (297, 216) r 17 · พื้นที่แตะ x ≥ 263, y ≥ 186 ·
  ซ่อนตอนมีซับไตเติลหรือพักจอ · บรรทัด "กำลังเล่น" ของวิทยุสั้นลงไม่ทับปุ่ม · กดค้างบนปุ่มไม่เริ่ม session ใหม่
**ทดสอบ:** host tests 2,230 checks ✓ (+ `open`, ชุดจริง < 15,400) · `pio run` (Flash 66.0%) · บนบอร์ด: setup 25,098 bytes ตั้งแต่บูต (มี `vehicle`),
`tool vehicle {"action":"open"}` ตอนแหล่งปิด → `sim` + `note`, `close` ผ่าน, heap 40 KB · ✅ ผู้ใช้แตะปุ่มแล้วหน้าปัดเปิด และสั่งด้วยเสียงได้ (2026-10-19)

## T078: หน้าปัดรถทำให้ Gemini ต่อไม่ได้ — "esp-aes: Failed to allocate memory" เพราะโค้ด BLE กิน IRAM 22 KB

**วันที่:** 2026-10-19 · **ผู้ใช้:** "ต่อ wifi ได้แต่ มัน error" (หลังแฟลช branch หน้าปัดรถ T076/T077 ลงบอร์ด)
**อาการ:** ต่อ Wi-Fi ได้ แต่ `[Gemini] Setup sent (24620 bytes)` → `Send failed - reconnecting` วนทุกโมเดล
(`E esp-aes: Failed to allocate memory` · `esp-tls-mbedtls: write error :-0x0001` · `transport_ws: Error write header`)
→ `[Fallback] all live models cooling down -> pausing 101 s` — แม้แหล่งข้อมูลรถเป็น `off`
**วัดบนบอร์ด (`mem`):**

| เฟิร์มแวร์ | heap ภายในตอนบูต | ระหว่าง session: free / ก้อนใหญ่สุด |
|---|---|---|
| main (ec0ba74) | 55 KB | 43 / 30 KB |
| branch หน้าปัด (T077) | **31 KB** | **19 / 8 KB** ← AES ของ TLS ขอ buffer DMA ไม่ได้ |
| หลังแก้ (T078) | 52 KB | 40 / 27 KB |

**สาเหตุ:** โค้ดอ้างถึง `BLEDevice` (แหล่ง `obd_ble`) → linker ดึง BT controller + NimBLE เข้ามา: **`.iram0.text` 98.9 → 121.1 KB**
(`r_lld_*_hack`, `btdm_controller_task`, `coex_pti_v2` … รวม ~20 KB จาก `xtensa-esp32s3-elf-nm`) — บน S3 IRAM กับ heap ภายในใช้ SRAM ก้อนเดียวกัน
คืนตอนรันไม่ได้ (override `bleInUse()` คืนได้แค่หน่วยความจำ controller ~36 KB ส่วนโค้ดใน IRAM ยังอยู่) ·
ตัวเลข "RAM 32.7%" ของ `pio run` นับแค่ `.dram0.data/.bss` จึงไม่มีใครเห็น (+3 KB)
และถ้าเปิด BLE จริงจะกินเพิ่มอีก ~40 KB (NimBLE host + connection) — ไปพร้อมกับ TLS ของ Gemini บนบอร์ดนี้ไม่ได้
**แก้:** OBD ผ่าน BLE เป็นตัวเลือกตอน build `-DVEHICLE_BLE=1` (ค่าเริ่มต้น **ปิด**, บรรทัด comment ใน `platformio.ini`)
- `VehicleData.h`: `VEHICLE_BLE` / `vehicle::kBleBuilt` · `VehicleLink.*`: `BleElmLink` + override `bleInUse()` อยู่ใน `#if VEHICLE_BLE`
- `Vehicle::setSource(obd_ble)` ตอบ error ภาษาไทย (แนะนำ ELM327 แบบสาย) · ค่า `obd_ble` ที่บันทึกไว้ใน NVS → ปิดตอนบูต
- เมนู "แหล่งข้อมูลรถ" ซ่อน BLE · enum `source` ของ tool `vehicle` ไม่มี `obd_ble`
**ทดสอบ:** host tests 2,227 checks ✓ (+ไม่มี `obd_ble` ใน declaration, `!kBleBuilt`) · `pio run` IRAM 99.5 KB, Flash 70.7 → 66.0% ·
build `-DVEHICLE_BLE=1` ผ่าน · บนบอร์ด: Gemini session ready, `dash source sim` → session ใหม่พร้อม tool `vehicle` ผ่าน,
classic / digital ผ่าน, `dash source obd_ble` → error, heap คงที่ 39–40 KB
**บทเรียน:** ฟีเจอร์ที่ลิงก์ไลบรารีใหม่ ให้เทียบ `xtensa-esp32s3-elf-size -A firmware.elf` (`.iram0.text`) และ `mem` บนบอร์ดระหว่าง Live session ด้วย ไม่ใช่ดูแค่ RAM % ของ pio

## T077: หน้าปัดรถ 3 รูปแบบ — วงกลมดิจิทัล สปอร์ต, เข็มวงกลม คลาสสิก, รถแข่ง

**วันที่:** 2026-10-18 · **ผู้ใช้:** "ยังมีพื้นที่เหลือ พอจะเพิ่ม theme มัน อยากได้หน้าตาหลายๆแบบ วงกลมแบบดิจิตอล สปอร์ต, วงกลมแบบเข็ม คลาสสิก, สไตล์รถแข่ง"
- `vehicle::DashStyle` (Race / Digital / Classic, NVS `veh/style`, `parseStyle` รับ race/digital/classic + sport/ring/needle/analog) · `Vehicle::setStyle`
- `DashScreen` แยกเป็น `drawRace` / `drawDigital` / `drawClassic` + ส่วนร่วม `drawHeader` / `drawWaiting` / `drawReadout` / `auxValues` / ป้ายชื่อแบบ
  · แตะข้อความสถานะบนแถบหัว = แบบถัดไป · เมนู "รูปแบบหน้าปัด" · console `dash style`
- คลาสสิก: หน้าปัด (ขอบ, ขีดทุก 500 rpm / 10 km/h, ตัวเลข, โซนแดง) วาดครั้งเดียวลง sprite PSRAM 320×240 — วาดใหม่เมื่อรอบสูงสุด/รอบ shift/ชนิดรถเปลี่ยน
  · เข็ม `drawWedgeLine` (เรียว ลบรอยหยัก) · เข็มความเร็วเลื่อนนุ่ม 0.15 วิ (ความเร็วจาก OBD/K-Line มาไม่กี่ครั้งต่อวิ)
- ตรวจด้วย preview: เลข 0–200 บนหน้าปัดความเร็วแน่นเกิน → รถยนต์เว้นทุก 40 · ฉาก shift ใน preview ต้องรอให้รอบถึง shift จริง (ตัวจำลองรถเก๋งสูงสุด ~6,070)
**ทดสอบ:** host tests 53 ชุด / 2,224 checks ✓ · `pio run` ผ่าน (RAM 32.7%, Flash 70.7% — +6 KB) · ภาพ 3 แบบ × 5 ฉาก

## T076: หน้าปัดรถ — ฟีเจอร์ใหม่ เขียนเองทั้งหมด (MIT) จากแนวคิดของ redline-gauge

**วันที่:** 2026-10-18 · **ผู้ใช้:** "อยากเพิ่ม repo นี้ (moomdate/redline-gauge) เข้ากับโปรเจคเป็นอีกฟีเจอร์" → เลือก **เขียนใหม่เอง (MIT)** + แหล่งข้อมูล SIM/TOUCH,
Honda K-Line, OBD ELM327 BLE และ "วางโปรเจคให้ครอบคลุมหลายแบบ ใช้ได้ทั้งมอเตอร์ไซค์และรถยนต์"
- **ทำไมไม่คัดลอก:** REDLINE เป็น PolyForm Noncommercial (ห้ามใช้เชิงพาณิชย์ + ต้องคงหน้า splash credit) ไม่เข้ากับ MIT → ไม่มีโค้ด/ภาพ/ฟอนต์ของเขาใน repo
- **ทำไมไม่ใช้ ELM327 Bluetooth Classic แบบต้นฉบับ:** ESP32-S3 มีแค่ BLE 5.0 (`SOC_BT_CLASSIC_SUPPORTED` ไม่มีใน soc_caps ของ S3)
  ผู้ใช้แจ้งว่าบอร์ดมี "Bluetooth 4.2 BR/EDR + LE" — เป็นสเปกของ ESP32 รุ่นแรก (CYD) ส่วน ES3C28P คือ ESP32-S3 (wiki 01) → ใช้ adapter รุ่น BLE
- **RAM ของ BLE:** Arduino 3.3 คืน ~36 KB RAM ภายในของ BLE ตอนบูตถ้า `bleInUse()` เป็น false → override `bleInUse()` (strong, `VehicleLink.cpp`) อ่าน NVS `veh/src`
  ตอนบูต: เก็บไว้เฉพาะเมื่อแหล่งข้อมูลเป็น `obd_ble` (เลือกแล้วรีสตาร์ท 1 ครั้ง) · ตรวจใน `firmware.elf`: `T bleInUse` = ของเรา, `W btInUse` = ของ core
  · ราคาที่จ่ายเสมอ: RAM คงที่ +2.9 KB (ไลบรารี BLE + หน้าปัด), flash +300 KB (64.8 → 70.6%)
- **ส่วนที่ทำ:** `src/vehicle/` — `VehicleData.h` (ช่องข้อมูล + เวลาสด 2.5 วิ, แหล่งข้อมูล, parser ข้อความ), `DashModel` (รอบลื่น, peak, shift light กระพริบ,
  ระดับเตือน, ประมาณเกียร์), `SimEngine` (แรงบิด, คลัตช์, เกียร์อัตโนมัติ, ลม/ล้อ, เบรก, อุ่นเครื่อง, ไดชาร์จ — รถเก๋ง/มอเตอร์ไซค์ 110-125cc),
  `Elm327` (init, PID ที่รถรองรับ, รอบทุกคำสั่งเว้นคำสั่ง, ATRV, timeout/เริ่มใหม่), `HondaKline` (ปลุก/hello/ตาราง, checksum, ตัด echo, layout ปรับได้),
  `Vehicle` (task เฉพาะเมื่อเลือกแหล่ง, NVS `veh`, `agent/vehicle.json`, แจ้งเตือน), `VehicleLink` (UART1 GPIO 43/44 + K-Line wake pulse, BLE scan/connect/notify)
  · `src/ui/DashScreen` · เมนู "หน้าปัดรถ" · console `dash ...` · tool `vehicle` (เดิมประกาศเฉพาะเมื่อเปิด +370 bytes — ตั้งแต่ T079 ประกาศทุก session) · AI พูดเตือนเครื่องร้อน/แบต · `Peripherals::usesPin`
  (แหล่ง UART ไม่ชนอุปกรณ์ใน devices.json)
- **`tools/dash_preview/`:** คอมไพล์ `DashScreen.cpp` ตัวจริง + LovyanGFX บน PC (SDL2) แล้วบันทึก PNG — ใช้ตรวจ layout ไม่ต้องมีบอร์ด (ภาพใน wiki 16)
  · ระหว่างตรวจพบ: ฟอนต์ GFX ไม่มีเครื่องหมายองศา → วาดวงกลมเล็กเอง · ขนาดตัวอักษรค้างจากเลขตัวใหญ่ → `setTextSize(1)` ก่อนข้อความไทย
- **ไม่ได้ทำ / เสี่ยง:** ยังไม่ได้ทดสอบบนบอร์ดและกับรถจริงเลย (BLE adapter แต่ละยี่ห้อ, layout ตาราง K-Line ของแต่ละรุ่น, ระดับแรงดันของโมดูล K-Line,
  RAM ตอน BLE + Live + คำปลุก 2 คำ) · ขาช่อง UART ยัง "สันนิษฐาน" ว่าเป็น 43/44 (wiki 15) · ESP32-AI Studio ยังไม่มีแท็บหน้าปัด (ใช้ console `dash`)
**ทดสอบ:** host tests 53 ชุด / 2,213 checks ✓ (ASan + UBSan; `vehicle_*` 5 ชุด + tool `vehicle`) · `pio run` ผ่าน (RAM 32.7%, Flash 70.6%, ไม่มี warning ในไฟล์ใหม่)
· ภาพ 5 ฉากจาก `tools/dash_preview` (เมือง, shift light, เตือน, มอเตอร์ไซค์ K-Line, รอ Bluetooth)

## T075: สร้างกุญแจเซ็นอัปเดตจาก ESP32-AI Studio ด้วยปุ่มเดียว

**วันที่:** 2026-10-18 · **ผู้ใช้:** "ให้ esp32_ai_studio สามารถสร้างกุญแจส่วนตัวให้ได้ โดยการกดปุ่ม"
- แท็บ 🔧 เฟิร์มแวร์ แถวใหม่ **กุญแจเซ็นอัปเดต (OTA):** 🔑 สร้างกุญแจ · 💾 สำรองกุญแจ... · 📂 นำกุญแจสำรองกลับมา... + สถานะ
  (ยังไม่มีกุญแจ / พร้อม / เฟิร์มแวร์มีกุญแจแต่ไม่พบกุญแจส่วนตัว / ไม่ตรงกัน / มีกุญแจส่วนตัวแต่ header ว่าง)
- ใช้โค้ดเดียวกับ command line: `tools/ota_keygen.py` แยกเป็นฟังก์ชัน `status()` / `create_key()` / `write_header_from_key()` /
  `restore_key()` ที่โยน `KeygenError` (เดิม `sys.exit`) — `make_release.py` / `publish_release.py` จับแล้วหยุดเหมือนเดิม
- 🔑 กดได้อย่างปลอดภัยทุกสถานะ: ไม่สร้างทับกุญแจเดิม, header มีกุญแจแต่ไม่มีกุญแจส่วนตัว = บอกให้นำสำรองกลับมา (ไม่สร้างใหม่ — จะล็อกบอร์ดเดิม),
  มีกุญแจส่วนตัวแต่ header ว่าง = เสนอเขียน header · ไม่มี `cryptography` = เสนอ `pip install cryptography` (ผลขึ้นในกล่อง output ของแท็บ)
  · สร้างเสร็จ = ถามสำรองต่อทันที + เตือนให้ commit `src/app/OtaPublicKey.h`
- 💾 ไม่ยอมบันทึกสำรองไว้ในโฟลเดอร์โปรเจกต์ (ห่างจาก GitHub แค่ `git add -A`) · 📂 รับเฉพาะกุญแจ P-256 ที่ตรงกับ header, ไม่ทับกุญแจอื่นที่มีอยู่
**ทดสอบ:** เปิด Studio จริงบน Xvfb (Python 3.12 + Tk 8.6) แล้วกดปุ่มด้วยสคริปต์ 9 กรณี: สร้าง (+สำรอง, ไฟล์สิทธิ์ 600) → กดซ้ำ (ไม่สร้างใหม่) →
ลบกุญแจ → กดสร้าง (เตือน ไม่สร้าง) → นำสำรองกลับ (พร้อม) → สำรองลงโฟลเดอร์โปรเจกต์ (ปฏิเสธ) → นำกุญแจอื่นกลับ (ปฏิเสธ, ไม่เขียนไฟล์) →
ไม่มี cryptography (เสนอ pip) ✓ · command line `ota_keygen.py` / `--header` และ `make_release.sign_app` ยังทำงานเดิม (ลายเซ็นตรวจผ่าน mbedtls)
· ยังไม่ได้ลองบน Windows (ฟอนต์/หน้าต่างเลือกไฟล์ของจริง)

## T074: ปิดงานค้างจากรีวิว — ลายเซ็น OTA (ECDSA P-256), ย้าย I2S ไป i2s_std, redirect แบบ relative ของวิทยุ

**วันที่:** 2026-10-18 · ผู้ใช้สั่ง "ปรับปรุงที่ยังไม่ได้ทำ" (จาก T069 / T073) · **SecretBox คงเดิม** (MAC + UID) — ผู้ใช้เลือกไม่เขียน eFuse
1. **OTA มีลายเซ็นแล้ว** — เดิมความน่าเชื่อถือ = บัญชี GitHub (sha256 อยู่ใน release เดียวกับไฟล์) · ตอนนี้: ECDSA P-256 ของ `-app.bin`
   (`-app.bin.sig`) ตรวจกับกุญแจสาธารณะใน `src/app/OtaPublicKey.h` ก่อนสลับช่องบูต (`util/OtaVerify.h`, `OtaUpdater::runInstall`)
   · Ed25519 ตามแผนเดิมใช้ไม่ได้: mbedtls 3.6 ของ IDF 5.5 ไม่มี EdDSA · `tools/ota_keygen.py` สร้างกุญแจ (ส่วนตัวอยู่นอก repo)
   · `make_release.py` เซ็น + `publish_release.py` แนบ `.sig` + workflow รับ secret `OTA_SIGNING_KEY` · รายละเอียด [[13-OTA-Update#ลายเซ็นของ release (T074)]]
   · **ยังไม่เปิดใช้:** header ว่างจนกว่าผู้ใช้จะรัน `ota_keygen.py` แล้ว commit (Claude ไม่สร้างกุญแจส่วนตัวแทนผู้ใช้)
2. **I2S: `driver/i2s.h` (legacy, หายใน IDF 6) → `driver/i2s_std.h`** — ช่องเดียว full duplex `i2s_new_channel(&tx, &rx)`, master,
   Philips 16-bit stereo, MCLK 256 fs, DMA 8 × 240 frames, `auto_clear` = ค่าเดียวกับเดิมทุกตัว · เปิดทั้งสองช่องใน `initI2S()` ก่อน `ES8311::begin` (ต้องมี MCLK)
   · `i2s_zero_dma_buffer` ไม่มีใน driver ใหม่ → `clearPlayback()` ปล่อยเสียงที่อยู่ใน DMA (≤ 80 ms) เล่นจนจบ (หยุด TX = หยุด clock ของไมค์ + ES8311)
   · ลบ `AudioManager::setDataPins` (ไม่มีใครเรียก) · warning deprecated ของ I2S หาย (16 → 0)
3. **วิทยุ: redirect แบบ relative** (`/stream`, `live.mp3`, `//cdn/x`, `?q`) → `redirect::resolve()` (`util/HttpRedirect.h`)
**ทดสอบ:** host tests 48 ชุด / 2,066 checks ✓ (+ `ota_signature_asset`, `radio_redirect_resolve`; ASan/UBSan) · `pio run` ผ่านทั้งไม่มีกุญแจ
(RAM 31.8%, Flash 64.8%) และมีกุญแจทดสอบ (64.9%) · ลายเซ็นจาก Python ตรวจด้วย mbedtls 3.6 + `OtaVerify.h` บน PC: ของแท้ผ่าน, แก้ 1 บิต = `bad signature`
**ต้องทดสอบบนบอร์ด:** เสียง AI + วิทยุออกลำโพงปกติ · ไมค์ส่งถึง AI (`[Mic]` / `mic` ใน console) · `Echo reference on` และช่องไมค์ยังเป็น L
(ถ้าสลับ L/R ปลุกด้วยเสียงขณะเปิดวิทยุจะพัง) · แตะจอหยุด AI แล้วเสียงค้างไม่เกิน ~0.1 วิ · หลังรัน `ota_keygen.py`: `ota install` ด้วย release ที่เซ็นแล้ว

## T073: รีวิวรอบ 4 — icy-metaint ติดลบจากสถานีวิทยุเขียนเกิน buffer, ลบโน้ตด้วยคำค้นลบหลายอัน, ไฟล์โน้ตเสียถูกเขียนทับ

**วันที่:** 2026-10-18 · รีวิวทั้งโปรเจครอบ 4 (เน้นโค้ด v4.0–4.1 และจุดที่รับข้อมูลจากภายนอก) · ผู้ใช้สั่ง "แก้ไขได้"
1. **`icy-metaint` จาก server วิทยุไม่ถูกตรวจ** (`RadioPlayer::session`) — ค่าติดลบ (`icy-metaint: -5`) ทำให้ `want` ติดลบ → `stream->read(d, n)`
   รับขนาดเป็น `size_t` = "อ่านทั้ง socket" → เขียนเกินท้าย buffer สตรีม 16 KB (PSRAM) หลาย KB · ส่งได้ทั้ง server ของสถานี
   และคนในวง LAN (สถานีส่วนใหญ่เป็น `http://`, `https://` ก็ `setInsecure()`)
   → `util/IcyMeta.h` `icy::metaInterval()`: รับเฉพาะตัวเลขล้วน 1–262,144 อย่างอื่น = 0 (ไม่มีชื่อเพลง แต่เสียงยังเล่น)
   + ตัวอ่าน body คืน 0 ทันทีเมื่อขอ ≤ 0 ไบต์ (host test `icy_meta_interval`)
2. **`notes` `delete` ด้วย `query` ลบทุกโน้ตที่มีคำนั้น** ("ซื้อ" = รายการซื้อของทุกอัน) แบบเดียวกับ `price_alert remove` ใน T069 ข้อ 9
   → ลบทีละโน้ต: `id` หรือ query ที่ตรง**โน้ตเดียว** · ตรงหลายอัน = error + `candidates` (id/title) ให้โมเดลถามผู้ใช้ ·
   ไม่ใส่ทั้ง id และ query = error (เดิมตอบ deleted 0) · ผลเป็น `deleted_id` + `title` (`util/NoteSearch.h`, host test `notes_delete_pick`)
3. **ไฟล์ `notes.json` / `alerts.json` ที่อ่านไม่ได้ถูกมองเป็น "ว่าง"** → `add` ครั้งถัดไปเขียนรายการใหม่ทับ = โน้ต/แจ้งเตือนเก่าหายหมด
   → `jsonfile::loadStatus()` แยก `Missing` (ไม่มีไฟล์ / ไฟล์ว่าง) กับ `Unreadable` (JSON เสีย, ใหญ่เกิน 256 KB, มีไฟล์แต่เปิดไม่ได้)
   · `Unreadable` = tool ตอบ error + `file` และไม่แตะไฟล์ (log `[Tool] ... cannot be read - not touched`) (host test `json_file_status`)
**ยังไม่ได้ทำ:** redirect ของสถานีวิทยุที่เป็น path แบบ relative (`Location: /stream`) ยังขึ้น "bad URL" • ความเสี่ยงเดิมจาก T069
(OTA ไม่มีลายเซ็น, legacy I2S driver, กุญแจ SecretBox จาก MAC + UID) • เนื้อหาเว็บ (ข่าว/Wikipedia) เข้าโมเดลตัวเดียวกับที่สั่ง relay ได้
**ทดสอบ:** host tests 46 ชุด / 2,036 checks ✓ (รันแบบ AddressSanitizer + UBSan ด้วย) · `pio run` ผ่าน (RAM 31.8%, Flash 64.8%, ไม่มี warning ใหม่)

## T072: get_weather ช้า 8–40 วิ — TLS ถูกแย่ง CPU (priority 2), จับมือซ้ำ, geocode ชื่อไทยพลาด

**วันที่:** 2026-10-18 · ต่อจาก T071 (ครั้งหนึ่ง 40.1 วิ) และ T069 (21.6 วิ) — ระหว่างนั้นโมเดลรอเงียบ (BLOCKING บน 3.8 Live)
- **วิธีวัด:** `httpRequest` พิมพ์ `[Web] <host> -> <code> in N ms (dns, tls, reply, body; bytes)` ทุก request (ถาวร) +
  probe ชั่วคราวที่ทำ GET เอง (แยก TCP / TLS / byte แรก) + เทียบ `curl` จาก PC
- **ผลวัด:** `get_weather` = HTTPS 2–4 ครั้งไป 3 โฮสต์ (geocoding / forecast / air-quality ของ Open-Meteo ที่เยอรมนี RTT ~200 ms) จับมือ TLS ใหม่ทุกครั้ง
  | ตอนวัด | TLS ต่อครั้ง | ทั้ง request |
  |---|---|---|
  | ตื่นอยู่ priority 2 (เดิม) | 2.3–2.8 วิ (ถึง 6.2) | ~2.7 วิ |
  | พักจอ (UI แทบไม่วาด) | 1.3–1.5 วิ | — |
  | priority 3 / **4** | 1.5 / **1.15–1.25 วิ** | ~1.7 / **~1.4 วิ** |
  | PC (เน็ตเดียวกัน) | ~0.55 วิ | ~1 วิ |
  probe: byte แรกหลังส่ง request = 1 RTT (181 ms Open-Meteo, 36–44 ms ipwho.is) → เวลาที่เหลือคือ CPU ของ TLS
- **สาเหตุ:**
  1. task `webTools` priority 2 บน core 1 อยู่**ใต้ UI** (priority 3 วาดตาทุก 16 ms) และ `wakefeed`/`wakeword` (3) → คณิต TLS ได้แค่ช่องว่างระหว่างเฟรม
  2. ชื่อจังหวัดภาษาไทยที่ geocoder ไม่รู้จัก ("อุบลราชธานี", "เพชรบุรี", "สระบุรี" ได้ `results` ว่าง 31 B) → geocode ซ้ำด้วยชื่ออังกฤษ = จับมือ TLS เพิ่มอีกครั้ง (ครั้งละ ~6 วิตอนตื่น)
  3. TLS handshake ของ framework มี timeout แยก **120 วิ** (`handshake_timeout`) — `setTimeout`/connect timeout 12 วิ ไม่ครอบ: แพ็กเก็ตหายระหว่างจับมือ (hotspot)
     ค้างได้นานเกินกว่า 12 วิมาก (น่าจะเป็นที่มาของ 21.6/40.1 วิ — ทดสอบ ~30 ครั้งไม่เจอซ้ำ) · `tls.setTimeout(12)` เดิมเป็นหน่วย ms ใน Arduino 3.x (ถูก connect ทับ ไม่มีผล)
  4. (เจอระหว่างวัด) `HTTPClient::begin()` บน client ที่ connect แล้ว เห็นเป็น "host ใหม่" แล้ว**ตัดทิ้งแล้วจับมือใหม่** → ต้อง `begin()` ก่อน connect
- **แก้:** `JobPriority` ใน `WebTools::loop` — งานที่โมเดล/console รอ รัน **priority 4** (เหนือ UI/คำปลุก, ใต้ agent/geminiIO 5; idle task core 1
  ไม่ถูก watchdog เฝ้า) เช็กแจ้งเตือนราคาเบื้องหลังยัง 2 · **`agent/ThaiProvinces.*`**: พิกัดเมืองหลัก 77 จังหวัด (จาก geocoder ของ Open-Meteo เอง, PPLA/PPLC)
  รับ "จังหวัด…", "จ.…", "เมือง…", อังกฤษสะกดต่างๆ ("Chonburi"/"Chon Buri", "Khon Kaen Province"), ชื่อย่อ (กทม, โคราช, อยุธยา, อุบล, อุดร) — อำเภอ/สถานที่อื่นยัง geocode ·
  `setHandshakeTimeout(10)` · `http.begin()` ก่อน `tls.connect()` · host test `thai_provinces`
- **ทดสอบบนบอร์ด (ตื่นอยู่, COM4):** จังหวัด (ลำพูน, อุทัยธานี, "จ.จันทบุรี", "Sing Buri") **2.8–2.9 วิ** (เดิม 8.3–11.8, geocode พลาด 15–23 วิ) ·
  หาดใหญ่ (geocode) 4.3 วิ · ไม่ระบุที่ (ipwho.is) 4.2 วิ · `ask อากาศที่ยโสธร...` (3.1 Flash Live) เรียก tool → ผลใน 2.8 วิ ตอบครั้งเดียว ·
  `wakeword` dropped 0 · RAM ภายในต่ำสุด 23 KB · host tests 43 ชุด / 2,007 checks ✓
- **แลกกับ:** ตอนจับมือ TLS (~0.5 วิ CPU ต่อครั้ง, 2 ครั้งต่อการถามอากาศ) ภาพตาหยุดนิ่งชั่วครู่ระหว่าง "กำลังดึงข้อมูล..." (เสียง/agent ไม่กระทบ — priority 5–6)
- ที่ยังเหลือ: ~1.15 วิต่อ handshake เป็นต้นทุนของ TLS 1.2 ไปเยอรมนี (3 RTT) — ลดอีกได้ด้วย TLS session resumption (ต้องเก็บ session ต่อโฮสต์) หรือรวบ PM2.5 ไว้ในแคช
  · `TextModelClient` / `RadioPlayer` / `OtaUpdater` ยังใช้ handshake timeout 120 วิของ framework (งานเบื้องหลัง ไม่ได้แก้ในรอบนี้)

## T071: ถามอากาศแล้ว AI ตอบข้อความเดิม 2 รอบ (3.8 Live) — scheduling SILENT อยู่ผิดที่ใน functionResponse

**วันที่:** 2026-10-18 · พบระหว่างทดสอบ T069: ถามอากาศ → `turnComplete` 2 ครั้งห่างกัน ~6–8 วิ ข้อความเดียวกัน — ปิดไมค์ (`mute`) ก็ยังซ้ำ
- **วิธีหา:** เพิ่มคำสั่ง serial **`trace on`** (`GeminiLiveClient::traceMessage`) — 1 บรรทัดต่อข้อความจากเซิร์ฟเวอร์ (transcript, toolCall + id,
  `generationComplete`/`turnComplete`; ก้อนเสียงแค่นับ) และทุก JSON ที่ส่ง (`[Trace] tx ...`)
- **log ก่อนแก้ (3.8 Live, ไมค์ปิด, `ask อากาศที่อุดรธานี...`):**
  ```text
  rx toolCall[ set_expression id=call_3381157 get_weather id=fc_1261... ]      <- เรียกคู่กันใน toolCall เดียว
  tx {"toolResponse":...{"name":"set_expression","response":{"result":{...},"scheduling":"SILENT"}}}
  tx {"toolResponse":...get_weather...}                                         (8.3 วิต่อมา, ส่งครั้งเดียว)
  rx ... generationComplete · turnComplete      "ตอนนี้ที่อุดรธานีมีเมฆบางส่วนค่ะ ..."
  rx (1.4 วิต่อมา) out:"มีเมฆบางส่วนค่ะ อุณหภูมิยี่สิบสี่จุดสอง..." · turnComplete    <- รอบ 2 โดยไม่มีอะไรส่งไปเลย
  ```
  toolResponse ของ `get_weather` ส่ง**ครั้งเดียว** และไม่มี clientContent/เสียงไมค์ส่งไปหลังคำตอบแรก → ไม่ใช่ `ask`, ไม่ใช่ช่วงฟังต่อ, ไม่ใช่ web tool ส่งซ้ำ
- **สาเหตุ:** บน 3.8 Live `set_expression` ประกาศเป็น `NON_BLOCKING` (ไม่ให้ขัดการพูด) และเราตอบ `scheduling: "SILENT"` — แต่ใส่ไว้**ใน `response`**
  ตาม API reference / schema v1beta `scheduling` เป็น field ของ **FunctionResponse ข้าง `response`** ("Only applicable to NON_BLOCKING function calls … Defaults to WHEN_IDLE")
  → ใน `response` เซิร์ฟเวอร์อ่านเป็นข้อมูลผลลัพธ์ธรรมดา แล้วใช้ค่าเริ่มต้น **WHEN_IDLE** = "add the result … and prompt to generate output without interrupting"
  → พอคำตอบอากาศจบ (idle) ผลของ `set_expression` ที่ค้างไว้กระตุ้นให้โมเดลพูดอีกรอบ = ตอบคำถามเดิมซ้ำ
  (ตัวอย่าง Python ในหน้า Live API tools วาง `scheduling` ไว้ใน dict ของ response — ทำให้เข้าใจผิด) · เกิดชัดตอนเรียกคู่กับ web tool เพราะ `get_weather` เป็น BLOCKING
  ผลของ `set_expression` จึงค้างคิวรอจนคำตอบหลักจบ · 3.1 Flash Live ไม่มี async (ทดสอบแล้วตอบครั้งเดียว)
- **แก้:** `AgentTools::responseScheduling(name, behavior)` → `fr["scheduling"] = "SILENT"` **ระดับ FunctionResponse** (เฉพาะ 3.8 Live + tool ที่ประกาศ NON_BLOCKING;
  BLOCKING เซิร์ฟเวอร์ไม่สนใจ, Extended Thinking ไม่รองรับ scheduling) — web tool ยังเป็น BLOCKING ไม่ใส่ scheduling
  · host test `tool_response_scheduling`: tool ที่ประกาศ NON_BLOCKING ทุกตัวได้ scheduling และมีแค่ตัวนั้น
- **ทดสอบบนบอร์ด (COM4, 3.8 Live, ไมค์ปิด):** `ask อากาศที่สงขลา...` (ไม่เรียก set_expression) · `ask ทำหน้าดีใจหน่อย แล้วบอกอากาศที่ระยอง...` และ
  `ask ทำหน้าตื่นเต้นแล้วบอกอากาศที่ชลบุรี...` (เรียก `set_expression` + `get_weather` คู่กันแบบเดียวกับที่ซ้ำ, tx เห็น `},"scheduling":"SILENT"}`)
  → **`turnComplete` ครั้งเดียวทุกรอบ** เฝ้าต่อ 37–55 วิไม่มีรอบ 2 · host tests 42 ชุด / 1,744 checks ✓
- หมายเหตุจากการทดสอบ: `get_weather` ครั้งหนึ่งใช้ **40.1 วิ** (ปกติ 8–12 วิ, ไม่มี error ใน log) → ดู T072
  · ค่าบนบอร์ดตอนเริ่มทดสอบเป็น `model 2` (3.1 Flash Live) — สลับเป็น 3.8 Live ชั่วคราวแล้วตั้งกลับ 3.1 + เปิดไมค์คืนแล้ว

## T070: สถานี AAC ทำให้บอร์ดรีบูต (task watchdog) — Helix AAC วนไม่รู้จบใน DecodeSectionData + ตรวจ/เพิ่มสถานีจาก Thailand.json

**วันที่:** 2026-10-18 · ผู้ใช้ให้ตรวจ `Thailand.json` (406 สถานี) แล้วเพิ่มที่ใช้ได้ลงบอร์ด (wiki 12)
- ลองเล่นทุกสถานีที่เพิ่มบนบอร์ด: **"Best Radio 89 ขอนแก่น" (AAC 48 kbps HE-AAC → 44.1 kHz) รีบูตบอร์ดใน ~5 วิ**
  `task_wdt: IDLE0 ... CPU 0: radio` · backtrace (`xtensa-esp32s3-elf-addr2line`): `raac_GetBits` ← `DecodeSectionData` (noiseless.c) ← `AACDecode` ← `RadioPlayer::session`
- **สาเหตุ:** Helix `DecodeSectionData` อ่านความยาว section จาก bitstream — เฟรมที่เสีย/อ่านเกินท้ายเฟรมได้ 0 → `sectLen = 0` → `sfb` ไม่ขยับ = **วนไม่รู้จบ** (radio task priority 4 บน core 0 ไม่คืน CPU)
  และ `sectLen` ที่เกิน `maxSFB` เขียน `sfbCodeBook` **เลยขอบ array** (สตรีมวิทยุคือข้อมูลจากภายนอก = หน่วยความจำเสียได้)
- **แก้:** `lib/helix-aac/src/noiseless.c` — `DecodeSectionData` คืน `ERR_AAC_INVALID_FRAME` เมื่อ section ยาว 0 หรือเกิน `maxSFB` (`DecodeICS` → `DecodeNoiselessData` ส่งต่อ)
  → `RadioPlayer` ข้ามเฟรมนั้นตามปกติ · `RadioPlayer`: ข้ามไบต์ที่ถอดไม่ได้คืน CPU ทุก 256 ไบต์, ไม่มีเฟรมดีใน 64 KB = เลิก ("AAC stream the decoder cannot read"),
  รอบที่ไม่ได้ถอดเฟรมใดเลยหน่วง 1 ms แม้ข้อมูลยังเข้า (เดิมวนเปล่า)
- **ทดสอบ:** สถานีเดิมเล่น 40 วิ ไม่รีบูต ชื่อเพลงขึ้น (`ลูกทุ่ง (ปรับความเร็ว ...)`) · 24/24 สถานีใหม่เล่นได้บนบอร์ด
- ระหว่างตรวจ: SHOUTcast v1 ส่งหน้า HTML ให้ UA "Mozilla" → ต่อท้าย `/;` ได้สตรีม (29 สถานี) · ผลตรวจทั้งหมด + สำรอง 25 สถานีใน wiki 12 · `tools/radio_check.py`

## T069: รีวิวรอบ 3 — โหมดคำปลุกทำให้ไม่ฟังต่อหลัง AI ตอบ + "AI ไม่ตอบ" หลอก, frame สงวนล้น stack, อุปกรณ์ชื่อกำกวม

**วันที่:** 2026-10-17 · รีวิวทั้งโปรเจครอบ 3 (เน้นโค้ดหลัง T053: คำปลุก/AEC, พูดแทรก, แยกความดัง, OTA, อุปกรณ์) · ผู้ใช้สั่ง "แก้ไขทั้งหมด"
1. **โหมดคำปลุก (ค่าเริ่มต้น `wakeMode = 2`) ปิดช่วง "ฟังต่อ 6 วิ" หลัง AI ตอบ** — ตั้งแต่ T067 ระหว่าง AI พูด `bargeIn` เปิดไมค์ให้ WakeNet
   → `_gateAllowed` ไม่เปลี่ยนเลย ส่วนที่ผูกกับการปิด/เปิด gate จึงไม่ทำงาน: (ก) ไม่ตั้ง `_followUp` หลังคำตอบ (ข) ประโยคที่ยังเปิดตอน AI เริ่มตอบ
   (เซิร์ฟเวอร์ตัด 900 ms, เรา 1.5 วิ) ปิดหลังคำตอบจบ → ตั้ง `_awaitingReply` ช้า → 8 วิต่อมาขึ้น **"AI ไม่ตอบ ลองพูดอีกครั้ง" ทั้งที่ตอบแล้ว** และไม่พัก/ไม่กลับวิทยุ
   (ค) ถ้ายังทยอยส่ง backlog ตอนปลุก เสียง 1.5 วิที่เก็บไว้ระหว่าง AI พูดถูกส่งต่อเป็น "เสียงผู้ใช้" (ผ่าน AGC สูงสุด x8)
   → `_replyHeld`: ขอบเริ่ม/จบของคำตอบ (half duplex + หางเสียง) แยกจาก gate — เริ่มตอบ = `endUtterance` + ล้าง preroll, จบ = ล้างบัฟเฟอร์พูดแทรก
   (ถ้าไม่ได้แทรก) + ตั้งช่วงฟังต่อ · `endUtterance` ขณะคำตอบกำลังเล่นไม่ตั้ง "รอ AI ตอบ" อีก (`[Mic] ... -> AI กำลังตอบ`)
2. **WakeWord ตั้ง `_detected` ก่อนเขียน `_lastWord` / `_lastDetectDb`** — agent (priority 5, core เดียวกัน) อาจอ่านคำ/ระดับเสียงของครั้งก่อน
   แล้วตัดสินการพูดแทรกผิด (เสียง "Jarvis" ของ AI เองหยุดคำตอบได้) → เขียนค่าก่อน + memory barrier แล้วค่อยตั้งธง
3. **GeminiLiveClient: opcode สงวน 0x3–0x7** ไม่ใช่ data และไม่ผ่านการเช็ก control ≤125 ไบต์ → payload (ถึง 1 MB) ถูกคัดลอกลง `ctrl[128]` บน stack
   → ตัดการเชื่อมต่อทันทีตาม RFC 6455 (`bad frame header (reserved opcode)`)
4. **`get_device_status` รายงาน `speaker_volume` = เสียง AI (ล็อก 80)** ทั้งที่ `set_volume` ปรับแค่วิทยุ (T068) → `radio_volume` + `voice_volume_locked`
5. **อุปกรณ์ (wiki 15):** `poll()` อ่านรายการโดยไม่ล็อกขณะ `devices reload/save` ทาง console เขียนใหม่ → poll ใช้ `xSemaphoreTake(_lock, 0)` (ข้ามรอบถ้าไม่ว่าง)
   + คัดลอกชื่อก่อนเรียก callback นอกล็อก · ชื่อบางส่วนที่ตรงหลายเครื่อง ("ไฟ" กับ "ไฟโต๊ะ"/"ไฟห้องนอน") เคยเลือกตัวแรก = สั่ง relay ผิดตัว
   → `periph::findByName` ตอบ "several devices match" (host test `device_config`)
6. **consolidation ส่งบทสนทนาเก่าซ้ำทุกบูต** — `_consolidatedUntil` เริ่ม 0 → 24 เทิร์นเก่าถูกส่งให้ Flash-Lite อีกรอบ และความจำที่ลบด้วย `forget_memory`
   อาจกลับมา → เก็บใน NVS `rt/consol`
7. **`AsyncFileSink::idle()` เป็นจริงตั้งแต่คิวว่าง** ขณะบรรทัดสุดท้ายยังเขียนอยู่ → `memclear` (compact: ลบ + rename) ชนกับการเขียนนั้นได้ → ธง `_writing`
   (peek ก่อน receive จึงไม่มีช่วงที่คิวว่างแต่ธงยังไม่ตั้ง)
8. **คิว web tool เต็ม → ตอบโมเดลว่า `unknown function`** (โมเดลเลิกใช้ tool นั้นทั้ง session) → ตอบ `busy ... try again`
9. **`price_alert remove` ไม่ใส่ id = ลบทั้งหมด** (โมเดลส่ง symbol แทน id ก็หายหมด) → ต้องมี id, `id = -1` = ลบทั้งหมด
10. **ประสิทธิภาพ:** ผลของ web tool เดิม + arguments เดิม ตอบจากที่จำไว้ (4 ช่อง, PSRAM, ไม่จำ error): อากาศ 10 นาที, น้ำมัน/ปฏิทิน 30 นาที,
    ข่าว 5 นาที, Wikipedia 1 ชม., ราคา/แลกเงิน/ภาพรวมตลาด 1 นาที — `get_weather` ซ้ำไม่ต้อง TLS handshake 2–3 ครั้ง (`[Tool] ... answered from the last N s`)
11. เล็กน้อย: warning `-Wvolatile` ใน `AsyncFileSink.h` / `AudioManager.h`
**ยังไม่ได้ทำ (ความเสี่ยงที่บันทึกไว้):** OTA ยังไม่มีลายเซ็น (บัญชี GitHub = เฟิร์มแวร์ — แนะนำ Ed25519 ฝัง public key) • legacy I2S driver
(`driver/i2s.h`) จะหายใน IDF 6 • SecretBox: ถ้า eFuse UID เป็นศูนย์ กุญแจมาจาก MAC อย่างเดียว (MAC ส่งออกอากาศ) — การ์ด SD หลุดอย่างเดียวพอถอดรหัส
**ทดสอบ:** `pio run` ผ่าน (RAM 31.8%, Flash 64.6%) · host tests 41 ชุด / 1,695 checks ✓
**ทดสอบบนบอร์ด (2026-10-17, แฟลช COM4, `wakeMode` 2, 3.8 Live):**
- ข้อ 1: หลังทุกคำตอบขึ้น `[Mic] ฟังต่อ 6 วิ หลัง AI ตอบ` (ก่อนแก้ในโหมดคำปลุกไม่เคยขึ้น) · ผู้ใช้พูด "สภาพอากาศวันนี้" ในช่วงนั้น → ส่งไป → `get_weather` + คำตอบ ✅
  · ไม่มี "AI ไม่ตอบ" หลังคำตอบใดๆ ในการทดสอบ 4 รอบ — ส่วนกรณีพูดซ้อนตอน AI เริ่มตอบสร้างด้วยการพิมพ์ไม่ได้ ต้องทดสอบด้วยเสียงอีกครั้ง
- แคช: `tool get_weather {"location":"เชียงใหม่"}` 11.8 วิ → ซ้ำใน 28 วิ = 0.0 วิ (`answered from the last 28 s`) · ภูเก็ตดึงใหม่ ✅
  · AI ส่ง arguments ต่างจาก console (`location_en` + `location`) = คนละ key → ดึงใหม่ (ตามที่ออกแบบ)
- **พบ (มีอยู่ก่อน ไม่เกี่ยวกับการแก้นี้):** ถามอากาศ (web tool + 3.8 Live) → **AI ตอบข้อความเดิม 2 รอบ** — ทดสอบแบบปิดไมค์ (`mute`, ไม่มีช่วงฟังต่อ)
  ก็ยังซ้ำ → **แก้แล้วใน T071** (`scheduling: SILENT` ของ `set_expression` อยู่ใน `response` แทนที่จะอยู่ข้างๆ → WHEN_IDLE)
- **RAM ภายในต่ำสุด 10 KB** (`[Health] ... min 10 KB`) ระหว่างดึงอากาศขณะ session เปิด + คำปลุก 2 คำ · ครั้งหนึ่ง TLS ต่อไม่ได้ (`start_ssl_client: connect failed`, อากาศใช้ 21.6 วิ)
  → ใช้คำปลุกคำเดียว (`set wakeword hiesp`) คืน ~16 KB

## T068: แยกความดังเสียง AI กับวิทยุ — AI ล็อก 80%, ปรับเสียง = วิทยุอย่างเดียว

**วันที่:** 2026-10-17 · **ผู้ใช้:** "เสียง AI ล็อกที่ 80% เมื่อปรับลดเสียงวิทยุ เสียง AI เท่าเดิม ลดเฉพาะวิทยุ"
- เดิม: เสียง AI + วิทยุผสมกันแล้วผ่าน volume ของ codec (ES8311 REG32) ตัวเดียว
- ตอนนี้: codec = `aiVolume` (NVS `aivol`, ค่าเริ่มต้น **80**, `set aivolume`, Studio "ความดังเสียง AI") · วิทยุ = gain ดิจิทัลตอนผสม
  (`AudioManager::setRadioVolume`, สเกลเดียวกับ codec 0.5 dB/ขั้น เทียบกับ codec — วิทยุ 70 ดังเท่าระดับเสียง 70 แบบเดิม, ไม่ดังเกินเสียง AI)
  ramp พร้อมการหรี่วิทยุ (ไม่มีเสียงคลิก) · `volume` (เมนู "เสียงวิทยุ", ปุ่ม +/- หน้าจอวิทยุ, Studio "ความดังวิทยุ", `set_volume`) = วิทยุ
- เสียงอ้างอิงของ AEC วัดหลังการผสม → ตามระดับวิทยุเอง ไม่ต้อง scale · เอาเสียง "ติ๊ง" ยืนยันออก (เล่นที่ระดับเสียง AI ไม่ใช่วิทยุ)
- ทดสอบ: `set_volume` 80/40/10 → codec คงที่ 80, `radio_out_level` 0.0198 / 0.000063 / ~0 · tool declarations 14,931/15,000 bytes

## T067: เฟส 3A — พูดแทรก AI ด้วยคำปลุก (และกัน AI ขัดจังหวะตัวเอง)

**วันที่:** 2026-10-17 · ผู้ใช้เลือกแบบ A (คำปลุก) · half duplex ยังอยู่ (เสียง AI ไม่ไปถึง Gemini) แต่ระหว่าง AI พูด ไมค์เปิดให้ WakeNet หลัง AEC
- จับคำปลุกได้ → `bargeInNow()`: `clearPlayback` + `_dropAudio` (เหมือนแตะจอ) + ฟังต่อ 6 วิทันที (`_followUp`) — เซิร์ฟเวอร์ยกเลิกคำตอบเก่าเองเมื่อได้ยินผู้ใช้
- ทดสอบครั้งแรก: ให้ AI อ่าน "Hi ESP ... Jarvis ..." → **Jarvis จับเสียง AI เอง** (เศษเสียงสะท้อน −63 dBFS; โมเดล TTS + AI พูดชื่อ "จาวิส" บ่อย)
  → ตอน AI พูด: มี 2 คำแทรกได้แค่ "Hi ESP" + ต้อง ≥ −50 dBFS · log `[Mic] ไม่นับพูดแทรก ...` เมื่อถูกกรองทิ้ง
- ทดสอบซ้ำ: อ่านข้อความที่มีคำปลุก 6 ครั้ง + นิทาน 30 วิ → ไม่หยุดตัวเอง (`heard` 0)
- **ผู้ใช้ทดสอบ:** Jarvis −64 dBFS (เสียง AI) ถูกกรองทิ้ง ✅ · "Hi ESP" −42 dBFS หยุดคำตอบ ✅ · แต่**คำสั่งต่อจากนั้นหาย** (`หมดช่วงฟังต่อ (ไม่มีเสียงพูด)`):
  WakeNet ยืนยันคำ ~0.5–1 วิหลังพูดจบ + หางเสียง 0.35 วิ ช่วงนั้นเสียงไปแค่ WakeNet → "Hi ESP ราคาทอง..." ในประโยคเดียวหายทั้งท่อน
  → ระหว่าง AI พูดเก็บเสียง (หลัง AEC) 1.5 วิไว้ใน `_preroll` · แทรกแล้วทำแบบปลุกด้วยเสียง (`_wakeBuffering/_wakeHeard`) = ส่งที่เก็บไว้ + ที่ตามมา
  · ทดสอบ: ยังไม่หยุดตัวเอง · ผู้ใช้รอบแรกเน็ตหลุดพอดี (อัปโหลด 6–26 KB/s, `Send failed`)
- **ผู้ใช้ยืนยัน (12:02):** นิทานลูกหมู → "Hi ESP" (−42 dBFS) → หยุดทันที → Gemini ได้ยิน `Hi, ESP.` → ขานรับ "ไฮค่ะ บอส มีอะไรให้ช่วยไหมคะ?" ✅

## T066: ใช้ 2 คำพร้อมกัน + เรียกคำปลุกแล้ว AI "พักหน้าจอ" ซ้ำทุกครั้ง

**วันที่:** 2026-10-17
- **2 คำพร้อมกัน** (`set wakeword both` = Hi ESP + Jarvis, WakeNet 2 ตัวใน AFE เดียว): RAM ภายในของ AFE 23 → 39 KB, บูต 56 KB, ต่ำสุดขณะวิทยุ 35 KB,
  dropped 0 · ผู้ใช้เรียกทั้งสองคำ: ปลุกติดทุกครั้งและบอกถูกว่าคำไหน (`[Wake] heard "<model>"`)
  · ข้อควรระวัง: ที่ 0.5 สองโมเดลจับข้ามคำกันได้ และ **Jarvis ปลุกเองจากวิทยุ** 1 ครั้งในการทดสอบ (−58 dBFS, ไม่มีคนเรียก) — ค่าเริ่มต้นยังเป็น "Hi ESP" คำเดียว
- **"พักหน้าจอ" ครั้งเดียว → ทุกครั้งที่เรียกแค่คำปลุก AI เรียก `rest_screen` อีก** (6 ครั้งติด): ตื่นแล้ว session ถูก resume พร้อมคำสั่งล่าสุด
  → Gemini ได้ยินแค่ "Jarvis" ก็ทำคำสั่งเดิม แม้ prompt ห้าม · แก้แบบเดียวกับวิทยุ: `requestSleep()` (go_to_sleep, rest_screen) ตั้ง `_freshNextWake`
  → ตื่นครั้งถัดไปเริ่ม session ใหม่ (หลับเพราะเงียบนานยัง resume ตามเดิม) · ทดสอบ: พักหน้าจอ → ตื่น → "จาวิส" ×2 = `new session`, ไม่มี `rest_screen`
- **ยังซ้ำ:** หลับเพราะเงียบ (วิทยุเล่น) แล้วตื่น → resume → `get_weather` ซ้ำ → **ตื่นทุกครั้งเริ่ม session ใหม่** (`enterSleep` ล้าง handle;
  เน็ตหลุดยัง resume) · ทดสอบ: ถามอากาศ → หลับเอง → ตื่น → "จาวิส" ×2 = `new session`, ไม่มี `get_weather`
- `loop held ~1.3 s`: log ใหม่ `[Mic] slow chunk 1332 ms: echo 1332` = agent ถูกแย่ง CPU กลางการตัดเสียงสะท้อน ตรงช่วง `Connecting...`→`Connected`
  = TLS handshake ของ `geminiIO` (priority 5, ไม่ผูก core) → agent priority 4 → **5** (time-slice เท่ากัน) · ทดสอบปลุก 3 ครั้งขณะวิทยุ: ไม่มี slow chunk
- **"ปิดวิทยุ" แค่หยุด** (ผู้ใช้): `stop_radio` หยุดสตรีมแต่หน้าจอวิทยุค้างที่สถานะหยุดชั่วคราว → `RadioScreen::requestClose()` = ปิดหน้าจอกลับหน้าหลักเหมือนปุ่ม ⏻
  · ทดสอบ: `tool stop_radio` และ `ask ปิดวิทยุ` → `[Radio] Screen closed (radio turned off)`

## T065: ปลุกด้วย "Hi ESP" ได้ แต่ลูปค้าง 10 วิ และ 45 วิ หลังตื่น

**วันที่:** 2026-10-17 · log จาก ESP32-AI Studio: ทุกบรรทัดตั้งแต่บูตลงเวลา `00:41:19` เท่ากันหมด
(= Studio ไม่ได้อ่าน serial ช่วงหนึ่ง แล้วรับมาทีเดียว) พร้อม `loop held 10045 ms (audioIn)` และ `45344 ms (sleep 35338 ms)`
- `Serial.setTxTimeoutMs(500)`: เมื่อโปรแกรมฝั่ง PC ถือพอร์ตไว้แต่ไม่อ่าน log ทุกบรรทัดรอ 500 ms → ลูป agent ค้าง
  (ทดลองปิดพอร์ต / เปิดค้างไม่อ่าน 40 วิ บน Windows ไม่เกิด — driver รับไว้ให้; ในเคสของผู้ใช้ Studio ไม่ได้อ่านนานกว่านั้น)
  → **20 ms**: ไม่มีคนอ่าน = บรรทัด log หาย แต่ผู้ช่วยไม่ค้าง · smoke test: คำตอบ tagged (OTA/TOOL/DIAG) ยังมาครบ
- **`loop held ~1.34 s (audioIn)` ทุกครั้งที่ตื่น** (1338/1339/1346 ms — คงที่ ไม่ใช่เน็ต): task AFE + `wakefeed` + `wakeword` อยู่ core 1
  priority 5 สูงกว่า agent (4) → ตอนจับคำได้ (ล้างบัฟเฟอร์ AFE) แย่ง CPU agent → priority **3** · วิทยุตอนหลับ 2 นาที: dropped 0, ลูปสูงสุด 9–12 ms
  · ผู้ใช้ยืนยัน: "Hi ESP" ปลุกจากโหมดนาฬิกาได้ ไม่มี `loop held` หลังตื่น, AI แค่ขานรับ
- ในรอบเดียวกัน: "Hi ESP" ปลุกติดขณะวิทยุเล่น 2 ครั้ง (−39 และ −57 dBFS) · AI ได้ยินคำปลุกเป็น "High ESP" / "Hi, it's P." แล้วขานรับ

## T064: คำปลุกไม่ติดกับเสียงจริง — "Jarvis" เป็นโมเดล TTS, ค่าความไว, AEC ของ AFE ช้าหลังเปิดวิทยุ

**วันที่:** 2026-10-17 · ทดสอบแบบนำทางบนจอ (`say s ...`) พูดช่วงละ 3 ครั้ง, `wakeword` วัดผล
| ทดสอบ | ผล |
|---|---|
| `wn9_jarvis_tts` ความไว 0.63: เงียบ "จาวิส" / "Jarvis" / วิทยุ "จาวิส" / ไว 0.5 "จาวิส" | 0 / 0 / 0 / 0 (เสียงถึง −19 dBFS) · วิทยุ "Jarvis" 1 |
| `wn9_hiesp` 0.63: เงียบ / วิทยุ | 0 / 0 |
| `wn9_hiesp` **0.5** วิทยุ (เล่นมาแล้ว > 1 นาที) | **3/3** |
| `wn9_hiesp` 0.5 วิทยุ**เพิ่งเปิด** (AEC ของ AFE) | 0/3 — `last_dbfs` −21 (ยังตัดวิทยุไม่หมด) |
| `wn9_hiesp` 0.5 + **AEC ของเราเอง** ("M"): เงียบ / วิทยุเพิ่งเปิด / เพิ่งเปลี่ยนสถานี | 1/3 / **2/3** / **3/3** |
- "Jarvis" ฝึกจากเสียงสังเคราะห์ (จับเสียง Gemini ได้ 8/8 แต่ไม่จับคนไทย) → ค่าเริ่มต้น **"Hi ESP"** (ฝึกจากคนจริง, `set wakeword hiesp|jarvis` มีผลหลังรีบูต)
- ความไว 0.63 ของโมเดลสูงไปกับสำเนียงไทย → `wakeThreshold` (NVS `wakethr`) ค่าเริ่มต้น **0.50** · `set wakethreshold 0.4–0.99`
- AEC ของ AFE ใช้เวลา ~1 นาทีหลังสตรีมเริ่ม → **WakeNet รับเสียงหลัง AEC ของเรา** (`WAKE_WORD_OWN_AEC 1`, AFE "M", ไม่มี AEC ซ้ำ) — RAM ภายในของ AFE 36 → **23 KB**
- "Hi ESP" ไปถึง Gemini ด้วย → AI เปลี่ยนสถานีวิทยุเอง → prompt "การเรียกชื่อ" รวมคำปลุกที่ตั้งไว้ (ห้ามเปิด/เปลี่ยนวิทยุ)
- **เรียกครั้งเดียว ขึ้นซ้ำ 4 รอบ** (ผู้ใช้): ที่ 0.5 คำเดียวกันถูกจับหลายเฟรม + เสียงค้างคิว 0.5 วิ → ไม่นับซ้ำ 2 วิหลังจับได้ + ทิ้งคิว (ทดสอบ: ตื่น 1 ครั้งต่อการเรียก)
- **ตื่นแล้วหลับทันที:** `sleep` ที่สั่งตอนหลับอยู่ค้างเป็น `_sleepPending` → `wake()` ล้างทิ้ง · รอบทดสอบนี้จับได้ 2/3 (เงียบ)
- ยังเปิดอยู่: `loop held ~1.3 s (audioIn)` เกิดบางครั้งตอนตื่น (ก่อนมีคำปลุกก็เคยเห็น) · ผู้ใช้เปิดวิทยุทิ้งไว้นาน: ไม่ตื่นเอง ✅

## T063: โหมด "คำปลุก" เรียก "จาวิส" (ใกล้มาก) ไม่มีอะไรเกิดขึ้น

**วันที่:** 2026-10-16 · **ผู้ใช้:** ตั้ง "ปลุกด้วยเสียง" = คำปลุก แล้วเรียกไม่ติด แม้พูดใกล้มาก
- **โหมดนาฬิกา (power save) ปิดไมค์** ตามที่ออกแบบไว้ (T051) — หลับครบ `clock` นาทีแล้วไมค์ไม่รับเสียงเลย คำปลุกจึงไม่มีทางได้ยิน
  → โหมด "คำปลุกอย่างเดียว" เปิดไมค์ในโหมดนาฬิกาด้วย (ปลุกได้แค่คำปลุก ระดับเสียงไม่ปลุก) · โหมดอื่นยังปิดไมค์เหมือนเดิม
- เครื่องมือใหม่: `wakeword` (สถานะ, `peak_dbfs` = เสียงดังสุดที่ WakeNet ได้), `wakeword threshold 0.4–0.9999` (ไม่บันทึกถาวร),
  `wakeword test [วิ]` = ให้คำปลุกฟังลำโพงด้วย (ไม่ปิดไมค์ตอนพูด, ไม่มี reference) แล้ว `ask` ให้ AI พูด "Jarvis" · diag `wake_word_peak_dbfs`
- **self-test บนบอร์ด:** AI พูด "Jarvis" 4 ครั้ง → จับได้ 4/4, "Hey Jarvis" 4/4 (peak −25 dBFS, dropped 0) = AFE + WakeNet + การป้อนเสียงใช้ได้
  → ถ้าผู้ใช้ยังเรียกไม่ติด เหลือเรื่องการออกเสียง ("จาวิส" ไม่มีเสียง r ของ "Jarvis") / ระดับเสียงที่ระยะจริง — ดูจาก `peak_dbfs` แล้วลด threshold

## T062: เรียก "จาวิส" แล้ว AI มั่ว — ค้นหาคำว่า "jawit" / เปิดวิทยุเอง + ลูปค้าง 1.3 วิ

**วันที่:** 2026-10-16 · **ผู้ใช้:** "มันยังมั่วๆหรือเปล่า" (log)
- ไม่มี `[Wake] heard` เลย = ที่ตื่นคือ**ระดับเสียง** (โหมด "ทั้งสองแบบ") — WakeNet ฝึกจาก "Jarvis" แบบอังกฤษ ส่วนผู้ใช้เรียก "จาวิส"
- Gemini ได้ยินแค่ชื่อ → `search_knowledge "jawit"`, "จาวิส คือใคร" · อีกครั้ง (session ที่ resume) เปิดวิทยุ
  → prompt "การเรียกชื่อ": ชื่ออย่างเดียว/คำทักทาย = ขานรับสั้นๆ ห้าม tool ห้ามค้นชื่อ ห้ามทำคำสั่งเก่า (ทดสอบ `ask จาวิส`, `ask jawit`: ไม่เรียก tool)
- `loop held 1346 ms (slowest: audioIn)`: `feed()` ของ AFE **บล็อก**เมื่อ ring เต็ม (AFE บน core 0 แย่ง CPU กับตัวถอด MP3 + เสียง + Wi-Fi) แล้วมันถูกเรียกในลูป agent
  → `WakeWord::feed()` ไม่บล็อก: ใส่ stream buffer ใน PSRAM (เต็ม = ทิ้ง, diag `wake_word_dropped`) + task `wakefeed` ป้อน AFE · AFE ย้ายไป core 1
  → วิทยุ 2.5 นาทีตอนหลับ: ลูปสูงสุด 54–57 ms, dropped 0, RAM ภายในต่ำสุด 33 KB

## T061: แฟลชเฟิร์มแวร์คำปลุกแล้วจอดับ ไฟเขียวติด — RAM ภายในหมด

**วันที่:** 2026-10-16 · **ผู้ใช้:** "หน้าจอบอร์ดดับ แต่ไฟเขียวติด"
1. การแฟลชครั้งแรกหลุดกลางทาง: `pio run -t upload` ใน Git Bash ที่ redirect output → `UnicodeEncodeError: 'gbk'` ตอนพิมพ์แถบความคืบหน้า (█░) → เฟิร์มแวร์ไม่ครบ
   → แฟลชจาก PowerShell + `PYTHONIOENCODING=utf-8`
2. แฟลชครบแล้วยังใช้ไม่ได้: log `[Wake] ... ready` **2 ครั้ง** (เรียก `_wakeWord.begin()` ซ้ำ) → AFE 2 ชุด 36 + 29 KB → RAM ภายในเหลือ 7 → 0 KB → Wi-Fi reason 201/36, วิทยุ `Giving up`
   → `begin()` กันเรียกซ้ำ · ไม่เปิดคำปลุกถ้าเหลือ < 50 KB · หา RAM คืน ~20 KB (ดู [[14-AEC-WakeWord-Plan]] 2a) → ต่ำสุด 34 KB
3. `srmodels.bin` ไม่ถูกแฟลช: builder คัดลอก `FLASH_EXTRA_IMAGES` ไปเป็นคำสั่ง esptool ก่อน post script → `tools/pio_sr_model.py` เติม `UPLOADERFLAGS` เองด้วย

## T060: ย้ายแกนไป Arduino 3.3.12 / IDF 5.5 (เฟส 1) — RAM ภายในหาย 35 KB, หยุดวิทยุแล้วตื่นเอง, สตรีมค้างตอนเริ่ม

**วันที่:** 2026-10-16 · branch `feature/esp-sr` · แผน [[14-AEC-WakeWord-Plan]] เฟส 1
- **compile:** แก้แค่ 2 จุด — mbedtls 3 (`mbedtls_sha256_*_ret` → `mbedtls_sha256_*` ใน SecretBox, OtaUpdater) · `esp_efuse_mac_get_default` ต้อง `#include <esp_mac.h>`
  (ที่เหลือเป็น warning: I2S driver เก่า deprecated, `volatile ++` ของ C++20)
- **RAM ภายในหาย ~35 KB:** ตอนบูต 66 KB (IDF 4: 101–109), ต่ำสุด 22 KB ตอน TLS 2 ช่อง (IDF 4: 65–82) — ระบบของ IDF 5 กินมากขึ้น
  (config เครือข่าย/mbedtls เท่าเดิม: เทียบ sdkconfig แล้ว) → `system/PsramTask.h`: stack ของ `geminiIO` 10 KB, `textModel` 8 KB, `radio` 16 KB อยู่ใน PSRAM
  (`xTaskCreatePinnedToCoreWithCaps`; เฉพาะ task ที่**ไม่เขียน flash เอง** — `webTools` เขียนไฟล์ได้ถ้าไม่มี SD จึงคงไว้) → บูต **102 KB**, ใช้งาน 88–101, ต่ำสุด 59–83
  · คำสั่งใหม่ `mem` = RAM ภายใน + stack ทุก task (อยู่ไหน, เหลือเท่าไร)
- **หยุดวิทยุ / เปลี่ยนสถานีตอนหลับ → "Waking up (voice)" ทุกครั้ง** (เจอบน IDF 5 แต่เป็นบัคของ v3.5.1): ตอนไม่มีเสียงเล่น `echo::Canceller` ส่งไมค์ดิบ
  (มีเสียงฮัม < 250 Hz) แต่ตอนวิทยุเล่นระดับวัดหลัง high-pass 250 Hz → พอหยุด ระดับกระโดดข้าม noise floor ที่เรียนตอนวิทยุ
  → VAD วัดระดับในย่าน high-pass เสมอ (`passthrough()` → `micRms()`) — เสียงที่ส่งให้ Gemini ไม่เปลี่ยน · จบ radio session = settle 1.5 วิ
  · ทดสอบ: เปลี่ยนสถานี 6 ครั้ง + หยุด 2 ครั้งตอนหลับ = ไม่ตื่นเอง · host test เสียงฮัม 50 Hz
- **วิทยุ "stream stalled" 12 วิแรก (3 ใน ~20 ครั้ง, เฉพาะ rstream.mcot.net):** log ใหม่ `[Radio] Stalled:` บอก **ได้ 5760 ไบต์ (= TCP window 1 รอบ)
  แล้วเงียบ socket ยังเปิด** — window update หาย/เซิร์ฟเวอร์ค้าง (TCP window 5760 เท่ากับ IDF 4) → ต่อใหม่เร็วขึ้น: ช่วงเริ่ม (< 16 KB) เงียบ 2 วิ, หลังจากนั้น 5 วิ
  (เดิม 12 วิ > บัฟเฟอร์ 4 วิ = เงียบ 8 วิ) · สตรีมที่เล่นมา > 10 วิแล้วหลุด ต่อใหม่ใน 0.3 วิ
- **ผลทดสอบบนบอร์ด:** host tests 40 ชุด / 1,667 ✓ · Gemini Live (setup/resume/tool) ✓ · tools HTTPS (อากาศ, ทอง, recall) ✓ · OTA check (GitHub TLS) ✓ ·
  วิทยุ MP3 http/https + AEC ERLE 10–31 dB ✓ · ไม่รีบูต

## T059: เรียกจาก 20–30 cm ปลุกติดแต่ AI ไม่ทำตามคำสั่ง

**วันที่:** 2026-10-16 · **ผู้ใช้:** "ไม่ตอบสนองเสียงวิทยุ แยกเสียงคนได้ · พูด 20–30 cm ถูกกระตุ้น หรี่วิทยุ ขึ้นสถานะฟัง แต่ไม่ทำตามคำสั่ง ต้องพูด 10 cm"
- log: ทุกครั้ง `เสียงสั้นเกินไป 0.0 วิ` แล้ว `Sleeping` ~1 วิต่อมา — คำที่พูดตอนกำลังต่อ session (3–4 วิ) อยู่ใน wake buffer แต่**ไม่ถูกนับเป็นเสียงพูด**
  → ประโยค "สั้นเกินไป" ไม่รอคำตอบ → กติกาวิทยุ (ว่าง 6 วิ → พัก) ปิด session ก่อน Gemini ตอบ · ระยะ 10 cm ได้เพราะเสียงดังพอจะพูดต่อหลัง session พร้อม
  → นับ chunk ที่มีเสียงใน wake buffer (`_wakeVoiced`) เข้าประโยค · จบประโยคที่มีเสียงพูด = `_awaitingReply` + `noteActivity` (ปลดเมื่อได้คำตอบ / ครบเวลา `checkNoReply`)
- คำสั่งหาย 0.5–1 วิทุกครั้ง: เน็ตอัปโหลด ~33 KB/s ตัด backlog ที่ 2 วิ (T058) → ไม่ต่อท้ายความเงียบตอนยังส่ง backlog (ต่อเฉพาะเสียงพูด + ช่องว่างสั้น < 300 ms) จึงไม่โตไม่สิ้นสุด
  → ขยายเพดานเป็น 6 วิ และเลิกรอหลัง hangover 8 วิ
**ทดสอบ:** วิทยุ micgain 5 ไม่มี bypass/reset · การเรียกจริงต้องให้ผู้ใช้ทดสอบ

## T058: ปลุกได้แต่ต้องพูดใกล้ + micgain สูงแล้ววิทยุปลุกเอง + วิทยุหรี่ค้าง

**วันที่:** 2026-10-16 · **ผู้ใช้:** "เรียกชื่อได้ยินถูกทุกครั้ง แต่ต้องพูด < 10 cm (micgain 4) · micgain 5–6 ได้ 20–30 cm แต่ชนกับเสียงวิทยุ AI ไม่ตอบวิทยุ แต่หรี่วิทยุแล้วไม่เพิ่มกลับ"
1. **วิทยุหรี่ค้าง (บัคจาก T053):** หลังปลุก ไมค์ส่งไม่หยุด (`ส่ง 115.8 วิ`) — คิวส่งเต็มตลอด (เน็ตอัปโหลดวัดได้ **26–48 KB/s** แต่เสียง 16 kHz ต้อง ~45) backlog ของ preroll ไม่เคยหมด
   → ประโยคจบไม่ได้ → ไม่หลับ → วิทยุหรี่ค้าง · แก้: backlog ≤ 2 วิ (ทิ้งเก่าสุด) + จบประโยคได้เมื่อเลยช่วง hangover 2 วิ · log `[Mic] อัปโหลดได้ X KB/s ... ทิ้งเสียงค้างส่ง`
2. **เปลี่ยน micgain แล้ว AEC พัง:** ADC 6 dB/step (วัด: tone 0.0035 → 0.0070 → 0.014 → 0.028 → 0.056) แต่ filter ไม่รู้ → `scale(2^Δ)` + settle เมื่อเปลี่ยน
3. **ตรวจ "คนพูดแทรก" ด้วยเกณฑ์ตายตัว 0.008:** ที่ micgain 6 เสียงสะท้อน 0.06–0.17 หลังตัด 20 dB ยังเกิน → ถูกนับเป็นคนพูด → filter แช่ → หลุด → `kDtEchoRatio` (ต้อง ≥ 30 % ของเสียงสะท้อนที่คาด)
4. **ต้นเหตุจริงของ AEC ไม่นิ่ง = เสียงเบส:** replay ไฟล์ `recref` ผ่านโค้ด `echo::Canceller` ตัวจริงบน PC (`aec_replay`) → ทุก bypass คือจังหวะกลอง/เบส: อ้างอิงดัง 0.2–0.4 แต่ไมค์ได้ยินแค่ 0.003–0.009
   — ลำโพงเล็กเล่นเบสไม่ออก (`radiotone` ใหม่: 200 Hz ถึงไมค์ 0.5 % ของอ้างอิง, 1 kHz 27 %) filter ทาย echo เกิน → **high-pass 250 Hz ทั้งไมค์และอ้างอิงก่อน AEC**
   → replay: คนพูดแทรก/bypass/reset 16/9/2 → **0/0/0**, ยังตัดได้ 20–33 dB
5. เกณฑ์ปลุกขณะวิทยุ: เทียบกับ**เสียงสะท้อนที่ตัดออกใน chunk เดียวกัน** (`AEC_WAKE_ECHO_RATIO` 0.8) + 6 ใน 8 chunk + ไม่นับ chunk ที่ bypass/clip (ทั้งตอนหลับและตอน AI ตื่น) + ขั้นต่ำ 0.006
   (0.4 = ปลุกเอง 1 ครั้ง/5.5 นาที, 0.8 = ไม่มี)
6. **เข้าใจผิดระหว่างทดสอบ:** ผู้ใช้ตั้ง `clock 3` → หลับ 3 นาทีเข้าโหมดนาฬิกา = **ไมค์ปิด** (ตามที่ตั้งใจใน T051) → ปลุกด้วยเสียงไม่ได้ ต้องแตะ
**ผลบนบอร์ด (วิทยุ ระดับ 70, ห้องเงียบ 0.0007):** micgain 5 4 นาที + micgain **6** 1.5 นาที **ไม่ตื่นเอง** ไม่มี reset · เครื่องมือใหม่: `recref`, `radiotone`, diag `aec_*`
· **micgain 6 ใช้ได้แล้ว** (ระยะ 20–30 cm) · ยังต้องให้ผู้ใช้ทดสอบพูดปลุกจริง

## T057: พูดปลุกขณะเปิดวิทยุไม่ติด — เปลี่ยนจากเทียบความดังเป็นตัดเสียงสะท้อน (NLMS)

**วันที่:** 2026-10-16 · **ผู้ใช้:** "มันยังไม่ทำงาน ยังคงต้องแตะที่หน้าจอถึงจะทำงาน" (log: พัก + วิทยุ 12:30–12:31 ไม่มีการตรวจผ่านเลยสักครั้ง)
- **สาเหตุ:** เสียงพูดที่ไมค์ 0.04–0.09 แต่เสียงวิทยุรั่วเข้าไมค์ (ระดับ 70) ~0.03–0.04 → เกณฑ์ T056 ต้องดังกว่า 3 เท่า (~0.1+) ต่อเนื่อง 8 chunk
  (คำไทยมีช่วงหยุดระหว่างพยางค์) → **การเทียบความดังใช้ไม่ได้กับเสียงพูดปกติ**
- **วัด:** คำสั่งใหม่ `recref <วิ>` อัดไมค์ + เสียงอ้างอิง (RECPAIRS) ตอนวิทยุเล่น 15 วิ → จำลองบน PC: เสียงสะท้อนมาหลังอ้างอิง 1.4 ms,
  NLMS 64 tap ตัดได้ 18 dB, **128 tap (8 ms) ตัดได้ 27 dB** (เหลือ ≤ 0.0036 ต่อ chunk), 256/512 tap ไม่ดีขึ้น → เสียงส่วนใหญ่ผ่านตัวบอร์ดเอง
- **ทำ:** `echo::Canceller` (`util/EchoCanceller.h`, PSRAM, host tested): out = mic − w·ref ทุก chunk (ไม่มีเสียงเล่น = ผ่านตรง) ·
  ปรับ w เฉพาะตอนเล่นและไม่ใช่คนพูดแทรก (pass แรกแช่ w วัด residual; > 3× floor และ > 0.008 = มีคนพูด) · `force` ช่วง 2.5 วิแรก ·
  พูดแทรก 4 วิติด = ทางเสียงเปลี่ยน → เรียนใหม่ · เปลี่ยนระดับเสียง = คูณ w ตาม dB · **ไม่มีวันทำให้แย่กว่าไมค์:** residual > 1.25× ไมค์ = ส่งไมค์ตรง, > 2× ซ้ำ 3 ครั้ง = เริ่มใหม่
  → การปลุก / VAD / เสียงที่ส่งให้ Gemini ใช้เสียงหลังตัดแล้ว (เสียงดีเจตอน AI ตื่นก็ถูกตัดออกด้วย) · ปลุกเมื่อ residual > `AEC_WAKE_MIN_LEVEL` 0.012
- **บนบอร์ด รอบ 1:** ตัดได้ 16–29 dB แต่ใช้ 10.5 ms ต่อ chunk 40 ms (26 % ของ core) → O3 + `dsps_dotprod_f32_ae32` (esp-dsp) = 7.8 ms
- **รอบ 2:** ตื่นเอง 2 ครั้งโดย residual > ไมค์ (0.024 vs 0.004) — ผลรวมพลังงานแบบบวก/ลบสะสมคลาดหลังเพลงดังหลายนาที เกินพลังงานจริงในช่วงเบา
  → step ใหญ่มาก → filter diverge → นับพลังงานใหม่ทุก 128 sample + พื้นขั้นต่ำ (regularization) + กันทำให้แย่กว่าไมค์
- **รอบ 3–4:** ปรับเกณฑ์ reset (เฉพาะ > 2× ไมค์) และ μ 0.5 → 0.3 → **วิทยุ 4.5 นาที ไม่ตื่นเอง ไม่ต้อง bypass ตัดได้ 14–42 dB เหลือ 0.0003–0.0005**
- diag: `aec_erle_db`, `aec_residual`, `aec_double_talk`, `aec_max_us`, `aec_bypass`, `aec_resets` · **การพูดปลุกจริงต้องให้ผู้ใช้ทดสอบ**

## T056: ปลุกด้วยเสียงขณะเปิดวิทยุ — ใช้เสียงอ้างอิงจาก ES8311 (เฟส 0 ของแผน AEC)

**วันที่:** 2026-10-16 · ผู้ใช้สั่งเริ่มเฟส 0 ของ [[14-AEC-WakeWord-Plan]]
- **วัด:** reg 0x44 = 0x50 → L ไมค์, R DAC loopback (wiki 01) · อ้างอิงอยู่**ก่อน** volume ของ codec (tone ทดสอบ 0.129 ทุกระดับ) แต่เสียงที่ไมค์ได้ยินเปลี่ยนมาก
  (volume 30 → 0.002, 60 → 0.008, 70 → 0.035, 90 → 0.31) — ระดับ 60 → 70 ตรงกับ +13 dB ของ codec พอดี
- **ทำ:** capture ring เก็บคู่ (ไมค์, อ้างอิง) 16 kHz (เขียนเฉพาะคู่ครบ — ครึ่งคู่จะเลื่อนทั้งสตรีม) · `readCapture()` คืน RMS อ้างอิงของ sample ชุดเดียวกัน ·
  `echo::WakeGate` (host tested) แทนโค้ด coupling เดิม
- **รอบแรกบนบอร์ด:** ตื่นเอง 2 ครั้ง — สตรีมสะดุด (buffer ว่าง, `R 0.00000`) → `radioSounding()` = false → ตกไปใช้เกณฑ์ปกติ ห้องนี้เสียงพื้น ~0.015 เกินเกณฑ์
  · peak ratio เพลงล้วน 3–9× ในช่วงเพลงเบา (เสียงห้องมากกว่าเสียงสะท้อน)
  → กฎเข้มตาม `gRadio.active()` · คาดหมายรวมเสียงห้องแบบพลังงาน · coupling จากค่าเฉลี่ยพลังงาน → peak 2.4–4.6×, 3.5 นาทีไม่ตื่นเอง
- **ระดับเสียง 85:** ไมค์ 0.50 RMS (ลำโพงทำให้ไมค์อิ่มตัว) ตื่นเอง 1 ครั้ง → ไมค์ > 0.35 ขณะเล่น = ไม่ปลุก/ไม่เรียนรู้
- **เปลี่ยนระดับเสียงแล้วเรียนใหม่จากศูนย์** ช่วงเพลงเบา → ช่วงดังถัดไปดู 19× → คูณ coupling ตาม dB ที่รู้ (`ES8311::volumeDb`, 0.5 dB/step)
**ผล:** 85 → 60 → 80 → 70 ไม่ตื่นเอง · host tests 39 ชุด / 1,649 checks · การพูดปลุกจริงขณะวิทยุดังต้องให้ผู้ใช้ทดสอบ

## T055: OTA — Arduino ยืนยันเฟิร์มแวร์ใหม่เองตอนบูต + CA ของ GitHub ไม่อยู่ในชุดเดิม

**วันที่:** 2026-10-16 · ระหว่างทำ OTA (v3.5.0, [[13-OTA-Update]])
1. **rollback จะไม่เคยเกิด:** bootloader ของ Arduino-ESP32 2.0.17 เปิด `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE` แต่ `initArduino()` เรียก
   `esp_ota_mark_app_valid_cancel_rollback()` ทันทีที่บูตถ้า `verifyRollbackLater()` (weak, C linkage) คืน `false`
   → เฟิร์มแวร์ที่พังหลังบูตไปแล้วจะถูกนับว่า "ใช้ได้" → override เป็น `extern "C" bool verifyRollbackLater() { return true; }` แล้วยืนยันเองหลังทำงาน 60 วิ + agent heartbeat
   (ตรวจด้วย objdump: เหลือสัญลักษณ์เดียว คืนค่า 1)
2. **api.github.com ต่อไม่ได้ด้วย CA ชุดเดิม:** github.com ใช้ chain Sectigo E46 → USERTrust ECC (ไม่มีใน `WEB_ROOT_CA_PEM`) · ไฟล์ release redirect ไป
   release-assets.githubusercontent.com (ISRG Root X1) → ชุดใหม่ `OTA_ROOT_CA_PEM` ใน `gen_root_ca.py` (ไม่แตะชุดเดิม)
3. ข้อความ error ภาษาไทยถูกตัดกลางตัวอักษร (บัฟเฟอร์ 96 ไบต์) → 192 + ตัดตามขอบ UTF-8 · ทดสอบครบวงจรเจออีก 2 ข้อความ ("กำลังอัปเดต… ห้ามปิดเครื่อง", "มีเฟิร์มแวร์ใหม่…") → บัฟเฟอร์ 192 ทุกข้อความ + `notice()` ตัดเศษตัวอักษรเสมอ (หลัง v3.5.0)
**ทดสอบบนบอร์ด:** check / fetch (sha256 ตรงกับ release v3.4.4) / selftest สลับช่อง + ยืนยัน / selftest + รีเซ็ตที่ 12 วิ → กลับช่องเดิม · **ครบวงจร:** build 3.4.99 → อัปเดตเองเป็น release v3.5.0 จาก GitHub → ยืนยันแล้ว

## T054: AI ทัก "เรื่องทริปโตเกียว" เกือบทุกครั้ง ทั้งที่ผู้ใช้ไม่เคยคุย

**วันที่:** 2026-10-16 · **ผู้ใช้:** "รีบูตแล้วพูดสวัสดี AI จะตอบเรื่องทริปโตเกียวเกือบ 90%"
**พบบนบอร์ด** (`tool recall_memory` / `recall_conversation` ทาง console):
- ความจำ #9 "บอสกำลังวางแผนไปเที่ยวโตเกียวกับเพื่อนอีกคน" (event, **importance 4** = core memory ใส่ใน prompt ทุก session) + #8 (importance 3) บันทึก 15 ต.ค.
  — คำว่า "บอส" = live model เรียก `save_memory` เอง หลังได้ยินเสียงที่ไม่ใช่ผู้ใช้ (07:49 AI ตอบ "ว้าว ไปกันสองต่อสอง..." · "ใช่ครับที่เขื่อน",
  "ที่อยู่เรื่อยๆ ครับ..." = เสียงดีเจวิทยุก่อนแก้ T050) · และ #11 "ผู้ใช้พูดถึงเรื่องที่เขื่อน", #5 "ผู้ใช้กำลังทดสอบระบบ" จากตัวจัดระเบียบ (importance ≤ 3 ไม่เข้า prompt)
- log ผู้ใช้: `recall_memory {"query":"ทริปโตเกียว"}` ถูกเรียก**ก่อน** transcript "สวัสดี" = มาจาก prompt
- ลบ #8 #9 แล้วยังทักเรื่องโตเกียว: คำทัก 10:08 ("เรื่องทริปโตเกียวเป็นไงบ้าง") อยู่ใน "บทสนทนาล่าสุด" 6 ประโยคที่ใส่ใน prompt → **วงวน** คำทักถูกบันทึกแล้วป้อนกลับ
- ระหว่างทดสอบพบอีกบัค: `new` (เริ่ม session ใหม่ / กดค้างบนจอ) บางครั้งได้ **resumed session** — `sessionResumptionUpdate` ที่ค้างในคิวของ session เก่าใส่ handle กลับหลัง `startFreshSession` ล้างไปแล้ว
**แก้:** ลบ #8 #9 และขยะ #5 #11 (`forget_memory`, เหลือ 3 ข้อ) • facts จากตัวจัดระเบียบ importance ≤ 3 (`consolidate::kMaxImportance`) + prompt ตัวจัดระเบียบข้ามเสียงวิทยุ/ทีวี/คำสั่งทดสอบ •
system prompt: บันทึกเฉพาะสิ่งที่ผู้ใช้พูดถึงตัวเองชัดเจน, core memory / บทสนทนาล่าสุด "อย่ายกขึ้นมาเองตอนทักทาย" • `_freshPending`: ไม่รับ handle จนกว่า session ใหม่ ready
**ทดสอบบนบอร์ด:** `new` + "สวัสดี" 4 รอบ = new session ทุกรอบ ไม่มีการค้นเรื่องโตเกียว (ก่อนแก้รอบแรกยังค้น "ทริปโตเกียว") · host tests 36 ชุด / 1,596 checks
(สังเกต: ข้อความที่พิมพ์ผ่าน `ask` กับ 3.1 Flash Live ไม่มี `[Chat] ai:` — ไม่มี output transcription สำหรับ text turn จึงไม่ถูกบันทึกเป็นประโยคของ AI)

## T053: รีวิวรอบ 2 — เสียงช่วงปลุกหาย, VAD ค้างเมื่อพัดลมเปิด, millis() วนกลับ 49.7 วัน + บัคเล็ก

**วันที่:** 2026-10-16 · จากการรีวิวทั้งโปรเจครอบ 2 (ผู้ใช้สั่ง "แก้บัคทั้งหมด")
1. **เสียงที่พูดตอนกำลังปลุกหายช่วงท้าย** — เก็บเสียงระหว่างต่อ session ได้ 6 วิ (+1.5 วิก่อนปลุกด้วยเสียง) แต่ `sendPreroll()` ส่งรวดเดียว
   เข้าคิวส่งที่จุ 64 ก้อน (≈2.5 วิ) และเสียงไมค์ไม่รอช่องว่าง → ส่วนเกินถูกทิ้งเงียบๆ (นับใน `gemini_dropped`) · ต่อนาน 4 วิ = หาย ~1.4 วิ
   → **ทยอยส่งตามที่คิวว่าง** (`drainPreroll`, เว้น 4 ช่องให้ toolResponse) เสียงสดต่อท้ายใน ring (ลำดับไม่สลับ) และไม่จบประโยคระหว่างยังส่งค้าง
2. **VAD ค้าง "มีเสียงพูด" ตลอด** — ระดับเสียงพื้นหลังปรับเฉพาะก้อนที่ไม่ใช่เสียงพูด: เปิดพัดลม/เครื่องฟอกอากาศจนดังเกิน 2.5 เท่า
   = ทุกก้อนเป็น "เสียงพูด" ตลอดไป → ตื่นอยู่: ส่งเสียงไม่หยุด (โทเคน) และไม่พัก · หลับ: ตื่นเองซ้ำๆ
   → `vad::NoiseFloor` (`src/util/NoiseFloor.h`): ดังต่อเนื่องไม่มีช่วงเงียบ 10 วิ (`AGENT_VAD_NOISE_RISE_MS`) = เสียงพื้นหลัง ค่อยๆ ไต่ขึ้น
   (ไม่ใช้ตอนวิทยุดัง — มีตัวประมาณเสียงรั่วของวิทยุอยู่แล้ว) · host test `vad_noise_floor`
3. **`millis()` วนกลับทุก 49.7 วัน** (บอร์ดเปิดทิ้งไว้) — `now >= deadline` ค้าง: **แจ้งเตือน/ตัวจับเวลาไม่ดัง**, สถานะ/หน้าข้อมูลไม่อัปเดต,
   ตาไม่กระพริบ; `monoSec() = millis()/1000` กลับเป็น 0 → cool-down / หยุดพักค้าง · และแบบ signed ที่ deadline ไม่ถูกตั้งใหม่ก็ "เก่า" ได้:
   `_followUpUntil = 0` อ่านเป็น "ยังฟังต่อ" เมื่อเปิดเกิน 24.8 วัน (ไมค์ส่งไม่หยุด), `_nextAttempt` เก่า = **ต่อ Gemini ไม่ได้หลังพัก**
   ถ้าไม่เคยหลุดเลย 24.8 วัน, ข้อความ error "ถาวร" หายหลัง 24.8 วัน
   → `src/util/Deadline.h`: `deadline::reached()`, `elapsed()`, `Timer` (ปลดตัวเองเมื่อหมดเวลา ไม่มีวัน "เก่า") ใช้กับ follow-up, tool busy,
   radio settle, ข้อความ/คำใบ้/อารมณ์บนจอ, ตา, หน้าข้อมูล, หน้าวิทยุ · `monoSec()` ใช้ `esp_timer_get_time()` (64-bit) ·
   Live client เริ่มต่อทันทีเมื่อ `start()` · host test `deadline_wrap`
4. **เสียงยืนยัน (`playTone`) ตั้งธง "จบคำตอบ"** — ถ้า `set_volume` เล่นเสียงตอนคำตอบกำลังมา เสียงคำตอบเริ่มเล่นโดยไม่รอ jitter buffer (กระตุกบนเน็ตช้า)
   → เสียงของ AI เขียนผ่าน `writeVoice()` ที่ล้างธงนั้น
5. **นาฬิกาซิงก์แล้วบทสนทนาก่อนซิงก์หายจาก prompt** — `_episodes.open()` ซ้ำล้าง working memory → `EpisodicLog::reloadDays()` โหลดเมื่อวาน/วันนี้แล้ววางเทิร์นของ boot นี้ต่อท้าย (ไม่ซ้ำ)
6. **แจ้งเตือนที่พลาดตอนเครื่องปิดดังตอนบูตว่า "ถึงเวลา"** → ช้าเกิน 15 นาที = "การแจ้งเตือนที่ตั้งไว้ DD/MM HH:MM ผ่านไปแล้ว (ตอนนั้นเครื่องปิดอยู่)"
7. **`recall_conversation` อ่านไฟล์ได้ถึง 90 วันใน agent loop** → งบอ่าน 384 KB (`maxScanBytes`) วันนี้อ่านเสมอ วันเก่าข้ามเมื่อเกิน + ตอบ `searched_days`
8. **Studio เรียก `root.after()` จาก worker thread** (ทดสอบ URL วิทยุ, build/upload) — Tk ไม่ thread-safe → ส่งผ่าน event queue (`call_in_ui`)
9. เล็กน้อย: ตัวกรอง transcript ลบคำอังกฤษจริงที่มี "function" (เช่น functional) → ลบเฉพาะชุดคำ scaffolding (`TranscriptClean.h`, test) •
   ผล web tool ที่ parse ไม่ได้ → ตอบ error แทน response ว่าง (แจ้งเตือนราคาว่างไม่ประกาศ) • ความยาว API key ขั้นต่ำใช้กฎเดียวกันทุกที่ (> 20)
**host tests:** 36 ชุด / 1,594 checks ✓ · build ผ่าน (RAM 25.6%, Flash 27.9%)

## T052: รีวิวโปรเจค — UTF-8 ในโน้ต, บัฟเฟอร์ไมค์, reboot ตัดการปิด session, save settings ซ้อนกัน

**วันที่:** 2026-10-16 · จากการรีวิวทั้งโปรเจค (ผู้ใช้สั่งแก้ 3 จุดหลัก + งานเล็กที่เสี่ยงต่ำ)
1. **โน้ตไม่มีหัวข้อ** → หัวข้อ = `content.substring(0, 40)` ตัดเป็น**ไบต์** (ไทย 3 ไบต์/ตัว) → UTF-8 เสียใน `notes.json` และใน toolResponse (WebSocket text ที่ UTF-8 เสีย = เซิร์ฟเวอร์ปิดได้ด้วย 1007)
   → ตัดตามขอบตัวอักษร (`utf8::clampToBoundary`) + ซ่อมหัวข้อเก่าที่เสียตอนโหลด (`utf8::completeLength`, host test `utf8_complete_length`)
2. **บัฟเฟอร์ไมค์ 64 KB (~2 วิ)** แต่ loop ของ agent ค้างได้ ~1.7 วิตอน TLS handshake ของ Live (`geminiIO` priority 5 > agent 4) = ช่วงเพิ่งปลุกที่ผู้ใช้กำลังพูด → **256 KB (~8 วิ, PSRAM)**
3. **`reboot` ทาง console** บังคับรีสตาร์ทที่ 4 วิ แต่ agent ใช้ได้ถึง ~5.7 วิ (close handshake 3.5 + flush ความจำ 2 + 0.2) → session ค้างบนเซิร์ฟเวอร์ (T035/T045) → **fallback 8 วิ**
4. **`Settings::update`** เขียน NVS/SD นอกล็อกด้วยสำเนาของตัวเอง → UI (เสียง/สถานี) กับ agent บันทึกพร้อมกัน สำเนาเก่าอาจลงทีหลัง → **`_saveLock`** หนึ่งคนเขียนต่อครั้ง และอ่านค่าล่าสุดในคิวของตัวเอง
5. **`set agent` / `set user` ทาง console** ตัด `strncpy` กลางตัวอักษร → ตัดตามขอบ UTF-8
6. **`.gitattributes`** (`* text=auto eol=lf`, `*.bat` CRLF, ไฟล์รูป/ไบนารี) — เลิกคำเตือน "LF will be replaced by CRLF" ทุก commit (index เป็น LF อยู่แล้ว ไม่มีไฟล์เปลี่ยน)
**ทดสอบบนบอร์ด:** โน้ตไทยไม่มีหัวข้อ → หัวข้อ "ทดสอบโน้ตภาษา" (ครบตัว) + ให้ AI อ่านรายการโน้ต session ไม่หลุด · `set agent` ชื่อไทยยาว → "ผู้ช่วยส่วนตัวอ" setup ผ่าน (คืนเป็น "จาวิส") · `reboot` → ปิด session แล้วรีสตาร์ทใน 0.7 วิ · PSRAM ว่าง 6.2 MB, RAM ภายใน 109 KB (ต่ำสุด 95)

## T051: แตะปลุกแล้วคำแรกหาย + AI เปิดวิทยุซ้ำตอนถามเรื่องอื่น + ไมค์ตอนหลับ/พักจอ

**วันที่:** 2026-10-16 · **ผู้ใช้:** (1) "แตะหน้าจอ AI ขึ้นว่ากำลังฟัง แต่พูดทันทีคำแรกๆ AI ไม่ได้ยิน" — พูด "ราคาทองคำวันนี้" ได้ `[Chat] user: คำปัจจุบัน`
(2) ถามราคาทอง AI ตอบ "เปิดวิทยุ 93.5 ให้แล้ว... ส่วนราคาทอง..." (3) "ตอนหลับไมค์ถูกปิดเอง ... อยากให้ตอนหลับไมค์เปิด พักหน้าจอไมค์ปิด แตะตอนพักแล้วไมค์เปิด"

1. **คำแรกหาย:** ปลุกด้วยเสียงเก็บเสียงช่วงต่อ session ไว้ส่งตาม (`_wakeBuffering`) แต่**ปลุกด้วยการแตะไม่เก็บ** — ต่อใช้ 2–4 วิ (log: แตะ 00:06:52, ready 00:06:56) คำที่พูดช่วงนั้นหาย
   → แตะปลุกก็เก็บ (ล้างเสียงก่อนแตะ) และ**ส่งเฉพาะถ้ามีเสียงพูด** (`_wakeHeard`) · บัฟเฟอร์ 2 → 6 วิ (PSRAM) · ก่อนปลุกด้วยเสียงเก็บ 1.5 วิเหมือนเดิม
2. **เปิดวิทยุซ้ำ:** session ที่ resume จำว่าเพิ่งเปิดวิทยุ + transcript ไม่ชัด → โมเดลเรียก `play_radio` อีก (สถานีเดิมถูก restart)
   → สถานีเดิมที่เล่นอยู่ = ไม่ restart ตอบ `already_playing` + note "ไม่ต้องพูดถึงวิทยุ" · prompt บอก "ตอนนี้วิทยุกำลังเล่น: X (เรียก play_radio เฉพาะเมื่อประโยคล่าสุดขอ)"
   · transcript เป็นอักษรลาว (`ລາຄາທອງຄຳ...`) = การถอดเสียงของ Gemini เดาภาษาผิด (ไทย/ลาวใกล้กัน) ตัวโมเดลเข้าใจถูก — แสดงผลอย่างเดียว
3. **ไมค์:** ในโค้ดตอนหลับไมค์ไม่ได้ปิด แต่**ไอคอนไมค์ตอนเปิดเป็นสีเทาจางดูเหมือนปิด** และตอนวิทยุดังการปลุกด้วยเสียงต้องดังกว่าเสียงรั่ว
   → ไอคอน "เปิด" = ไมค์สีเขียว (ฟังอยู่ = ฟ้า, ปิด = แดง+ขีด) · **พักหน้าจอ (นาฬิกา) = ปิดไมค์** (gate `!_powerSave`) แตะ = ตื่น + ไมค์เปิด · หลับ = ไมค์เปิด
   · เปลี่ยนสถานีตอนหลับเคยปลุกเอง ("Waking up (voice)" ตอนแตะสถานีถัดไป) → วิทยุเริ่มเล่นใหม่ = เรียนรู้เสียงรั่วใหม่ 2.5 วิก่อนรับการปลุก
**ทดสอบบนบอร์ด:** เปลี่ยนสถานีตอนหลับไม่ตื่น · แตะปลุกเงียบไม่ส่งอะไร · "ราคาทองคำวันนี้" ระหว่างวิทยุ = get_market_quote อย่างเดียว ไม่พูดถึงวิทยุ · พักจอ → แตะ → ตื่น
(การพูดทันทีหลังแตะต้องทดสอบด้วยเสียงจริงโดยผู้ใช้)

**รอบ 2 (ผู้ใช้: "มันยังมั่วๆอยู่"):** แตะปลุกแล้วพูดทันทีได้ยินครบแล้ว ("ราคาทองคำปัจจุบัน") แต่
- AI ยังเปิดวิทยุซ้ำ แม้ได้ note "เล่นอยู่แล้ว" — session ที่ **resume** มีคำสั่ง "เปิดวิทยุ" ค้างใน context พอเสียงไม่ชัด (transcript "a sweet girl" = เนื้อเพลง) ก็ทำซ้ำทั้งเทิร์นก่อน
  → หลัง `play_radio` ตื่นครั้งถัดไป = **session ใหม่** (`_freshAfterRadio` → ล้าง resume handle ตอนพัก; ความจำระยะยาว/prompt ยังอยู่) · เรียกสถานีที่เล่นอยู่ซ้ำ = **error** "ไม่ได้ทำอะไร ห้ามพูดว่าเปิดวิทยุ"
- ตื่นเองตอนกด "+" บนหน้าวิทยุ: ระดับเสียงตั้งที่ codec (หลัง `radioOutLevel`) ลำโพงดังขึ้นแต่ค่าเสียงรั่วที่เรียนไว้ยังเป็นของระดับเดิม → **เปลี่ยนระดับเสียง = เรียนรู้ใหม่ 2.5 วิ** · ตื่นจากเสียงตอนวิทยุเล่นมี log `[Mic] ปลุกด้วยเสียงขณะวิทยุเล่น: ระดับ / คาดว่ารั่ว / เกณฑ์`
- สถิติ "จบประโยค" หลังปลุกด้วยเสียงเป็นของประโยคก่อน → `beginUtterance` ก่อนส่งบัฟเฟอร์
**ทดสอบบนบอร์ด (ลำดับเดียวกับ log ผู้ใช้):** เปิดวิทยุ → "+" 2 ครั้งตอนหลับ ไม่ตื่น 20 วิ → แตะ + "ราคาทองคำวันนี้" = new session, get_market_quote อย่างเดียว ไม่พูดถึงวิทยุ

## T050: เปิดวิทยุแล้ว AI ฟังเสียงวิทยุและตอบ + ตื่นเอง + เปิดสถานี 1 ทุกครั้ง

**วันที่:** 2026-10-15 · **ผู้ใช้:** "ช่วงแรกที่สั่งเปิดวิทยุ เสียงวิทยุดังตามระดับเสียง 80% AI จะฟังเสียงวิทยุอยู่สักพักและตอบเสียงจากวิทยุด้วย · อยากให้จำสถานีล่าสุด ปัจจุบันล็อกที่ Station 1 ทุกครั้ง"
**จาก log ผู้ใช้:**
1. หลัง AI ยืนยันสถานี → `[Mic] ฟังต่อ 6 วิ หลัง AI ตอบ` → ไมค์ส่งเสียงดีเจ 18.7 วิ → `[Chat] user: ที่อยู่เรื่อยๆ ครับ...` (เสียงวิทยุ) → พักได้หลัง 50 วิ เพราะ `_vadOpen` ค้าง
2. ตอนพักกับวิทยุ: `Waking up (voice)` ซ้ำๆ ระดับ 0.005–0.008 ไม่มี transcript (ช่วงเพลงเบา ค่าเสียงรั่วที่คาดไว้ต่ำ เกณฑ์ ×3 จึงผ่าน)
3. โค้ดจำสถานีถูกแล้ว แต่โมเดลใส่ station เอง (เช่นเลข 1 หรือคำกลางๆ) เพราะ declaration ไม่ชัด
**แก้:** `play_radio` → `requestSleep()` (พักหลังพูดจบ, ไม่เปิดช่วงฟังต่อเมื่อ `_sleepPending`, `_awaitingReply` หลังส่ง toolResponse กันพักก่อนเสียงตอบมา) ·
วิทยุเริ่มจากจอขณะตื่นและว่าง → พัก · `RADIO_WAKE_MIN_LEVEL` 0.02 · prompt บอกสถานีล่าสุด + "ไม่ระบุ = ไม่ใส่ station" + กรองคำกลางๆ · log args ของ tool
**ผล (บอร์ด):** ดู [[12-Internet-Radio#เปิดวิทยุแล้วพักทันที + จำสถานีล่าสุด (v3.4, T050)]] · หมายเหตุ: สถานี 94 Bangkok Smile หลุดแล้วต่อใหม่ทุก ~15 วิ (ฝั่งสถานี — ต่อใหม่สำเร็จเอง)

## T049: เลิกใช้ Google Search + ประเมิน DuckDuckGo + ข่าวตามหัวข้อได้ข่าวเก่า

**วันที่:** 2026-10-15 · **ผู้ใช้:** "ไม่ต้องใช้ Search ของ google ตรวจสอบและเปลี่ยนไปใช้ duckduckgo ว่าใช้งานได้ฟรีหรือไม่"
**ประเมิน DuckDuckGo (ทดสอบจาก PC):**
| ช่องทาง | ผล |
|---|---|
| `api.duckduckgo.com` Instant Answer (ทางการ, ฟรี, ไม่ต้อง key) | ได้เฉพาะบทคัดย่อสารานุกรมภาษาอังกฤษ (Bangkok, Python) — คำถามไทย/ข่าว/ราคา = ว่าง · ซ้ำกับ `search_knowledge` (Wikipedia ไทย+อังกฤษ) |
| `html.duckduckgo.com/html` (ไม่ใช่ API) | 2 ครั้งแรกได้ผล 10 รายการ จากนั้น**ทุกคำค้น HTTP 202 หน้าตรวจบอท ("anomaly")** |
| `lite.duckduckgo.com` | หน้าตรวจบอทตั้งแต่ครั้งแรก |
→ **ไม่มี API ค้นเว็บฟรีของ DuckDuckGo** และหน้า HTML กันโปรแกรมอัตโนมัติ — ไม่นำมาใช้ (ไม่หลบระบบตรวจบอท)

**ทำแทน:** ปิด Google Search เป็นค่าเริ่มต้น (`googleSearch = false`, บอร์ดผู้ใช้ `set search 0`) · prompt สอน AI ว่าเรื่องล่าสุด (ผลกีฬา หวย เหตุการณ์ ราคาทองไทย) ให้ใช้ `get_news` ระบุ topic แล้วบอกวันที่ ข้อเท็จจริงใช้ `search_knowledge` หาไม่ได้ให้บอกตรงๆ ห้ามเดา
**ข่าวเก่า:** ทดสอบ "ผลบอลแมนยูนัดล่าสุด" → AI เล่าแมตช์ ก.พ. / พ.ค. เพราะ Google News เรียงตามความเกี่ยวข้องย้อนหลังหลายเดือน
- แก้ 1: topic ค้น `when:7d` ก่อน (ไม่เจอค่อยค้นทุกช่วง, `range` บอก AI)
- แก้ 2 (ลองเรียงใหม่สุดจาก 40 ข่าว → ข่าว UCL ทั่วไปดันข่าวแมนยูตก): เอา **8 ข่าวที่เกี่ยวข้องสุด** แล้วเรียงใหม่สุดก่อน → "แมนยูเสมอสเปอร์ส 1-1 เมื่อ 11 ต.ค." · ทองคำแท่ง: 15 ต.ค. ขึ้นก่อน
**ถ้าอนาคตต้องการค้นเว็บจริง:** API ที่มีโควตาฟรีแต่ต้องสมัคร key เช่น Brave Search API / Tavily — หรือผูก billing ให้ Google Search (ทั้งโปรเจกต์รวมการคุยด้วยเสียงจะคิดเงิน ~$1.4/ชม.)

## T048: Google Search ขึ้น "quota เต็ม" ตลอด ตั้งแต่ 14 ต.ค. — key ไม่มีสิทธิ์ใช้ Search + การตรวจด้วย REST ผิด

**วันที่:** 2026-10-15 · **ผู้ใช้:** "Search เอาไว้ทำอะไร ทำงานตอนไหน เพราะขึ้นว่า quota เต็มตลอดเวลา ตั้งแต่เมื่อวานจนปัจจุบัน"

**Search ทำอะไร / ทำงานตอนไหน:** บอร์ดแค่ประกาศ `{"googleSearch":{}}` ใน setup ของ Live session — ตัวโมเดล**เลือกเอง**ระหว่างคุยว่าจะค้นเว็บเมื่อไหร่
(คำถามที่ tools ในเครื่องไม่ครอบคลุม เช่น ผลบอล, ข่าวเชิงลึก, ราคาทองไทยเป็นบาท, ผลประกาศเศรษฐกิจ) แล้วค้นบนเซิร์ฟเวอร์ Google บอร์ดไม่ได้เรียกเอง
**ทำไมเต็มตลอด:** เซิร์ฟเวอร์ปิด session ด้วย `1011 exceeded your current quota` **ภายใน 0.8 วิหลังส่ง setup** — ยังไม่ทันค้นอะไร = ไม่ใช่ "ใช้จนหมด"
แต่โปรเจกต์ของ key **ไม่มีโควตา Search สำหรับ Live** (limit 0 หรือไม่ได้เปิด) ซึ่งตรงกับที่เห็นมาตั้งแต่ T028 ทุกโมเดล ทุกครั้ง
- เอกสารราคา (2026-10): Live 3.8 / 3.1 Flash Live free tier = Search "Supported"; Flash-Lite / Flash (REST) free tier = **"Not available"**; paid = 5,000 ครั้ง/เดือนฟรีรวมทุก Gemini 3.x แล้ว $14/1,000
- ตรวจลิมิตจริงของโปรเจกต์: https://ai.dev/rate-limit (ลิงก์ในข้อความ error) — ถ้า Search = 0 ต้องเปิด billing หรือปิด Search (`set search 0` / เมนู "ค้นหาเว็บ")

**ข้อผิดพลาดใน T045 (แก้แล้ว):** การตรวจด้วย REST (Flash-Lite + googleSearch) ได้ 429 **เสมอ**สำหรับ key free tier เพราะ REST ไม่มี Search เลย
→ สรุปว่า "โควตาหมด" ทุกครั้ง แม้ต้นเหตุจริงเป็น session ค้างหลังรีบูต · ข้อสรุปเดิมใน T028 ("REST 429 = grounding หมด") ก็ผิดด้วยเหตุผลเดียวกัน
**แก้:** ตัด REST check ออก ให้ Live ตัดสินเอง (`search::Gate`): quota ตอนมี Search → ต่อใหม่ไม่มี Search →
ใช้ได้ = Search ใช้ไม่ได้จริง (ปิด 6 → 12 → 24 → 48 ชม. ถ้าล้มติดกัน, NVS `rt`: `srchoff` + `srchn`) · quota เหมือนกัน = ไม่ใช่ Search · session ที่มี Search ใช้ได้ = ล้างตัวนับ
Studio `apitest` อธิบายว่า 429 ของ Flash-Lite บน free tier ไม่ได้แปลว่า Search ของ Live ใช้ไม่ได้
**ทดสอบบนบอร์ด:** `searchretry` → setup มี Search → 1011 ใน 0.8 วิ → ต่อใหม่ไม่มี Search → ready → `[Search] quota with Google Search, fine without it -> Search off for 6 h (1 in a row, kept across reboots)`

**ผู้ใช้แย้ง (ภาพหน้าโมเดลใน AI Studio):** "ตัว live ทุกโมเดลรองรับ Search grounding" — ถูก: "Supported" = ความสามารถของโมเดล แต่ไม่ได้บอกโควตาของโปรเจกต์
→ พิสูจน์เพิ่มด้วย `setupmode searchonly` (ใหม่: setup มีแค่ model + `googleSearch` = **140 ไบต์** ไม่มี prompt / tools / VAD):
| โมเดล | ผล |
|---|---|
| gemini-3.1-flash-live-preview | 1011 quota ใน 0.5 วิ |
| gemini-3.8-live | 1011 quota |
| gemini-3.8-live-extended-thinking | 1011 quota |
ส่วน setup เต็ม (prompt 6.8 KB + 42 tools) แต่ไม่มี Search → ready ทุกครั้ง ⇒ **โปรเจกต์ของ key นี้ถูกปฏิเสธ Search grounding ใน Live ทุกโมเดล** ไม่เกี่ยวกับ setup ของเรา
สิ่งที่ผู้ใช้ทำได้: เปิด https://ai.dev/rate-limit (ล็อกอินบัญชีเดียวกับ key) ดูแถว Grounding with Google Search / Search · ตรวจว่าโปรเจกต์เป็น free หรือผูก billing ·
ลองสร้าง key ใหม่ในโปรเจกต์อื่น แล้ว `setupmode searchonly` (ปุ่ม "ทดสอบ Search" ใน Studio) — ขึ้น `[Diag] SEARCH ONLY setup accepted` = ใช้ได้

## T047: v3.4.0 ต่อ Gemini ไม่ได้ - TLS handshake -0x004E / -0x004C (keep-alive pointer ค้าง)

**วันที่:** 2026-10-15 · ทดสอบบนบอร์ดหลังแฟลช v3.4.0: Wi-Fi ต่อได้ เวลา sync ได้ tools HTTPS (บางจาก, `apitest` ไป host เดียวกัน) ใช้ได้ แต่ Live WebSocket ล้มทุกครั้ง
`esp-tls-mbedtls: mbedtls_ssl_handshake returned -0x004E` (NET_SEND_FAILED) / `-0x004C` (NET_RECV_FAILED), 1–8 วิหลังเริ่มเชื่อมต่อ
**แยกสาเหตุ (bisect บนบอร์ด):** v3.3.0 ต่อได้บนเน็ตเดียวกัน · v3.4 + `keymode query` ยังล้ม (ไม่ใช่ header) · v3.3 + โค้ด agent/ai ของ v3.4 ต่อได้ → ต่างแค่ layout หน่วยความจำ (`SettingsData` เล็กลงหลังถอด MT5)
**ต้นเหตุ:** `esp_transport_ssl_set_keep_alive(_ssl, &ka)` เก็บแค่ **pointer** (`esp_tls_cfg_t::keep_alive_cfg`) และอ่านใหม่ทุกครั้งที่ connect แต่ `ka` เป็นตัวแปร local ใน `GeminiLiveClient::begin()`
→ ตอน connect อ่านค่าขยะจาก stack ที่ถูกใช้ซ้ำ → ตั้ง TCP keep-alive ผิด (idle/interval/count มั่ว) → socket ถูกตัดกลาง handshake · v3.3 รอดเพราะบังเอิญ stack ตรงนั้นยังเป็นค่าที่ใช้ได้
**แก้:** ย้ายเป็นสมาชิก `GeminiLiveClient::_keepAlive` (อายุเท่า transport) — หลังแก้: setup complete ใน ~2.8 วิ ทุกครั้ง
**บทเรียน:** API ของ ESP-IDF ที่รับ pointer ของ config (`*_set_keep_alive`, `cert_data`, ...) ต้องดูว่า copy หรือเก็บ pointer — `esp_transport_ws_set_config` copy เอง, `ssl_set_cert_data` เก็บ pointer (ใช้ค่าคงที่ใน flash จึงปลอดภัย)

**ยืนยันบนบอร์ดพร้อมกัน:**
- T045: รอบ bisect เจอ quota ตอนมี Search → REST check = 429 → บันทึกลง NVS · boot ถัดไป **ไม่ชน quota เลย** (`search_state: "quota"`, เหลือ ~5.9 ชม.)
- T046: `get_oil_price` (มีผล 9 ต.ค. 05.00 น., 6 วันก่อน, `change_at_last_adjustment`), `get_weather` (`us_aqi_pm25` 81, PM2.5 26), `get_market_quote` (PTT `market_open:false`, `delayed_min:15`; ทอง/BTC/USDTHB เปิด), `get_news` (`published` + `age_hours`), `as_of` ครบทุกตัว
- เวลาบน hotspot มือถือ: weather 18 วิ (3 TLS handshakes), quote 4 ตัว 11 วิ, news 8 วิ, oil 5 วิ

## T046: tool น้ำมันบอกวันที่ไม่ตรงปัจจุบัน + ตรวจความถูกต้องของ tools ทั้งหมด + รอผล Search

**วันที่:** 2026-10-15 · **ผู้ใช้:** "ตรวจสอบความถูกต้องของ tool ต่างๆทั้งหมด เช่น tool น้ำมัน วันที่ไม่ตรงปัจจุบัน" และ "ระวังที่รอผล Search"
**วิธีตรวจ:** เรียก API จริงทุกตัวจาก PC (บอร์ดต่อ Wi-Fi ไม่ได้ตอนนั้น) แล้วเทียบกับโค้ดที่แปลงผล — รายละเอียดใน [[11-Data-Tools-and-Cards#ความถูกต้องของวันที่ / เวลาในผลลัพธ์ (ตรวจ 2026-10-15 กับ API จริง — T046)]]
- **น้ำมัน (ต้นเหตุที่ผู้ใช้เห็น):** API บอก `OilRemark2` = "ราคามีผล ณ วันที่ 9 ต.ค. 69" และ `PriceYesterday` = ราคาก่อนปรับ → tool เดิมเรียกว่า "เมื่อวาน" และหัวการ์ด "วันนี้"
- PM2.5 ใช้ AQI รวม (โอโซน) · ราคาหุ้นนอกเวลาไม่บอกว่าเป็นราคาปิด · ข่าวไม่มีวันที่ · ปฏิทินพังถ้านาฬิกายังไม่ซิงก์
- ผ่าน (ไม่ต้องแก้): พยากรณ์อากาศ (timezone ไทย, วันแรก = วันนี้), geocoding, ipwho.is, ค่าเงิน, สแกนหุ้น, Wikipedia, Fear & Greed, เวลาโลก/เครื่องคิดเลข/แปลงหน่วย (host tests)

**รอผล Google Search:** Search ทำงานบนเซิร์ฟเวอร์และไม่ส่งอะไรมาจนได้คำตอบ (มัก 10–20 วิ) แต่บอร์ดขึ้น "AI ไม่ตอบ ลองพูดอีกครั้ง" ที่ 8 วิ และเลิกแสดงหน้า "กำลังคิด" ที่ 12 วิ
→ ผู้ใช้พูดซ้ำ = ตัดคำตอบที่กำลังมา · **แก้:** session ที่มี Search และได้ยินคำถามแล้ว (มี transcript) รอ 25 วิ (`AGENT_NO_REPLY_SEARCH_MS`) ทั้งข้อความเตือนและหน้ากำลังคิด
· การตรวจโควตา Search (T045) ไม่ยิงซ้ำภายใน 10 นาทีหลังผล "ใช้ได้" (`kRecheckSec`) — กัน session ค้างที่ยังอยู่หลายนาทีทำให้ตรวจวน

## T045: "โควตา Google Search หมด" ขึ้นทุกครั้งหลัง boot

**วันที่:** 2026-10-15 · **อาการ (ผู้ใช้):** "มันมักขึ้น search ติดโควต้า ตอน boot ใหม่"
**สาเหตุ (จากโค้ด — ตอนตรวจบอร์ดต่อ Wi-Fi ไม่ได้ จึงยังไม่ได้เก็บ log จริง):**
1. การปิด Search 6 ชม. (T028) เก็บเป็น `millis()` ใน RAM → รีบูตแล้วหาย → session แรกหลัง boot เสนอ Search อีก → ถ้าโควตา grounding หมดจริงก็ชน + ขึ้นข้อความซ้ำ**ทุก boot**
2. รีบูตแบบไม่มี close handshake (ถอดไฟ, ปุ่ม RESET, แฟลช, watchdog) ทิ้ง session เก่าค้างบนเซิร์ฟเวอร์ (T035) → Live ปิดด้วย `1011 ... exceeded your current quota` ข้อความเดียวกัน
   → โค้ดเดิมเห็น quota ตอน setup มี Search ก็**โทษ Search ทันที** ทั้งที่ Search ไม่ได้หมด

**แก้ (`src/agent/SearchGate.h`, host test `search_gate`):**
- quota ตอน setup มี Search = **สงสัย** เท่านั้น: ต่อใหม่ทันทีโดยไม่มี Search (คุยได้เลยเหมือนเดิม) และไม่ขึ้นข้อความบนจอ
- `TextModelClient::submitSearchCheck()` ยิง REST 2 ครั้งด้วย Flash-Lite: ping ธรรมดา → ping ที่มี `tools:[{googleSearch:{}}]` (แบบเดียวกับ `apitest`)
  - **429** = โควตา grounding หมดจริง → ปิด Search 6 ชม. + ข้อความ "โควตา Google Search หมด" + **บันทึกเวลาสิ้นสุด (epoch) ใน NVS `rt`/`srchoff`** → รีบูตแล้วยังปิดอยู่ (ก่อน SNTP sync ถือว่ายังปิด)
  - **200** = Search ใช้ได้ → error เมื่อกี้มาจากอย่างอื่น (เช่น session ค้าง) → เปิด Search ตั้งแต่ session ถัดไป
  - ping ธรรมดาก็ล้ม / เน็ตล่ม = บอกไม่ได้ → ปิด Search ไว้ไม่เกิน 30 นาที
- ยืนยันก่อน SNTP sync → บันทึกลง NVS เมื่อนาฬิกาพร้อม · หมดเวลา → ลบออกจาก NVS เอง · `searchretry` / `set search 1` / ปุ่มใน Studio = ล้างทั้งหมด
- diag: `search_state` (`ok` / `checking` / `quota`), `search_off_s` · log `[Search] ...`

**ตรวจบนบอร์ด:** หลังแฟลช ดู log ตอน boot: ถ้าขึ้น `[Search] Grounding works (REST 200)` แปลว่าเป็นกรณี session ค้าง (ข้อ 2)
ถ้าขึ้น `Grounding quota used up (REST 429)` = โควตาหมดจริง → รีบูตอีกครั้งแล้วต้อง**ไม่**ขึ้นข้อความซ้ำ และ `diag` แสดง `search_state: "quota"`

## T044: เสียง AI ตอบกลับกระตุก - jitter buffer เล็ก + WebSocket อ่าน header ผิดจังหวะ

**วันที่:** 2026-10-15 · **อาการ (ผู้ใช้):** "เสียงที่ AI ตอบกลับมา บางครั้งมันกระตุก"
**วัด:** เพิ่ม diag `voice_underruns`, `voice_last_gap_ms`, `voice_prebuffer_ms`, `audio_out_gap_max_ms`, `agent_loop_max_ms`, `ws_read_max_ms`, `ws_write_max_ms` + log `[Agent] loop held N ms (slowest: …)` แล้วให้ AI เล่านิทานยาวๆ ผ่าน `ask` (hotspot มือถือ, RSSI −63)

| ผลวัด | ความหมาย |
|---|---|
| `audio_out_gap_max_ms` ≤ 6, `agent_loop_max_ms` ≤ 37 ระหว่างพูด | ลูปลำโพงและ agent task ไม่ได้ช้า |
| `ws_read_max_ms` 300–860 ms | ข้อความเสียงจาก Gemini หนึ่งก้อน (~1 วิของเสียง) ใช้เวลามาถึงครึ่งวินาที — ข้อมูลมาเป็นก้อนๆ |
| 3 gap ในเรื่องแรก (gap 30–108 ms) ที่ jitter buffer 120 ms | **สาเหตุ 1:** บัฟเฟอร์เล็กกว่าช่วงที่ข้อมูลขาด → เสียงหมดกลางประโยค → รอเติมใหม่ = กระตุก |
| `Server closed (17527): ALwAVwBX…` กลางคำตอบ | **สาเหตุ 2:** `esp_transport_ws` ของ IDF 4.4.7 อ่าน header ของ frame (2 + 2/8 ไบต์) ด้วยการอ่านครั้งเดียว ไม่วนจนครบ — ถ้า TLS record ตัดกลาง header จะได้ความยาวผิด → อ่านเหลื่อมไปกลางข้อมูลเสียง base64 แล้วเจอ "opcode close" ปลอม → หลุดการเชื่อมต่อ เสียงขาดกลางคำตอบ |
| `_flush` ค้างเมื่อ `generationComplete` มาหลังเสียงเล่นหมด | **สาเหตุ 3:** คำตอบถัดไปเริ่มเล่นทันทีโดยไม่มีบัฟเฟอร์เลย → ต้นประโยคกระตุก |

**แก้:**
1. **Adaptive jitter buffer** (`AudioManager`): เริ่ม 200 ms; เสียงหมดกลางคำตอบแล้วมีต่อภายใน 3 วิ = gap → บัฟเฟอร์ ×2 (สูงสุด 600 ms); ตอบครบ 5 ครั้งไม่มี gap → ลด 40 ms (ลดช้าๆ ไม่ให้วนกลับมา gap) · ค่าอยู่ใน RAM ตลอดการเปิดเครื่อง
2. **ตัวอ่าน WebSocket frame เอง** (`GeminiLiveClient::readOneFrame` + `readExact`): อ่านตรงจาก TLS transport แบบวนจนครบทุกไบต์ (header, ความยาว 16/64 บิต, mask, payload), ใช้ FIN บอกว่าข้อความจบ, ถ้าข้อความใหญ่เกินก็ยังอ่านทิ้งให้ครบเพื่อไม่ให้เหลื่อม, control frame > 125 ไบต์ = สตรีมเพี้ยน → ต่อใหม่ — ส่วน handshake และการส่งยังใช้ `esp_transport_ws` เหมือนเดิม
3. เคลียร์ `_flush` เมื่อเสียงหมดแล้ว + ไม่นับการขัดจังหวะ (`clearPlayback`) เป็น gap

**ผล:** 5 คำตอบยาว: gap 1 ครั้ง (ข้อความหนึ่งมาช้า 0.86 วิ → บัฟเฟอร์ขยับเป็น 400 ms เอง) จากเดิม 3 ครั้งในเรื่องแรก · ไม่มี close ปลอมอีก · หน่วงก่อนเริ่มพูดเพิ่ม ~0.1 วิ (เน็ตดีจะเริ่มเร็วกว่านี้ได้ถ้าลด `AUDIO_PREBUFFER_MS`)
**ข้อสังเกต:** ก้อนข้อมูลที่อ่านนาน (≤ 5 วิ ต่อ frame) ทำให้ I/O task ส่งเสียงไมค์ไม่ได้ช่วงนั้น — เห็น `gemini_dropped` 59 ครั้งหนึ่งหลังจบคำตอบ (เหมือนเดิมก่อนแก้ ยังไม่แก้)

**รอบ 2 (log จากผู้ใช้ 17:44–18:01):** ถามอากาศ/ราคาทองแล้วกระตุกเหมือนแผ่นเสียงสะดุด
- `[Agent] loop held 202 ms (audioIn)` ซ้ำๆ = คิวส่งเสียงไมค์เต็ม (> 2.5 วิค้าง) และ `Send failed … transport_poll_write` = ขาขึ้นค้าง 5 วิ → **แก้:** พอ AI เริ่มตอบ ทิ้งเสียงไมค์ที่ค้างส่ง (`discardQueuedMic`, เลข generation ต่อก้อน) · `audioStreamEnd` ไม่รอคิวแล้ว (ค้างไว้ส่งทีหลัง) · DMA ลำโพง 60 → 80 ms · แก้ตัวแปร `t0` ซ้อนใน `flushOutbox` ที่ผมทำพลาดรอบแรก
- บรรทัดสรุปต่อคำตอบ `[Audio] จบคำตอบ: …` เผยว่ารอบถัดมา: ลำโพงรอนานสุด 2–3 ms, ทิ้งไมค์ 0 ก้อน แต่ก้อนเสียงมาช้าสุด 1.2 วิ และราคาทองกระตุก 7 ครั้งทั้งที่บัฟเฟอร์ 600 ms
- **ต้นเหตุจริง: TCP receive window ของ lwIP ใน Arduino-ESP32 2.0.17 = 5,760 ไบต์** (`CONFIG_LWIP_TCP_WND_DEFAULT`, คอมไพล์มาในไลบรารีสำเร็จรูป แก้ตอนรันไม่ได้) → ความเร็วรับสูงสุด ≈ window ÷ RTT ≈ 57 KB/s ที่ RTT 100 ms ของ hotspot มือถือ แต่เสียง Gemini (24 kHz PCM16 เป็น base64 ใน JSON) ต้องการ ~64 KB/s → **เสียงมาช้ากว่าที่เล่น** บัฟเฟอร์เล็กเท่าไรก็กระตุก
- **แก้ (ที่ทำได้โดยไม่เปลี่ยน framework):** วัด "เน็ตส่งเสียงทัน X% ของเวลาจริง" ต่อคำตอบ แล้วตั้งบัฟเฟอร์คำตอบถัดไป = เสียงที่ขาด (ยาวเสียง × (1 − X)) + 20% สูงสุด 3 วิ — เน็ตช้าจะรอตอนต้นทีเดียวแทนการสะดุดหลายครั้ง, เน็ตเร็วจะลดกลับ ×0.8 ต่อคำตอบที่ไม่กระตุก
- **แก้ถาวร (ยังไม่ทำ):** build lwIP ใหม่ให้ window ใหญ่ (เช่น 32–64 KB) — ต้องย้ายไป Arduino 3 / pioarduino (`custom_sdkconfig`) หรือ Arduino เป็น component ของ ESP-IDF; หรือใช้ Wi-Fi ที่ RTT ต่ำ (บ้าน ~20–30 ms → ~200 KB/s เหลือเฟือ)

## T043: บอร์ดรีบูต task_wdt IDLE0 ขณะเปิดวิทยุ + เรียก tool ออนไลน์

**วันที่:** 2026-10-15 · log: `E task_wdt: ... - IDLE0 (CPU 0) ... CPU 0: webTools ... Aborting.` → `rst:0xc (RTC_SW_CPU_RST)`

**สาเหตุ:** Arduino-ESP32 เปิด `CONFIG_ESP_TASK_WDT_CHECK_IDLE_TASK_CPU0` (5 วิ) แต่ไม่เฝ้า CPU1 — core 0 มี audioOut/audioIn (prio 6), radio (4), webTools (2), textModel (1), LED, Wi-Fi
ตอนวิทยุเติมบัฟเฟอร์ ตัวถอดรหัสทำงานรวดไม่รอ และ webTools ทำ TLS handshake (คณิตศาสตร์หนัก บัฟเฟอร์ TLS อยู่ PSRAM ช้าลง) + แยก JSON ใหญ่ — idle task ของ core 0 ไม่ได้รันนานเกิน 5 วิ

**แก้:** `RadioPlayer` เรียก `vTaskDelay(1)` หลังถอดรหัสทุกเฟรม และย้าย `webTools` + `textModel` ไป **core 1** (prio 2/1 ต่ำกว่า agent 4, ui 3 จึงใช้เวลาว่างของ core 1) — core 0 เหลือเสียง วิทยุ Wi-Fi
ทดสอบ: วิทยุ + search_knowledge ×2 + market_overview + get_weather ซ้อนกัน 2 นาที ไม่รีบูต · รายละเอียด [[12-Internet-Radio#ทดสอบบนบอร์ด (2026-10-15)]]

## T042: รหัส Wi-Fi และ API key เก็บเป็นข้อความธรรมดาในแฟลช

**วันที่:** 2026-10-15 · **พบจาก:** อ่านพาร์ติชัน NVS (0x9000, 20 KB) ด้วย `esptool read_flash` — สคริปต์นับเฉพาะจำนวน ไม่แสดงค่า

| ก่อนแก้ | พบ |
|---|---|
| API key แบบข้อความ (`cfg/key`) | 1 |
| รหัส Wi-Fi ที่**ไดรเวอร์ Wi-Fi เก็บเอง** (`nvs.net80211/sta.pswd`) — Arduino ตั้ง `WiFi.persistent(true)` เป็นค่าเริ่มต้น | 4 จุด |

**แก้ (v3.2):**
1. `src/app/SecretBox.*` — AES-256-GCM; กุญแจ = SHA-256(label + MAC โรงงาน + eFuse `OPTIONAL_UNIQUE_ID`) ชื่อ key ใน NVS เป็น AAD (สลับช่องกันไม่ได้), IV สุ่มทุกครั้ง
2. `Settings` เก็บเป็น `pass_e` / `key_e` / `mt5tok_e` และเขียนใหม่เฉพาะเมื่อค่าเปลี่ยน (ลดการสึกของแฟลช)
3. `WiFi.persistent(false)` ก่อนใช้ Wi-Fi ทุกครั้ง
4. ย้ายข้อมูลเดิมอัตโนมัติครั้งเดียว: self-test การเข้ารหัส → `nvs_flash_erase()` ทั้งพาร์ติชัน (การลบ key ปกติแค่ทำเครื่องหมาย ข้อความยังค้างในแฟลช) → เขียนค่าทั้งหมดกลับแบบเข้ารหัส → อ่านกลับมาเทียบ ถ้าไม่ตรงจะคืนค่าแบบเดิมเพื่อไม่ให้ข้อมูลหาย
5. `config` มี `secretsSealed`, `secretsMigratedAtBoot`; Studio แสดง 🔒 ใต้ช่อง API key

| หลังแก้ | พบ |
|---|---|
| API key แบบข้อความ | 0 |
| `sta.pswd` | 0 |
| blob ที่เข้ารหัส `pass_e` / `key_e` | มี |

บูตซ้ำ 2 รอบ: `secretsSealed=true`, ไม่ย้าย/ล้างซ้ำ, Wi-Fi ต่อได้, เซสชัน AI พร้อม, key ยาว 53 ตัวเท่าเดิม

**ต่อยอด (v3.2, ตามที่ผู้ใช้ต้องการ):** ย้ายที่เก็บไปการ์ด SD — `Settings::attachSecretStore("/sdcard")` หลัง mount การ์ด
- มีการ์ด → ความลับอยู่ใน `/sdcard/agent/secrets.json` (blob เดิมเป็น base64, AAD ชื่อเดิม) และลบ `pass_e`/`key_e`/`mt5tok_e` ออกจาก NVS; ไม่มีการ์ด → NVS
- ลำดับความใหม่: NVS ได้ความลับเฉพาะตอนไม่มีการ์ด จึงถือว่าใหม่กว่า → ย้ายขึ้นการ์ดเมื่อเสียบการ์ด
- `ai-setup.txt` ที่รากการ์ด (`src/util/SetupFile.h`, host test `sd_setup_file`) → นำเข้า → เขียน 0 ทับ → ลบ; ข้ามเฉพาะค่าตัวอย่าง `<...>`
- ไฟล์ของบอร์ดอื่น (ถอดรหัสไม่ได้) จะไม่ถูกเขียนทับจนกว่าบอร์ดนี้จะได้รับค่าใหม่ — ย้ายการ์ดกลับไปบอร์ดเดิมยังใช้ได้
- ทดสอบบนบอร์ด: `config` → `secretsStore: "sd"`, `secretsMovedFromNvs` true ครั้งแรก/false ครั้งต่อไป, Wi-Fi + AI ทำงาน, key 53 ตัวครบ

**v3.4:** ถอด MT5 ออก → ความลับเหลือ `pass_e` / `key_e`; คีย์เก่า `mt5url`, `mt5tok`, `mt5tok_e`, `mt5trade`, `mt5lot` ถูกลบตอน boot (`Settings::kLegacyKeys`; token แบบข้อความธรรมดา `mt5tok` → ล้าง NVS ทั้ง partition แบบเดียวกับ migrate) และ `secrets.json` ที่ยังมี `mt5tok_e` ถูกเขียนใหม่ 1 ครั้ง

**ข้อจำกัด:** ไม่ใช่ flash encryption — คนที่มีทั้งบอร์ดและเฟิร์มแวร์นี้ยังคำนวณกุญแจได้ (MAC/eFuse อ่านได้เมื่อไม่ได้เปิด eFuse protection)
Flash encryption ของจริงต้องเผา eFuse (ย้อนกลับไม่ได้) และใช้ ESP-IDF build เอง จึงไม่ทำบนบอร์ดทดลอง

## T041: TLS ล้มเหลว -0x7F00 เมื่อเปิดหลายการเชื่อมต่อ - RAM ภายในไม่พอ

**วันที่:** 2026-10-15 · **อาการ:** กด "ทดสอบ API key" ระหว่าง AI กำลังต่อใหม่ → log `E esp-tls-mbedtls: mbedtls_ssl_setup returned -0x7F00`
(`MBEDTLS_ERR_SSL_ALLOC_FAILED`) และ `[Health] heap … (min 15 KB)` — ปุ่ม/tool ที่ใช้อินเทอร์เน็ตล้มเหลวเป็นครั้งคราว

**สาเหตุ:** SDK ที่คอมไพล์มากับ Arduino-ESP32 2.0.17 ตั้ง `CONFIG_MBEDTLS_INTERNAL_MEM_ALLOC=y` → ทุกการเชื่อมต่อ TLS
(Gemini Live, web tools, REST probe, จัดความจำ) จอง ~40 KB จาก RAM ภายใน (มีแค่ ~130 KB) เปิดพร้อมกัน 2–3 ตัวก็หมด

**แก้:** `src/main.cpp` เรียก `mbedtls_platform_set_calloc_free(tlsCalloc, heap_caps_free)` ก่อนเชื่อมต่ออะไร —
ก้อน ≥ 512 B ไป PSRAM, ก้อนเล็กอยู่ RAM ภายใน (AES/SHA hardware คัดลอกผ่าน bounce buffer ให้เองบน S3)

| | ก่อน | หลัง |
|---|---|---|
| RAM ภายในว่าง (idle) | 44–88 KB | ~127 KB |
| ต่ำสุดตอน apitest + ต่อ AI ใหม่ + 2 web tools พร้อมกัน | 15 KB + TLS ล้มเหลว | 85 KB, สำเร็จทั้งหมด |

เสียง/ความเร็ว: ถาม AI + `get_weather` ตอบปกติ (8.3 วิ เท่าเดิม)

## T040: พอร์ต tools จาก PersonalAIBot - field TradingView และข้อมูลที่ผ่านไปแล้ว

**วันที่:** 2026-10-15 · **เกี่ยวข้อง:** [[11-Data-Tools-and-Cards]]

| อาการ | สาเหตุ | แก้ |
|---|---|---|
| การ์ดวิเคราะห์หุ้นไม่มีแถว "ปันผล" | field `dividend_yield_recent` ของ scanner คืน `null` | ใช้ `dividends_yield_current` (PTT = 5.22%) |
| การ์ดวิเคราะห์ + `fundamentals` ตัดแถว P/E ทิ้ง | การ์ดมีได้ 8 แถว | ถ้าขอปัจจัยพื้นฐาน แสดงเทคนิคแค่ RSI/MACD/EMA50/EMA200 |
| สัญญาณ "กลางๆ" เป็นสีเขียว/แดง | ใช้สีตามเครื่องหมาย (score 0.06) | สีเทาเมื่อ -0.1 < score < 0.1 (เกณฑ์เดียวกับข้อความ) |
| ปฏิทินเศรษฐกิจ "สัปดาห์นี้" มีแต่ข่าวที่ประกาศไปแล้ว | feed เป็นทั้งสัปดาห์ | การ์ดแสดงเฉพาะที่ยังไม่ถึง (เผื่อ 2 ชม.), JSON ยังมีครบพร้อม `done: true` |
| ชื่อเรื่องยาวเกินการ์ด ("ทองคำ (USD/ออนซ์) • หลายกรอบเวลา") | ชื่อ alias ยาว | ย้าย "ทุกกรอบเวลา" ไปบรรทัดรอง |

ข้อสังเกต: ระหว่างทดสอบเห็น `Server close 22549 (transient): <ข้อความอ่านไม่ออก>` 1 ครั้ง หลังส่ง toolResponse — ระบบ resume
เซสชันต่อเองและตอบครบ ทดสอบซ้ำ 3 บทสนทนาไม่เกิดอีก (เฝ้าดูต่อ ถ้าเจอบ่อยให้เก็บ log เต็ม `[Gemini]`)

## T039: บอร์ดรีบูตเอง CORRUPT HEAP หลัง error เครือข่าย - race ใน esp_websocket_client

**วันที่:** 2026-10-15 · log จากผู้ใช้ (Wi-Fi "MyHome 1" −72…−74 dBm):
```
E TRANSPORT_WS: Error transport_poll_write
E WEBSOCKET_CLIENT: Network error: esp_transport_write() returned 0, errno=0      <- agent task (ส่งเสียงไมค์)
E TRANSPORT_BASE: poll_read select error 0 ... esp_transport_poll_read() returned -1  <- websocket task
CORRUPT HEAP: Bad head at 0x3fcbd800 ... assert failed: multi_heap_free  -> Rebooting
```
**สาเหตุ:** ส่งเสียงด้วย timeout 200 ms → Wi-Fi อ่อนส่งไม่ทัน (write คืน 0) → `esp_websocket_client` ปิดการเชื่อมต่อ **จาก task ที่ส่ง**
ขณะที่ task ของมันเองอยู่ใน `esp_transport_poll_read()` (นอก lock) บน TLS session เดียวกัน → session ถูกใช้หลัง free / free ซ้ำ → heap พัง
(บั๊ก race ของ IDF 4.4 — ยิ่งส่งเสียงต่อเนื่องมากยิ่งเกิดบ่อย)
**แก้:** เขียน `GeminiLiveClient` ใหม่บน `esp_transport_ws` + SSL โดยมี **task `geminiIO` ตัวเดียว** ที่ connect / เขียน / อ่าน / ping / close
- task อื่น (agent) แค่ `enqueue` ข้อความ (copy ลง PSRAM, outbox 64 ช่อง ≈ 2.5 วิ) — คิวเต็ม = ทิ้งเสียง 40 ms แทนการบล็อก
- write timeout 5 วิ; เขียนไม่ครบ = reconnect (จาก task เดียวกัน จึงไม่มีใครใช้ TLS อยู่) · back-off 1→2→…→15 วิ
- ping ทุก 15 วิ, ไม่มีข้อมูล 45 วิ = ลิงก์ตาย · TCP keep-alive · ข้อความแรกของทุกลิงก์ต้องเป็น setup (ทิ้งของค้างจากลิงก์เก่า)
- ปิดด้วย close handshake เสมอ (T035) · อ่าน close reason เอง (`propagate_control_frames`)
**ผลบนบอร์ด:** ทั้ง 3 โมเดล setup ได้, `ask` ตอบปกติ, พัก↔ตื่น 4 รอบ resume ได้ทุกรอบ quota 0, ไม่แครช

## T036: ไอคอนไมค์ขึ้นแต่ AI เงียบ - 3.8 Live ไม่ค่อยตอบ

**วันที่:** 2026-10-15 · ผู้ใช้: "Gemini 3.8 Live ไม่ค่อยตอบสนอง • 3.1 Flash Live ดีกว่าแต่ต้องพูดหลายรอบ • ไอคอนไมค์ตอบสนองแต่ AI เงียบ"
**หลักฐานจาก log:** 3.1 ได้ transcript เพี้ยน (`user: o`, `user: Sou`) แต่ยังตอบเรื่องวันที่ถูก · 3.8 ไม่มี transcript เลย 4 นาที
**วิเคราะห์:**
1. 3.8 Live เปิด **proactive audio ถาวร** — โมเดลเลือก "ไม่ตอบ" ถ้าไม่แน่ใจว่าพูดกับมัน/เสียงไม่ชัด → ไวต่อคุณภาพเสียงมากกว่า 3.1
2. Local VAD เดิมส่งเสียงเฉพาะช่วงที่เกิน threshold (min RMS 0.006, onset 2 chunk, pre-roll 320 ms, hangover 1.2 วิ)
   → ต้นคำ/คำเบาถูกตัด ประโยคไทยที่เว้นจังหวะถูกแบ่งเป็นหลาย turn (Google แนะนำ *hybrid VAD*: ให้ server หาจุดเริ่มเอง)
3. ไอคอนฟ้า = chunk เดียวเกิน threshold ก็ขึ้น แต่การส่งต้องเกิน 2 chunk ติดกัน → "ไอคอนขึ้นแต่ไม่ได้ส่ง"
4. เลือกช่อง mic L/R อัตโนมัติจากพลังงาน — ถ้าอีกช่องมีสัญญาณลำโพง (DAC loopback) จะสลับช่องผิดช่วง ~0.7 วิแรกหลัง AI พูดจบ

**แก้ (v3.1, รอยืนยันด้วยการพูดจริง):**
- VAD: min 0.004, noise ×2.5, pre-roll 600 ms, hangover 1.5 วิ · **ฟังต่อ 6 วิหลัง AI พูดจบ** (ส่งต่อเนื่องไม่รอ onset — คนมักตอบทันที/เบา)
- **AGC** ก่อนส่ง: ยกเสียงพูดเบาไปที่ RMS 0.08 (สูงสุด ×6, ลดเร็ว/เพิ่มช้า, ตัดยอดกัน clip)
- Server VAD: `startOfSpeechSensitivity HIGH`, `endOfSpeechSensitivity LOW`, `prefixPaddingMs 300`, `silenceDurationMs 900`
- เลือกช่อง mic เฉพาะตอนลำโพงเงียบ >1.5 วิ
- **log `[Mic]`**: เริ่มส่ง / จบประโยค (ส่งกี่วิ ดังแค่ไหน ขยายกี่เท่า) / เสียงสั้นไม่ถึงเกณฑ์ / **⚠ ส่งแล้วแต่ AI ไม่ได้ยิน-ไม่ตอบใน 8 วิ** (+ ข้อความบนจอ)
- **`rec <วิ>`** อัดสิ่งที่ส่งให้ AI จริง (หลัง AGC) พร้อมธง VAD ต่อ 40 ms → PC app บันทึก WAV ใน `recordings/` + เล่น + กราฟ (ฟ้า = ส่ง, ส้ม = ได้ยินแต่ไม่ส่ง)
- ทั้ง 3 โมเดลรับ `realtimeInputConfig` (ทดสอบ 2026-10-15) · ถ้าโมเดลใดปฏิเสธ (1007/not supported) จะลองใหม่โดยไม่ใส่ แทนการพักโมเดล

**วัดจริง (ห้องเงียบ ไม่มีคนพูด):** ช่อง L = R เท่ากันทุกครั้ง (ES8311 ส่ง ADC ทั้งสองช่อง, reg 0x44 = 0) → การเลือกช่องไม่ใช่สาเหตุ ·
พื้นหลัง −76 dBFS (PGA 30 dB `0x14=0x1A`, ADC scale 18 dB `0x16=3`, ADC vol +4.5 dB `0x17=0xC8`)
**ผู้ใช้ยืนยัน 2026-10-15:** "พูดเสียงปกติต้องพูดใกล้มากเกือบติดบอร์ด" → ADC scale 18 → **36 dB** (`micGain` ค่าเริ่มต้น 6, ปรับได้ 0–7
ที่เมนู "ความไวไมค์" / `set micgain` / PC app) · พื้นหลังหลังปรับ ≈ −56 dBFS (+18 dB ตามคาด) · AGC สูงสุด ×8
→ ผู้ใช้ทดลองแล้ว **ระดับ 5 (30 dB) ดีที่สุด** พูดปกติระยะ ~40 cm → ตั้งเป็นค่าเริ่มต้น · log `[Mic]` ยืนยัน: "สวัสดี" ส่งแล้วได้ transcript + คำตอบทุกครั้ง

**พบเพิ่มจาก log เดียวกัน:**
- `1008 "The operation was aborted."` (เซิร์ฟเวอร์ตัดกลางคัน) ถูกจัดเป็น NotFound → ไปปิด VAD tuning ผิดๆ ·
  แก้: 1008 ที่ไม่มีข้อความบอกชนิด = Transient · ถือว่า "ปฏิเสธ VAD tuning" เฉพาะตอนยังไม่ ready และ code 1007 / reason พูดถึง realtime/activity
- คำตอบ 3.1 Flash Live หลังเรียก tool หลายตัวพร้อมกันมี `functionreponsetextfunction` ปนใน transcript (และบางครั้งพูดซ้ำ 2 รอบ — ฝั่งโมเดล)
  → กรองคำภาษาอังกฤษที่มี "function" ออกจาก transcript ก่อนแสดง/บันทึก

## T037: ภาพจับหน้าจอใน app "เขินอาย" แต่บอร์ดปกติ

ไม่ใช่ภาพผิด: การคลิกบนภาพใน app = แตะหน้าตาบนบอร์ด → ตาทำท่าดีใจ + แก้มแดง ~1.5 วิ (ดูคล้ายเขิน) และ app จับภาพ 0.5 วิหลังแตะ
→ ได้ภาพตอนกำลังทำท่า ขณะที่บอร์ดกลับเป็นปกติแล้ว · **แก้:** จับภาพอีกครั้งที่ 2.3 วิ (หลังท่าจบ) + แสดงเวลาของภาพ
(ดวงตาขยับตลอด — ภาพนิ่งอาจจับตอนกะพริบ/มองข้าง)

## T038: "failed to send setup" หลังบันทึกค่าหลายค่าจาก PC app

PC app ส่ง `set` หลายบรรทัดติดกัน → แต่ละค่าสั่ง restart session ซ้อนกัน → Connected ของรอบก่อนถูกประมวลผลหลังรอบใหม่เริ่ม → ส่ง setup ไม่ได้ (แล้วค่อยหายเอง)
**แก้:** รอให้ค่าหยุดเปลี่ยน 1.5 วิ แล้วค่อย restart ครั้งเดียว (`_restartAt`)

## T035: quota ทุกโมเดลแม้ปิด Search - session ค้างบนเซิร์ฟเวอร์

**วันที่:** 2026-10-15 · หลังทดสอบหนัก (รีบูต/แฟลชหลายครั้ง, พัก-ตื่น) ทั้ง 3 โมเดลได้ `1011 ... exceeded your current quota` แม้ setup ไม่มี Google Search
ไม่กี่นาทีต่อมาเชื่อมต่อได้เอง → สอดคล้องกับลิมิต **session พร้อมกัน** ของ Live API (สันนิษฐาน — ข้อความ error ไม่บอกชนิดโควตา)
**สาเหตุที่ทำให้ session ค้าง:** `esp_websocket_client_stop()` ปิดแค่ TCP **ไม่ส่ง close frame** → เซิร์ฟเวอร์ถือว่า session ยังอยู่จน timeout
และเราเรียกมันทุกครั้งที่พัก (auto-sleep ทุก 3 นาทีเงียบ), สลับโมเดล, reconnect และรีบูต
**แก้:** `GeminiLiveClient::closeConnection()` ใช้ `esp_websocket_client_close()` (close handshake, timeout 1.5 วิ) แล้วค่อย stop ถ้าไม่สำเร็จ ·
`reboot` (console) และเมนู "รีสตาร์ทเครื่อง" ปิด session + flush ความจำก่อน `ESP.restart()`
**ผล:** พัก→ตื่น 5 รอบติด = resume สำเร็จ 5/5, quota error 0 · (แฟลชผ่าน USB ยังตัดแบบไม่ handshake — หลังแฟลชบ่อยๆ อาจต้องรอไม่กี่นาที; fallback จะหยุดพักแล้วลองใหม่เอง)

## T034: "session not found or expired" ถูกตีความเป็นโมเดลหาย - 2 โมเดลโดนพัก 24 ชม.

**วันที่:** 2026-10-15 · `diag` พบ `last_close: 1008 not_found: BidiGenerateContent session not found or expired` และ
`gemini-3.8-live` + `extended-thinking` มี cool-down ~24 ชม. (กำลังใช้ 3.1 Flash Live แทน)
**สาเหตุ:** ปลุกจากพักแล้วต่อด้วย resumption handle ที่หมดอายุ → เซิร์ฟเวอร์ปิด 1008 พร้อมคำว่า "not found" → `classifyText` จับเป็น NotFound (โมเดลไม่มี)
**แก้:** `Failure::SessionExpired` (ตรวจก่อนกฎ "not found") → ทิ้ง handle แล้วเริ่ม session ใหม่ทันทีกับโมเดลเดิม ไม่ลงโทษโมเดล · test ใน `model_fallback_key_wide_quota`

## T030: เครื่องหลับทันทีหลังแตะจอหรือพิมพ์ - unsigned underflow

**อาการ:** ส่งข้อความ (`ask`) แล้วเครื่อง "Sleeping" ภายใน 1 วิ
**สาเหตุ:** loop สุ่ม `now = millis()` ตอนต้นรอบ แล้ว handler ในรอบเดียวกันตั้ง `_lastActivity = millis()` (ใหม่กว่า now) →
`now - _lastActivity` เป็น uint32 ติดลบ = ค่ามหาศาล > เวลาพัก → `enterSleep()` (แตะจอขณะเชื่อมต่อก็โดน)
**แก้:** สุ่ม `now` หลัง handler ที่ประทับเวลา + `sinceMs(now, t)` คืน 0 ถ้า t ใหม่กว่า (ใช้กับ sleep, busy, listening, thinking, consolidation)

## T031: เซิร์ฟเวอร์รับ socket แต่ไม่ตอบ setup

ระหว่างติด quota บางครั้งส่ง setup ช้า (10 วิ) แล้วเงียบ จนกว่า ping timeout 60 วิ → เพิ่ม **setup timeout 15 วิ** ใน `GeminiLiveClient::poll()` → reconnect และนับเป็น transient

## T032: Wi-Fi ต่อไม่ได้ reason 2 / 39 - เราเตอร์ปฏิเสธ

**วันที่:** 2026-10-14 · หลังรีบูตหลายสิบครั้งระหว่างทดสอบ บอร์ดต่อ "MyHome 2" ไม่ได้ (เคยต่อได้ใน 1–4 วิ) ทั้งที่สแกนเห็น −64 dBm
`[WiFi] Disconnect reason 2` (AUTH_EXPIRE) แล้วเป็น `39` (TIMEOUT) — เราเตอร์ไม่ตอบ/ปฏิเสธ (band steering หรือกันเครื่องที่ต่อถี่)
**แก้ฝั่ง firmware:** ปิด auto-reconnect ทุกวินาทีของ Arduino → retry แบบ back-off 3→6→12→…→60 วิ · log reason · แสดงบนจอ
"ต่อ Wi-Fi "…" ไม่ได้: <เหตุผล> (รหัส N)" หลังล้ม 3 ครั้ง
**ผู้ใช้:** เลือกเครือข่าย 2.4 GHz โดยเฉพาะ (เช่น `MyHome_2.4G`) ในเมนู Wi-Fi หรือ PC app / รีสตาร์ทเราเตอร์

| reason | ความหมาย |
|---|---|
| 2 | AUTH_EXPIRE — เราเตอร์ปฏิเสธ |
| 15 / 204 / 202 | handshake / auth fail — รหัสผ่านผิด |
| 39 / 205 | timeout / connection fail — เราเตอร์ไม่ตอบ |
| 200 | beacon timeout — สัญญาณอ่อน |
| 201 | ไม่พบ SSID |

## T033: แตะหน้าจอแล้วไมค์ปิดเอง

แตะที่ใดก็ตามบนหน้าตา = เปิด/ปิดไมค์ ทำให้ผู้ใช้ปิดไมค์โดยไม่ตั้งใจ (log `[Agent] Mic off` ทุกครั้งที่แตะ)
**แก้:** ปุ่มไมค์แยกมุมซ้ายบน (เทา = เปิด, ฟ้า = กำลังได้ยิน, แดง+ขีด = ปิด) · แตะที่อื่น = หยุด AI พูด / ปลุก / ลองเชื่อมต่อใหม่ / ตาเด้งดีใจ

---

## T022: แตะเฟืองไม่ได้ - แกนทัชไม่ตรงกับจอแนวนอน

**วันที่:** 2026-10-14 · **รายงานโดยผู้ใช้:** แตะตรงไหนก็เป็นเปิด/ปิดไมค์ แตะรูปเฟืองไม่ติด
**สาเหตุ:** การแปลงพิกัดตั้งสมมติฐานว่า FT6336 รายงานพิกัดแนวตั้งตรงกับ panel (แบบ LovyanGFX `convertRawXY`) แต่บนบอร์ดจริงแกน
สลับ/กลับด้าน → จุดที่แตะไปตกนอกพื้นที่เฟือง (การทดสอบด้วย `ui tap` ใช้พิกัดจอโดยตรงจึงไม่เจอปัญหานี้)
**แก้:**
1. หน้า **Calibration 3 จุด** (ซ้ายบน → ขวาบน → ซ้ายล่าง) ขึ้นเองตอนบูตครั้งแรก → คำนวณ `x = raw[a]·s + o`, `y = raw[b]·s + o` เก็บ NVS
2. **กดปุ่ม BOOT ค้าง 1.5 วิ = เปิดเมนูตั้งค่า** (เข้าได้เสมอแม้ทัชเพี้ยน) → "ปรับการแตะหน้าจอ"
3. log `[Touch] raw x,y -> screen x,y` ทุกครั้งที่แตะ ช่วยวินิจฉัย

**ผลวัดจริง (ผู้ใช้แตะ 3 จุด):** `x = 324.9 − 1.021·raw_y`, `y = 1.083·raw_x − 15.6`
→ ทัชถูกติดตั้ง **หมุน 180° เทียบกับ LCD** · แก้ค่าเริ่มต้นใน `UiManager::mapTouch()` เป็น `rotation ^ 2`
(บอร์ดที่ยังไม่ calibrate ก็แตะได้ถูกตำแหน่ง; calibration ยังใช้ชดเชยความคลาดเคลื่อนของแต่ละบอร์ด)

## T023: Build error - macro `_max` ของ Arduino

`error: macro "_max" requires 2 arguments` — Arduino-ESP32 นิยาม `_max(a,b)` เป็น macro จึงชนกับชื่อตัวแปรสมาชิก `_max` → เปลี่ยนเป็น `_maxItems`

## T024: ข้อความค้างจอไม่แสดง - `UINT32_MAX` กับการเทียบเวลาแบบ signed

`setSystemText(text, 0)` ตั้งเวลาหมดเป็น `UINT32_MAX` แต่ตรวจด้วย `(int32_t)(until - now) > 0` ซึ่งกลายเป็นค่าลบ → ข้อความไม่ขึ้น
แก้: ใช้ `now + 0x7FFFFFF0` (~24 วัน) แทน "ตลอดไป"

## T025: Screenshot มีรอยฉีก

คำสั่ง `screenshot` อ่าน sprite จาก loopTask ขณะ UI task กำลังวาดเฟรมถัดไป → ภาพเป็นแถบสลับเฟรม (เห็นตอนทดสอบ wink/shy)
แก้: ส่งคำสั่งผ่านคิวให้ UI task ถ่ายหลังเฟรมเสร็จพอดี

## T026: Gemini 3.8 Extended Thinking ปฏิเสธ BLOCKING tools

ตามเอกสาร `gemini-3.8-live-extended-thinking` รองรับเฉพาะ `NON_BLOCKING` (BLOCKING = hard error) และไม่รองรับ scheduling;
`gemini-3.1-flash-live-preview` ไม่รองรับ async เลย → `AgentTools::addDeclarations()` ใส่ `behavior` ตามโมเดลที่ใช้จริง (รวมกรณี auto-fallback)

---

## T013: I2S DIN/DOUT สลับกัน - ไมค์อ่านได้ 0 ตลอด

**วันที่:** 2026-10-14 · **พบจาก:** ทดสอบบนบอร์ดจริงผ่าน Serial console
**อาการ:** I2S RX ทำงาน (นับ block ได้ ~50/วินาที) แต่ค่า RMS ทั้งช่อง L และ R = `0.00000` เสมอ
**สาเหตุ:** ตารางของผู้ผลิตตั้งชื่อขาจากฝั่ง **codec** — `pins_config.h` เดิมตั้ง `I2S_DOUT=6`, `I2S_DIN=8` ซึ่งกลับกัน
ESP32 จึงส่งเสียงเข้าขา output ของ codec (ลำโพงเงียบ) และอ่านจากขาที่ไม่มีใครขับ (ไมค์ = 0)
**พิสูจน์:**
```text
> pins 8 6          → raw RMS L 0.00034 R 0.00034   (มี noise ของไมค์จริง)
> reg 44 60         → ES8311 ส่งข้อมูล DAC กลับออก ADC (loopback)
> tone 1000 2000    → raw RMS 0.12946  (ทฤษฎี 6000/32768/√2 = 0.1295 ✓)
```
**แก้:** `include/pins_config.h` → `I2S_DOUT 8` (MCU→codec), `I2S_DIN 6` (codec→MCU) และแก้ [[01-Hardware-ES3C28P-Pinout]]

---

## T014: ES8311 ไม่ทำงาน - ลำดับ init ไม่ครบ

**วันที่:** 2026-10-14
**สาเหตุ (โค้ด v1):** หลัง reset ปล่อย `REG00 = 0x00` (state machine ปิด), `REG01 = 0x30` (เปิดแค่ MCLK/BCLK ไม่เปิด clock ของ ADC/DAC),
ไม่ตั้ง `0x0D/0x0E` (analog power), `0x13` (output), `0x14` (เลือกไมค์ + PGA) และตั้งชื่อ `0x0F/0x10` ผิดเป็น ADC
**แก้:** `src/audio/ES8311.cpp` ใช้ลำดับของ Espressif: `00←1F → 00 → 80`, `01←3F`, clock coeff สำหรับ 256·fs, `09/0A←0C`,
`0D←01, 0E←02, 12←00, 13←10, 1C←6A, 37←08`, `17←C8, 14←1A`, `16←gain`, `32←volume`
**ตรวจ:** console `regs` แสดงค่าตรงตามนี้, chip id `FD:83`

---

## T015: WebSocket หลุด code 1009 เมื่อข้อความใหญ่กว่า 15 KB

**สาเหตุ:** `links2004/WebSockets` กำหนด `WEBSOCKETS_MAX_DATA_SIZE = 15*1024` แบบไม่มี `#ifndef` และเรียก `clientDisconnect(1009)` เมื่อ frame ใหญ่กว่า
ข้อความเสียงจาก Gemini (Base64) ใหญ่ได้หลายสิบ KB · นอกจากนี้ `beginSSL()` ที่ไม่ใส่ CA จะ `setInsecure()`
**แก้:** เปลี่ยนเป็น ESP-IDF `esp_websocket_client` + ประกอบข้อความเองใน PSRAM + ตรวจ TLS กับ Google roots — ดู [[05-Gemini-Live-API-Protocol]]

---

## T016: เสียง AI ช้าและทุ้ม - sample rate ไม่ตรง

**สาเหตุ:** I2S ตั้ง 16 kHz ทั้ง TX/RX (codec ใช้ LRCK ร่วม) แต่ Gemini ส่ง 24 kHz และไม่เคยเรียก `setPlaybackSampleRate()`
→ เสียงเล่นช้าลงเหลือ 2/3 และคิวเต็มจนเสียงหาย
**แก้:** I2S 24 kHz ทั้งสองทาง; ไมค์ผ่าน `Downsampler24to16` (polyphase FIR, ทดสอบ: DC gain 1, 1 kHz ±3%, 10 kHz ถูกลด > 34 dB); คิวเล่น 1 MB

---

## T017: AI ขัดจังหวะตัวเอง - เสียงลำโพงย้อนเข้าไมค์

**สาเหตุ:** ไมค์ส่งเสียงตลอดเวลา ไม่มี AEC → server ได้ยินเสียง AI เองแล้วส่ง `interrupted`
**แก้:** `AGENT_HALF_DUPLEX` — ไม่ส่งไมค์ระหว่างลำโพงเล่น + 350 ms, ส่ง `audioStreamEnd` ตอนปิด gate, หยุด AI ด้วยการแตะจอ/ปุ่ม BOOT
(ถ้าอนาคตใส่ AEC เช่น ESP-SR ค่อยเปิด barge-in ด้วยเสียง)

---

## T018: ฟอนต์ไทยบรรทัดสูงเกิน - ซับไตเติลล้น

**อาการ:** log `[AvatarUI] Ready (Thai font OK, line 34 px)` → 3 บรรทัด = 102 px > กรอบ 94 px
**สาเหตุ:** LovyanGFX ใช้ max(ascent/descent ใน header, ขอบ glyph) — ค่า TTF ของ Sarabun เผื่อพื้นที่มาก
**แก้:** `gen_thai_font.py` เขียน ascent/descent จากขอบ glyph จริง (22/6 → 28 px) + คำนวณจำนวนบรรทัดตามความสูงจริง

---

## T019: Gemini ไม่เรียก tool / ตอบก่อนได้ผลความจำ

**สาเหตุ:** v1 จัดการ `control_led` ใน `onToolCall` แต่ไม่เคยประกาศ `tools` ใน setup; และ `gemini-3.8-live` ใช้ NON_BLOCKING เป็นค่า default
**แก้:** ประกาศ 8 tools ทุกครั้งพร้อม `"behavior": "BLOCKING"`, ตอบ `toolResponse` ทุก call (รวมที่ไม่รู้จัก), ตรวจ args ก่อนใช้ (v1 `strcmp(NULL)` จะ crash)

---

## T020: Serial console ข้อมูลหาย

**อาการ:** `screenshot` ได้ 12 KB จาก 150 KB; คำสั่ง `tool` ภาษาไทยยาวๆ ถูกตัด
**สาเหตุ:** USB CDC (HWCDC) ทิ้งข้อมูลเมื่อ buffer ส่งเต็ม; buffer รับ default 256 B
**แก้:** ส่งทีละ 256 B + `Serial.flush()`; `Serial.setRxBufferSize(2048)` ก่อน `Serial.begin()`

---

## T021: ปากยิ้มกลับหัว

**อาการ:** จาก screenshot หน้าจอ ERROR ปากเป็น ∪ (ยิ้ม)
**สาเหตุ:** แกน y ของจอชี้ลง สูตร `y = i²/(2w)` ใน v1 ให้รูป ∩ (หน้าบึ้ง) แต่ถูกใช้เป็น "ยิ้ม"
**แก้:** ยิ้ม `y = (w² − i²)/(2w)`, บึ้ง `y = i²/(2w)`

---

## T011: GeminiLiveClient ตัวแปร Config ไม่ครบและ Deprecated Warning

**วันที่:** 2026-10-14  
**อาการ:** คอมไพล์ `src/ai/GeminiLiveClient.cpp` ไม่ผ่าน ฟ้อง error:
`'GEMINI_WS_PATH' was not declared in this scope`, `'GEMINI_HOST' was not declared in this scope` พร้อมทั้งคำเตือน deprecation จาก ArduinoJson v7 (`containsKey` is deprecated)

**สาเหตุ:**
1. `GeminiLiveClient.h` ไม่ได้รวมไฟล์ `secrets.h` หรือไม่มีค่า default fallback สำหรับโมเดลและ WebSocket URL
2. ไลบรารี `bblanchon/ArduinoJson` v7 แนะนำให้ใช้ `!doc["key"].isNull()` แทนฟังก์ชัน `doc.containsKey("key")`

**วิธีแก้ไข:**
1. เพิ่มการ include แบบปลอดภัยและประกาศค่า default ใน [`src/ai/GeminiLiveClient.h`](../src/ai/GeminiLiveClient.h):
```cpp
#if __has_include("secrets.h")
#include "secrets.h"
#endif

#ifndef GEMINI_MODEL
#define GEMINI_MODEL    "models/gemini-3.8-live"
#endif

#ifndef GEMINI_HOST
#define GEMINI_HOST     "generativelanguage.googleapis.com"
#endif

#ifndef GEMINI_PORT
#define GEMINI_PORT     443
#endif

#ifndef GEMINI_WS_PATH
#define GEMINI_WS_PATH  "/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent"
#endif
```
2. แก้ไขใน [`src/ai/GeminiLiveClient.cpp`](../src/ai/GeminiLiveClient.cpp) เปลี่ยนจากการเรียก `containsKey(...)` เป็น `!doc["key"].isNull()` หรือ `!serverContent["key"].isNull()`

**เอกสารที่เกี่ยวข้อง:** [[03-Libraries-and-Dependencies]] | [[05-Gemini-Live-API-Protocol]]

---

## T012: LVGL Build Error - Dropdown Dependency ใน Calendar Widget

**วันที่:** 2026-10-14  
**อาการ:** คอมไพล์ LVGL ไม่ผ่าน ฟ้อง error:
`lv_calendar_header_dropdown.c:94:38: error: 'lv_dropdown_class' undeclared`

**สาเหตุ:**
ใน `include/lv_conf.h` มีการปิดใช้งาน Dropdown (`#define LV_USE_DROPDOWN 0`) แต่คอมโพเนนต์ Calendar Header Dropdown ของ LVGL ถูก compile เข้ามาด้วยและต้องการ class นี้ นอกจากนี้ LVGL ยังต้องการ path include `-I include` เพื่อค้นหา `lv_conf.h` อย่างถูกต้อง

**วิธีแก้ไข:**
1. ใน [`platformio.ini`](../platformio.ini) เพิ่ม `-I include` ใน `build_flags`:
```ini
build_flags =
    -DBOARD_HAS_PSRAM
    -DARDUINO_USB_CDC_ON_BOOT=1
    -DLV_CONF_INCLUDE_SIMPLE=1
    -DLV_TICK_CUSTOM=1
    -I include
```
2. ใน [`include/lv_conf.h`](../include/lv_conf.h) เปิดใช้งาน Dropdown และปิดการคอมไพล์ Calendar ที่ไม่ได้ใช้งาน:
```c
#define LV_USE_DROPDOWN         1
#define LV_USE_CALENDAR         0
#define LV_USE_CALENDAR_HEADER_DROPDOWN 0
#define LV_USE_CALENDAR_HEADER_ARROW    0
```

**เอกสารที่เกี่ยวข้อง:** [[03-Libraries-and-Dependencies]] | [[06-Avatar-and-Thai-UI]]

---

## T001: PSRAM ไม่ทำงาน / ตรวจไม่พบ

**อาการ:** `ESP.getPsramSize()` คืนค่า 0 หรือ `psramFound()` คืนค่า `false`

**สาเหตุที่เป็นไปได้:**
1. ไม่ได้ตั้ง build flag `-DBOARD_HAS_PSRAM`
2. ตั้งค่า `board_build.arduino.memory_type` ผิด (ต้องเป็น `qio_opi` สำหรับ N16R8)
3. PSRAM เป็นแบบ OPI ต้องใช้โหมด OPI ไม่ใช่ QPI

**วิธีแก้ไข:**
```ini
# platformio.ini
build_flags = -DBOARD_HAS_PSRAM
board_build.arduino.memory_type = qio_opi
```

ตรวจสอบ:
```cpp
void setup() {
    Serial.begin(115200);
    Serial.printf("PSRAM size: %d bytes\n", ESP.getPsramSize());
    Serial.printf("Free PSRAM: %d bytes\n", ESP.getFreePsram());
}
```

**ผลลัพธ์ที่ถูกต้อง:** PSRAM size: 8,388,608 bytes

**เอกสารที่เกี่ยวข้อง:** [[01-Hardware-ES3C28P-Pinout]] | [[03-Libraries-and-Dependencies]]

---

## T002: จอมืด - ไม่มีภาพแสดงบนหน้าจอ

**อาการ:** โปรแกรมรันปกติ (Serial Monitor แสดงข้อมูล) แต่หน้าจอดำมืดไม่แสดงผล

**สาเหตุที่เป็นไปได้:**
1. **ไม่ได้เปิด Backlight (GPIO 45)** — สาเหตุพบบ่อยที่สุด!
2. SPI pin configuration ผิด
3. ไม่ได้ตั้ง DC pin (GPIO 46)
4. ILI9341 initialization sequence ไม่ถูกต้อง

**วิธีแก้ไข:**
```cpp
// ต้องเปิด Backlight ด้วยตนเอง!
void setup() {
    // วิธีที่ 1: Direct GPIO
    pinMode(45, OUTPUT);
    digitalWrite(45, HIGH);  // Backlight ON

    // วิธีที่ 2: PWM สำหรับปรับความสว่าง
    ledcSetup(0, 5000, 8);     // Channel 0, 5kHz, 8-bit
    ledcAttachPin(45, 0);
    ledcWrite(0, 200);          // ค่า 0-255 (200 = ~78%)
}
```

> [!WARNING] ข้อควรระวัง  
> GPIO 45 ของ ES3C28P เป็น Active HIGH และค่าเริ่มต้นเป็น LOW (ปิด)  
> ดู [[01-Hardware-ES3C28P-Pinout#📺 LCD Display — ILI9341V]] สำหรับรายละเอียด

**เอกสารที่เกี่ยวข้อง:** [[01-Hardware-ES3C28P-Pinout]]

---

## T003: เสียงไม่ออกลำโพง

**อาการ:** I2S ทำงานปกติ, ES8311 ตอบรับ I2C แต่ไม่มีเสียงออกลำโพง

**สาเหตุที่เป็นไปได้:**
1. **ไม่ได้เปิดแอมป์ลำโพง FM8002E (GPIO 1)** — สาเหตุพบบ่อยที่สุด!
2. PA_ENABLE เป็น Active LOW แต่ตั้ง HIGH ไว้
3. ES8311 DAC output muted
4. I2S pin configuration ผิด

**วิธีแก้ไข:**
```cpp
void enableSpeaker() {
    // FM8002E Amplifier Enable: Active LOW!
    pinMode(1, OUTPUT);
    digitalWrite(1, LOW);    // LOW = เปิดลำโพง
}

void disableSpeaker() {
    digitalWrite(1, HIGH);   // HIGH = ปิดลำโพง
}
```

**ตรวจสอบ I2S:**
```cpp
// ตรวจสอบว่า I2S ส่งข้อมูลออกถูกต้อง
size_t bytes_written;
int16_t test_tone[256];
for (int i = 0; i < 256; i++) {
    test_tone[i] = (int16_t)(sin(2.0 * PI * i / 256.0) * 16000);
}
i2s_write(I2S_NUM_0, test_tone, sizeof(test_tone), &bytes_written, portMAX_DELAY);
Serial.printf("I2S wrote %d bytes\n", bytes_written);
```

> [!CAUTION] Critical  
> GPIO 1 เป็น Active LOW! ตรงข้ามกับสัญชาตญาณ  
> `LOW = ON` (เปิดลำโพง), `HIGH = OFF` (ปิดลำโพง)  
> ดู [[01-Hardware-ES3C28P-Pinout#🔊 Audio System — ES8311 Codec + FM8002E Amplifier]]

**เอกสารที่เกี่ยวข้อง:** [[01-Hardware-ES3C28P-Pinout]] | [[04-System-Architecture]]

---

## T004: ทัชสกรีนไม่ตอบสนอง

**อาการ:** FT6336G ไม่ตอบรับบน I2C scan หรือ touch event ไม่ทำงาน

**วิธีแก้ไข:**
1. Reset touch controller:
   ```cpp
   pinMode(18, OUTPUT);
   digitalWrite(18, LOW);
   delay(10);
   digitalWrite(18, HIGH);
   delay(300);  // Wait for FT6336G boot
   ```
2. ตรวจ I2C address: ต้องเป็น `0x38`
3. ตรวจ I2C bus: SDA=16, SCL=15
4. ตรวจ Interrupt pin: GPIO 17 (Active LOW)

**I2C Scanner:**
```cpp
#include <Wire.h>
void scanI2C() {
    Wire.begin(16, 15);
    for (uint8_t addr = 1; addr < 127; addr++) {
        Wire.beginTransmission(addr);
        if (Wire.endTransmission() == 0) {
            Serial.printf("Found device at 0x%02X\n", addr);
        }
    }
}
// Expected: 0x18 (ES8311), 0x38 (FT6336G)
```

**เอกสารที่เกี่ยวข้อง:** [[01-Hardware-ES3C28P-Pinout]] | [[04-System-Architecture]]

---

## T005: WebSocket SSL หลุดบ่อย

**อาการ:** WebSocket เชื่อมต่อได้แต่หลุดหลังจากไม่กี่นาที หรือ SSL handshake ล้มเหลว

**สาเหตุที่เป็นไปได้:**
1. Heap memory ไม่พอสำหรับ SSL buffer (~40 KB per connection)
2. Wi-Fi signal อ่อน
3. ไม่ได้ตั้ง ping/pong keep-alive
4. Certificate ไม่ถูกต้องหรือหมดอายุ
5. Gemini Live API session timeout (15 นาที)

**วิธีแก้ไข:**
```cpp
// 1. ใช้ PSRAM สำหรับ SSL buffers
WiFiClientSecure client;
client.setBufferSizes(4096, 4096);  // Reduce from default 16384

// 2. ตั้ง Keep-alive
webSocket.enableHeartbeat(15000, 3000, 2);  // ping every 15s, timeout 3s, 2 retries

// 3. Auto-reconnect with backoff
void onDisconnect() {
    static int backoff = 1000;
    delay(backoff);
    backoff = min(backoff * 2, 30000);  // Max 30s
    connectWebSocket();
}

// 4. Monitor free heap
Serial.printf("Free heap: %d, Min heap: %d\n",
    ESP.getFreeHeap(), ESP.getMinFreeHeap());
```

> [!TIP] Heap Watch  
> If free heap drops below ~50 KB, SSL connections will start failing.  
> Use `heap_caps_malloc(size, MALLOC_CAP_SPIRAM)` to move large allocations to PSRAM.

**เอกสารที่เกี่ยวข้อง:** [[05-Gemini-Live-API-Protocol]] | [[04-System-Architecture]]

---

## T006: I2C Bus Conflict - ทัชกับ Audio ค้าง

**อาการ:** ระบบค้างเมื่อเข้าถึง FT6336G และ ES8311 พร้อมกัน, I2C timeout

**สาเหตุ:** ทั้ง FT6336G (0x38) และ ES8311 (0x18) ใช้ I2C bus เดียวกัน (SDA=16, SCL=15) แต่อยู่คนละ FreeRTOS task

**วิธีแก้ไข:** ใช้ Mutex ป้องกัน concurrent access
```cpp
SemaphoreHandle_t i2cMutex = xSemaphoreCreateMutex();

// ในทุก I2C transaction:
if (xSemaphoreTake(i2cMutex, pdMS_TO_TICKS(100))) {
    Wire.beginTransmission(addr);
    // ... I2C operations ...
    Wire.endTransmission();
    xSemaphoreGive(i2cMutex);
} else {
    Serial.println("I2C mutex timeout!");
}
```

**เอกสารที่เกี่ยวข้อง:** [[01-Hardware-ES3C28P-Pinout]] | [[04-System-Architecture]]

---

## T007: Build Error - PSRAM Related

**อาการ:** Build error เกี่ยวกับ PSRAM allocation หรือ `ps_malloc` not found

**วิธีแก้ไข:**
```ini
# platformio.ini ต้องมีค่าเหล่านี้:
build_flags = -DBOARD_HAS_PSRAM
board_build.arduino.memory_type = qio_opi
```

ใช้ `heap_caps_malloc` แทน `ps_malloc`:
```cpp
// แบบเก่า (อาจมีปัญหา):
void* buf = ps_malloc(size);

// แบบใหม่ (แนะนำ):
void* buf = heap_caps_malloc(size, MALLOC_CAP_SPIRAM);
if (buf == NULL) {
    Serial.println("PSRAM allocation failed!");
}
```

**เอกสารที่เกี่ยวข้อง:** [[03-Libraries-and-Dependencies]] | [[04-System-Architecture]]

---

## T008: Audio เสียงแตก / Crackling

**อาการ:** เสียงจากลำโพงแตกๆ, มีเสียง click/pop, หรือเสียงตัดเป็นช่วงๆ

**สาเหตุที่เป็นไปได้:**
1. I2S DMA buffer เล็กเกินไป
2. Ring buffer underflow (อ่านเร็วกว่าเขียน)
3. Sample rate mismatch (Gemini ส่ง 24kHz แต่ I2S ตั้ง 16kHz)
4. FreeRTOS task priority ไม่เหมาะสม

**วิธีแก้ไข:**
```cpp
// 1. เพิ่ม DMA buffer size
i2s_config_t i2s_config = {
    .dma_buf_count = 8,      // จาก 4 เป็น 8
    .dma_buf_len = 1024,     // จาก 256 เป็น 1024
};

// 2. ตรวจ buffer level ก่อน play
if (ringBuffer.count < MIN_PLAY_THRESHOLD) {
    // Buffer too low, wait for more data
    memset(silence_buf, 0, buf_size);  // Play silence
}

// 3. ตั้ง sample rate ให้ตรงกับ Gemini output
i2s_set_sample_rates(I2S_NUM_0, 24000);  // Gemini sends 24kHz

// 4. Audio task ต้องมี priority สูงสุด
xTaskCreatePinnedToCore(audioTask, "audio", 8192, NULL, 5, NULL, 0);
```

**เอกสารที่เกี่ยวข้อง:** [[04-System-Architecture]] | [[05-Gemini-Live-API-Protocol]]

---

## T009: Guru Meditation Error (Panic)

**อาการ:** ESP32 restart พร้อม error "Guru Meditation Error: Core X panic'ed (LoadProhibited)" หรือ stack overflow

**วิธีแก้ไข:**
1. เปิด Exception Decoder:
   ```ini
   monitor_filters = esp32_exception_decoder
   ```
2. เพิ่ม stack size ของ FreeRTOS task:
   ```cpp
   // เพิ่มจาก 4096 เป็น 8192 หรือมากกว่า
   xTaskCreatePinnedToCore(myTask, "task", 8192, NULL, 1, NULL, 0);
   ```
3. ตรวจ stack high watermark:
   ```cpp
   UBaseType_t stackLeft = uxTaskGetStackHighWaterMark(NULL);
   Serial.printf("Stack remaining: %d bytes\n", stackLeft * 4);
   ```
4. ใช้ `heap_caps_check_integrity_all(true)` เพื่อตรวจ heap corruption

**เอกสารที่เกี่ยวข้อง:** [[04-System-Architecture]]

---

## T010: Wi-Fi เชื่อมต่อไม่ได้

**อาการ:** Wi-Fi connection loop, ไม่ได้ IP address, หรือ disconnect ตลอด

**วิธีแก้ไข:**
1. ตรวจ credentials ใน `secrets.h`
2. ใช้ 2.4 GHz network เท่านั้น (ESP32-S3 ไม่รองรับ 5 GHz)
3. ตรวจ signal strength:
   ```cpp
   Serial.printf("RSSI: %d dBm\n", WiFi.RSSI());
   // < -70 dBm = signal อ่อน
   ```
4. ใช้ static IP ถ้า DHCP มีปัญหา:
   ```cpp
   IPAddress ip(192, 168, 1, 100);
   IPAddress gateway(192, 168, 1, 1);
   IPAddress subnet(255, 255, 255, 0);
   IPAddress dns(8, 8, 8, 8);
   WiFi.config(ip, gateway, subnet, dns);
   ```
5. ใน `platformio.ini` ถ้าใช้ Native USB:
   ```ini
   build_flags = -DARDUINO_USB_CDC_ON_BOOT=1
   ```

**เอกสารที่เกี่ยวข้อง:** [[02-Installation-and-Setup]] | [[05-Gemini-Live-API-Protocol]]

---

## Template สำหรับบันทึกปัญหาใหม่

```markdown
## TXXX: [ชื่อปัญหา]

**วันที่:** YYYY-MM-DD  
**อาการ:** [อธิบายอาการที่พบ]

**สาเหตุที่เป็นไปได้:**
1. ...

**วิธีแก้ไข:**
```code
// solution code
```

**เอกสารที่เกี่ยวข้อง:** [[related-doc]]
```

---

*Back to [[00-Home-Dashboard]]*
