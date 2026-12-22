---
tags: [hardware, esp32-s3, esp32-c3, oled, xh-s3e-ai, xmini-c3]
created: 2026-11-03
updated: 2026-11-03
status: active
---

# 📟 เฟิร์มแวร์บอร์ดจิ๋วจอ OLED (SparkleIoT XH-S3E-AI_V1.0 & Xmini-C3)

> **หน้าหลัก:** [[00-Home-Dashboard]]
> **โปรเจกต์แยกอิสระ:**
> - `firmware-s3-mini/` — สำหรับบอร์ดสีม่วง **SparkleIoT XH-S3E-AI_V1.0** (`ESP32-S3-N16R8`, 16 MB Flash + 8 MB OPI PSRAM)
> - `firmware-c3-mini/` — สำหรับบอร์ดสีดำ **Xmini-C3** (`ESP32-C3`, 16 MB Flash, No PSRAM, รองรับทั้ง Revision V1/V2 และ V3 แบบตรวจจับอัตโนมัติ)

---

## 1. ภาพรวมฮาร์ดแวร์ทั้ง 2 บอร์ด

| คุณสมบัติ | บอร์ด 1: **Xmini-C3** (`firmware-c3-mini/`) | บอร์ด 2: **SparkleIoT XH-S3E-AI_V1.0** (`firmware-s3-mini/`) |
|---|---|---|
| **MCU** | `ESP32-C3` (RISC-V Single-Core 160 MHz) | `ESP32-S3` (`XH-S3E` / `N16R8`, Xtensa LX7 Dual-Core 240 MHz) |
| **Flash / PSRAM** | 16 MB NOR Flash / **ไม่มี PSRAM** (400 KB SRAM) | 16 MB Flash / **8 MB Octal PSRAM** (512 KB SRAM) |
| **ระบบเสียง (Audio)** | **Full-Duplex I2S** ผ่านชิป Codec **ES8311** (`0x18`) + แอมป์ **NS4150B** (3W) | **Simplex Dual-I2S** แยก 2 พอร์ต: ลำโพงดิจิทัล **NS4168** (`I2S_NUM_0`) + ไมค์ดิจิทัล **MEMS** (`I2S_NUM_1`) |
| **หน้าจอ (Display)** | 0.96" OLED I2C `128×64` (`SSD1306` / `SH1106`, `0x3C`) | 0.96" OLED I2C `128×64` (`SSD1306` / `SH1106`, `0x3C`, ถอดแยกได้) |
| **ปุ่มกดบนบอร์ด** | 1 ปุ่ม (`BOOT` GPIO 9) | 3 ปุ่ม (`BOOT` GPIO 0, `Vol+` GPIO 40, `Vol-` GPIO 39) |
| **ไฟสถานะ / แบตเตอรี่** | LED ออนบอร์ด (`GPIO 2`) + ชาร์จแบต `LGS4056` + ADC แบต | `WS2812` RGB LED (`GPIO 48`) |
| **Wake Word / AEC** | Local Adaptive VAD + Echo Gate (ประหยัด RAM บน C3) | **ESP-SR WakeNet9** (9 คำปลุกออฟไลน์) + **AEC** ตัดเสียงสะท้อน |

---

## 2. ตารางขา Pinout

### 2.1 บอร์ดสีม่วง: SparkleIoT `XH-S3E-AI_V1.0` (`firmware-s3-mini/`)

อ้างอิงจากซิลค์สกรีนด้านหลังบอร์ด (`39×26 mm`) และ `xingzhi-abs-2.0`:

| หมวด | สัญญาณ | GPIO | หมายเหตุ |
|---|---|---|---|
| **I2C (จอ OLED 4 ขา)** | `SDA` / `SCL` | **GPIO 41** / **GPIO 42** | บัส I2C 400 kHz สำหรับจอ OLED `0x3C` (รองรับ Hot-Plug) |
| **ลำโพง (`NS4168` `I2S_NUM_0`)** | `BCLK` / `WS` / `DIN` | **GPIO 15** / **GPIO 16** / **GPIO 7** | 24 kHz, 32-bit Mono Left |
| **เปิดแอมป์ (`NS4168 CTRL`)** | `CTRL` (`PA_ENABLE`) | **GPIO 17** | **Active HIGH** (`HIGH` = เปิดลำโพงช่องซ้าย) |
| **ไมค์ (`MEMS` `I2S_NUM_1`)** | `SCK` / `WS` / `SD` | **GPIO 5** / **GPIO 4** / **GPIO 6** | 16 kHz, 32-bit Mono Left + DC Blocker |
| **ปุ่มกด 3 ปุ่ม** | `BOOT` / `Vol+` / `Vol-` | **GPIO 0** / **GPIO 40** / **GPIO 39** | Active LOW (`INPUT_PULLUP`) |
| **ไฟสถานะ RGB** | `WS2812` | **GPIO 48** | NeoPixel 1 ดวง |

### 2.2 บอร์ดสีดำ: `Xmini-C3` (`firmware-c3-mini/`) — รองรับ 2 Revision อัตโนมัติ

บอร์ด `Xmini-C3` ในตลาดมี 2 Revision (`V1/V2` และ `V3`) ที่ใช้ขา GPIO ต่างกัน เฟิร์มแวร์ `firmware-c3-mini` จึงมีระบบ **Runtime Auto-Detect** ตอนบูตโดยสแกนหาชิป `ES8311` (`0x18`) หรือจอ OLED (`0x3C`) บนคู่ขา `GPIO 3/4` ก่อน หากไม่พบจะสลับไปลองคู่ขา `GPIO 0/1` อัตโนมัติ:

| หมวด | สัญญาณ | **Revision V1/V2 (`xmini-c3`)** | **Revision V3 (`xmini-c3-v3`)** | หมายเหตุ |
|---|---|---|---|---|
| **I2C (`ES8311` + `OLED`)** | `SDA` / `SCL` | **GPIO 3** / **GPIO 4** | **GPIO 0** / **GPIO 1** | แชร์บัสเดียว (`0x18` + `0x3C`) |
| **I2S (`ES8311` Full-Duplex)** | `MCLK` / `BCLK` / `WS` | **GPIO 10** / **GPIO 8** / **GPIO 6** | **GPIO 10** / **GPIO 8** / **GPIO 7** | 24 kHz Full-Duplex |
| **I2S Data** | `DOUT` (ลำโพง) / `DIN` (ไมค์) | **GPIO 5** / **GPIO 7** | **GPIO 5** / **GPIO 6** | `ES8311` DAC + ADC |
| **แอมป์ `NS4150B`** | `PA_ENABLE` (`CTRL`) | **GPIO 11** *(เช็ค eFuse `VDD_SPI_AS_GPIO` ก่อนใช้)* | **GPIO 20** | **Active HIGH** (`HIGH` = เปิดลำโพง) |
| **ปุ่มกด / LED / แบต** | `BOOT` / `LED` / `ADC` | **GPIO 9** / **GPIO 2** / **GPIO 0** | **GPIO 9** / **GPIO 2** / **GPIO 4** | ปุ่ม `BOOT` Active LOW |

> **คำสั่งตรวจสอบและล็อกรุ่นบอร์ด `Xmini-C3` เมื่อได้บอร์ดจริง:**
> - พิมพ์ `pins` ใน Serial Console (หรือแท็บ Console ของ ESP32-AI Studio) เพื่อดูว่าบอร์ดตรวจเจอ Revision ใดและใช้ขา GPIO ใดอยู่
> - พิมพ์ `boardrev auto` (ค่าเริ่มต้น), `boardrev v1` หรือ `boardrev v3` (หรือเลือกในเมนู **ตั้งค่า > รุ่นบอร์ด Xmini-C3** บนจอ OLED) เพื่อล็อก Revision ลง NVS แล้วรีบูต

---

## 3. หน้าจอ Monochrome 128×64 OLED UI & การควบคุมด้วยปุ่มกด

เฟิร์มแวร์ทั้ง 2 โปรเจกต์วาดกราฟิกลง `LGFX_Sprite(128, 64)` (16-bit RGB565 บน XH-S3E-AI / 8-bit RGB332 บน Xmini-C3 สำหรับส่งภาพหน้าจอสีเข้า **ESP32-AI Studio** ผ่านคำสั่ง `screenshot` ที่ขยาย 4 เท่าเป็น `512×256` พิกเซล) และแปลงเป็น **1-bit Monochrome Page-Diff** ส่งออกจอจริง `SSD1306` (0.96") หรือ `SH1106` (1.3", ปรับผ่าน `set oledtype 0|1` หรือเมนูตั้งค่าหน้าจอ) เฉพาะ Page ที่เปลี่ยน

> **T279 — รองรับ UI & AI Live 5 ภาษา (`th/en/zh/vi/id`) บนจอ OLED ด้วย 0-RAM `MultiFont`:**
> ทั้ง `firmware-s3-mini/` และ `firmware-c3-mini/` ใช้ `MultiFont` (`ThaiFont20` VLW + `LangVi14` U8g2 6.3 KB + `CjkCn12` U8g2 117.7 KB, ไม่กิน SRAM เพิ่ม) รองรับเมนู/สถานะ/นาฬิกา/สภาพอากาศ/Live Translate และ AI Live ครบทั้ง 5 ภาษา (`set uilanguage` ซิงก์ `set language` อัตโนมัติ, แยกตั้ง `Auto` ได้) — ผ่านการตรวจสอบ glyph 0 missing และ build ผ่านทั้งสองบอร์ด (`xh-s3e-ai` Flash 71.8% / RAM 25.4%, `xmini-c3` Flash 47.7% / RAM 19.0%)

### การควบคุมด้วยปุ่มกดบนบอร์ด

| การทำงาน | **XH-S3E-AI_V1.0** (3 ปุ่ม: `BOOT`, `Vol+`, `Vol-`) | **Xmini-C3** (1 ปุ่ม: `BOOT` GPIO 9) |
|---|---|---|
| **อยู่ที่หน้าหลัก (ดวงตา AI / นาฬิกา)** | • กด `BOOT` สั้น: ปลุก AI / หยุดพูด / คุยต่อ *(หรือเปิดไมค์ทันทีหากปิดอยู่)* — รอ 0.3 วิ ดูว่าจะกดครั้งที่สองไหม (นาฬิกา: ปลุกทันที)<br>• **ดับเบิลคลิก `BOOT`: ปิด/เปิดไมค์ทันที** (T184)<br>• กด `BOOT` ค้าง 0.9 วิ: เปิดเมนูตั้งค่า<br>• กด `Vol+` / `Vol-`: เพิ่ม/ลดเสียง AI ±5% (เสียงวิทยุเมื่อเปิดอยู่) | • **กด 1 ครั้ง (Click)**: ปลุก AI / หยุดพูด / คุยต่อ *(หรือเปิดไมค์ทันทีหากปิดอยู่)*<br>• **กด 2 ครั้งติดกัน (Double-Click)**: ปิด/เปิดไมค์ทันที<br>• **กดค้าง 0.85 วิ (Long-Press)**: เปิดเมนูตั้งค่า |
| **อยู่ในเมนู / รายการ / ตั้งค่า** | • กด `Vol-` สั้น: เลื่อนลง / ถัดไป<br>• กด `Vol+` สั้น: เลื่อนขึ้น / ก่อนหน้า<br>• กด `BOOT` สั้น: เลือก / ตกลง / สลับค่า<br>• กด `BOOT` ค้าง: ย้อนกลับ (Back) | • **กด 1 ครั้ง (Click)**: เลื่อนไปรายการถัดไป (วนรอบ)<br>• **กด 2 ครั้งติดกัน (Double-Click)**: เลือก / ตกลง / สลับค่า<br>• **กดค้าง (Long-Press)**: ย้อนกลับ (Back) |

> **การควบคุมระดับเสียงและไมโครโฟนบนบอร์ดจิ๋ว:**
> - **XH-S3E-AI_V1.0 (`NS4168`)**: เนื่องจากแอมป์ดิจิทัล `NS4168` ไม่มีรีจิสเตอร์ลดเสียงฮาร์ดแวร์ ระบบจึงคำนวณระดับเสียงด้วยโค้ง Perceptual (`volumeScale(0..100)`) แยกอิสระระหว่างเสียงพูด AI (`vGain`) และเสียงวิทยุ/เพลง (`_radioVolume`) ก่อนผสมสัญญาณและส่งเข้า Software Echo Reference สำหรับ AEC และ Echo Gate
> - **Xmini-C3 (`ES8311`)**: ใช้รีจิสเตอร์ DAC Volume ของชิป `ES8311` ร่วมกับการชดเชยระดับเสียงวิทยุ/AI แบบ dB และการอ่าน DAC Loopback
> - **การปลดล็อกไมค์ (Unmute)**: หากสั่ง AI ปิดไมค์ (`mute_microphone`) หรือเผลอกดปุ่มปิดไมค์ สามารถกดปุ่ม `BOOT` สั้นๆ ที่หน้าหลักเพื่อเปิดไมค์กลับได้ทันที หรือเข้าไปเปิด/ปิดในเมนู **ตั้งค่า > ตั้งค่าเสียง > ไมโครโฟน** บนจอ OLED

---

## 4. การ Build, Upload และใช้งานร่วมกับ ESP32-AI Studio

### 4.1 คำสั่ง Build & Upload (Windows PowerShell)

```powershell
# 1. บอร์ดสีม่วง SparkleIoT XH-S3E-AI_V1.0 (ESP32-S3-N16R8)
pio run -d firmware-s3-mini
chcp 65001 > $null; $env:PYTHONUTF8 = "1"; $env:PYTHONIOENCODING = "utf-8"; pio run -d firmware-s3-mini -t upload --upload-port COM3

# 2. บอร์ดสีดำ Xmini-C3 (ESP32-C3 16MB No-PSRAM)
pio run -d firmware-c3-mini
chcp 65001 > $null; $env:PYTHONUTF8 = "1"; $env:PYTHONIOENCODING = "utf-8"; pio run -d firmware-c3-mini -t upload --upload-port COM3
```

### 4.2 การใช้งานผ่าน ESP32-AI Studio (`tools/pc_app/esp32_ai_studio.py`)
- เมื่อเสียบสาย USB-C เข้ากับบอร์ดแล้วกด **เชื่อมต่อ** ในโปรแกรม **ESP32-AI Studio** โปรแกรมจะอ่านค่า `"chip": "xh-s3e-ai"` หรือ `"chip": "xmini-c3"` จาก `CONFIG` อัตโนมัติ
- แท็บ **🖥️ หน้าจอ** จะปรับขนาดจอเสมือนเป็น `128×64` (ขยาย 4x เป็น `512×256` พิกเซล) สามารถคลิกเมาส์บนจอเสมือนเพื่อกดปุ่มเมนู/รายการจากคอมพิวเตอร์ได้ทันที
- แท็บ **🔧 เฟิร์มแวร์** สามารถเลือกบอร์ด `ESP32-S3 • XH-S3E-AI_V1.0 (จอ 0.96" OLED)` หรือ `ESP32-C3 • Xmini-C3 (จอ 0.96" OLED)` เพื่อกด **Build** หรือ **Build + Upload** ได้โดยตรง

### 4.3 อัปเดตผ่าน Wi-Fi / ไฟล์ใน release (T169)
- แต่ละบอร์ดหาไฟล์ของตัวเองเท่านั้น: `OTA_ASSET_VARIANT` = `-xh-s3e-ai` → `*-app-xh-s3e-ai.bin`, `-xmini-c3` → `*-app-xmini-c3.bin`
  (XH-S3E-AI เป็น ESP32-S3 เหมือน ES3C28P: ถ้าหยิบ `-app.bin` จะติดตั้งผ่านและบูตด้วยขา/จอผิด)
- `python tools/make_release.py --board xh-s3e-ai` / `--board xmini-c3` (ค่าปกติ build ทุกบอร์ด) · `publish_release.py` แนบไฟล์ของทั้ง 4 บอร์ด
- แอปมือถือยังรู้จักแค่ S3 / P4 — อย่าใช้แฟลชบอร์ดจิ๋ว (XH-S3E-AI จะถูกมองเป็น ES3C28P)

### 4.4 ไมค์ XH-S3E-AI: กันเสียงห้อง / เสียงลำโพงที่ยังก้อง (T179)
- ไมค์ MEMS อยู่ติดลำโพง NS4168 → ค่า VAD ใน `firmware-s3-mini/src/app/AppConfig.h` เข้มกว่า ES3C28P:
  `AGENT_ECHO_TAIL_MS` 700 (ไมค์เปิดหลังลำโพงเงียบ), `AGENT_VAD_ONSET_CHUNKS` 3, `AGENT_VAD_ONSET_MIN_LEVEL` 0.04 (RMS ก้อนที่ดังสุดในช่วงเริ่มพูด)
- วัดจริง: เสียงห้อง 0.018–0.07 · คนพูดใกล้บอร์ด 0.13–0.38 · เสียงลำโพงที่ยังก้องหลังหยุดพูด 350 ms ~0.06 (เสียง 100)

### 4.5 การ์ดผลของ tool บนจอ 128×64 (T180, XH-S3E-AI)
- ตาราง: หัวการ์ด 17 px + 3 แถว × 15 px (ฟอนต์ไทย 20 px ต้องใช้ ~17 px ถึงจะเห็นวรรณยุกต์ครบ) · ตัวเลขใช้ Font0 6×8
- เนื้อหาเกิน 3 แถว = เลื่อนหน้าเองทุก 4 วิ (ข่าว 5.5 วิ) มี "1/3" มุมขวาบน · **Vol+ / Vol−** เลื่อนหน้าเอง · ปุ่มอื่น/แตะ = ปิดการ์ด (การ์ดอยู่ 30 วิ)
- การ์ดตาม tool: อากาศ (2 หน้า: ตอนนี้ + พยากรณ์) · ราคาเดี่ยว/แปลงเงิน · ตารางราคา/น้ำมัน/สแกนหุ้น/ปฏิทิน · ข่าว (หน้าละข่าว) · ข้อความ (คำนวณ, หน่วย, เวลาโลก, ตำแหน่ง, Wikipedia, ขนาดสัญญา, แจ้งเตือน) · วิเคราะห์ (ราคา + สัญญาณรวม) · แท่งเทียน/SMC (แนวรับ-ต้าน, โซน) · กราฟเส้น (ระดับน้ำ 1 สถานี, เศรษฐกิจ) · แถบ (กลัว/โลภ 0–100, ระดับน้ำ % ตลิ่ง, ฝน มม.)
- ตรวจภาพจริง: `tool <ชื่อ> <json>` แล้ว `screenshot` ใน serial (ต้อง `wake` ก่อน — โหมดนาฬิกาไม่แสดงการ์ด)

### 4.6 Xmini-C3 บนบอร์ดจริง (T181)
- v4.9.1 บูตไม่ขึ้น (abort วนรีบูต) → แก้แล้ว: pre-roll 600 ms, ตัวแปลงเสียงจำนวนเต็ม (C3 ไม่มี FPU), ไม่มีวิทยุ/เพลง/echo canceller — บูตเสร็จ ตอบ console ได้
- ~~ยังต่อ Gemini ไม่ได้~~ → **คุยด้วยเสียงได้แล้ว** (framework สร้างเองผ่าน `custom_sdkconfig` ใน `firmware-c3-mini/.pio-core`, setup แบบ stream, ถอดเสียงระหว่างอ่าน — ดู T181)
- **tool การลงทุน (TradingView) ใช้ได้ แต่ทำงานต่างจาก S3:** RAM ไม่พอเปิด TLS สายที่สองข้าง session ของ Gemini — AI พูด "ขอเช็คสักครู่" แล้วบอร์ดปิด session,
  ดึงข้อมูล, ต่อ session ใหม่แล้วให้ AI เล่าผล → ช้ากว่าเดิม ~3–5 วิ และ session ใหม่จำบทสนทนาจาก log ล่าสุดเท่านั้น (ไม่ resume)
- เวลาจริง (log): AI พูด "รอสักครู่นะ" ~2.5 วิ → ดึงข้อมูล 1.5–6 วิ (ราคา ~1.5, กราฟ ~5) → ต่อ session ใหม่ ~2 วิ แล้วเล่าผล
- กราฟแท่งเทียนบน C3 ใช้ 60 แท่ง (S3 300) · request ในงานเดียวกันใช้ TLS เดียว (keep-alive) · ไม่มี cache ผล tool · อากาศหน้าปัด/แจ้งเตือนราคา/สรุปความจำทำตอนไม่มี session เท่านั้น · ไม่มี `control_led`
- **tool ที่ต่างจากบอร์ดอื่นเพราะ RAM (T203):** `water` ระดับน้ำ / ฝน ต้องระบุจังหวัด (ทั้งประเทศไม่มี — AI จะถามจังหวัด) อ่านแบบไม่บีบทีละสถานี ~2.5–3.5 วิ ·
  `economic_calendar` อ่านทีละเหตุการณ์ เก็บเฉพาะ High / Medium · TradingView ขอทีละ series (economy 10 ชุด ~3 วิ; สัญญาณ 4 กรอบเวลา / เทียบสินทรัพย์ บางชุดตกไปใช้ Yahoo) ·
  `market_sentiment` ไม่มี `stocks` (ต้องใช้ ~120 KB) — ใช้ `get_market_quote TVC:VIX` แทน · ไม่มี `market_anticipation`, `vehicle`, `play_radio` / `stop_radio`, `control_led`
- ทดสอบ tool ข้อมูลสดจาก console: ~~`sleep` ก่อน~~ — **T255: คำสั่ง `tool` (console / Studio / ปุ่มทดสอบของแอป Flasher) ปิด session ของ Gemini
  ให้เองแบบเดียวกับ AI เรียก** (`_consoleWebPending` นับเข้า `_webPending` → `serviceOfflineTool` ปิดหลัง 0.3 วิ แล้วต่อใหม่เมื่อบรรทัด TOOL ออก;
  tool ที่ไม่ใช้เน็ต — calculate / convert_units / position_size / notes — ไม่ปิด) · `tools` พิมพ์รายการที่ประกาศได้แล้ว (T203)
- จอ OLED ของ Xmini-C3 เป็นสองโซน: แถว 0–15 สีเหลือง (แถบสถานะ / หัวการ์ด) ที่เหลือสีฟ้า — ไม่มีซับไตเติลคำพูด ดวงตาอยู่กลาง y 36 ตลอด (T183; XH-S3E ก็ไม่มีซับไตเติลคำพูดแล้วเช่นกัน) · หน้านาฬิกาพักจอ: วันที่ + อากาศอยู่แถบเหลืองด้านบน เวลาอยู่ด้านล่าง
- แถบสถานะ (ทั้งสองบอร์ด) สูง 16 px = แถบเหลือง · ข้อความแจ้งเตือน/ข้อความระบบขึ้นในแถบสถานะ บรรทัดเดียว ยาวเกิน = ตัวอักษรวิ่ง (ไม่ทับดวงตา)
- build: ต้องสั่งจาก PowerShell; ครั้งแรกหลังแก้ `custom_sdkconfig` ล้ม (สร้าง libs ใหม่ ~9 นาที) → `pio run` ซ้ำผ่าน

### 4.7 Smart Life (Tuya Cloud) บน Xmini-C3 (T255)
- ผู้ใช้: "ทดสอบ smart_home กับทั้ง 2 บอร์ด" (sp154 + Xmini-C3) — C3 ยังไม่มี (T254 = บอร์ด S3) → tool `smart_home` + console `tuya` + `smarthome::begin()`
  ใน setup เหมือน S3 · `firmware-c3-mini/src/agent/SmartHome.*` + `util/TuyaSign.h` = **ไฟล์เดียวกับ S3 / P4** (แก้ที่ `src/` แล้วก๊อป)
- **ครั้งแรกต่อ Tuya ไม่ได้ (`GET /v1.0/token -> -1` ใน 0.2 วิ):** session Live เปิดอยู่ heap เหลือ 24 KB ก้อนใหญ่สุด 13 KB — TLS สายที่สองไม่พอ
  (เหมือน tool อื่นของ C3, T181) → ใน `SmartHome.cpp` บล็อก `#if defined(BOARD_XMINI_C3)`: `nethold::Hold` ทั้งงาน (รอ Live ปิด + RAM) +
  `useBuiltinCACertBundle()` แทน PEM 4 root · บอร์ดอื่นไม่เปลี่ยน
- ทดสอบบนบอร์ด (COM6, รหัสปลอม): `tuya set` → sg ✓ · `tool smart_home list` ตอน session เปิด → ปิด Live 0.3 วิ, token 200 ใน 1.1 วิ, Tuya ตอบ 2009 (รหัสผิด = ถูก),
  session กลับมาใน ~4 วิ ✓ · `ask` "ในบัญชี Smart Life ของฉันมีอุปกรณ์อะไรบ้าง" → AI เรียก `smart_home list` เอง แล้วบอกว่าดึงไม่ได้ ✓ ·
  รีบูตแล้วรหัสอยู่ ✓ · `tuya clear` ✓ (บอร์ดไม่มีรหัสแล้ว) · ยังไม่ได้ลองรหัสจริง / สั่งสวิตช์จริง
- image 2,404,288 B (ช่อง 5 MB) · ปุ่มตั้ง Smart Life ในแอป Flasher (.exe 2.4.0 / .apk 2.3.0) ใช้กับบอร์ดนี้ได้เลย (คำสั่งเดียวกัน)
