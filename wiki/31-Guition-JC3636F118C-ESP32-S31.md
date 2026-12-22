---
tags: [hardware, pinout, guition, esp32-s31, board, st77916, cst816s, pdm, pcm5100a, round-display, knob, arduino-4]
created: 2026-12-05
status: verified on the user's board (COM11, 2026-12-06) — HUD 360x360 (4 watchfaces: Arc HUD, Classic Clock, Weather+PM2.5, Market Ticker), DRV2605L haptic, Multi-Mode Smart Dial (Menus/Timer/Smart Home/BT DAC), Bluetooth A2DP Source + Sink Hi-Fi DAC, thermal/power management (320/160/80 MHz + Core-0 die temp ~29-32 C + idle 5/1 fps + XSMT auto-mute), and full PC/Mobile Flasher & Studio Ecosystem support
---

# 31 — บอร์ด Guition JC3636F118C (ESP32-S31, ปุ่มหมุนจอกลม 1.8" 360×360)

> **Related:** [[28-SenseCAP-Watcher]] (จอกลม + knob — UI 240×240 ขยายลงวงกลมแบบเดียวกัน) · [[27-Waveshare-S3-LCD-1.54]] (UI 240×240, ทัช CST816S) ·
> [[26-JC3248W535-3.5inch]] (เสียงไม่มี codec — `AUDIO_SIMPLEX`) ·
> [[07-Troubleshooting-Log#T273 บอร์ด Guition JC3636F118C (ESP32-S31) — ซอร์สเดียวกันบน Arduino 4.0 / IDF 6.1]]

**Guition JC3636F118C-I-YR1** — กล่องปุ่มหมุนโลหะ CNC (Ø66 × 22 มม.) รุ่นอัปเกรดของ JC3636K518C (ESP32-S3) · ชิป **ESP32-S31NRV16**
(RISC-V HP 2 คอร์ 320 MHz + LP core, SRAM 512 KB, Wi-Fi 6 2.4 GHz, BT 5.4 LE + Classic, 802.15.4) + flash **16 MB QIO** + PSRAM **16 MB octal 250 MHz** ·
จอกลม **1.8" 360×360 ST77916 (QSPI)** + ทัช **CST816S** · **knob** (encoder A/B) · ไมค์ **PDM MEMS MSM261D4030H1CPM** · ลำโพงผ่าน **DAC PCM5100A** (I2S, ไม่มี codec) ·
IMU **QMI8658C** · microSD (SDMMC 4-bit) · แบต (รุ่นมีแบต) · ชิปสั่น **DRV2605L** (ขาไม่อยู่ในไฟล์ของ Guition)

**ที่มา:** ผู้ใช้ได้บอร์ดนี้มา (2026-12-05, T273) → เฟิร์มแวร์ `firmware-s31/` · release `-factory-jc3636f118.bin` / `-app-jc3636f118.bin` ·
`config` "chip" = `jc3636f118` · บทความ: globalbyteshop.com "guition-jc3636f118c-esp32-s31-rotary-encoder", CNX Software 2026-10-22

> **ซอร์สแยกของตัวเอง (2026-12-06, ผู้ใช้: "s31 สร้างเฟิร์มแวร์แยกต่างหากจาก s3 จะดีกว่า ไม่ต้องระวังบอร์ดอื่นใช้งานไม่ได้"):**
> `firmware-s31/src/` + `firmware-s31/include/` (+ `secrets.h` ของตัวเอง, git-ignore) + `firmware-s31/partitions_sr.csv` = สำเนาจาก `src/` / `include/`
> ณ วันนั้น (พร้อมงาน T273 ทั้งหมด) — แบบเดียวกับ `firmware-p4/` · `lib/` (ตัวถอด helix) ยังใช้ร่วม · `src/` / `include/` ของ S3 กลับเป็นโค้ดก่อน T273
> ทุกบรรทัด ยกเว้นแก้บั๊ก Watcher หนึ่งจุด (แถบภาพสุดท้ายอ่าน `srcOf` เลยตาราง — `src/ui/UiManager.cpp`) · ทุก path `src/…` ในหน้านี้ที่เป็นงานของ S31
> (`RoundHud`, `BtSpeaker`, `AdcRead`, `CryptoCompat`, `LGFX_JC3636F118`) = `firmware-s31/src/…` · ฟีเจอร์ที่อยากได้ทั้งสองฝั่ง ต้องแก้ทั้งสองชุด ·
> build ทดสอบหลังแยก: S31 image เท่าเดิม (4,421,184 B), S3 ทั้ง 8 env, host tests 4,545 ผ่าน
>
> **T279 — รองรับ UI & AI Live 5 ภาษา (`th/en/zh/vi/id`):** พอร์ต `UiLang` + 5 ภาษาครบทุกหน้าจอของ S31 (`RoundHud`, `HudArt`, `DialScreens`, `BtDacScreen`, `SettingsScreens`, `CardScreen`, `RadioScreen`, `LangScreen`) พร้อมฟอนต์ `LangExt15/18` + `CjkCn16` (0 missing glyphs) และ `set uilanguage` / `set language` — build `jc3636f118` ผ่าน (RAM 32.5%, Flash 87.7%)

## ⚠️ ชิปใหม่ = core ใหม่

ESP32-S31 ต้องใช้ **Arduino-ESP32 4.0.0 / ESP-IDF 6.1.1** (pioarduino **61.04.00**, ออก 2026-11-19, บอร์ด `esp32-s31-coreboard-1`) —
บอร์ดอื่นทุกตัวยังอยู่บน 55.03.312 (Arduino 3.3.12 / IDF 5.5.5) · จึงแยกโฟลเดอร์ `firmware-s31/` ที่มี **core ของตัวเอง** (`core_dir = .pio-core`,
แบบ `firmware-s3-tcp` / `firmware-c3-mini`) — framework 4.0, libs และ toolchain GCC 15 ไม่ไปทับของบอร์ด S3 ใน `~/.platformio`
· build: `cd firmware-s31` แล้ว `pio run` / `pio run -t upload` · ครั้งแรกดาวน์โหลด core ~1+ GB ลง `firmware-s31/.pio-core` (git-ignore)

## ขา (Guition `board_pins.h` / `board_peripherals.yaml` / `board_devices.yaml`, jc3636f118)

| หน้าที่ | ขา |
|---|---|
| จอ ST77916 (QSPI บน SPI2, mode 0 — Guition 80 MHz, ที่นี่ 40 MHz) | CS **13**, SCK **12**, D0–D3 **14 / 15 / 16 / 17**, RST **18**, TE 19 (ไม่ใช้) · ไฟจอ **5** (PWM, HIGH = ติด) |
| ทัช CST816S (I2C0, 400 kHz) | SDA **11** / SCL **10**, RST **9**, INT **8** · แอดเดรส **0x15** (yaml ของ Guition เขียน 0x2A = แบบ 8 บิต) |
| IMU QMI8658C (I2C1) | SDA **42** / SCL **43** (ยังไม่ได้ใช้) |
| ไมค์ PDM (I2S0 — PDM→PCM มีแค่ I2S0) | CLK **39**, DATA **37** |
| ลำโพง I2S → PCM5100A (I2S1, Philips 16-bit stereo, ไม่มี MCLK) | BCLK **53**, LRCK **51**, DOUT **52** · ไม่มีขาเปิดแอมป์ในไฟล์ |
| Knob | A **7**, B **6** · **ไม่มีสวิตช์กด** ในไฟล์ของ Guition |
| แบต | ADC **GPIO 55** ผ่าน 15k / 10k (**×2.5**) · ไม่มีขาบอกการชาร์จ |
| microSD (SDMMC slot 1, 4-bit) | CLK **24**, CMD **25**, D0–D3 **20 / 21 / 22 / 23** |
| BOOT | GPIO **61** (Arduino 4.0 `BOOT_PIN` ของ S31) — อยู่ในกล่อง กดไม่ได้ |
| USB-C | หันด้านหนึ่ง = "Firmware Programming" (USB Serial/JTAG ของ S31, VID 303A), อีกด้าน = "File Transfer" (ตามเอกสารผู้ผลิต) |

ตาราง init จอของ Guition (`lcd_init_commands.h`, Apache-2.0 ของ Espressif) = **ของ JC3636K518 ทุกคำสั่ง** และ = `Panel_ST77916` ของ LovyanGFX
(183 คำสั่ง เทียบทีละคำสั่ง) ต่างแค่ท้ายตารางที่ Guition ส่ง INVON → ที่นี่ `cfg.invert = true`

## เฟิร์มแวร์

- **หน้าหลักใหม่ "HUD จอกลม" (T273, ผู้ใช้ขอ: ล้ำสมัย เหมาะกับจอวงกลม):** `src/ui/RoundHud.*` วาดที่ **360×360 เต็มจอ** (ไม่ขยาย) — `LCD_ROUND_NATIVE`:
  `Screen::native()` / `drawNative()` → `UiManager` วาดหน้าจอนั้นลง sprite 360×360 (PSRAM 253 KB) แล้ว push 1:1, ทัชเป็นพิกเซลจอ; หน้าอื่น (เมนู)
  ยังเป็น 240×240 ขยาย (ตอนสลับกลับลบวงรอบ band ครั้งเดียว) · จากขอบเข้าใน: bezel ขีด 60 ขีด + **ดาวหางวิ่งตามวินาที** · วงแถบเกจ: **NET** (Wi-Fi 5 ขีด,
  ซ้ายบน — แดงเมื่อหลุด), **แบต** (ขวาล่าง, USB = ฟ้า), **MIC** (เสียงคน, ซ้าย), **AI** (เสียงผู้ช่วย, ขวา) แบบ segment + peak · ปุ่มกลมบนวง: **⚙ ตั้งค่า (ขวาบน —
  ตรงกับข้อความตั้งค่า)**, **ไมค์ เปิด/ปิด (ซ้ายล่าง)**, **🔔 แจ้งเตือน (ล่าง, เมื่อมี)** · วงหมุนสวนกัน 2 วง (3 โค้ง / 64 ขีด) เร็วตามสถานะ · **แท่งเสียง 72 แท่ง**
  รอบแกน ขยับตามคนที่พูด · แกนกลาง: แก้วมืด + ขอบเรืองแสง (คิด = จุดร้อนวิ่งรอบ), **เวลา Orbitron**, วันที่ไทย/อากาศสลับทุก 6 วิ, สถานะภาษาไทย ·
  สีตามสถานะ: ฟ้า พร้อม / เขียวน้ำทะเล ฟัง / อำพัน คิด / ม่วง พูด / น้ำเงิน เชื่อมต่อ / แดง ขัดข้อง / เหลือง ตั้งค่า / เทา ไมค์ปิด · หลับ = หรี่ + "แตะเพื่อคุย"
  (ไม่มีคำปลุก) · ข้อความระบบ / ตัวเลขที่ AI พูด (FactBox) / วิทยุ แสดงครึ่งล่าง · แตะที่อื่น = คุย, กดค้าง = เซสชันใหม่, ปัดซ้าย-ขวา = เครื่องเล่นเพลง
  · **การวาด:** ส่วนนิ่ง (พื้น gradient, จุด hex, วง, ขีด, แก้ว, ปุ่ม + ชื่อเกจ) วาดครั้งเดียวลง `_bg` (ปุ่ม/ชื่อวาดใหม่เฉพาะตอนหน้าตาเปลี่ยน) · ส่วนเคลื่อนไหว
  ใช้ตารางพิกเซลเชิงขั้วที่คำนวณไว้ (index + มุม 15 บิต + น้ำหนักนิ่ง) → ต่อเฟรมเป็นงาน integer + บวกแสง (additive) · วัดบนบอร์ด: วาด ~17 ms
  (copy 5.7, เกจ 1.9, วง 2.8, glow 3.5, แท่ง 1.7, กลาง 1.3) + push 22.5 ms ที่ 80 MHz → ~16 fps (console `uistat` บรรทัด HUD) · ตอนแรกใช้ float ต่อพิกเซล = 90 ms/เฟรม
  · console **`hud <idle|listen|think|speak|sleep|error|connect|setup> [ระดับ]`** = ดูสถานะนั้น 20 วิ (แคปด้วย `screenshot` ได้ภาพ 360×360)
  · ธีม "ดวงตา" (`facetheme eyes`) และหน้านาฬิกาหรี่ (power save) ยังเป็น 240×240 เดิม
  · (ภาพและการวาดของหน้า Arc HUD ตอนนี้เป็นของ T275 ด้านล่าง — ย่อหน้านี้คือ T273 รุ่นแรก)
- **ธีมหน้าหลักใหม่ 5 แบบ (T275, 2026-12-07 — ผู้ใช้: 5 ธีมเดิมไม่สวย ไม่ล้ำสมัย; คอนเซ็ปต์เดียว: วงแหวนรอบนอก = นาฬิกา, ที่เหลือปรับได้หมด):**
  `src/ui/HudArt.*` = C++ ล้วน ไม่มี Arduino → **โค้ดเดียวกันพรีวิวบน PC ได้:** `tools\hud_preview\build.bat [hh mm ss]` (MSVC) → `tools/hud_preview/build/theme<N>_<idle|listen|think|speak>.png`
  + `sheet.png` (ข้อความไทยใช้ฟอนต์ VLW ชุดเดียวกับบอร์ด, พิมพ์เวลาที่ใช้ต่อชั้น) · `RoundHud` เหลือแค่ต่อสาย สถานะ เวลา และหน้าปัดอื่น 3 แบบ (ไม่เปลี่ยน)
  - **ทุกธีม:** ชั่วโมง / นาที / วินาที อยู่บนวงแหวนรอบนอก (แต่ละธีมแสดงต่างกัน) · กลาง = เวลาตัวใหญ่ 50 px ด้วย **ฟอนต์เวกเตอร์ของเราเอง** (เส้นมุมตัด
    anti-alias + เรืองแสง ขนาดไหนก็คม — แทน Orbitron ที่เป็น bitmap 1 บิตขอบแตก) · บน = วันที่ / อากาศสลับทุก 6 วิ · ล่าง = สถานะ (สีตามสถานะเดิม) · วงเสียง
    รัศมี 106 กระเพื่อมตามเสียง + โค้งวิ่ง (คิด = จุดร้อนหมุน) · ปุ่ม 4 มุมที่ r = 130 (`hudart::kPodR` — `hit()` ใช้ค่าเดียวกัน) + กระดิ่งล่างเมื่อมีแจ้งเตือน ·
    ปุ่มที่กำลังใช้ (ไมค์ตอนฟัง, ตั้งค่าตอนรอตั้งค่า) มีวงหายใจรอบ · ปุ่มแบตมีโค้งระดับแบต (เขียว/ส้ม/แดง) + ตัวเลข, USB = สายฟ้า
  - `0 ฮาโล` (ค่าเริ่มต้น): เรียบ ใส · ขีด 60 ขีดที่วินาทีผ่านสว่างแล้วจางตามหลัง + ลูกปัดเลื่อนลื่นบนเส้นใน · โค้งขาวจาก 12 ถึงนาที + จุดหัว · ขีดฟ้าที่ชั่วโมง
  - `1 เตาพลังงาน`: เซลล์ 60 ช่อง = นาที (ชาร์จไล่ฟ้า ช่องล่าสุดขาว ช่องนาทีปัจจุบันเติมตามวินาที) · หมุดทอง 12 จุด + เส้นทองถึงชั่วโมง · ประกายวิ่งบนรางทอง = วินาที · พื้นรังผึ้ง
  - `2 เรดาร์`: เขียวฟอสเฟอร์ทั้งหน้า · **ลำแสงกวาด = เข็มวินาที** (หางจาง + ขีดสเกลสว่างตาม + จุดเป้าติดเมื่อกวาดผ่าน) · สามเหลี่ยมที่ขอบ + เส้น = นาที · เส้นทิศประ = ชั่วโมง · เลข 00–55 · scanline
  - `3 นีออน`: ไฟ LED เอียง 60 ช่อง = นาที (ชมพู → ฟ้า) · แท่งฟ้าเรือง = ชั่วโมง · จุดวิ่งแยกสี RGB = วินาที · ตัวเลขแยกสีชมพู/ฟ้า + glitch สั้น ๆ ทุก 9 วิ · พื้นกริด synthwave · แท่ง spectrum 48 แท่ง
  - `4 โครโนกราฟ`: หน้าปัด sunburst + ขอบเซรามิกพิมพ์เลข 5–55 + สามเหลี่ยมส้มที่ 12 · เข็มชั่วโมง/นาทีอยู่บนขอบ (นาทีปลายส้ม) · เข็มวินาทีส้มเดิน 8 จังหวะ/วิ · เกจเสียง ซ้าย = คน ขวา = AI
  - **การวาด 3 ชั้น:** **base** ต่อธีม ครั้งเดียวตอนเปลี่ยนธีม (วัดบนบอร์ด 0.5 s ที่ 320 MHz, 0.9–1.3 s ที่ 160, 2.5 s ที่ 80) → **overlay** (นาที/ชั่วโมงบนวง ตัวเลข ข้อความ ปุ่ม) วาดลงสำเนา
    base เฉพาะเมื่อเปลี่ยนนาที / ไมค์ / Wi-Fi / แบต (~0.1–0.28 s ที่ 160 MHz) — เปลี่ยนสถานะ AI วาดแค่แถบบรรทัดสถานะ, วันที่/อากาศแค่แถบบรรทัดบน (ไม่กระตุก) · Wi-Fi bars มี hysteresis 3 dB
    → **live** ต่อเฟรม (วินาที วงเสียง การเคลื่อนไหว) ผ่าน **ตารางพิกเซลเชิงขั้วเรียงตามมุม** (3 วง: 140–180, 106–150, 90–122 ~0.6 MB PSRAM) → งานในเสี้ยวมุมจ่ายแค่พิกเซลในมุมนั้น
    · ต่อเฟรมวัดได้ copy 7.6–8.2 + motion 11–15 ms ที่ 160 MHz (เดิม ~80 ms ทุกเฟรม) · console `uistat` บรรทัด HUD = base / overlay / copy / motion / hint + overlay ล่าสุด + MHz + stack ที่ไม่เคยใช้ของ task `ui`
  - กับดักที่เจอ: (1) task `ui` stack 6 KB ล้น (Guru Meditation "Breakpoint" ใน `ink()`) — Pen ~1.2 KB ต่ออัน → stack 10 KB + ส่วนของแต่ละธีมเป็น `HUD_NOINLINE` (เหลือ ~4.9 KB)
    (2) libm ของ S31 ช้า: atan2f / expf / cosf / fmodf ต่อพิกเซลทำ base 3.5 s → `angleOf()` polynomial, ตาราง exp, แสงทิศทางคิดจาก dx/dy, ตัดสิน bbox ต่อรูปทรงใน Pen
  - NVS `"hudtheme"` เดิม (0–4) ใช้ต่อได้ (เลขเดิม ได้ธีมใหม่) · console `hudtheme 0..4|next|prev` · ตั้งค่า → หน้าจอ → "ธีมหน้าหลัก" / Quick Hub
- **UI หน้าอื่น:** UI 240×240 แบบ smartwatch ของ Waveshare 1.54 (`LCD_SQUARE_PANEL` + `LCD_ROUND_PANEL`) — `UiManager::present()` ขยาย **1.17 เท่า (280 px,
  `LCD_ROUND_BAND`)** วางกลางจอ (x/y 40–319): วงกลมรัศมี 180 เห็น canvas ถึง 154 px จากกลาง (Watcher 152 px) · ทัช map ย้อนกลับใน `mapTouch()`
  · แก้ไปด้วย: แถบสุดท้ายของ Watcher (324 = 40.5 แถบ × 8 แถว) อ่าน `srcOf[324..327]` เลยตาราง → ตอนนี้แถบสุดท้ายสั้นตามจริง
- **จอ:** `LGFX_JC3636F118.hpp` — `lgfx::Panel_ST77916` ของ LovyanGFX ตรง ๆ (LovyanGFX **1.3.1** ใน env นี้ — รองรับชื่อ component ของ IDF 6) ·
  **ไม่ใช้ DMA** (`dma_channel = 0`): บนบอร์ดจริง เฟรมแรกแบบ DMA ไม่จบ (บูตค้างหลัง `[UI] 240x240`) — LovyanGFX เขียน register ของ GDMA เองและไม่มี layout ของ S31;
  `fillScreen` (CPU เติม FIFO) ใช้ได้ → ทุกอย่างผ่าน FIFO · SPI **80 MHz** (ของ Guition; 40 MHz push 360×360 = 35 ms, 80 MHz = 22.5 ms)
- **ทัช:** `TouchCST816.h` ตัวเดิม + `setRange(360, 360)` (เดิม clamp 0–239)
- **เสียง (`AUDIO_SIMPLEX`, `AudioSimplex.cpp`):** ลำโพง I2S1 24 kHz 16-bit stereo → PCM5100A (สร้างนาฬิกาเองจาก BCK) · ระดับเสียงเป็น gain ดิจิทัล ·
  ไมค์ **PDM บน I2S0** 16 kHz 16-bit stereo — **บนบอร์ดจริงสองช่องได้ข้อมูลเดียวกัน** (console `audio` บรรทัด `PDM slots`) ช่องไหนก็ได้ · บังคับช่อง: `pdmslot L|R|auto` ·
  gain แบบเดียวกับไมค์ I2S (×16 ที่ `micgain` 5, ขั้นละ 6 dB) · echo reference = สิ่งที่ส่งไปลำโพง
- **Knob:** หมุน = เสียงผู้ช่วย ±5 % (ตัวนับ quadrature ใน interrupt ร่วมกับ Watcher, 4 ขอบ/คลิก) · ไม่มีปุ่มกด → แตะ / กดค้าง / เมนู = ทัชจอ
- **SD:** SDMMC 4-bit (ตกไป 1-bit ถ้า 4-bit ไม่ขึ้น — โค้ดเดิมของ ES3C28P)
- **ขาว่าง (devices.json):** ไม่มี — ทุกขาเป็นของบอร์ด
- **ไม่มีคำปลุก:** libs ของ Arduino 4.0 **ไม่มี ESP-SR สำหรับ S31** (มีแค่ S3 / P4) → `WakeWord.cpp` เป็น stub (`__has_include`) ·
  ผู้ช่วยตื่นด้วยการแตะจอ หรือเสียงดัง (แบบบอร์ดที่ไม่มี model partition) · `pio_sr_model.py` / `make_release.py` ไม่แฟลช `srmodels.bin` ให้ชิปที่ไม่มี ESP-SR
- **ยังไม่ได้ทำ:** IMU (QMI8658C บน 42/43 ไม่ตอบสแกนบนบอร์ดรุ่นนี้), ตรวจการชาร์จ
- **อัปเกรด 5 ด้านใหญ่สำหรับ S31 (T274, 2026-12-06 — ทดสอบบน COM11 ครบ):**
  1. **ชิปสั่น Haptic `DRV2605L` (`0x5A` บน I2C0 ร่วมกับทัช 11/10):** `src/system/Haptic.*` ใช้ ROM waveform library ของ TI (`tick`, `limit`, `tap`, `confirm`, `alert`, `play(1..123)`), จำกัดอัตรา 18 ms กันชนทัช, สวิตช์เปิด/ปิด + เลือก `LRA`/`ERM` ในตั้งค่า → เสียง และ console `haptic` (ตรวจเจอบนบอร์ดจริง `id 7 ready`)
  2. **Smart Dial หลายโหมด (`src/ui/DialScreens.*`, `Screen::onKnob`):** ปัดขึ้นที่หน้าหลัก → **Quick Hub** (`วิทยุ/MP3`, `ลำโพง Bluetooth DAC`, `จับเวลา Smart Dial`, `Smart Home Dial`, `สลับหน้าปัด 360°`, `ตั้งค่า`) · หมุน knob เลื่อนรายการใน `ListScreen` และเปลี่ยนหน้าใน `SmartwatchMenuScreen` ได้ พร้อมสั่น tick/limit · หน้า **Timer Dial** 360×360 (หมุนตั้งนาที Pomodoro/จับเวลา, แตะกลางเริ่ม/พัก, สั่น+ติ๊ดเมื่อหมดเวลา) · หน้า **Smart Home Dial** 360×360 แบบ Nest (หมุนคุมแอร์ 16–30°C / หรี่ไฟ / สวิตช์ผ่าน Tuya async worker)
  3. **หน้าปัด Native 360×360 4 แบบ + ธีมหน้าหลัก Sci-Fi 5 สไตล์ (`RoundHud.cpp`, ปัดซ้าย-ขวาที่หน้าหลัก / console `hudface 0..3` & `hudtheme 0..4` / Quick Hub / ตั้งค่า → หน้าจอ):**
     - `0 Arc HUD` — ธีม 5 แบบ (จำไว้ใน NVS `"hudtheme"`) · **T275 (2026-12-07) แทนที่ 5 ธีม Sci-Fi ของ T274 ทั้งชุด** (ผู้ใช้: ไม่สวย ไม่ล้ำสมัย) — ดูหัวข้อ "ธีมหน้าหลักใหม่ 5 แบบ (T275)" ด้านล่าง
       (T274 เดิม: Orbital / Mark-85 / CrimsonRadar / CyberOverdrive / ChronoTurbine — วงเวลา 3 ชั้นแบบแถบโหลด วาดใหม่ทุกเฟรม ~80 ms)
     - `1 นาฬิกาเข็มคลาสสิก` (Classic Analog Clock + เข็มวินาทีแดง + วันที่ไทย/อุณหภูมิ), `2 อากาศ & PM2.5 เต็มวง` (วง AQI Air4Thai + ความชื้น + PM2.5), `3 ราคาตลาด (Ticker)` (XAUUSD / BTCUSDT / NVDA / AAPL / USDTHB ดึงสดผ่าน HTTPS `webtools::scanTickers()` ทุก 90 วิ, แตะซ้าย/ขวาเปลี่ยนสินทรัพย์) · จำหน้าปัดไว้ใน NVS `"hudface"`
  4. **Bluetooth Receiver / Hi-Fi DAC (`A2DP Sink` → 5-Band EQ → แจ็ค 3.5 มม. PCM5100A):**
     - `BtSpeaker.*` รองรับสลับโหมด **Source (ส่งไปหูฟัง)** ↔ **Sink (รับเสียงจากมือถือชื่อ `ESP32-AI DAC`)** สด ๆ โดยไม่ต้องรีบูต (ตั้งค่า → เสียง → Bluetooth, Quick Hub, หรือ console `bt mode sink|source` / `bt dac`) · รับ SBC เต็มสปีด (Bitpool 53 ~327 kbps)
     - **อัปเกรดคุณภาพเสียง Hi-Fi ให้ดังและใสเท่า MP3 ในตัว:** เปลี่ยนตัวแปลงความถี่ 44.1→48 kHz เป็น **4-Point Cubic Hermite (Catmull-Rom) Resampler** (48 kHz ตรงใช้ direct copy ไม่ลดทอนรายละเอียด) + **Primed Jitter Buffer 110 ms (กู้คืนเร็ว 30 ms, เป้า 130 ms) + Clock-Drift Tracking (±0.3%) + Wi-Fi/BT Coexistence (`ESP_COEX_PREFER_BT` + `ESP_COEX_BT_ST_A2DP_STREAMING`) + งดสแกน Wi-Fi roaming ระหว่างฟัง BT DAC** กันเสียงกระตุก/underrun จาก Wi-Fi, เพิ่ม **`SPK_MAKEUP_GAIN` (+6 dB) + Linked-Stereo Peak Envelope Limiter (`-0.8 dBFS`, release 100 ms)** แทน waveshaper + ปรับเส้นระดับเสียง BT เป็น `x^1.45` และรายงานมิเตอร์ `audio` dBFS ตรงกับโหมด MP3, แยกโหมดเอาต์พุต DAC (`audioeq::dacStereo()`, ค่าเริ่มต้น **Stereo แท้** สำหรับลำโพง/AUX 3 ขีด — แตะสลับ `Stereo ↔ TRRS` ได้ทันทีบนหน้าจอ DAC)
     - **5-Band Studio Biquad Equalizer (`src/audio/AudioEq.*`):** EQ 5 ย่านความถี่สเตอริโอ 48 kHz (`60Hz` Low-Shelf, `230Hz`, `910Hz`, `3.6kHz`, `12kHz` High-Shelf; `-9..+9 dB` ลด pre-attenuation เหลือเฉพาะส่วนเกิน +3 dB เพื่อให้เสียงร้องและแหลมใสพุ่งชัดเท่า MP3) · 6 พรีเซ็ต (`Flat`, `Hi-Fi นุ่มใส` ค่าเริ่มต้น, `Bass+` `[+5,+3,0,+2,+3]`, `Vocal`, `Rock`, `EDM`) + `Custom` ปรับเองทีละย่านด้วยปลายนิ้วหรือหมุน **Red CNC Knob** (บันทึก NVS, console `eq [preset|band|stereo|trrs]`)
     - **AVRCP CT + TG สมบูรณ์ + CoD ลำโพง:** ตั้ง Bluetooth Class of Device เป็น **Loudspeaker (`0x240414`)** หลังเริ่ม A2DP, รีอินิท AVRCP CT+TG ครบเมื่อสลับโหมด Source↔Sink, ส่งคำสั่ง **เล่น/หยุด (`II`/`>`), เพลงถัดไป (`>>`), เพลงก่อนหน้า (`<<`)** ด้วย **ตัวจับเวลาค้างปุ่ม 85 ms (`esp_timer`)** ก่อนส่ง `RELEASED` เพื่อรองรับ Android/HONOR MagicOS (ไม่ส่ง `RELEASED` ทันที 0 ms), ขยายรัศมีแตะปุ่มบนจอกลมเป็น 32 px กันนิ้วขยับเล็กน้อยแล้วปุ่มหลุด, ยึดสถานะ `AVRCP PLAY_STATUS` + `gPauseHoldUntil` กรองแพ็กเก็ตเงียบ 3 วิหลังหยุดของ Android ให้ไอคอน `II`/`>` นิ่งทันทีไม่เด้งกลับ, กรองข้อความ `"Not Provided"`, และซิงค์ระดับเสียง 2 ทางระหว่างปุ่มเสียงมือถือกับปุ่มหมุนบนบอร์ด (`ESP_AVRC_TG_SET_ABSOLUTE_VOLUME_CMD_EVT`) · หมายเหตุเรื่อง **AAC**: IDF 6.1 Bluedroid รองรับ `ESP_A2D_MCT_M24` เฉพาะเมื่อเปิด `CONFIG_BT_A2DP_USE_EXTERNAL_CODEC=y` (ต้อง rebuild hybrid libs และใช้ external AAC/SBC codec ทั้ง Sink และ Source)
  5. **บริหารพลังงาน + ลดความร้อนบอดี้โลหะ + Ecosystem:**
     - แก้ `_cpuMhz` (เดิมติด 240 ทำให้ค้าง 320 MHz ตลอด) → สเกล native CPLL **320 MHz** (Active/Burst) / **160 MHz** (ตื่นว่าง) / **80 MHz** (Sleep) + Wi-Fi Modem Sleep (`WIFI_PS_MIN_MODEM`)
     - อ่านอุณหภูมิชิป S31 บน Core 0 (`adcReadTempC()` ผ่าน `driver/temperature_sensor.h` ใน `adc_core0` กัน ABBA deadlock) แสดงใน `diag` (`temp_c`) + `bat` (`die %.1f C`) + Thermal Backlight Guard (≥ 68°C ลดไฟจอ ≤ 45%, ≤ 62°C คืนค่า)
     - ลดเฟรมเรต QSPI 360×360 ตอนนิ่ง/หลับ (**5 fps** ตอนตื่นว่าง, **1 fps** ตอนหลับ), ข้ามลูป float PDM ตอนปิดไมค์, และ soft-mute `DAC_XSMT_PIN` (GPIO 50 LOW) อัตโนมัติตอนเงียบ (`setPa(false)`) — วัดจริงบน `COM11`: CPU ลดลง **160 MHz** ตอนว่าง / **80 MHz** ตอนหลับ, อุณหภูมิชิปลดเหลือ **29.4–32.4 °C**, `gpio 50 = 0` ตอนเงียบ
     - กัน `i2cscan 11 10` ไม่ให้เรียก `Wire1.end()` ทับ `Wire0` (ใช้ `i2c.probe()` ผ่าน mutex แทน — พบ `0x15` + `0x5A` ปลอดภัย)
     - เพิ่มการรองรับ `ESP32-S31` (`jc3636f118`, chip id `32`, bootloader `0x2000`, eFuse `0x20715050`, SPI `0x20501000`) ใน `tools/pc_app/esp_flash.py` + `esp32_ai_studio.py` (zoom 1:1 สำหรับ 360×360), `tools/pc_flasher` (C# Flasher), `tools/mobile_app/esp32` (Android Flasher), และ `tools/publish_release.py` (unit tests ผ่านครบ: Python 17/17, C# 59/59, Android 117/117)

## ย้ายซอร์สให้ build บน Arduino 4.0 / IDF 6.1 ได้ (ซอร์สเดียวกับ S3 — S3 ยัง build ได้เหมือนเดิม)

| ปัญหาบน IDF 6.1 | แก้ |
|---|---|
| **mbedTLS 4.1** (TF-PSA-Crypto): `mbedtls/gcm.h`, `mbedtls/sha256.h` กลายเป็น private, ไม่มี `mbedtls_pk_get_type()` | `src/util/CryptoCompat.h` — SHA-256 / AES-256-GCM / ตรวจกุญแจ P-256: mbedTLS 3 = คำสั่งเดิมทุกตัว (blob ของ SecretBox / digest OTA เหมือนเดิม), mbedTLS 4 = PSA Crypto · ใช้ใน `SecretBox.cpp`, `OtaUpdater.cpp`, `OtaVerify.h`, `MusicLibrary.cpp` |
| `i2s_port_t` หายไป (`I2S_NUM_0` เป็น int) | `AudioManager.cpp`: `constexpr auto kPort = I2S_NUM_0` |
| `dsps_dotprod_f32_ae32` (esp-dsp) มีแค่ Xtensa — link ไม่ผ่านบน RISC-V | `EchoCanceller.h`: ใช้ assembly เฉพาะ `__XTENSA__`, S31 ใช้ลูปธรรมดา (O3) |
| ไม่มี ESP-SR | `WakeWord.cpp` stub (ด้านบน) |

ที่เหลือ (Gemini Live ผ่าน `tcp_transport`, LovyanGFX 1.3.1, ArduinoJson, SD_MMC, LittleFS, Wi-Fi, I2S std / PDM) คอมไพล์ผ่านโดยไม่ต้องแก้

**ขนาด (2026-12-05):** `firmware.bin` **3,687,264 B** (69.3 % ของช่อง app 5 MB — ไม่มี ESP-SR / esp-dl) · RAM static 91.7 KB ·
factory image 3.6 MB (bootloader ที่ **0x2000** — esptool: 2 sector แรกของ S31 สงวนไว้) · `python tools/make_release.py --board jc3636f118` ผ่าน
(ใช้ esptool 5.6 ใน `firmware-s31/.pio-core` ที่รู้จัก esp32s31) · build `esp32s3` / `watcher` / `jc3248w535` ยังผ่าน · host tests 4,543 ผ่าน

## ผลบนบอร์ดจริงของผู้ใช้ (2026-12-05, COM11)

- esptool: **ESP32-S31 rev v0.0**, Wi-Fi 6 / BT 5.4 / 802.15.4, flash 16 MB (Boya, JEDEC 68 4018), USB-Serial/JTAG, MAC 1c:29:04:d0:6b:9c · SDK รับ rev v0.0 (`REV_MIN 0`)
- **สำรองเฟิร์มแวร์โรงงานแล้ว:** `_backup/jc3636f118-factory-16MB.bin` (16,777,216 B, sha256 `35ff3502…1ce16c36`, git-ignore) — พาร์ทิชันโรงงาน:
  nvs 0x9000, otadata, app0/app1 4 MB, spiffs 2 MB, assets 0xA10000 (5.9 MB), coredump · คืนเฟิร์มแวร์เดิม:
  `firmware-s31\.pio-core\penv\Scripts\python.exe firmware-s31\.pio-core\packages\tool-esptoolpy\esptool.py -p COM11 write-flash 0 _backup\jc3636f118-factory-16MB.bin`
- **บูตครบ:** PSRAM 16 MB, ทัช CST816 (0x15) id 0xB6, SD 4-bit (การ์ด 480 MB ที่มีข้อมูล agent + เพลง 21 เพลงอยู่แล้ว), เสียงเริ่ม, agent รอตั้งค่า
  (secrets บน SD ถูกปิดผนึกกับบอร์ดอื่น — ต้องใส่ Wi-Fi / API key ใหม่บนบอร์ดนี้) · ฟรี: internal 264 KB, PSRAM ~10.7 MB
- `analogReadResolution()` ไม่มีบน S31 (log error ทุกบูต) → ข้ามบน S31 (`analogReadMilliVolts` ใช้ได้)
- console ผ่าน USB-Serial/JTAG: สคริปต์ต้องเปิดพอร์ตแบบ dtr/rts ปิด · การรีเซ็ตด้วย RTS เองไม่ได้ผล — ใช้ `esptool --after hard-reset` แล้วค่อยเปิดพอร์ต (log บูตมาครบ)
- **console รับคำสั่งค้างหลังรีเซ็ต — แก้แล้ว (T276, 2026-12-08):** อาการ ESP32-AI-Flasher ขึ้น "บอร์ดไม่รับคำสั่ง — น่าจะเป็นเฟิร์มแวร์อื่น"
  หลังสแกนบอร์ด ทั้งที่ log ยังไหล · สาเหตุ: `HWCDC::begin()` ของ **Arduino 4.0** ปิดและ**ล้าง** flag interrupt ของ USB Serial/JTAG ทุกตัว รวม
  "packet received" — บรรทัดที่ PC ส่งมาระหว่างบอร์ดบูต (Flasher ต่อกลับทันทีหลังรีเซ็ตที่จบการสแกน) ค้างใน OUT endpoint โดยไม่มี interrupt มาอ่าน
  → endpoint เต็ม PC เขียนอะไรต่อก็ timeout จนรีเซ็ตครั้งหน้า (Arduino 3.3 ของบอร์ด S3 ไม่ล้าง flag นี้ — ไม่เป็น) · แก้ใน `firmware-s31/src/main.cpp`:
  `usbRxLost()` อ่านไบต์ที่ค้าง (มีข้อมูลแต่ flag ว่าง, ปิด interrupt ของ core นี้ — interrupt อยู่ core เดียวกับ `Serial.begin()`) ทันทีหลัง
  `Serial.begin()` แล้วให้ `pollConsole()` รันเป็นคำสั่ง (log `[USB] read N byte(s) the PC sent while the board was booting`) + ตรวจซ้ำทุกรอบ `loop()`
  (ต้องเจอ 2 รอบติด) · ทดสอบ: รีเซ็ตแบบ Flasher แล้วส่ง `config` ระหว่างบูต 6 ครั้ง × 4 รอบ ไม่ค้าง ตอบครบ (ก่อนแก้: ค้างทุกครั้ง) · ยิง 6,000+ บรรทัดไม่มีการกู้ผิดจังหวะ · ผู้ใช้ยืนยันใน ESP32-AI-Flasher: เจอบอร์ดปกติแล้ว
- **สั่ง "เปิดเพลง … จาก YouTube" ผ่านมือถือทาง Bluetooth (T277, 2026-12-12 — ผู้ใช้ขอ):** ตอนบอร์ดอยู่โหมดรับเสียง ("ESP32-AI DAC") และมือถือเล่นเสียงผ่านบอร์ด
  แอป ESP32-AI Flasher 2.6+ (แท็บ "🎵 เพลง BT") เปิดช่อง SPP บน Bluetooth เส้นเดิม → tool `phone_music` ของ AI สั่งแอปเปิด YouTube Music (เพลงที่ตรงที่สุดเล่นทันที;
  ไม่มีแอปนี้ = หน้าค้นหา YouTube) · หยุด / เล่นต่อ / ถัดไป / ก่อนหน้า / เพลงอะไร = AVRCP ไม่ต้องมีแอป · ไม่ต้องจับคู่ USB / Wi-Fi เดียวกัน (รายละเอียด: wiki 18 T277)
  · `custom_sdkconfig` + `CONFIG_BT_SPP_ENABLED=y` (build libs ใหม่ 27 นาที) · image 4,552,880 B (85.8 % ของช่อง) · RAM ภายในตอน BT พร้อม 196 KB (เดิม 198)
  · ทดสอบบน COM11: บูตขึ้น `[BT] SPP ready`, `phone music <q>` ไม่มีลิงก์ → "no phone connected", สลับโหมดรับเสียง → `tools` มี `phone_music` และ tool ตอบ
    "no phone plays through this device" (สลับกลับโหมดหูฟังตามเดิมแล้ว)
  · ผู้ใช้ทดสอบกับมือถือ (2026-12-13): สั่งด้วยเสียงได้, YouTube Music เปิดหน้าค้นหา**แต่ไม่เล่นเอง** (ข้อจำกัดของ YouTube Music — wiki 18) และ **AI คุยกับเสียงเพลง**
    → แก้: ปลุก AI = เพลงในมือถือหยุดชั่วคราว, AI หลับ = เล่นต่อ, สั่งเพลงแล้ว AI หลับหลังตอบ, เพลงเล่นอยู่ = ความดังไม่ปลุก AI (แตะจอ) — แฟลช COM11 แล้ว
    (2026-12-13, image 4,553,488 B): บูตโหมดรับเสียง + `[BT] SPP ready`, `tools` มีคำอธิบายใหม่ · พฤติกรรมหยุด/เล่นต่อ **รอผู้ใช้ทดสอบกับมือถือ** ROM bootloader ของ S31 (ตอนนี้) ตอบแต่ละคำสั่ง**ช้าหนึ่ง USB packet**
  — SYNC ตอบ แต่ `GET_SECURITY_INFO` / `READ_REG` ตอบเมื่อ packet ถัดไปมาถึง (ทดสอบด้วย SLIP ตรง: ส่ง `0xC0` เปล่าตามหลังแล้วคำตอบมา) · เป็นตั้งแต่คืนนี้
  แม้ถอดเสียบสาย (ช่วง T275 แฟลชผ่านตามปกติ — ยังไม่รู้ว่าอะไรเปลี่ยน) · ทางออก: **`tools/esptool_s31_push.py`** (esptool ตัวเดิม + ส่ง `0xC0` เปล่าหลังทุกคำสั่ง)
  แบบ `--no-stub` (stub สะดุดกับ `0xC0` ที่ค้าง) ~70 วิ สำหรับ 4.5 MB — คำสั่งเต็มใน `CLAUDE.md` · ESP32-AI-Flasher / Studio / แอปมือถือ ยังไม่มีทางนี้
- **ลำโพง/ไมค์:** `radiotone 1000 3000 12000` — echo reference (สิ่งที่ส่งไป DAC) = 0.12 แต่ไมค์ไม่ขยับเลย (0.0003–0.0007 ก่อน/ระหว่าง/หลัง) →
  ลำโพงไม่ดัง หรือไมค์รับได้น้อยมาก — **ต้องให้ผู้ใช้ฟัง** (ไฟล์ของ Guition ไม่มีขาเปิดแอมป์; ถ้าลำโพงเงียบ อาจมีขา enable / XSMT ที่ต้องหาใน schematic)

- **AI หลุด ๆ ต่อ ๆ (ผู้ใช้แจ้ง) = Wi-Fi 6:** `diag` มี `ws_write_max_ms 28569` — setup 44 KB ส่ง 28 วิ → "No reply to setup in 15 s" → ต่อใหม่ →
  Google ปิด `1008 session is already connected` วนไป · console `nettest 64` (TLS upload ไป googleapis): **802.11ax 3.4 KB/s** (เขียน 1 KB ค้าง 3.6 วิ,
  ต่อ TLS 3.8 วิ) vs **b/g/n 46.9 KB/s** (ต่อ 1.4 วิ) จุดเดิม RSSI −63 · แก้: `WIFI_NO_11AX` → `esp_wifi_set_protocol(11b/g/n)` ก่อนต่อ Wi-Fi (`AgentSession`)
  → "Setup complete - session ready" ทันที · console `wifiproto ax|n` ไว้ลองเทียบ
- **ลำโพงเงียบ:** สมมติฐาน — PCM5100A ไม่มี MCLK ล็อกนาฬิกาจาก BCK ได้เฉพาะอัตรามาตรฐาน (24 kHz ไม่อยู่ในนั้น; Guition ใช้ 48 kHz) → `SPK_I2S_RATE 48000`
  (มิกซ์ 24 kHz ขยาย ×2 แบบเส้นตรง) · ไมค์ยังไม่ได้ยิน tone (รอผู้ใช้ยืนยันว่าลำโพงดังไหม) · เฟิร์มแวร์โรงงาน (Night7 Workshop: "KNOB UAC PCM510X",
  Surface Dial, A2DP sink/source, USB audio) เล่นเพลงผ่าน DAC ตัวเดียวกัน
- **Knob ไม่ทำงาน:** interrupt นับได้ 0 ขณะผู้ใช้หมุน · เฟิร์มแวร์โรงงานใช้ `iot_knob` ของ Espressif (poll ด้วย `knob_timer`) → เปลี่ยนเป็น poll 1 kHz
  (esp_timer) + นับการเปลี่ยนของแต่ละขา (`knob`) · console `pinwatch start` / `pinwatch` = ขาว่างทุกขาที่เปลี่ยน (หาขาจริงถ้าไม่ใช่ 6 / 7)
- **ผลทดสอบรอบ 2 (ผู้ใช้: AI ตอบได้ = ไมค์ใช้ได้, แต่ไม่มีเสียงออก, knob ไม่มีผล):**
  - knob: ทั้งสองขามีสัญญาณจริง (`knob`: A(IO7) 482 ครั้ง, B(IO6) 78 ครั้ง, edges สุทธิ 10) — ขา A เด้ง (bounce) มากกว่า B ~15 เท่า → ได้แค่ ~2 ขั้นเสียง
    เลยดูเหมือนไม่ทำงาน · แก้: debounce แต่ละขา 3 ms (ค่าต้องคงที่ 3 รอบ poll — แบบ iot_knob) ก่อนถอดรหัส Gray
  - `pinwatch` (ค่าเริ่มต้น): ขา 26–28 / 30–32 เปลี่ยนตลอด = บัส flash (ตัดออกแล้ว) · `pinwatch start 51 52 53` ขณะเล่น tone: BCLK 53 / WS 51 วิ่งตลอด,
    **DOUT 52 มีข้อมูลระหว่าง tone** → I2S ออกถูกขาแล้ว · console `gpio <pin> [in|pullup|pulldown]` (ไม่ขับขาออก)
  - เปิด pull-up / pull-down ภายในบนขาว่างทุกขา (0–4, 35, 36, 38, 40, 44–50, 54, 56, 57, 60) ขณะเล่น tone → ไมค์ไม่ขยับ (ไม่เจอขาเปิดแอมป์ด้วยวิธีที่ปลอดภัย)
  - สมมติฐานหลัก: **PCM5100A เป็น DAC แบบ line-out (ขับลำโพงเองไม่ได้)** + เฟิร์มแวร์โรงงานเป็นอุปกรณ์ "USB speaker" (UAC) → เสียงน่าจะออกทาง
    **ช่องเสียบหูฟัง 3.5 มม.** (ภาพสินค้ามีรูกลมข้าง USB-C) ไม่ใช่ลำโพงในตัว — รอผู้ใช้ลองเสียบหูฟัง
  - เครื่องรีบูตเองหนึ่งครั้งระหว่างที่ผู้ใช้ทดสอบ (uptime 277 วิ) — เพิ่ม `Reset reason: N` ในแบนเนอร์บูต (1 เปิดเครื่อง, 3 software, 4 panic, 5–7 watchdog, 9 ไฟตก, 11 USB/esptool; ใน `diag` = `reset_reason`)
- **หูฟังแบบ 4 ขีด (TRRS) ในแจ็ค 3 ขีด:** ผู้ใช้เสียบหูฟังมีไมค์แล้วเงียบ — กราวด์ของหูฟังไม่แตะ จึงได้ยินแค่ "ซ้ายลบขวา" ซึ่งเราส่งเสียงเดียวกันทั้งสองข้าง = 0 ·
  console **`spkmode both|left|right|anti`** (เก็บใน NVS "t273") — `anti` = ช่องขวากลับเฟส หูฟัง TRRS ได้ยินเต็ม · ตั้งเป็น `anti` ให้ผู้ใช้ลองแล้ว
- **หูฟัง Bluetooth (ผู้ใช้ขอ — S31 มี Bluetooth Classic):** libs ของ Arduino 4.0 สำหรับ S31 เป็น BLE อย่างเดียว (NimBLE, `BTDM_CTRL_MODE_BLE_ONLY`)
  แต่ controller ของ S31 ใน IDF 6.1 รองรับ BR/EDR → `firmware-s31/platformio.ini` `custom_sdkconfig`: Bluedroid + Classic + A2DP, ไม่มี BLE
  (hybrid build: pioarduino คอมไพล์ libs ของ IDF ใหม่ — ครั้งแรกนาน) · `src/audio/BtSpeaker.*`: A2DP source ทาง API แบบ legacy (PCM 44.1 kHz stereo →
  Bluedroid เข้ารหัส SBC เอง) · มิกซ์ 24 kHz จาก `AudioSimplex` resample เป็น 44.1 kHz ลง ring 4 วิ (ดูหัวข้อ "เสียงขาด ๆ หาย ๆ" ด้านล่าง) · `btClassicInUse()` คืน true
  (ไม่งั้น Arduino ปล่อยหน่วยความจำ Classic ตอนบูต) · console **`bt` / `bt scan [วิ]` / `bt list` / `bt connect <ชื่อ|aa:bb:..>` / `bt off` / `bt forget`
  / `bt volume <0-100>` / `bt log on|off`** ·
  จับคู่แบบ "just works" / PIN 0000 · จำเครื่องไว้ (NVS "t273" `btaddr`) แล้วต่อเองตอนบูต · Wi-Fi + BT ใช้วิทยุเดียวกัน (coexistence) — ต้องวัดว่า Live ยังลื่นไหม
- **hybrid build สำเร็จ (2026-12-06):** image 4,410,736 B (83 % ของช่อง 5 MB — Bluedroid +0.7 MB), RAM static 96.5 KB · บูตครบ (PSRAM 16 MB octal) ·
  `bt` เริ่ม Bluedroid ได้ ("ready (A2DP source)"), internal RAM เหลือ 134 KB (จาก 192) · Live ยัง "session ready" · ปัญหาที่ต้องแก้ระหว่างทาง (ครั้งละ ~8–20 นาที):
  1. core ในโฟลเดอร์โปรเจค → CMake ให้ path ของ IDF แบบ relative → pioarduino หา `.dummy\.pio-core\...psa_crypto.c` ไม่เจอ → ย้าย core ไป `E:\APP-JARVIS\.pio-core-s31`
     (`core_dir = ../../.pio-core-s31`; ย้ายโฟลเดอร์เดิม + ให้สร้าง `penv` ใหม่) · `make_release.py` อ่าน `core_dir` จาก platformio.ini แล้ว
  2. ค่าบอร์ดของ hybrid เปลี่ยน PSRAM เป็น **QUAD 80 MHz** → ใส่ `CONFIG_SPIRAM_MODE_OCT=y` / `QUAD=n` / `SPEED_250M=y` ใน `custom_sdkconfig`
  3. `-DARDUINO_USB_CDC_ON_BOOT=1` ใน build_flags ซ้อนกับ `=0` ของไฟล์บอร์ด → mbedTLS ของ IDF (-Werror) ล้ม → ย้ายไป `board_build.extra_flags`
  4. LE Audio (`esp_ble_audio`: BAP/CAP/TBS/… `select BT_AUDIO` → `BT_ISO` → `BT_BLE_FEAT_ISO_EN`) ค้างจาก libs เดิม + ไม่มี BLE → `btm_ble_api.h: unknown type
     tBTM_BLE_ISO_CBACK` → ปิดทุกตัวเลือกของ esp_ble_audio / esp_ble_iso ที่เปิดอยู่ (39 ตัว)
  5. แก้ `custom_sdkconfig` แล้วค่าไม่เปลี่ยน — `sdkconfig.jc3636f118` เดิมทับ `sdkconfig.defaults` → ลบไฟล์ก่อน build
  6. hybrid คัดลอก libs + `sdkconfig.h` แต่ไม่คัดลอก header ของ component ใหม่ (Bluedroid) และ link list เดิมไม่มี controller BR/EDR → `-I` ไปที่ IDF
     `bt/host/bluedroid/api/include/api` + `-lbredr_app` จาก `bt/controller/lib_esp32s31/esp32s31-bt-lib`
- **ทดสอบกับหูฟังจริง (Earbuds X7e, 2026-12-06):** `bt connect X7e` → เจอ "Earbuds X7e Active" (84:9d:4b:9d:81:47, cod audio) → จับคู่ → ต่อ → **streaming** ·
  ปัญหาที่เจอ: (1) สตรีม A2DP วิ่งตลอดแม้เงียบ → แย่งวิทยุ Wi-Fi: อัปโหลดไมค์ตกเหลือ 25 KB/s (ต้องการ ~45) + log `BT_L2CAP: l2cab is_cong_cback_context` ~5 ครั้ง/วิ
  → **พักสตรีมเมื่อเงียบ 3 วิ** (`btspk::service()` ใน loop) แล้ว START ใหม่เมื่อมีเสียง (ring เก็บต้นเสียงไว้ ≤0.5 วิ, ไม่ตัดคิวช่วง 1.5 วิแรก) + ปิด log `BT_L2CAP`
  · (2) ลองลด bitpool ด้วย `esp_a2d_source_set_pref_mcc` (SBC joint stereo bitpool 32) → หูฟังปฏิเสธ START แล้วหลุด → เอาออก ใช้ค่าปกติ
  · (3) หลังหลุด หูฟังกลับไปต่อมือถือ บอร์ดค้าง "connecting" → ต่อไม่ได้ใน 20 วิ = เลิก แล้วลองใหม่ทุก 60 วิ ตราบที่จำเครื่องไว้ (`bt off` / `bt forget` หยุด)
  · บูตแล้วต่อเองได้ (autoConnect) · internal RAM หลังเปิด BT ~134–218 KB
- **เสียงหูฟัง BT "ขาด ๆ หาย ๆ กระตุก และเบา" (ผู้ใช้, 2026-12-06) — แก้แล้ว รอผู้ใช้ฟัง:**
  - สาเหตุ 1: Bluedroid หยุดดึง PCM ขณะคิวส่งเต็ม (Wi-Fi ใช้วิทยุ: L2CAP congestion) แล้วดึงชดเชยทีหลังได้ถึง 2 เท่า — เพดาน 200 ms เดิมตัดเสียงที่ค้างทิ้ง (วัดได้ 328 → 88 ms)
  - สาเหตุ 2: หูฟัง **START สตรีมช้า 1–2 วิ** หลังพัก (พักเมื่อเงียบ 3 วิ) → ต้นคำตอบ AI 1–2 วิหาย
  - สาเหตุ 3 (เสียงเบา): ระดับเสียงที่ลดไว้ 30 ตอนทดสอบหูฟังสาย → คืน `aivolume 95` / `volume 70` + หูฟังไม่ได้รับระดับเสียงจากบอร์ด
  - แก้ (`BtSpeaker.cpp`): ring **4 วิ** · ตัดคิวเฉพาะเกิน 3 วิ · เริ่มเล่นเมื่อมี 150 ms (เผื่อวิทยุสะดุด) · clock drift แก้ด้วย resampler ≤0.4 % ·
    ความหน่วงจาก START เรียกคืนด้วยการ**ย่อช่วงเงียบระหว่างคำ** (ไม่ตัดเสียงจริง) · **AVRCP absolute volume** แบบมือถือ: ตั้ง 86 % (110/127) ตอนต่อ,
    ปุ่มเสียงบนหูฟังแจ้งกลับแล้วจำไว้ (NVS "t273" `btvol`), console `bt volume <0-100>`
  - ผลวัด: เพลง SD คิวนิ่ง 166–194 ms, pull gap ≤ 29 ms, underrun 0 · คำตอบ AI: START ~1 วิ → ย่อช่วงเงียบ 940 ms → คิว 956 → 150 ms ใน 3 วิ, ไม่ตัด
  - ที่ยังเหลือ: บางช่วงลิงก์ส่งได้ช้ากว่าเวลาจริง 3–8 % (คิวโตเองแม้ปิด session AI; `wifips none|min` ไม่ต่าง) — คลื่น 2.4 GHz / หูฟังต่อมือถือพร้อมกัน ·
    ถ้ายังสะดุด: ลด bitrate SBC (328 kbps; เสียงจริงแค่ 24 kHz mono) ด้วย `esp_a2d_source_set_pref_mcc` แต่ต้องรอ reconfigure เสร็จก่อน START
  - console `bt` บอก buffered (max) / underruns / cut / pauses shortened / pull gap max (~30 ms ปกติ, ยาว = คิวส่งเต็ม) / drift / headphone volume ·
    `wifips none|min|max|stop` ตั้ง power save ของ Wi-Fi ชั่วคราว / หยุด Wi-Fi (ทดสอบ coexistence, `reboot` คืน) · `btcoex bt|wifi|balance`
- **รอบ 2 — ผู้ใช้: "ยังกระตุก — AI น้อยลง, เพลง mp3 เยอะ":**
  - ลด bitpool ด้วย `esp_a2d_source_set_pref_mcc` แบบรอ reconfigure เสร็จก่อน START → Earbuds X7e **ตัดการเชื่อมต่อทันที** ที่ขอ reconfigure (reason 0)
    และ Bluedroid ล้างค่า codec ที่เลือกไว้ทุกครั้งที่ต่อใหม่ (เลือกก่อนต่อไม่ได้) → ค่าปกติไม่ขอแล้ว (`bt bitpool` = 0) + ถ้าหูฟังหลุดตอนขอ = เลิกขอเอง (ไม่วน)
  - วัดเพลง SD 3 แบบ: ปกติ / `btcoex bt` / `wifips stop` (ปิด Wi-Fi) → **ทุกแบบบอร์ดป้อนเสียงทันเวลา** (คิวนิ่ง ~1.1 วิ, pull gap ≤ 31 ms, underrun 0)
    = เสียงหายระหว่างทางในอากาศ ไม่ใช่ในบอร์ด; เพลงต่อเนื่องจึงได้ยินทุกครั้ง, เสียง AI มีช่วงเงียบจึงได้ยินน้อยกว่า
  - แก้ (libs build ใหม่ ~24 นาที): **กำลังส่ง ACL 0..12 dBm** (เดิมเพดาน +4, ชิปได้ −18..+18; `CONFIG_BT_CTRL_BR_EDR_TX_PWR_ACL_*` +
    `BR_EDR_DYNAMIC_TX_PWR_EN`, console `bt power <dBm>`) · **SBC 200 kbps** (เดิม 328) ด้วยแพตช์ `tools/pio_s31_bt_patch.py`: Bluedroid อ่าน
    `esp32ai_sbc_bitrate` ที่เฟิร์มแวร์ตั้ง (bitpool อยู่ในหัวทุกเฟรม SBC = หูฟังรับได้โดยไม่ต้อง reconfigure; console `bt kbps <n>`, 0 = 328)
  - บูตแล้ว log: `SBC target 200 kbps`, `TX power 0..12 dBm (chip -18..18)` · ทดสอบกับหูฟังยังไม่ได้: หูฟังไม่ตอบ page (หลุดหลัง 5 วิ = อยู่ในกล่อง / ต่อมือถืออยู่)
- **รอบ 3 — ผู้ใช้: "วิทยุ / MP3 แทบไม่กระตุกแล้ว แต่ AI ยังขาด ๆ หาย ๆ เป็นช่วง ๆ":**
  - `bt` หลังผู้ใช้ทดสอบ: underrun 0, cut 0, คิวสูงสุด 2.4 วิ, **ย่อช่วงเงียบไป 1,520 ms**, pull gap สูงสุด **359 ms** (อากาศค้างครั้งหนึ่ง) ·
    บอร์ดนี้ half duplex (ไมค์ปิดตอน AI พูด) → ระหว่างคำตอบ Wi-Fi รับเสียง Gemini (~64 KB/s base64) พร้อม A2DP บนวิทยุเดียวกัน
  - ข้อสังเกต: คิวที่ค้างจาก START ช้า (~2 วิ) คือเบาะกันเสียง Gemini มาช้าด้วย — แต่การย่อช่วงเงียบเดิม (ทุกช่วง > 20 ms จนคิวเหลือ 250 ms) ใช้เบาะหมด
    → แก้: ย่อเฉพาะตอนคิว > 1 วิ และเก็บ 120 ms แรกของทุกช่วงเงียบ (ช่องว่างระหว่างคำ / พยัญชนะกักไม่ถูกตัด)
  - log ใหม่ทุกครั้งที่สตรีมพัก: `[BT] sound N s (then silence): earbuds started in … ms | air stalls >= 100 ms: … | queue max … | ran dry … |
    pauses shortened …` — คู่กับ `[Audio] จบคำตอบ: …` (เน็ตส่งเสียงทัน %) บอกได้ว่าสะดุดจากอากาศ (stalls), บอร์ด (ran dry) หรือเน็ต (ทัน < 100 %)
  - `bt kbps` มีผลที่ START ถัดไป (Bluedroid คำนวณ bitpool ใหม่ทุกครั้งที่สตรีมเริ่ม: `btc_a2dp_datapath_open` → `encoder_update`) — ไม่ต้องต่อหูฟังใหม่
  - Wi-Fi หลังแฟลช: เครือข่ายหลักของบอร์ด = hotspot **HONOR X9d** (ไม่อยู่ในระยะ: reason 201) และ `katebooncho_2.4G` ตอบ auth ไม่ทัน (reason 2) →
    AI ก่อนหน้านี้น่าจะวิ่งผ่าน hotspot มือถือ — ทดสอบรอบถัดไปต้องเปิด hotspot
- **รอบ 4 — ผู้ใช้เปิด hotspot แล้วให้ AI เล่านิทานผ่านหูฟัง: "เสียงขาดหาย 4 ครั้ง":** log ระหว่างนั้น — ทุกบรรทัด `[BT] sound …`: air stalls 0,
  ran dry 0, pull gap สูงสุด 30 ms (**Bluetooth สะอาดแล้ว**) · แต่ `[Audio] จบคำตอบ: กระตุก 2–3 ครั้ง (นานสุด 2.2–2.6 วิ) … เน็ตส่งเสียงทัน 66–70 %`
  (บัฟเฟอร์ขึ้นถึงเพดาน 3 วิแล้วก็ยังไม่พอ) + ไมค์อัปโหลดได้ 13–28 KB/s (ต้องการ ~45) · ถาม `ask` เรื่องเดียวกันตอน **BT ปิด** บน hotspot เดิม →
  **122 %**, กระตุก 0 = BT ลด throughput ของ Wi-Fi ราวครึ่ง · สาเหตุ: TCP window ของ libs = 5,760 B → เพดาน = window / round trip และวิทยุที่แบ่งกับ A2DP
  ทำ round trip ยาวขึ้น (ตัวเลขเข้ากัน: ~74 ms → ~137 ms) — ปัญหาเดียวกับ T238 (`firmware-s3-tcp`) · แก้: `custom_sdkconfig` เพิ่ม
  `LWIP_TCP_WND_DEFAULT=28720`, `TCP_SND_BUF_DEFAULT=22976`, `TCP_RECVMBOX_SIZE=22` (ค่าของ T238; บัฟเฟอร์ lwIP อยู่ PSRAM ได้) — libs build ใหม่ ·
  ✅ **ผู้ใช้ยืนยัน (2026-12-06): "AI ผ่านหูฟังไม่ขาดแล้ว"**
- **ระดับเสียง 2 ที่ไม่ประสานกัน + knob ยังใช้ไม่ได้ (ผู้ใช้ 2026-12-06):** "หน้าเล่นเพลง 100 % ยังเบา, ตั้งค่าเป็น 50 % — ตั้งเป็น 100 % แล้วดังขึ้น" ·
  มีระดับเสียงสองตัวโดยออกแบบ: `aiVolume` (เสียง AI) กับ `volume` (เพลง / วิทยุ — แถบในหน้าเล่นเพลงกับ "ความดังวิทยุ / เพลง" ในตั้งค่าเป็นตัวเดียวกัน:
  ทดสอบ `set volume 50` → หน้าเล่นเพลงขึ้น 50 %) · **knob ปรับแค่ `aiVolume`** → หมุนตอนเล่นเพลงไม่มีผล
  - **knob ถอดรหัสไม่ได้:** `knob` หลังผู้ใช้หมุน = A 68 / B 84 changes แต่ **0 step** — debounce 3 ms ก่อน Gray code ทำให้สองขาเปลี่ยนใน tick เดียวกัน =
    กระโดด 2 บิต นับเป็น 0 → เขียนใหม่แบบ `iot_knob` ของ Espressif (ที่เฟิร์มแวร์โรงงานใช้): ทุก 3 ms, debounce 2 tick ต่อขา, ขาไหนเปลี่ยนก่อนบอกทิศ
    (A ก่อน B = −1, B ก่อน A = +1), 1 event = 1 step (`knob` "1 a click")
    → ผู้ใช้: **"ขยับแค่ 1 ครั้ง (7 → 8) หมุนต่อไม่ทำงาน, หมุนกลับ 8 → 7 แล้วนิ่ง"** · `knob`: A 126 / B 76 changes แต่ net 0 — ขา A เด้งราวสองเท่าของ B,
    การเปลี่ยนแปลงหลงทีเดียวทำให้การจับคู่ "ขาไหนก่อน" เลื่อนครึ่งรอบ → ทุกคู่ต่อมาอ่านเป็นทิศกลับ (+1 −1 … = 0)
  - **ตัวถอดรหัสที่ 3:** ตารางสถานะเต็มรอบ (Ben Buxton) อ่าน 2 kHz ไม่ debounce — นับ 1 step เฉพาะตอนสองขากลับมาจุดพัก 1 / 1 หลังผ่านอีก 3 สถานะ
    ตามลำดับ; การเด้งแค่ขยับสถานะไปมาระหว่างช่องติดกัน นับไม่ได้และกลับทิศไม่ได้ · ผู้ใช้: **"หมุนแล้วไม่มีอะไรเกิดขึ้น"** (`knob`: A 200 / B 318, 0 step)
  - **ตัวที่ 4:** พอร์ต `knob_handler()` ของ iot_knob ทีละบรรทัด (อ่านซอร์สจริงจาก esp-iot-solution, Apache-2.0) — สิ่งที่ตัวที่ 2 ขาด: ขาเดิมเปลี่ยนซ้ำก่อนอีกขา
    = **ยกเลิก step** (กันการจับคู่เลื่อน) และสถานะ `KNOB_CHECK` รอสองขาเท่ากันก่อนเริ่ม · 3 ms, debounce 2 tick · + **`knob log`**: บันทึกทุกการเปลี่ยนของสองขา
    (สุ่ม 2 kHz, เวลา 0.1 ms, 128 ครั้งล่าสุด) ไว้ดูสัญญาณจริงถ้ายังไม่ได้ · ผู้ใช้: **"ยังไม่มีอะไรเกิดขึ้น"**
  - **สัญญาณจริง (`knob log` ขณะผู้ใช้หมุนตามเข็ม 3 คลิก + ทวนเข็ม 3 คลิก):** `+4285→01 +81→11 +862→01 +107→11 +958→01 +80→11 +3575→10 +87→11 …` —
    **ไม่ใช่ encoder แบบ quadrature:** แต่ละคลิกดึง **ขาเดียว** ลง ~60–110 ms อีกขานิ่ง — **ขา A (IO7) = ตามเข็ม, ขา B (IO6) = ทวนเข็ม** · หมุนเร็ว: จังหวะ
    ~9–35 ms ทุก ~25–70 ms บนขาเดียว ช้าลงเรื่อย ๆ (วงแหวนหมุนต่อด้วยแรงเฉื่อย) · ตัวถอดรหัสทั้ง 4 แบบรอ "อีกขาตาม" ซึ่งไม่มีวันเกิด
  - **ตัวที่ 5:** 1 step = ขาใดขาหนึ่งต่ำค้าง 2 ms หลังจากสูงค้าง 2 ms (re-arm) — A = +1 (เสียงขึ้น), B = −1 · จำลองกับ log ที่จับได้ด้วย Python: 3 คลิกตามเข็ม = +3,
    ทวนเข็ม = −3 (+1 จังหวะเกินที่ log มี), ช่วงหมุนเร็ว 58 จังหวะ = 58 step ไม่กลับทิศ · 5 % ต่อ step · รอผู้ใช้ลอง
  - console ค้าง (ฝั่งรับของ USB: ทุก write จาก PC timeout แต่ log ของบอร์ดยังออก, loop ยังวิ่ง) ครั้งหนึ่งหลังผู้ใช้หมุน knob — รีเซ็ตด้วย esptool แล้วหาย; ยังไม่รู้สาเหตุ
  - ✅ ผู้ใช้: **"ขยับได้แล้ว"** แต่ขอ: **มาตรฐานเดียว 0–100 %, ±1 % ต่อคลิก** (เสียง AI ±5 ต่อคลิก, เพลงดูเหมือน 0–10 ±1) + บั๊ก "เพลง 1 → 5 → 0 / 0 → 5 → 1"
    · บั๊กคือ toast: กว้างได้ ~216 px แล้ว `drawFitted` ตัดท้ายเป็น "…" — "เสียงเพลง / วิทยุ 95%" กลายเป็น "…วิทยุ 9…" (เห็นแค่หลักแรก: 95 → 9, 10 → 1, 5 → 5)
    · แก้: `kKnobVolumeStep = 1` ทั้งเพลงและ AI, ช่วง 0–100 ทั้งคู่ (AI เดิม 10–100: `Settings.cpp` โหลดค่าต่ำกว่า 10 เป็น 80 → เหลือเช็กแค่ > 100,
      `set aivolume` 0–100), toast สั้น **"เสียงเพลง N%" / "เสียง AI N%"**, ตั้งค่าเลือกระดับเสียงแสดงค่าจริง (`openVolumePicker`: ทีละ 5 + ค่าปัจจุบัน
      ถ้าไม่ลงตัว — เดิม `/ 10 * 10` 47 % เปิดที่ 40) · บันทึก NVS เมื่อ knob นิ่ง 150 ms หรือทุก 300 ms ระหว่างหมุน (หมุนเร็ว ~50 คลิก) toast ขึ้นทุกคลิกทันที
    · console **`knob step <n>`** = เหมือนหมุน n คลิก · ทดสอบบนบอร์ด (ภาพหน้าจอ): ไม่มีเพลง `knob step -3` → "เสียง AI 17%" (20 → 17), เล่นเพลง `knob step -4`
      → "เสียงเพลง 31%" และแถบหน้าเล่นเพลง 31 % (35 → 31) · คืนค่า 35 / 20 แล้ว
  - **knob ปรับตามที่กำลังฟัง:** เพลง / วิทยุเล่นอยู่ → `volume` (toast "เสียงเพลง / วิทยุ N%"), ไม่เล่น → `aiVolume` ("เสียงผู้ช่วย N%") แบบปุ่ม VOL ของบอร์ดอื่น ·
    หลังแฟลช ค่าในเครื่องเปลี่ยนเอง AI 95 → 85, เพลง 100 → 95 ระหว่างทดสอบ (ผู้ใช้หมุน knob) — ยังรอผู้ใช้ยืนยันทิศ / ขั้นละเท่าไร
  - **ระดับขยายเสียง (ผู้ใช้ขอให้ตรวจ):** เพิ่มมิเตอร์ขาออกใน console `audio` (`OUT voice in peak … | music/radio in peak … | out peak …, RMS … |
    limited / clipped samples …`) · วัดที่ AI 85 % / เพลง 95 %: เสียง Gemini peak −1.5 dBFS, เพลง (MP3) peak −5.7 dBFS — ถึง DAC เกือบเต็มสเกลแล้ว ไม่มีอะไร
    ลดเสียงซ่อนอยู่ แต่ RMS ของเสียงพูด ~−21 dBFS (crest factor สูง) จึงฟังเบา · บอร์ด ES8311 ที่ 85 / 95 % ขยายใน codec +12.5 / +25.5 dB, บอร์ดนี้
    (line-out ไม่มี codec) เพดาน 0 dB, เส้นโค้ง (v/100)² (50 % = −12 dB, 40 % = −16 dB)
  - แก้: **`SPK_MAKEUP_GAIN 2.0` (+6 dB) หลังระดับเสียง + peak limiter ที่ −1 dBFS** (attack ทันที, release ~100 ms) ใน `AudioSimplex::outLoop()` ·
    วัดซ้ำค่าเดิม: เพลง RMS −22.0 → **−16.4 dBFS** (limited 113 sample = 0.06 %), AI RMS −20.8 → **−14.0 dBFS**, peak ทั้งคู่ −1.0 ไม่ clip
- **ผู้ใช้ขอ 3 อย่าง (2026-12-06, ส่งภาพหน้าจอ HUD มา):**
  - **ขอบจอเป็นนาฬิกา** (สเกล 12 ขีดมีอยู่แล้ว, วงนอกสุดมีดาวหางหมุน): ดาวหาง = **วินาที** (เดิม) + `bezelHand()` ใน `RoundHud.cpp` (anti-aliased, แสงบวก)
    **เข็มชั่วโมง** = สามเหลี่ยมกว้างสีอำพัน r 160–178.5 และ **เข็มนาที** = เข็มขาวยาวบาง r 156–178.5 — เดินต่อเนื่อง (ชั่วโมงขยับตามนาที, นาทีตามวินาที)
    อยู่นอกแถบเกจ (148–158.5) · วาดเฉพาะเมื่อเวลาถูกต้อง (หลัง NTP)
  - **หมุนจอ 180° ไม่ได้ (แอป Flasher / ตั้งค่า "หมุนจอ 180°"):** บอร์ดนี้ `LCD_SQUARE_PANEL` → `setRotation(3)` ตั้ง `_turn = 2` ซึ่งเมนู (canvas 240) หมุนตาม
    แต่ **หน้าหลัก HUD วาด native 360×360 แล้ว push ตรง ไม่สน `_turn`** (ทั้งภาพและการแตะ) → `UiManager::frame()`: `_turn == 2` = กลับลำดับพิกเซลในบัฟเฟอร์
    (สลับ word หัว-ท้ายและสลับครึ่ง word; HUD วาดใหม่ทุกเฟรม) + `mapTouch()` native: x / y กลับด้าน · บอร์ดผู้ใช้มี `rotation 3` ค้างอยู่ (จากที่ลองในแอป) →
    ตอนนี้หน้าหลักกลับหัวด้วยแล้ว (ภาพหน้าจอยืนยัน), ปิดได้ที่ตั้งค่า → หน้าจอ → หมุนจอ 180°
  - **ตั้งค่า Bluetooth:** ตั้งค่า → เสียง → **"หูฟัง Bluetooth"** (แถวแรก, ค่าบอก ปิด / เปิด / ต่ออยู่: ชื่อ) → หน้า `openBluetooth()`: สวิตช์เปิด / ปิด,
    อุปกรณ์ที่ต่ออยู่ (+ ความดังหูฟัง AVRCP, ตัดการเชื่อมต่อ) / กำลังเชื่อมต่อ / เชื่อมต่ออุปกรณ์ที่จำไว้, **ค้นหาอุปกรณ์** (10 วิ), รายการที่พบ (เสียงก่อน แล้วตาม
    สัญญาณ) แตะเพื่อเชื่อมต่อ, "ไม่พบอุปกรณ์" หลังค้นหาว่าง, ลืมอุปกรณ์นี้ (ท้ายสุด) · รีเฟรชเองเมื่อสถานะเปลี่ยน (0.5 วิ)
    · `btspk::enabled()` / `setEnabled()` (NVS "t273" `bton`, ค่าปกติเปิด): ปิด = ตัดการเชื่อมต่อ หยุดต่อใหม่ ไม่รับ page (`NON_CONNECTABLE`) — วิทยุเป็นของ Wi-Fi,
    `scan` / `connect` ปฏิเสธ, บูตไม่ต่อ; เปิด = ต่ออุปกรณ์ที่จำไว้ทันที · `connect(ที่อยู่)` ใช้ชื่อจากผลค้นหา (เดิมคงชื่ออุปกรณ์เก่าไว้)
    · ทดสอบบนบอร์ดด้วย `ui tap` + ภาพหน้าจอ: เปิด / ปิด (log `[BT] Bluetooth off` / `on` → `connecting to Earbuds X7e Active`), ค้นหา 10 วิ (ไม่มีอุปกรณ์จับคู่
    ใกล้ ๆ: 0 เครื่อง → "ไม่พบอุปกรณ์")
- **ลำโพง JBL Clip 3 ต่อไม่ได้ + เปิด Earbuds แล้วขึ้นชื่อ "JBL Clip 3" (ผู้ใช้):** `bt` = `streaming | device "JBL Clip 3" 84:9d:4b:9d:81:47` (ที่อยู่ของ
  Earbuds) · **บั๊ก:** Earbuds ต่อเข้ามาเอง (incoming) ระหว่างที่บอร์ดพยายามต่อ JBL → `CONNECTED` บันทึกที่อยู่ Earbuds คู่ชื่อ `gPeerName` ที่ค้าง (JBL)
  และ `DISCONNECTED` ของความพยายามที่แพ้ ทับสถานะของลิงก์ที่ต่ออยู่ → แก้: `gLink` = อุปกรณ์ของลิงก์ที่ต่ออยู่จริง, `CONNECTED` ใช้ที่อยู่ที่ต่อเข้ามา (ชื่อจากผลค้นหา)
  + `esp_bt_gap_read_remote_name()` ทุกครั้ง (`READ_REMOTE_NAME_EVT` แก้ชื่อที่บันทึกผิด), `DISCONNECTED` ของอุปกรณ์อื่นขณะมีลิงก์ = แค่ log
  · **JBL เอง:** log ใหม่ (ACL + A2DP connecting): `A2DP connecting with d1:64:77:55:a2:c9` → 0.2 วิ → **`ACL link … failed (0x11e)`** = HCI 0x1E
  **Invalid LMP Parameters** — JBL ปฏิเสธลิงก์ระดับ baseband ก่อนจับคู่ / A2DP · ซ้ำทุกครั้ง (3 ครั้ง) และ **ปิด Wi-Fi แล้วก็เหมือนเดิม** (ไม่ใช่ coexistence / AFH) ·
  ลองช่วงกำลังส่งแบบ stock (−13..4, `bt power <max> [min]` ใหม่) → JBL ไม่ตอบแล้ว (page timeout 0x04, ปิดไปเอง) ยังสรุปไม่ได้ · เฟิร์มแวร์โรงงานสร้างด้วย IDF
  v6.1-dev-6940 (ของเรา 6.1.1 — ไลบรารี controller BR/EDR คนละรุ่น) · หน้า Bluetooth แสดง **เหตุที่ต่อไม่สำเร็จ** (`lastFailure()`: ไม่ตอบ / จับคู่ไม่ผ่าน /
  ต่อกับเครื่องอื่น / ปฏิเสธ LMP 0x1E)
  · **ทดสอบรอบ 2 (ผู้ใช้เปิด JBL โหมดจับคู่):** ต่อปกติ → 0x11e · ช่วงกำลังส่ง stock −13..4 (`bt power 4 -13`) → 0x11e · `bt bonds` = มีแค่ Earbuds
    (ไม่มีกุญแจเก่าของ JBL) · `bt name <addr>` (ลิงก์ ACL เปล่าแค่ขอชื่อ ไม่มี A2DP / จับคู่) → JBL ล้มใน **0.2 วิ** vs ที่อยู่ที่ไม่มีจริง ล้มหลัง page timeout 5.2 วิ
    = JBL ตอบ page ทันทีแล้ว **ปฏิเสธการตั้งลิงก์ระดับ LMP เอง** · สรุป: ความเข้ากันระหว่าง controller BR/EDR ของ S31 (IDF 6.1.1) กับชิปของ JBL —
    ไม่ใช่ Wi-Fi, กำลังส่ง, กุญแจจับคู่, A2DP · console ใหม่: `bt name`, `bt bonds`, `bt unpair`, `bt power <max> [min]` · คืนค่า 0..12 dBm + ต่อ Earbuds ใหม่แล้ว
    · **เทียบกับเฟิร์มแวร์โรงงาน (ผู้ใช้สั่ง; สำรอง `_backup/jc3636f118-ours-2026-12-06b-16MB.bin` ก่อน, แอปตรงกับ build ทุกไบต์):** โหมด Bluetooth → A2DP source →
      Device scan เจอ "JBL Clip 3 (-57 dBm)" → Connect: `hcif conn complete ... st 0x4` (page timeout) → `A2DP connection timed out` → ครั้งต่อ ๆ ไป
      `Conn Exists (0x0b)` × 6 ทุกรอบ = **โรงงาน (IDF 6.1-dev) ก็ต่อ JBL ไม่ได้** แต่ต่อ Earbuds X7e ได้ (`Connection state=2`) และก็มี `audio tx queue overflow` /
      `l2cab is_cong` แบบที่เราเคยแก้ · **สรุป: ESP32-S31 กับ JBL Clip 3 ตัวนี้เข้ากันไม่ได้ ไม่ว่า IDF รุ่นไหน — ไม่ใช่เฟิร์มแวร์เรา**
      · เขียนคืน: ครั้งแรก esptool ไม่ได้เขียน (เห็นแค่ "Hard resetting", `verify-flash` ไม่ตรง) — เขียนซ้ำ "Hash of data verified" บูตปกติ ค่าตั้งครบ,
      อุปกรณ์ที่จำไว้ขึ้นชื่อ "Earbuds X7e Active" ถูกแล้ว (การอ่านชื่อจากอุปกรณ์ได้ผล) · บทเรียน: เขียนคืนแล้วต้อง `verify-flash` ทุกครั้ง
- **บอร์ดรีบูตเองทุก ~15 นาที (เจอใน log 30 นาทีที่บอร์ดว่าง: 4 ครั้ง, `Reset reason: 5`):** `Interrupt wdt timeout on CPU0` — สองคอร์รอ lock กันเอง
  (ABBA deadlock ใน port S31 ของ IDF 6.1): วิทยุถือ lock ของบัส I2C ภายใน (`regi2c_ctrl.c` `mux`) แล้วขอ `rtc_spinlock` ใน `temp_sensor_get_raw_value()`
  — ทั้ง PLL tracking ทุกวินาที (esp_timer: `phy_track_pll_timer_callback`) และทุกครั้งที่ Wi-Fi เปลี่ยนช่อง (`scan_next_channel` → `phy_change_channel`;
  บอร์ดที่หาเครือข่ายไม่เจอสแกนตลอด) · ส่วนการอ่าน ADC (แบต, `uiTask` → `analogReadMilliVolts` → `adc_oneshot_read`) ถือ `rtc_spinlock` แล้วเขียนบัส I2C
  ภายใน (การรีบูตเองตอน uptime 277 วิก่อนหน้านี้น่าจะเป็นตัวเดียวกัน) · ลองครั้งแรก: อ่านใต้ PHY lock (`phy_get_lock()`) → ยังค้าง (การเปลี่ยนช่องไม่ใช้ lock นั้น) ·
  แก้: **task วิทยุทุกตัวผูกกับ core 0** (esp_timer, Wi-Fi, BT controller, Bluedroid) และ critical section ปิด interrupt ของคอร์ตัวเอง → การอ่าน ADC ทุกครั้ง
  บน S31 ส่งไปทำใน task เล็ก `adc_core0` ที่ผูก core 0 (`src/util/AdcRead.*`: `adcReadBegin()` / `adcReadMilliVolts()`; บอร์ดอื่นอ่านตรงเหมือนเดิม) ·
  console **`adcstress <วิ> [raw]`**: อ่าน ADC ติดกัน — `raw` (จาก core 1 แบบเดิม) ค้างภายใน 1 นาทีทุกครั้งที่ลอง
- **แจ็ค 3.5 มม. เงียบ (ผู้ใช้: ลำโพงทั้งปลั๊ก 3 ขีด / 4 ขีด ไม่มีเสียงเลย):** `spkmode anti` ที่ตั้งไว้ทดสอบหูฟัง TRRS = ช่องขวากลับเฟส → ลำโพงที่รวม
  ซ้าย + ขวาเป็นโมโน (ลำโพงพกพาส่วนใหญ่) ได้ L + (−L) = **0 เงียบสนิท** · ตั้ง **`spkmode left`** แล้ว (ช่องขวาเงียบ: ได้ยินทุกแบบ — โมโน / สเตอริโอ /
  TRRS ที่กราวด์ไม่แตะ) · เฟิร์มแวร์โรงงาน ("N7_KNOB_UAC_PCM510X", Night7 Workshop) เล่นเพลง / USB audio ออก DAC ตัวนี้ → ถ้า `left` ยังเงียบ
  ขั้นต่อไป = แฟลชเฟิร์มแวร์โรงงานชั่วคราวเทียบ (สำรอง NVS ก่อน)
- I2C ทัช (10 / 11): 0x15 ทัช CST816S + **0x5A = DRV2605L** (ชิปสั่น) · `i2cscan` บน 42 / 43 (บัส IMU) ทำ console ค้าง — ยังไม่ได้ใช้

## ยังต้องตรวจกับผู้ใช้

1. จอจริงสีถูกไหม (ภาพแคปจาก buffer ถูกต้องแล้ว) · สีกลับ: `set invert 0/1` · แดง-น้ำเงินสลับ: `rgb_order`
2. ทัชตรงตำแหน่งไหม (แตะ ⚙ ขวาบน → เมนูต้องเปิด; log `[Touch] raw … -> screen …`)
3. หมุน knob → toast "เสียง xx%" · ทิศ / 4 ขอบต่อคลิก (`knob`)
4. ลำโพง: ปัดซ้าย-ขวาบนหน้าหลัก → เครื่องเล่นเพลง → เล่นเพลงจาก SD · ไมค์: พูดใกล้ ๆ แล้วดู `audio`
5. แบต ×2.5 เทียบมิเตอร์ (`bat`)
6. ✅ แอป PC (Studio + Flasher .exe) และแอปมือถือ (Flasher .apk) รู้จักชิป ESP32-S31 (`jc3636f118`, chip id 32, bootloader `0x2000`) แล้ว (T274)
7. ~~หูฟัง BT (Earbuds X7e): เสียง AI ยังขาดไหม~~ ✅ ผู้ใช้: ไม่ขาดแล้ว (TCP window 28 KB) · เพลง / วิทยุ: แทบไม่กระตุก · ดังพอไหม (`bt volume`) ยังไม่ได้ถาม
8. ✅ แจ็ค 3.5 มม. มีเสียงแล้ว (GPIO 50 = XSMT, ดูด้านล่าง) — ประวัติ: **`spkmode left` ก็ยังเงียบ** (ผู้ใช้ 2026-12-06) → ไม่ใช่เรื่องการต่อสาย · `board_pins.h` ของ Guition ไม่มีขา mute / enable ใด ๆ และค่า I2S
   ของเรา (ขา 53/51/52, 48 kHz, 16-bit stereo Philips, ไม่มี MCLK) ตรงกับ `board_peripherals.yaml` ทุกค่า
   - **ทดสอบด้วยเฟิร์มแวร์โรงงาน:** สำรอง flash ของเรา 16 MB (`_backup/jc3636f118-ours-2026-12-06-16MB.bin`; ตรวจแล้ว: ต่างจาก build แค่ ELF hash / เวลา build /
     checksum) → เขียน `_backup/jc3636f118-factory-16MB.bin` (sha256 ตรง) → ผู้ใช้: **หูฟังมีไมค์ที่แจ็คมีเสียง, knob ปรับเสียงได้** (ต่ำกว่า 40 % แทบไม่ได้ยิน —
     หูฟัง 4 ขีดในแจ็ค 3 ขีดได้ยินแค่ซ้าย − ขวาของเพลง) = **ฮาร์ดแวร์ปกติ ปัญหาอยู่ที่เรา**
   - **ค่า I2S ของโรงงาน (แกะจาก image):** โค้ดที่ 0x117c40 เขียน `i2s_std_config_t` global (0x2f02b93c): gpio mclk −1 / bclk 53 / ws 51 / dout 52 / din −1,
     ไม่กลับขั้ว (เหมือนเรา) แต่ **`clk_src` = 19 = `SOC_MOD_CLK_APLL`** (ของเรา `I2S_CLK_SRC_DEFAULT` = XTAL 40 MHz: 12.288 MHz ต้องหารเศษ = BCK สั่น,
     PCM5100A ที่ไม่มี MCLK ล็อก PLL จาก BCK ไม่ได้) · rodata 0x53f6c มีแม่แบบ slot `{16-bit, slot 32, stereo, both, ws 32}` (BCK 64 fs) ข้าง Philips 16-bit ปกติ
   - **แก้ (`firmware-s31` เท่านั้น):** `SPK_I2S_APLL_64FS` ใน `pins_config.h` → `AudioSimplex::initI2S()`: `clk_src = I2S_CLK_SRC_APLL`, `slot_bit_width = 32`,
     `ws_width = 32` (บัฟเฟอร์ยัง 16-bit) · เขียน flash ของเราคืน + แฟลช build ใหม่: บูตปกติ, `spkmode left` / หูฟัง BT ที่จำไว้กลับมาครบ · ผู้ใช้: **ยังเงียบ**
   - **ต้นเหตุจริง = ขา mute ของ DAC:** ต้นฟังก์ชัน DAC init ของโรงงาน (0x117a88) = `helper_0x17bab2(50, 1)` (pinMode OUTPUT) แล้ว
     `helper_0x17bb26(50, 1 & ~mute)` (digitalWrite) — ไล่ทุก call ของสอง helper ใน image: ใช้กับ **GPIO 50 ที่เดียว** = **XSMT ของ PCM5100A**
     (soft mute, low = เงียบ) ซึ่งไม่อยู่ในไฟล์ของ Guition (`gpio_config` ที่ใช้ขาคงที่มีแค่ 19 = TE และ 54 = ขาคู่ของ ADC แบต 55) ·
     แก้: `DAC_XSMT_PIN 50` ใน `firmware-s31/include/pins_config.h` → `initI2S()` ขับ HIGH หลัง I2S เริ่ม (`gpio 50` = 1) · APLL / slot 32-bit คงไว้แบบโรงงาน
   - ปลั๊กของผู้ใช้ = **ขีดดำ 3 ขีด (TRRS 4 ขั้ว, หูฟังมีไมค์)** ในแจ็ค 3 ขั้ว → ได้ยินแค่ ซ้าย − ขวา (โรงงานจึงเบาต่ำกว่า 40 %) → ตั้ง **`spkmode anti`** (ได้ 2 × ซ้าย) · ✅ **ผู้ใช้ยืนยัน (2026-12-06): "หูฟังมีเสียงแล้ว"** · ลำโพงปลั๊ก 3 ขั้ว (ขีดดำ 2 ขีด, ไม่มีไมค์) ก็ "เสียงออกปกติ"
     (ยัง `spkmode anti`: ลำโพงสเตอริโอได้ซ้ายกับซ้ายกลับเฟส — ฟังได้ แต่เบสหักล้างกันบ้าง; ลำโพงที่รวมเป็นโมโนจะเงียบ → ใช้ `both` กับปลั๊ก 3 ขั้ว)
9. ✅ **รีวิวและแก้ชุดบั๊กทั้งหมดของ `firmware-s31` + แฟลชทดสอบจริงบน COM11 (2026-12-06):**
   - `BtSpeaker`: แก้ `gStartAsked` ค้างถาวรเมื่อ media control ถูกปฏิเสธหรือลิงก์หลุด, เปลี่ยน ring buffer เป็น power-of-2 (`1 << 18`, 1 MB PSRAM) + `std::atomic<uint32_t>` acquire/release และ `btspk::clear()` แบบ lock-free, ล็อก `gLock` ครบทุกจุดข้าม Core 0/1 (รวม `connect()` ค้นหาด้วยชื่อ และ `READ_REMOTE_NAME_EVT`), กัน incoming link ตอนปิด BT, แก้ `disconnect()` ตัด `gLink`, คืน `St::Idle` เมื่อ `start_discovery` พลาด, เช็ก `esp_bluedroid_get_status()` ใน `begin()`, เพิ่ม `foundVersion()`
   - `AudioManager` / `AudioSimplex`: เรียก `btspk::clear()` ใน `clearPlayback()` / `sleep()` (กดหยุด AI แล้วเสียงในหูฟัง BT หยุดทันที), ปิด `DAC_XSMT_PIN` (GPIO 50) LOW ตอน `sleep()`, ขยาย `dma_frame_num` เป็น `480` (คืน cushion 80 ms ที่ 48 kHz), รีเซ็ต `limEnv` / `prevOut` ตอนว่าง, ใส่ `portMUX_TYPE` กัน torn 64-bit `_mOutSq`
   - หน้าตั้งค่า Bluetooth (`SettingsScreens`): รีเซ็ต `gBtScanned` เมื่อเข้าหน้า/ปิด BT, รวม `peerName()` + `foundVersion()` ใน `onTick` ให้ชื่ออุปกรณ์อัปเดตทันที
   - `main.cpp` (Knob & Console): ลด `knobPoll` เหลือ 1 kHz (`kKnobPressTicks = 2`, `esp_timer` กิน CPU Core 0 แค่ 1.8%), ใช้ `std::atomic<int32_t> gKnobEdges`, แก้ overshoot ของ `pending` และอัปเดตเสียงทันทีทุกคลิก (ยังหน่วงเขียน NVS), กันขา SPI Flash/PSRAM/USB (`26–34`) ใน `gpio`/`pinwatch`/`i2cscan`, ตั้ง `Wire1.setTimeOut(50)` + `Wire1.end()` (แก้ `i2cscan` บน 42/43 ไม่ค้างแล้ว), แก้ boot banner `N16R16`, แก้ error `(I2S)`, อัปเดต `describeBoard`
   - `RoundHud` / `UiManager` / `CryptoCompat` / `AdcRead`: คืน PSRAM หาก `RoundHud::begin()` พลาดกลางทาง, เพิ่ม `static_assert` การกลับ 180°, ใช้ `mbedtls_platform_zeroize`, แยก `lastPin` ใน `AdcRead`
   - ทดสอบบน `COM11` หลังแฟลช (hash verified): บูต `N16R16`, Wi-Fi + Gemini 4 Live พร้อม (`ws_write_max_ms 155 ms`), `gpio 26` ปฏิเสธ, `gpio 50 = 1`, `i2cscan` ไม่ค้าง (`0 device(s)`), `knob step` ผ่าน, `adcstress 3` ผ่าน 9,184 reads, `IDLE0 89.1%` / `esp_timer 1.8%`
