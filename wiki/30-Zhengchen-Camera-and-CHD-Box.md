---
tags: [hardware, pinout, zhengchen, chdbox, esp32-s3, board, st7789, es8311, es7210, pca9557, ft6336, xiaozhi]
created: 2026-12-02
status: built, not run on hardware — both boards are a customer's (the user has neither); made from xiaozhi-esp32's board files + the customer's two Flasher scans
---

# 30 — บอร์ดกล้อง xiaozhi สองรุ่น: Zhengchen AI camera (T259) + CHD ESP32-S3-BOX (T260)

> **Related:** [[01-Hardware-ES3C28P-Pinout]] (UI ต้นแบบ 320×240) · [[27-Waveshare-S3-LCD-1.54]] (ES8311 + ES7210 ชุดเดียวกัน) ·
> [[29-Spotpear-S3-LCD-1.54-muma]] (หน้าต่างตั้งค่าด้วยปุ่ม T248) · [[17-Mobile-Flasher]] · [[07-Troubleshooting-Log#T259 / T260 บอร์ดกล้อง xiaozhi สองรุ่นของลูกค้า]]

**ที่มา (2026-12-01):** ลูกค้าส่งรายงานสแกนจาก ESP32-AI Flasher .apk 2.4.0 มา 2 บอร์ด ทั้งสองขึ้น "⚠ ขาและชิปบนบอร์ดไม่ตรงกับบอร์ดที่รองรับ"
· log ตอนบูตเป็นเฟิร์มแวร์ **xiaozhi** ของโรงงาน → เทียบกับ `main/boards/` ของ [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) (commit 2026-11-29) ได้ตรงทั้งคู่
· ผู้ใช้สั่ง (2026-12-02): พอร์ตทั้งสองบอร์ด **รูปแบบตาม ES3C28P (ESP32-S3, 2.8")** — ผู้ใช้ไม่มีบอร์ด: **ยังไม่ได้ลองบนเครื่องจริง**

ทั้งสองบอร์ดใช้ **UI ของ ES3C28P ทั้งชุด** (ดวงตา / การ์ด / เมนู — หน้าปัดรถถอดออกทุกบอร์ดใน T271, จอ 320×240 แนวนอน, หมุนกลับหัวได้) — จอ ST7789 ทั้งคู่ขนาด 240×320 เท่า ILI9341 ของ ES3C28P
· เสียง = **ES8311 เล่น + ES7210 อัด** (ไดรเวอร์และเส้นทางเสียงเดียวกับ Waveshare 1.54 — MIC1 = ไมค์, echo reference = สิ่งที่ส่งออกลำโพง)
· **ไม่มีช่อง SD** ทั้งคู่ (`SD_NONE`): ความจำอยู่ใน LittleFS · กล้องไม่ได้ใช้ (เฟิร์มแวร์ S3 ไม่มีส่วนกล้อง)

## Zhengchen AI camera — env `zhengchen` (`BOARD_ZHENGCHEN`, T259)

征辰科技 "小智AI带摄像头" — ESP32-S3 N16R8 (flash Boya 16 MB, PSRAM 8 MB Octal), USB ของชิปเอง (303A:1001) · xiaozhi board `zhengchen-cam`

| หน้าที่ | ขา |
|---|---|
| จอ ST7789 320×240 (SPI3, 40 MHz — xiaozhi 80) | CLK 41, MOSI 40, DC 39, **CS = PCA9557 P0** (ค้างไว้ LOW), RST ไม่มี · ไฟจอ **42 active LOW** · INVON (IPS) · RGB |
| ทัช | **ไม่มี** |
| I2C (บัสเดียว) | **SDA 1 / SCL 2**: ES8311 0x18, **PCA9557 0x19**, **ES7210 0x41** (xiaozhi 0x82) · กล้อง GC0308 0x21 (SCCB บัสเดียวกัน เมื่อเปิดไฟกล้อง) |
| PCA9557 | P0 = CS จอ (LOW = เลือก), P1 = แอมป์ลำโพง (HIGH = เปิด), P2 = ไฟกล้อง (HIGH = ปิด — เราปิดไว้) · config 0xF8 |
| I2S | MCLK 38, BCLK 14, WS 13, DOUT 45 (→ ES8311), DIN 12 (← ES7210) |
| ปุ่ม | BOOT 0, **VOL+ 3**, **VOL− 46** (active LOW, pull-up ในชิป) |
| LED | WS2812 ที่ 48 |
| แบต | ADC 10 (ADC1 ch9) ×2 · ชาร์จ = **47 HIGH** (input ไม่มี pull) |
| กล้อง GC0308 (ไม่ใช้) | XCLK 17, D0–D7 7/4/5/6/8/9/11/15, VSYNC 21, HREF 18, PCLK 16 — ขา 8 / 15 / 16 ที่สแกนว่า "อ่านแปลก" คือสายนี้ |

**ปุ่ม (ไม่มีทัช — แทนการแตะจอของ ES3C28P):**
- **BOOT กด** = คุย / หยุด / ปลุก (หน้าหลัก) · ย้อนกลับ (หน้าอื่น — หน้าวิทยุก็กลับหน้าหลัก วิทยุเล่นต่อ, สั่งวิทยุด้วยเสียง) แบบ ES3C28P
- **BOOT ค้าง 1.5 วิ** ที่หน้าหลัก = **หน้าต่างตั้งค่าด้วยปุ่ม** (T248 ของ Spotpear: เสียง, ความสว่าง, ไมค์, คำปลุก, ชุดผู้ช่วย, ภาษา, พักจอ, หมุนจอ, อัปเดตเฟิร์มแวร์ ...)
  — ในหน้าต่างนั้น **VOL+ = ข้อถัดไป · VOL− = เปลี่ยนค่า · BOOT = ออก**
- **VOL+ / VOL−** = เสียง ±10 % (ของที่เล่นอยู่: วิทยุ / เพลง ไม่งั้นเสียงผู้ช่วย) · **VOL− ค้าง 1.5 วิ** = เปิด/ปิดไมค์
- โหมดแปลภาษา: **BOOT = สลับทิศ · BOOT ค้าง = หยุด** (ข้อความที่ผู้ช่วยบอกผู้ใช้ / ปุ่มบนจอบอกตามนี้)
- ไม่ได้ตั้งค่า: จอบอกให้ใช้ Studio / แอปแฟลช (`setNoTouch`) · ไม่มีหน้าปรับเทียบทัชตอนบูตครั้งแรก

## CHD ESP32-S3-BOX — env `chdbox` (`BOARD_CHDBOX`, T260)

虫洞 (Wormhole) "chd-esp32s3-box" — ESP32-S3-WROOM-1 N16R8 (flash XMC 16 MB), USB ของชิปเอง · มีโมดูล 4G ML307 เสริมได้ (UART0 43/44 — ไม่ใช้)

| หน้าที่ | ขา |
|---|---|
| จอ ST7789 2.8" 320×240 (SPI3, 40 MHz) | CLK 7, MOSI 6, CS 5, DC 4, RST ไม่มี · ไฟจอ **47 active HIGH** · **INVOFF** (xiaozhi `DISPLAY_INVERT_COLOR false`) · RGB |
| ทัช FT6336 | 0x38 บนบัสเดียวกับเสียง, INT / RST ไม่มี — ใช้ `TouchFT6336` ตัวเดียวกับ ES3C28P (ปรับเทียบตอนบูตครั้งแรกแบบ ES3C28P) |
| I2C (บัสเดียว) | **SDA 8 / SCL 18**: ES8311 0x18, FT6336 0x38, ES7210 0x40, **0x68 (ไม่รู้ว่าอะไร — ไม่มีในโค้ด xiaozhi, IMU / RTC?)** · กล้อง GC2145 0x3C (ต้องมี XCLK) |
| I2S | MCLK 2, BCLK 17, WS 45, DOUT 15 (→ ES8311), DIN 16 (← ES7210) |
| แอมป์ | **46 active HIGH** (ขา strapping มี pull-down บนบอร์ด) |
| ปุ่ม | BOOT 0 (แบบ ES3C28P: กด = คุย / ย้อนกลับ, ค้าง 1.5 วิ = เมนูตั้งค่า) |
| แบต | ADC **1** (ADC1 ch0 — คอมเมนต์ "IO14" ในโค้ด xiaozhi เก่า; `EXTRA_BUTTON_GPIO 1` ใน config.h ชนกับขานี้ — ไม่ทำปุ่ม) ×2 · ชาร์จ = **48 LOW** (pull-up) |
| กล้อง GC2145 (ไม่ใช้) | XCLK 39, PCLK 14, VSYNC 42, HREF 41, D0–D7 12/10/9/11/13/21/38/40 — ขาข้อมูลอ่านต่ำทั้งหมดในสแกน |

**รุ่นจอ 3.5":** xiaozhi มี build `chd-esp32s3-box-lcd35` (ST7796 480×320, `CONFIG_CHD_ESP32S3_BOX_LCD_35`) — env นี้ทำ **เฉพาะ 2.8"** (ST7789)
· log / สแกนของลูกค้าบอกไม่ได้ว่าเป็นรุ่นไหน → **ต้องถามลูกค้าว่าจอกี่นิ้ว** (จอ 3.5" กับ firmware นี้จะเห็นภาพผิด)

## เฟิร์มแวร์ (ร่วมกัน)

- `include/pins_config.h` — บล็อก `BOARD_ZHENGCHEN` / `BOARD_CHDBOX` (ต่อจาก ES3C35P) · `LCD_BL_INVERT`, `LCD_PANEL_INVERT`, `ES7210_I2C_ADDR`,
  `PCA9557_I2C_ADDR`, `BOARD_NO_TOUCH`, `KEY_SETTINGS_WINDOW`, `SD_NONE`
- `src/display/LGFX_ST7789_320.hpp` — Panel_ST7789 init แค่ SLPOUT / NORON / DISPON (แบบ esp_lcd ของ xiaozhi, gamma โรงงาน) · rotation 1 = MV|MX
  = swap_xy + mirror_x ของ xiaozhi (แนวนอน) · `invert` ของแผง XOR กับค่า "สีกลับด้าน" ในการตั้งค่า (ค่าเริ่มต้นเปิด): Zhengchen ได้ INVON, CHD ได้ INVOFF
- `src/system/Pca9557.h` — เขียน output (0x01) แล้ว config (0x03 = 0xF8) · main.cpp: ก่อน `lcd.init()` ตั้ง CS LOW + กล้องปิด, แอมป์เปิดหลัง `audio.begin()`
- `src/audio/ES7210.h` — ที่อยู่จาก `ES7210_I2C_ADDR` (ค่าเดิม 0x40) · `AudioManager.h` เปิด `AUDIO_ES7210` ให้สองบอร์ดนี้ด้วย
- `Storage::mountSd()` คืน false เมื่อ `SD_NONE` · `DeviceConfig` ขาว่างมีแค่ UART0 43/44 (OBD ELM327 ผ่าน UART ได้)
- หน้าต่างตั้งค่าด้วยปุ่ม (`setupKeySettings`) เปิดสำหรับ `KEY_SETTINGS_WINDOW` ด้วย · ข้อ "หน้าหลัก" (คลื่นเสียง / ดวงตา) มีเฉพาะจอสี่เหลี่ยมจัตุรัส
- `describeBoard` / ข้อความ OTA ("กด BOOT ค้าง > อัปเดตเฟิร์มแวร์") / `screen` tool (`touch_screen: false`, วิธีใช้ปุ่ม) ตามบอร์ด

## แอปแฟลช / Studio

- Flasher .apk **2.4.1** / .exe **2.5.1** / แอปใหญ่ 2.2.8 รู้จักทั้งสอง: ไม่มีขา pull-up ของเรา → **ชิปบนบอร์ดตัดสิน**:
  Zhengchen = ES7210 **0x41** ที่ SDA 1 / SCL 2 · CHD = ES7210 **0x40** ที่ SDA 8 / SCL 18 (ใช้ค่าจากสแกนจริงของลูกค้าเป็น unit test)
- รายงานสแกน: 0x19 ชื่อ "PCA9557 (IO expander) / ES8311 ..." · `esp_flash.py` / Studio / make_release / publish_release มีทั้งสองบอร์ด
- release: `-factory-zhengchen.bin` / `-app-zhengchen.bin` · `-factory-chdbox.bin` / `-app-chdbox.bin` · `config` "chip" = `zhengchen` / `chdbox`

## ทดสอบแล้ว (บน PC เท่านั้น, 2026-12-02)

- build `zhengchen` 4,990,464 B · `chdbox` 4,979,920 B (ช่อง app 5,242,880 B) · env เดิมทั้ง 6 (esp32s3, es3c35p, jc3248w535, ws154, sp154, watcher) build ผ่าน
- host tests 4,893 checks · Flasher .exe 53 · Android 112 · `test_esp_flash.py` 16 — ผ่านทั้งหมด (ลายเซ็นชิปใช้ค่าจากสแกนจริงของลูกค้า)

## ยังไม่ได้ลอง / ต้องให้ลูกค้าเช็ก

1. ภาพบนจอ: ทิศ (แนวนอน ไม่กลับด้าน / ไม่สะท้อน), สี (ดำเป็นดำ — ถ้ากลับสี: ตั้งค่า "สีกลับด้าน"), CHD: จอ 2.8" จริงไหม
2. CHD: ทัชตรงจุดหลังปรับเทียบ · Zhengchen: ปุ่ม VOL+ / VOL− / BOOT ค้าง
3. เสียงลำโพง (แอมป์: Zhengchen ผ่าน PCA9557, CHD ขา 46) · ไมค์ ES7210 (MIC1 ตามแบบ Waveshare — ถ้าเงียบ อาจเป็น MIC2)
4. แบต: % และสถานะชาร์จ (Zhengchen 47 HIGH, CHD 48 LOW)
5. **สำรอง flash 16 MB ก่อนแฟลช** (xiaozhi มี assets 8 MB + ค่าตั้ง) — ปุ่ม **💾 สำรอง flash** ใน ESP32-AI-Flasher .exe 2.6.0 / .apk 2.5.0
   (T262, ย้อนกลับด้วย "ไฟล์ .bin ในเครื่อง") หรือ `esptool --chip esp32s3 read_flash 0 0x1000000 xiaozhi-full16MB.bin`
