---
tags: [flash, android, usb, release, tools]
created: 2026-10-20
status: active
---

# 📱 แอปมือถือ — Personal AI Bot (Android): ผู้ช่วย Jarvis + หน้าบอร์ด ESP32 (แฟลช + คอนโซลแบบ Studio)

> **Related:** [[00-Home-Dashboard]] | [[02-Installation-and-Setup]] | [[13-OTA-Update]] | [[10-PC-Studio-App]] | [[07-Troubleshooting-Log#T080 แอปมือถือ Android แฟลชเฟิร์มแวร์ผ่านสาย USB (OTG)]] | [[07-Troubleshooting-Log#T081 แอปมือถือ — สถานะ, log, ตั้งค่า, แชท แบบ ESP32-AI Studio]]

> **ตั้งแต่ 2026-10-23 (T088):** แอปมือถือของ repo นี้คือ **แอป Jarvis จากโปรเจค PersonalAIBot (`composeApp`)** ที่ย้ายมาไว้ใน
> `tools/mobile_app/` แล้วเติมหน้า **"บอร์ด ESP32"** (ไอคอนชิป 🔲 ที่แถบบนของ Jarvis) — หน้านี้คือแอป ESP32-AI Flasher เดิมทั้งชุด
> (แท็บบอร์ด / Log / ตั้งค่า / นำทาง / แฟลช ตามตารางด้านล่าง) ทำงานเหมือนเดิมทุกอย่าง · เสียบบอร์ดตอนแอปปิดอยู่ Android จะเสนอเปิดหน้านี้ตรงๆ
>
> | โมดูล | คืออะไร |
> |---|---|
> | `tools/mobile_app/composeApp` | แอป Jarvis (Kotlin Multiplatform + Compose): แชท/Live เสียง Gemini, ความจำ, tools, avatar Godot, automation ฯลฯ — package `com.skyliner2008.jarvis` (applicationId เดิมของ Jarvis → ติดตั้งทับแอป Jarvis เดิมได้ ข้อมูลอยู่ครบ ถ้าเซ็นด้วยกุญแจเดียวกัน) |
> | `tools/mobile_app/esp32` | Android library = ESP32-AI Flasher เดิม (โค้ด + test ไม่เปลี่ยน, package `io.github.skyliner2008.pabflasher`) เปิดด้วย `pabflasher.MainActivity` |
>
> **T279 — รองรับ UI 5 ภาษาเต็มรูปแบบ (ESP32-AI Flasher v2.7.0 / `flasherVersionCode=29`):**
> - 🇹🇭 ไทย (`th`) · 🇺🇸 English (`en`) · 🇨🇳 中文 (`zh`) · 🇻🇳 Tiếng Việt (`vi`) · 🇮🇩 Bahasa Indonesia (`id`) — เพิ่ม `AppLang.kt`, ไฟล์ทรัพยากร `res/values-{en,zh,vi,in}/strings.xml` และ `flasher/res/values-{en,zh,vi,in}/flasher.xml` พร้อมปุ่มธงมุมซ้ายบนของแถบหัวสำหรับสลับภาษาแอปทันที (จำไว้ใน `SharedPreferences`)
> - แท็บตั้งค่า (หมวดโมเดล & ภาษา) เพิ่มตัวเลือก **"ภาษา UI บนบอร์ด"** (`set uilanguage`) ซิงก์อัตโนมัติกับ **"ภาษาที่ AI พูด (Live)"** (`set language 0..5`) โดยยังปรับเป็น `Auto` แยกได้ · `:esp32:testDebugUnitTest` + `:flasher:compileDebugKotlin` ผ่านทั้งหมด
>
> **T272 — ตรวจการเปลี่ยนเป็น Gemini 4 Live / 4 Live Translate (แอป 2.2.12):** ผู้ช่วยใช้ `gemini-4-live` เป็นค่าเริ่มต้นและนำ fallback · ไม่ส่ง
> `thinking_config` ให้รุ่น 4 (= MINIMAL; ส่งเฉพาะรุ่น `gemini-3*`) · ไม่มี `thinking_budget` / `XHIGH` / `proactivity` / `enable_affective_dialog` ·
> tool ไม่ระบุ `behavior` (= NON_BLOCKING ค่าปกติของรุ่น 4) และไม่ส่ง `scheduling` ✓ · `LiveWorker` / `LiveVoiceAlertEngine` / `esp32/CloudCheck` ใช้ 4 Live ไม่ส่ง thinking ✓ ·
> **แก้ในโหมดแปล (`LiveSpecialistService`):** (1) `gemini-4-live-translate` ได้ `system_instruction` ตอน setup (แปลอย่างเดียว คงชื่อแบรนด์/ticker/ศัพท์เทคนิค
> ภาษาสุภาพ ลงท้าย ค่ะ/ครับ ตามเพศเสียงที่ล็อก — ข้อความเดียวกับบอร์ด; รุ่น 3.5 ไม่ส่ง) (2) กด "พัก" ไม่ส่ง `audioStreamEnd` ให้รุ่น 4 แล้ว (T269 แก้แค่บอร์ด —
> บนบอร์ดเคยทำให้หลอนแปลประโยคเก่าซ้ำ; โหมดประชุม/รุ่น 3.5 ยังส่ง) · unit tests ใน `LiveSessionReviewFixesTest`
>
> **T182 — แอปรุ่น lite (2.2.0): ติดตั้งจากไฟล์ได้โดย Play Protect ไม่บล็อก + คำปลุกปล่อยไมค์ให้แอปกล้อง**
> - **อาการ:** ติดตั้ง APK v4.9.1 ที่ดาวน์โหลดจาก GitHub ผ่าน Chrome แล้วขึ้น "Google Play Protect — แอปถูกบล็อกเพื่อปกป้องอุปกรณ์ของคุณ
>   … ขอสิทธิ์เข้าถึงข้อมูลที่ละเอียดอ่อน" → "ไม่ได้ติดตั้งแอป"
> - **สาเหตุ:** Play Protect "enhanced fraud protection" (เปิดในไทยแล้ว) บล็อก APK จากเบราว์เซอร์ / แอปแชท / ตัวจัดการไฟล์ที่ประกาศ
>   RECEIVE_SMS, READ_SMS, **notification listener** หรือ **Accessibility service** — แอปมี 3 ตัว: `JarvisAccessibilityService`
>   (ควบคุมแอปอื่น), `JarvisNotificationListener` (อ่านแจ้งเตือน LINE/SMS + เพลงที่เล่น), `MapsListener` ของหน้าบอร์ด (จุดเลี้ยว Google Maps)
> - **ตัดออก (ผู้ใช้สั่ง "ให้เหลือเฉพาะโหมดหุ่น 3D avatar"):** ทั้ง 3 service + **โหมดขับขี่ / โหมดควบคุม** (หน้า `DriveModeScreen`,
>   `DriveBridge`, โปรไฟล์ `DRIVE`, จุดจอดรถ, โหมดลดแสง) + tool ที่ต้องใช้มัน 11 ตัว (`device_read_screen`, `_screenshot`, `_tap`,
>   `_gesture`, `_type_text`, `_scroll`, `_press_button`, `_get_app_info`, `_open_app`, `_notification_read`, `_notification_reply`)
>   + `media_control(now_playing)` · Always Live = **โหมดอวตารอย่างเดียว** (คำสั่ง "โหมดขับขี่ / ควบคุม" เปิดอวตารแทนและบอกว่าตัดออกแล้ว)
>   · เล่น/หยุด/ข้ามเพลงยังได้ (ปุ่มมีเดียของระบบ) · หน้าบอร์ด: ส่ง GPS + "นำทางไป …" (เปิด Google Maps) ยังได้ แต่**ไม่ส่งจุดเลี้ยวให้บอร์ดแล้ว** ([[18-Phone-Link-Navigation-Plan]])
> - **ตรวจได้:** `aapt dump xmltree dist/PersonalAIBot-Mobile.apk AndroidManifest.xml | grep BIND_` ต้องว่าง
> - **คำปลุกแย่งไมค์ (`MicSharing`):** เดิมตัวฟัง "Hey Jarvis" ถือไมค์ตลอดเวลาที่ไม่มี Live → แอปกล้องอัดวิดีโอไม่ได้ · ตอนนี้
>   (1) แอปอื่นเปิดกล้องขณะแอปเราไม่อยู่หน้าจอ (`CameraManager.AvailabilityCallback`, ไฟฉายไม่นับ) → หยุดฟังทันทีก่อนกดอัด และ Live ที่ค้างในพื้นหลังปิดเอง
>   (2) แอปอื่นอัดเสียง (`AudioRecordingCallback`; session ของแอปเราเอง `OwnMic` และ hotword ของระบบไม่นับ) → หยุดฟัง ·
>   ทั้งสองหมดแล้วฟังต่อเอง (1 วิ) · logcat `WakeWord`: `mic sharing: another app opened camera …`, `… the wake word gives the mic to it`,
>   `another app opened the camera - closing the background Live session to free the mic`
>
> **T091 — คำปลุกในมือถือ "Hey Jarvis"** (openWakeWord บน ONNX Runtime ในเครื่อง, แอป 2.1.0) — คำปลุกกับ Live ผลัดกันใช้ไมค์:
> - **ไม่มี Live เปิดอยู่** (จอเปิดหรือดับ, ไม่ต้องเปิด Always Live): ฟังคำปลุกด้วยไมค์ของตัวเอง (`WakeWordService`)
> - **"Hey Jarvis"** → เสียงชิป → เปิด Live (จอดับก็เปิดในพื้นหลัง) · Always Live ที่พักจออยู่ยังขึ้นจอเต็มเหมือนเดิม
> - **Live เปิดอยู่:** คำปลุกหยุดฟัง เสียงไปหา Gemini ตามปกติ (กดเปิด Live เองก็เหมือนกัน; โหมดประชุม/แปลภาษาก็ให้ไมค์เช่นกัน)
> - **ไม่มีการคุย** (AI ไม่ได้พูด, ผู้ใช้ไม่ได้พูดจบประโยค) ครบเวลาที่ตั้ง (1/2/5/10 นาที, ค่าเริ่ม 5) → **Live ปิดเอง** → กลับมาฟังคำปลุก
>   · Live ปิดเพราะเหตุอื่น (กดปิด, error) ก็กลับมาฟังเช่นกัน (`WakeWordController` เช็คทุก 5 วิ)
> - **คำปลุก 3 แบบ** (Settings → คำปลุก): **Hey Jarvis** (โมเดลสำเร็จรูป) · **+ เสียงฉัน** (ฝึก "Hey Jarvis" ด้วยเสียงผู้ใช้ 5 ครั้ง:
>   ปลุกเมื่อโมเดลเดิมผ่าน **หรือ** เสียงตรงกับที่ฝึก ขณะมีคนพูด — ไม่รอคะแนนโมเดลเดิม: "Hey Jarvis" ของผู้ใช้ตอนพูดปกติได้แค่ 0.00–0.08
>   แม้กับ openWakeWord ทางการ แต่ตรงกับเสียงที่ฝึกที่ระยะ 0.016–0.052 (เกณฑ์ ~0.08, ประโยคอื่น 0.21–0.25))
> - เสียงที่อัดตอนฝึก 5 ครั้งล่าสุด: `Android/data/com.skyliner2008.jarvis/files/wake_enrol/take_N.pcm` (16 kHz PCM16, `adb pull` ไปตรวจบน PC; ลบไปพร้อมแอป) · **คำของฉัน** (ตั้งคำเอง ภาษาไทยได้ เช่น "จาวิส" —
>   เทียบกับเสียงที่ฝึกอย่างเดียว ขณะมีคนพูด) · ปุ่ม **ฝึกเสียง** อัด 5 ครั้ง ครั้งละ 2.5 วิ (คำปลุกปล่อยไมค์ระหว่างอัด) · **ล้าง** ลบเสียงที่ฝึก
> - **เทียบเสียงที่ฝึก (`PersonalWake`):** เก็บ speech embedding ของ Google (96 ค่า/80 ms ที่ openWakeWord คำนวณอยู่แล้ว) ของแต่ละครั้ง →
>   เทียบเสียงสดด้วย DTW (พูดช้า/เร็วก็ตรงกัน) · เกณฑ์เรียนจากเสียงที่ฝึกเอง (ระยะของคู่ที่ห่างเป็นอันดับ 2 × 1.15; ความไวคูณเพิ่ม/ลด)
>   · เก็บใน Settings DB `wake_profile_jarvis` / `wake_profile_custom` · ไม่ต้องเทรนโมเดล ไม่ใช้เน็ต · จำเสียงคนที่ฝึกเป็นหลัก
> - **คะแนนเฉลี่ย (`WakeScorer`):** ตัวตรวจตัดเสียงเป็นช่วง 80 ms — "Hey Jarvis" เดียวกันเลื่อนไป 0–70 ms คะแนนแกว่ง 0.19…0.98 (ต้นเหตุ "เสียงเดิม บางครั้งติด")
>   → รัน 2 ตัวห่างกัน 40 ms แล้วเฉลี่ยคะแนนล่าสุดของทั้งคู่ (เกณฑ์ = ความไว × 0.8) → 0.47…0.99 บนเสียงเดียวกัน · เฉลี่ย 3 ค่าต่ำไป (0.32)
> - มือถือเชื่อมบอร์ด ESP32 อยู่ (USB / Wi-Fi) = มือถือไม่ตอบคำปลุก (บอร์ดตอบ "Jarvis" เอง)
> - ตั้งค่า: Settings → **คำปลุก (Hey Jarvis)** — เปิด/ปิด, แบบคำปลุก + ฝึกเสียง, ปิด Live เมื่อไม่มีการคุย, ความไว (0.35 / 0.5 / 0.65) · ปิดคำปลุก = Always Live ใช้แบบเดิม (เสียงดัง + ถอดเสียง)
> - **พูดคำไทย (เช่น "จาวิส") → ใช้ "คำของฉัน"** ไม่ใช่ "+ เสียงฉัน": โหมด 1 ยังฟังโมเดล "hey jarvis" อยู่ (คนอื่นพูด "Hey Jarvis" ก็ปลุก)
>   · หน้าฝึกโหมด 1 เตือนเมื่ออัด ≥ 3 ครั้งแล้วโมเดลเดิมได้ < 0.05 ทุกครั้ง (T093)
> - **ดู log:** Logcat กรอง tag `WakeWord` — `no Live session - listening`, `heard (mode …) in the last 5 s: average score … (need …), voice distance … (match <= …)`
>   (เฉพาะช่วงที่ได้ยินเสียงพูด — ห้องเงียบไม่ log, โหมด 2 ไม่แสดงคะแนนโมเดลเดิม; T093), `near miss`,
>   `wake word heard by the stock model / own recordings (mode …, average score …, voice distance …)`, `… takes the mic - wake word stops listening`, `no conversation for … min - closing the Live session`
> - **Logcat ทั้งแอปแบบไม่รก:** `package:com.skyliner2008.jarvis -tag~:^VRI\[|BLASTBufferQueue|SurfaceComposerClient|HWUI|ViewRootImpl|Insets|Ime|InputMethodManager|InputTransport|DecorView|SurfaceView|OpenGLRenderer|Choreographer|WindowOnBackDispatcher|NativeCustomFrequencyManager|ScrollIdentify|ProfileInstaller|nativeloader|CompatChangeReporter|^libc$|BufferQueueProducer|BBA2|Kumiho|^Dialog$|RemoteInpu|InteractionJankMonitor|ActivityThread|PhoneWindow|iner2008\.jarvis`
>   (หน้าบอร์ด ESP32 ไม่เขียน Logcat — ดูแท็บ Log ในแอป)
> - ยังไม่ได้ทำ: คำสั่งที่พูดต่อท้าย "Hey Jarvis" ทันที (ก่อน Live พร้อม ~1–2 วิ) ยังไม่ถูกส่ง — รอเสียงชิป/AI ทักก่อนแล้วค่อยพูด
> - โมเดล `assets/models/openwakeword/` (~3.7 MB, **CC BY-NC-SA 4.0** — ใช้แบบไม่ใช่เชิงพาณิชย์) · ตัว port Kotlin `OpenWakeWord.kt` ตรวจกับ
>   package Python ทางการบนเสียงเดียวกัน (`OpenWakeWordTest`: ทุก chunk ต่างไม่เกิน 0.05, "Hey Jarvis" ≈ 0.998, ประโยคอื่น < 0.002)
>
> **T090:** ปิดหน้าบอร์ด (✕ / back) ตอนต่อ USB อยู่ → แอปสลับไปส่ง GPS/การนำทางทาง Wi-Fi ให้เอง (เดิมส่งเข้าพอร์ตที่ปิดแล้ว) ·
> อยู่หน้า Jarvis ก็นับว่าแอปเปิดอยู่บนจอ (บอร์ดสั่งเปิด Google Maps ได้โดยไม่ต้องมีสิทธิ์ "แสดงทับแอปอื่น") · handshake Wi-Fi v2 (wiki 18)
> **T089:** หน้าบอร์ดใช้ธีมเดียวกับ Jarvis (พื้นมืด `#0A0A14`, การ์ด `#1C1C2E`, ฟ้า Cyan `#00E5FF`, หัวกลาง + ปุ่ม ✕ กลับ Jarvis) ·
> **ถอด MT5 ออกทั้งหมด** (เทอร์มินัล MT5, Auto Trading, tools `trading_mt5_*`, ตารางฐานข้อมูล MT5 — ลบทิ้งตอนอัปเกรด) —
> ข้อมูลการเงินในแอปมาจาก TradingView อย่างเดียว ตรงกับเฟิร์มแวร์ (ไม่มี MT5 ตั้งแต่ v3.4) ·
> ไฟล์ที่ git-ignore และต้องคัดลอกเองถ้าต้องการ: `composeApp/google-services.json` (Firebase/Vertex AI), `composeApp/libs/godot-lib.*.aar`
> (ไม่มี = Gradle ดึงจาก Maven), `composeApp/src/androidMain/godot-assets/` (หุ่น 3D ของ Avatar mode export จาก `pet_godot/` ของ repo PersonalAIBot;
> ไม่มี = ใช้หน้าหุ่น 2D) · APK release ~224 MB (Godot + โมเดล ML) · Android 8.0+

แฟลช PersonalAIBot-ESP32 ลงบอร์ด ES3C28P จากมือถือ Android โดยเสียบสาย USB-C จากมือถือเข้าพอร์ต Type-C ของบอร์ด —
ไม่ต้องมีคอมพิวเตอร์ ไม่ต้องลงไดรเวอร์ ไม่ต้อง root — และ (T081) ใช้เป็น **ESP32-AI Studio ฉบับพกพา**: ดูสถานะ, log สด, ตั้งค่า, แชท
ผ่านสายเส้นเดียวกัน

| แท็บ | ทำอะไรได้ (คำสั่ง console เดียวกับ Studio — [[10-PC-Studio-App#Protocol (serial console)]]) |
|---|---|
| 🤖 **บอร์ด** | การ์ดสถานะจาก `diag` ทุก 3 วิ (สถานะ, เซสชัน AI, Wi-Fi/IP, โมเดล, Search, ไมค์/พัก, วิทยุ, โทเคน/นาที, RAM, เวลาเปิด) — แตะการ์ด = อัปเดตทันที • ปุ่มด่วน 🎤 ไมค์ (`mute`) / 💤 พัก / ☀ ปลุก / ↻ ต่อ AI ใหม่ (`retry`) / 🆕 บทสนทนาใหม่ (`new`) / ⟲ รีบูต (ถามก่อน) • **แชท**: พิมพ์ถึงผู้ช่วย (`ask`) — คำตอบมาจาก log `[Chat] ai:` และพูดออกลำโพงบอร์ด |
| 📜 **Log** | log สดสีตามชนิด (กติกาเดียวกับ Studio: error แดง, fallback ส้ม, Gemini ฟ้าเขียว, แชท, Wi-Fi ม่วง ...) • กรองด้วยคำ • ซ่อน Touch/Health • แสดง/ซ่อนคำตอบ JSON • เลื่อนตาม • ล้าง • **แชร์ log** (ส่งเข้า LINE/อีเมล) — กดค้างบรรทัด = แชร์บรรทัดเดียว • ช่องพิมพ์คำสั่ง console + ↑ ประวัติคำสั่ง + help • เก็บล่าสุด 3,000 บรรทัด |
| ⚙️ **ตั้งค่า** | Wi-Fi (📶 สแกนจากบอร์ด → เลือก + รหัสผ่าน) • Gemini API key (บันทึก / 🔍 ทดสอบบนบอร์ด → ผลเป็นภาษาไทย) • ผู้ช่วย: ชื่อ, ชื่อผู้ใช้, โปรไฟล์สำเร็จรูป, เสียง, นิสัย, เพศ, สีดวงตา • โมเดล Live / ระดับการคิด / Text model, Google Search (+ ลองเปิดใหม่), จัดความจำ • ความดังวิทยุ / เสียง AI / ความสว่าง / ความไวไมค์ (ส่งทันทีเมื่อปล่อยนิ้ว), ปลุกด้วยเสียง, **คำปลุกของบอร์ด (1 จาก 9 คำ) + ความไวคำปลุก** (T145, ต้อง build APK ใหม่), พักเมื่อเงียบ, นาฬิกาหลังพัก, แสงจอตอนนาฬิกา, หมุนจอ • การเงิน (TradingView) • **บันทึกทั้งหมด** = ส่งเฉพาะค่าที่เปลี่ยน (โปรไฟล์ก่อน แบบ Studio) แล้วอ่านค่ากลับ |
| 🧭 **นำทาง** (T083) | ส่ง GPS + จุดเลี้ยวจาก Google Maps ให้บอร์ด (Wi-Fi / USB), บอร์ดสั่งเปิด/หยุด Maps ได้ · สิทธิ์ที่ต้องใช้ + ปุ่มไปหน้าตั้งค่า (Android 13+: dialog แนะนำปลดล็อค ⋮ การตั้งค่าที่ถูกจำกัด, T085) · ทดสอบ Maps · ข้อความดิบจาก Maps → [[18-Phone-Link-Navigation-Plan]] |
| ⬇️ **แฟลช** | ของเดิม (T080) — ระหว่างแฟลชแท็บอื่นหยุดเชื่อมต่อชั่วคราว แล้วต่อใหม่เองเมื่อบอร์ดรีสตาร์ต |

![[images/mobile_board.png]] ![[images/mobile_log.png]] ![[images/mobile_settings.png]] ![[images/mobile_settings_device.png]] ![[images/mobile_nav.png]]

*ภาพจาก Android emulator ต่อกับ "บอร์ดจำลอง" ที่ตอบคำสั่ง console ด้วยข้อมูลตัวอย่าง (ใช้ถ่ายภาพเท่านั้น ไม่อยู่ในแอป) — ภาพ Log: เลื่อนความดังวิทยุ
→ ส่ง `set volume 68` ทันที แล้วปิด Search + กดบันทึกทั้งหมด → ส่งแค่ `set search 0`*

- **จอทุกขนาด / Android 15 (T082):** เว้นขอบตามแถบสถานะ แถบนำทาง และคีย์บอร์ดของเครื่องเอง · ตอนพิมพ์ แถบแท็บหลบ และแท็บบอร์ดเหลือแชท + ช่องพิมพ์
  ![[images/mobile_board_typing.png]]
- **เชื่อมต่ออัตโนมัติ** เมื่อเสียบบอร์ดและเคยอนุญาต USB แล้ว (แถบบนสุด: สถานะ • fw • สถานะผู้ช่วย • Wi-Fi) · ปุ่ม "เชื่อมต่อ" ขอสิทธิ์ครั้งแรก
- **ไม่รีเซ็ตบอร์ด** ตอนเชื่อมต่อ: console ไม่แตะ DTR/RTS เลย (แบบเดียวกับ Studio ที่ตั้ง DTR/RTS = off) — มี test ยืนยัน
- **ความลับ:** รหัส Wi-Fi / API key เขียนอย่างเดียว — บอร์ดไม่เคยส่งกลับ (มีแค่ `keyHint`, `passSet`), log ในแอปแสดงคำสั่งเป็น `set key ***` / `set pass ***`,
  `key=` ใน URL ถูกซ่อน, แอปไม่บันทึกค่าเหล่านี้ลงมือถือ
- ยังไม่มี (มีใน Studio): จอเสมือน, รัน tool, อัดเสียงไมค์, จัดการวิทยุ, อัปเดต OTA ผ่าน Wi-Fi, ส่งออก/นำเข้าไฟล์ตั้งค่า

| | |
|---|---|
| โค้ด | `tools/mobile_app/esp32/` (Kotlin, ไม่มี AndroidX) · package `io.github.skyliner2008.pabflasher` — อยู่ในแอป `tools/mobile_app/composeApp` |
| มือถือ | Android 8.0+ (API 26) ที่รองรับ **USB OTG** · iPhone/iPad ใช้ไม่ได้ (iOS ไม่ให้แอปคุยกับพอร์ต USB serial) |
| สาย | USB-C ↔ USB-C (หรือ OTG adapter + สาย A↔C) ที่**ส่งข้อมูลได้** |
| Build | `python tools/build_mobile_apk.py` → `dist/PersonalAIBot-Mobile.apk` · `publish_release.py` แนบไฟล์นี้ให้ release อัตโนมัติถ้ามี — **ยกเว้น `--no-mobile-app`** (T196: ตั้งแต่ v4.9.6 release ไม่มี APK ใหญ่ / `.json` → ปุ่ม "อัปเดตแอป" ของแอปใหญ่จะไม่เจออัปเดต; ESP32-AI-Flasher.apk ยังแนบอยู่) |

![[images/flasher_main.png]] ![[images/flasher_factory_confirm.png]]

*ภาพจาก Android emulator (API 30) — ในเครื่องที่ถ่าย GitHub ถูกดักด้วย proxy จึงขึ้นข้อความ "เชื่อมต่อแบบปลอดภัยไม่ได้"; บนมือถือจริงจะเป็น "เวอร์ชันล่าสุดบน GitHub: v…"*

## ใช้งาน
1. ติดตั้ง `PersonalAIBot-Mobile.apk` (จาก GitHub Release หรือ build เอง) — Android จะถามให้อนุญาต "ติดตั้งแอปที่ไม่รู้จัก" ครั้งแรก
2. เปิดแอป → แตะไอคอนชิปที่แถบบน (หน้า "บอร์ด ESP32") → เสียบสายเข้าบอร์ด → ขึ้น "✔ พบบอร์ด ESP32 (USB 303A:1001)" (เสียบตอนแอปปิดอยู่ Android จะเสนอให้เปิดแอปนี้ —
   ติ๊ก "ใช้เป็นค่าเริ่มต้น" แล้วจะไม่ถามสิทธิ์ USB อีก)
3. เลือกเฟิร์มแวร์:
   - **อัปเดต** — ดาวน์โหลด `-app.bin` ของ release ล่าสุด เขียนที่ app0 (0x10000) + otadata = `boot_app0` (0xe000) → **การตั้งค่า Wi-Fi/API key และความจำอยู่ครบ**
   - **ติดตั้งใหม่ทั้งหมด** — `-factory.bin` ที่ 0x0 (bootloader, partition table, app, โมเดลคำปลุก) → **ล้างการตั้งค่า** (NVS 0x9000 ในไฟล์ factory เป็น 0xFF)
     · ความจำใน LittleFS (0xD50000) / การ์ด SD ไม่ถูกแตะ · แอปถามยืนยันก่อน · ใช้ครั้งแรก หรือเมื่อ partition เปลี่ยน (เช่น v3.x → v4)
   - **ไฟล์ .bin ในเครื่อง** — แยกชนิดจากเนื้อไฟล์ (มี partition table `AA 50` ที่ 0x8000 = factory, ขึ้นต้น `E9` = app)
4. กด **แฟลชลงบอร์ด** → แอปรีเซ็ตบอร์ดเข้าโหมดแฟลชเอง → เขียน → ตรวจ MD5 → รีสตาร์ต (ระหว่างนี้จอมือถือไม่ดับ)

ถ้าบอร์ดไม่เข้าโหมดแฟลช (เช่นเฟิร์มแวร์เก่าปิด USB): กด **BOOT** ค้าง แตะ **RESET** ปล่อย BOOT แล้วกดแฟลชอีกครั้ง ·
สายหลุดกลางทาง: เสียบใหม่แล้วแฟลชซ้ำ (ROM bootloader อยู่ในชิป ไม่มีทางเสีย)

### ทดสอบรหัสก่อนบันทึก + คำอธิบาย Smart Life พับเก็บ (T256, .exe 2.5.0 / .apk 2.4.0 / แอปใหญ่ 2.2.7)

ผู้ใช้ (ภาพหน้าจอ .apk): "คำอธิบายดูรก · ปุ่มทดสอบทดสอบไม่ได้นอกจากบันทึกลงบอร์ดก่อน ตามหลักควรทดสอบความถูกต้องแล้วจึงค่อยบันทึก · api key ก็เหมือนกัน"
- **ทดสอบก่อนบันทึก:** มีค่าในช่อง = **แอปทดสอบค่านั้นเองจาก PC / มือถือ** (ไม่ต้องบันทึก ไม่ต้องต่อบอร์ด) · ช่องว่าง = ทดสอบค่าบนบอร์ดแบบเดิม
  (`tool smart_home` / `apitest`, ผลขึ้นต้น "รหัสบนบอร์ด:" / "key บนบอร์ด") · ผลถูก = "→ ถูกต้องแล้ว กด บันทึก…"
  - Smart Life: `CloudCheck` (Windows `Shared/CloudCheck.cs`, Android `CloudCheck.kt`) = คำขอชุดเดียวกับเฟิร์มแวร์ (`SmartHome.cpp` / `TuyaSign.h`):
    token → รายการอุปกรณ์ของบัญชีที่เชื่อม → (ว่าง) รายการอุปกรณ์ของโปรเจค · ลายเซ็น HMAC-SHA256 แบบ Tuya · ผลรูปเดียวกับ `TOOL smart_home`
    (ชื่อ / ชนิดไทย / จำนวนช่อง / ออนไลน์) · error ไทย: 2009 = "Access ID ไม่ถูก หรือ data center ไม่ตรงกับโปรเจค", 1004 = Access Secret, 1106 = สิทธิ์ IoT Core
  - API key: GET โมเดล `gemini-3.8-live` + `gemini-3.5-flash-lite` → generateContent สั้นๆ (Flash-Lite + Live: 429 = โควตาหมด) เหมือน `apitest` ·
    key ไปใน header `x-goog-api-key` ไม่อยู่ใน URL · Google ไม่รับ key = "✘ Google ไม่รับ key นี้: HTTP 400 … API key not valid"
- **คำอธิบายพับเก็บ:** หัวหมวดเหลือบรรทัดเดียว "ให้ AI เปิด/ปิดอุปกรณ์ในแอป Smart Life (Tuya)" + ลิงก์ **"วิธีหารหัส ▾"** กดแล้วขึ้น 3 ขั้นตอน ·
  สถานะบอร์ดพูดตรงๆ: ไม่ได้ต่อบอร์ด = "ยังไม่ได้เชื่อมต่อบอร์ด — ทดสอบรหัสได้เลย" · บอร์ดไม่ตอบใน 3 วิ = "เฟิร์มแวร์ยังไม่มี Smart Life" (เดิมขึ้น "กำลังอ่าน…" ตลอด)
- tests: `dotnet test` 52 ผ่าน (`CloudCheckTuyaSigning` = ตัวอย่างลายเซ็นของ Tuya เอง, `CloudCheckTuyaFlows`, `CloudCheckGeminiKey` ด้วย cloud ปลอม) ·
  gradle `CloudCheckTest` 3 + `SmartLifeTest` 4 ผ่าน · **cloud จริงด้วยรหัสปลอม** (โค้ดใน .exe ที่ build แล้ว + JVM ของ Android ครั้งเดียว):
  Tuya sg / us → "Tuya 2009 … data center" ✓ · Gemini → "Google ไม่รับ key นี้ … API key not valid" ✓ · ⚠ ยังไม่ได้กดในหน้าจอแอปจริง

### ตั้ง Smart Life (Tuya) โดยไม่ต้องพิมพ์คำสั่ง (T254, .exe 2.4.0 / .apk 2.3.0 / แอปใหญ่ 2.2.6)

ผู้ใช้: "ปรับปรุง app ESP32-AI-Flasher ทั้ง exe และ apk ให้ตั้งค่า Access ID, Access Secret ได้ โดยไม่ต้องพิมพ์คำสั่ง"
- แท็บตั้งค่า → หมวดใหม่ **Smart Life**: วิธีสร้างโปรเจค iot.tuya.com สั้นๆ · ช่อง **Access ID** · **Access Secret** (ช่องรหัส) ·
  **Data center** (ค่าแรก = Singapore สำหรับบัญชีไทย, ตามด้วย Western America สำหรับบัญชีเก่า และ us-e / eu / eu-w / in / cn)
- ปุ่ม **บันทึกลงบอร์ด** = `tuya set <id> <secret> <region>` (ตรวจความยาว 10-64 / 16-80 และช่องว่างก่อนส่ง — กฎเดียวกับเฟิร์มแวร์) ·
  **🔍 ทดสอบ (ดูอุปกรณ์)** = `tool smart_home {"action":"list"}` → "✔ เชื่อม Tuya Cloud ได้ — พบ N อุปกรณ์" + ชื่อ / ชนิด / จำนวนช่อง / ออนไลน์
  หรือ error ของ Tuya · **ลบรหัส Smart Life** = `tuya clear` (ถามยืนยันก่อน)
- เปิดหมวดนี้ / อ่านค่าใหม่ขณะเปิดหมวดนี้ = `tuya` → "บนบอร์ด: Access ID abcd...6789 • data center Singapore • 🔒 secret ปิดผนึกในบอร์ด"
  (เฟิร์มแวร์เก่าไม่ตอบ = ข้อความบอกให้อัปเดตเฟิร์มแวร์)
- **secret ไม่ขึ้นใน log** (`tuya set ***`) และแอปไม่เก็บไว้ในเครื่อง / มือถือ · ช่อง secret ล้างหลังส่ง
- โค้ด: Windows `Shared/SmartLife.cs` + หมวดใน `MainWindow.xaml.cs` · Android `SmartLife.kt` + `SettingsPage.kt` (โมดูล esp32 = ทั้ง
  ESP32-AI-Flasher.apk และแอปใหญ่) · tests: `dotnet test` 49 ผ่าน (`SmartLifeKeys`) · gradle `SmartLifeTest` 4 ผ่าน
- ทดสอบบนบอร์ดด้วยคำสั่งชุดเดียวกับที่แอปส่ง (ES3C28P + ws154, รหัสปลอม): ได้ `TUYA` / `TOOL smart_home` ตามที่ตัวแปลผลของแอปอ่าน ✓ ·
  ⚠ ยังไม่ได้กดในหน้าจอแอปจริง (.exe / .apk) และยังไม่ได้ลองรหัสจริงผ่านแอป

### บอร์ดใหม่ Spotpear 1.54 muma (T244, .apk 2.2.2 / แอปใหญ่ 2.2.5 / .exe 2.3.1)

- รุ่น `sp154` ในทุกแอป (Windows / Android / Studio `esp_flash.py`) · ลายเซ็นชิป **ES8311 0x18 ที่ SDA 15 / SCL 14** → สแกน "✔ ชิปบนบอร์ดตรงกับ Spotpear 1.54"
- pull-up ของบอร์ดนี้มี 41 / 42 (= คู่ขา XH-S3E-AI / Waveshare) — เดิมจะให้ผู้ใช้เลือกสองรุ่นนั้น · เพิ่มลายเซ็น pull-up **3 ขา 11 / 7 / 21** แบบ "strong"
  (`S3_PROBE_STRONG` / `S3ProbeStrong`) ชนะคู่ขาอื่น — tests ใช้ค่า pull-up จากสแกนจริงของ Spotpear (2026-11-28) และ Waveshare (2026-11-20)
- tests: .exe 48 ผ่าน · Android 104 ผ่าน · `test_esp_flash.py` 16 ผ่าน · ยังไม่ได้สแกนบอร์ดจริงด้วยแอปเวอร์ชันใหม่ (บอร์ดมีเฟิร์มแวร์เราแล้ว — `config` บอกรุ่นเอง)
- รายละเอียดบอร์ด [[29-Spotpear-S3-LCD-1.54-muma]]

### บอร์ดกล้อง xiaozhi 2 รุ่นของลูกค้า (T259 / T260, .apk 2.4.1 / แอปใหญ่ 2.2.8 / .exe 2.5.1)

- รุ่น `zhengchen` (Zhengchen AI camera) และ `chdbox` (CHD ESP32-S3-BOX 2.8") ในทุกแอป + Studio + release
- **ไม่มีลายเซ็น pull-up** (แบบ SenseCAP Watcher): ขาที่ดึงขึ้นของสองบอร์ดไม่ตรงคู่ขาของรุ่นอื่น → ชิปบนบอร์ดตัดสิน:
  **ES7210 0x41 ที่ SDA 1 / SCL 2** = Zhengchen · **ES7210 0x40 ที่ SDA 8 / SCL 18** = CHD box (Waveshare 1.54 ใช้ 0x40 ที่ 42 / 41 คนละคู่ขา)
- ชื่อชิป 0x19 ในรายงานสแกน: "PCA9557 (IO expander) / ES8311 (ที่อยู่ที่ 2) / LIS3DH" (บอร์ด Zhengchen มี PCA9557)
- tests ใช้ pull-up / ชิปจากสแกนจริงของลูกค้า (2026-12-01): .exe 53 ผ่าน · `test_esp_flash.py` 16 ผ่าน · Android 112 ผ่าน · ยังไม่ได้กดในแอปจริงกับสองบอร์ดนี้
- รายละเอียดบอร์ด [[30-Zhengchen-Camera-and-CHD-Box]]

### สแกน: บัส I2C ค้าง → "บอร์ดนี้ไม่ใช่ ES3C35P" ทั้งที่ใช่ (T263, .apk 2.5.0 / .exe 2.6.0)

- บอร์ดลูกค้า: รายงาน "✖ ในบอร์ดติดตั้งเฟิร์มแวร์ของ ES3C35P อยู่ แต่บอร์ดนี้ไม่ใช่ ES3C35P — ไม่พบ codec ที่ SDA 38 / SCL 39" แต่ log บูตในรายงานเดียวกัน
  เฟิร์มแวร์เจอ ES8311 + ทัช 0x55 ที่ 38/39 · ขา 38 อ่านเป็น "D" (ถูกดึงต่ำ) → การสแกนข้ามคู่ขานี้ไปเลย (ลองเฉพาะขาที่ดึงขึ้น / ไม่มีอะไรดึง)
- สาเหตุ: เฟิร์มแวร์อ่านทัชทุกเฟรม รีเซ็ตเข้าโหมดแฟลชกลางการอ่าน → ชิปค้าง SDA ต่ำรอ clock · การตรวจก่อนแฟลช (`hasSignature`) ส่ง 9 clock (`recover()`) ก่อน
  จึงผ่าน — สแกนไม่ได้ทำ
- แก้ (ทั้งสองแอป): ก่อนรอบปกติ ถามบัสของบอร์ดเราทุกคู่ (`SIGNATURES` ของชิปนี้) ที่ขาไม่ได้ดึงขึ้นทั้งคู่ — recover + ถามชิปของมัน (~0.5 วิ/คู่บนมือถือ)
  เจอแล้วค่อยกวาดทุกที่อยู่ · test ใช้ค่าขาจากสแกนจริงของลูกค้า + บัสจำลองที่ SDA ค้างจนได้ 5 clock

### สำรอง flash เดิม + ย้อนกลับ (T262, .apk 2.5.0 / แอปใหญ่ 2.2.9 / .exe 2.6.0)

ผู้ใช้: "เพิ่มการสำรอง flash เดิมไว้ใน ESP32-AI-Flasher" (บอร์ดลูกค้ามากับ xiaozhi — ก่อนแฟลชของเราควรเก็บของเดิมไว้)
- ปุ่ม **💾 สำรอง flash** (.exe ข้างปุ่มสแกน: เลือกที่เก็บได้ ค่าเริ่มต้น `Documents\ESP32-AI-Flasher\backups\<รุ่น>-flash-backup-<วันเวลา>.bin`)
  / **💾 สำรอง flash เดิม (ก่อนแฟลช)** (.apk: `Downloads/ESP32-AI-Flasher/…bin`, Android 10+) — อ่านอย่างเดียว ไม่เขียนอะไรลงบอร์ด แล้วบอร์ดรีสตาร์ตกลับเฟิร์มแวร์เดิม
- ROM ของ S3 / C3 / P4 ไม่มีคำสั่งอ่าน flash แบบเร็ว → โหลด **flasher stub** ลง RAM ก่อน (MEM_BEGIN / MEM_DATA / MEM_END → "OHAI") แล้ว `READ_FLASH` (0xD2)
  ทีละ 1 MB: เฟรม 4 KB, ตอบรับทุกเฟรม, ท้ายแต่ละ MB stub ส่ง MD5 มาเทียบ · stub = Espressif **esp-flasher-stub v1.2.2** (ตัวเดียวกับ esptool 5.x
  `stub_flasher/2`, ไลเซนส์ **MIT หรือ Apache-2.0** — ใช้แบบ MIT, ข้อความไลเซนส์อยู่หัวไฟล์) · **ไม่ได้ก๊อปโค้ด esptool (GPL)** แค่ทำตามโปรโตคอล
  · `tools/gen_flasher_stubs.py` สร้าง `FlasherStubs.cs` / `FlasherStubs.kt` จาก JSON ของ esptool ในเครื่อง (S3, C3, P4 v3+, P4 รุ่นก่อน v3 = `esp32p4-rev1`)
- ขนาดที่อ่าน = ขนาดจริงของชิป flash (JEDEC) สูงสุด 16 MB (SenseCAP Watcher 32 MB → 16 MB แรก) · ผ่าน USB ของชิปเอง (303A) ปิด RTC WDT / SWD ก่อนแบบ esptool
- ชิปแปลง USB-UART: stub เปลี่ยนเป็น 921600 (`CHANGE_BAUDRATE`) — .exe ทุกชิป, .apk เฉพาะ CDC-ACM (CH342/CH343/CH9102) + CP210x (CH340 อยู่ 115200 ช้า)
- มือถือส่งทีละเฟรม (inflight 1 — Android ถาม USB เฉพาะตอน read) · .exe 16 เฟรม
- **SPI_ATTACH ของ stub รับพารามิเตอร์ 4 ไบต์** (ROM 8 ไบต์) → attach ตอนยังอยู่ใน ROM แล้วส่งแค่ SPI_SET_PARAMS ให้ stub (แบบ esptool) — ครั้งแรกล้ม "attach the flash failed"
- **ย้อนกลับ:** "ไฟล์ .bin ในเครื่อง…" รับไฟล์สำรองทั้งก้อน (`FullBackupChip` / `fullBackupChip`: 2–16 MB ยกกำลังสอง + bootloader ของชิปเราที่ offset ของมัน) — เขียนทับทั้ง flash ที่ 0x0
- **ทดสอบกับบอร์ดจริง (.exe code ผ่าน test `REAL_BACKUP_PORT`):** Waveshare 1.54 บน COM9 — 16 MB ใน 99 วิ (165 KB/s) MD5 ผ่านทุก MB, 8 KB แรกตรงกับ `esptool read-flash`
  ทุกไบต์ · ยังไม่ได้: กดปุ่มในหน้าจอ .exe / .apk จริง, บอร์ด CH34x / P4 / C3, ย้อนกลับไฟล์สำรองลงบอร์ดจริง
- tests: .exe 57 (stub + READ_FLASH + MD5 เสีย + เลือก stub ของ P4 + ไฟล์สำรอง + `REAL_BACKUP_PORT` บอร์ดจริง) · Android 115 (ผ่าน USB มือถือแบบทีละเฟรม) · esp_flash 16

### รายงานสแกนไม่ขึ้นชื่อบอร์ดที่ติดตั้งเฟิร์มแวร์เราไว้ บางรุ่น (T261, .apk 2.4.1 / .exe 2.5.1)

- ผู้ใช้: "มันรู้จักบอร์ด แต่มันไม่ขึ้นชื่อบอร์ด บางรุ่น" · สแกนอ่านรุ่นจากบรรทัด `Board: <BOARD_LABEL>` ตอนบูต โดยหา**ชื่อย่อในแอป**ในบรรทัดนั้น
  → Waveshare 1.54 พิมพ์ `Waveshare ESP32-S3-Touch-LCD-1.54` (แอป: "Waveshare 1.54"), Spotpear พิมพ์ `Spotpear ESP32-S3-LCD-1.54 (muma)` (แอป: "Spotpear 1.54 muma")
  → ไม่ขึ้น "เฟิร์มแวร์ในบอร์ด: ของ …" / "✔ เฟิร์มแวร์ที่ติดตั้ง (…) ตรงกับบอร์ด" (ชิปบนบอร์ดยังบอกรุ่นได้ จึง "รู้จัก" แต่ไม่มีชื่อ)
- แก้: `Chip.fromBanner` / `Esp.FromBanner` — บรรทัดใหม่ `Board id: <BOARD_CHIP>` ก่อน (เฟิร์มแวร์ S3 4.9.28+), ไม่มีก็ชื่อย่อ หรือชื่อเต็มของเฟิร์มแวร์ที่ต่างจากชื่อในแอป
- test อ่าน `BOARD_CHIP` + `BOARD_LABEL` / `BOARD_NAME` จากซอร์สเฟิร์มแวร์ทุกตัว (S3 ทุก env, P4, XH-S3E-AI, Xmini-C3) แล้วเช็กว่าแอปตั้งชื่อถูกทุกรุ่น
  ทั้งมีและไม่มีบรรทัด `Board id:` → บอร์ดใหม่ที่ชื่อไม่ตรงจะ test ล้มทันที
- ชื่อบอร์ดตอนเชื่อมต่อ ("● ชื่อรุ่น" / แท็บแฟลช) มาจาก `config` "chip" อยู่แล้ว — ถูกทุกรุ่น

### สแกน / แฟลชบนมือถือ: "ไม่ใช่ Xmini-C3 / ES3C28P" ทั้งที่ใช่ (T240, .apk 2.2.1 / แอปใหญ่ 2.2.4 / .exe 2.3.0)

ผู้ใช้สแกน Xmini-C3 และ ES3C28P ด้วยแอป Android 2.2.0 (2026-11-27) → "✖ ในบอร์ดติดตั้งเฟิร์มแวร์ของ Xmini-C3 อยู่ แต่บอร์ดนี้ไม่ใช่ Xmini-C3 —
ไม่พบ codec ES8311 / จอ OLED ที่ SDA 3 / SCL 4" แต่บรรทัดถัดมา "✔ ชิปบนบอร์ดตรงกับ Xmini-C3" และ "ขั้นที่ไม่สำเร็จ: สแกน I2C: บอร์ดไม่ตอบ
(ชุดคำสั่ง 1/25)" · .exe สแกนบอร์ดเดียวกันได้ปกติ
- **สาเหตุ:** I2C แบบ bit-bang ส่งคำสั่ง ~25–30 ข้อในการเขียนครั้งเดียวแล้วอ่านคำตอบทีหลัง (`EspLoader.batch`) — บน PC ไดรเวอร์อ่านพอร์ตรอไว้ตลอด
  แต่ USB host API ของ Android ขอข้อมูลจากบอร์ดเฉพาะตอน `read()` และ USB ของชิป ESP32 (USB-Serial-JTAG) เก็บคำตอบที่ยังไม่มีใครมารับได้ 1 ก้อน
  ROM ทิ้งที่เหลือ → ได้คำตอบข้อแรกข้อเดียว · **การแฟลช S3 / C3 ผ่านมือถือใน 2.2.0 ก็ติด** — การตรวจชิปก่อนลบใช้ชุดคำสั่งเดียวกัน
  (หยุดที่ "บอร์ดไม่ตอบ (ชุดคำสั่ง 1/25)" ก่อนลบ บอร์ดไม่เสียหาย · P4 ไม่กระทบ — ยังไม่ถามชิป I2C ของ P4)
- **แก้:** `SerialPort.keepsReplies` — พอร์ต USB ของแอป (`UsbCdcPort`, CH340 / CP210x) = false → `batch()` ส่งทีละคำสั่งแล้วรอคำตอบ
  (แบบเดียวกับคำสั่งอื่นทั้งหมดที่ใช้บนมือถือได้อยู่แล้ว) · รายงาน: สแกน I2C ไม่จบ (`i2cFailed`) → ไม่ตัดสินว่า "ไม่ใช่" / "ตรงกับ"
  แต่ขึ้น "⚠ สแกนชิปบนสาย I2C ไม่จบ … สแกนอีกครั้ง" (แก้ `BoardScan.cs` ของ .exe ด้วย — รายงานขัดกันแบบเดียวกันถ้าบอร์ดหยุดตอบกลางทาง)
- **ทดสอบ:** `FakeRom.androidUsb` จำลอง USB ของมือถือ (คำตอบหลังข้อแรกของการเขียนครั้งเดียวหาย) — วิธีเดิมได้ "ชุดคำสั่ง 1/25" ตรงกับของผู้ใช้,
  วิธีใหม่พบชิปครบ + แฟลช ES3C28P / Waveshare 1.54 / Xmini-C3 ได้ · unit tests 103 ผ่าน, .exe 47 ผ่าน · **บอร์ดจริงของผู้ใช้ ส่งทีละคำสั่ง**
  (`REAL_SCAN_ONE_BY_ONE=1` + bridge): Xmini-C3 (COM6) ✔ ES8311 + OLED 3/4 ใน 24 วิ · ES3C28P (COM3) ✔ ES8311 + ทัช 16/15 ใน 80 วิ
  · `tools/serial_tcp_bridge.py` ส่งคำตอบต่อทันที (เดิมรอ timeout 10 ms ทุกครั้ง)
- **ยังไม่ได้ลอง:** บนมือถือจริง (รอผู้ใช้ลอง 2.2.1)

### แอป Android ทำได้เหมือน ESP32-AI-Flasher.exe (T239, .apk 2.2.0 / แอปใหญ่ 2.2.3)

ผู้ใช้ถาม (2026-11-26) "เวอร์ชั่น Android มีปุ่มแสกนบอร์ดมั้ย" → ไม่มี → "ตรวจสอบอย่างอื่นด้วย เพิ่มให้เหมือนเวอร์ชั่น exe" · เทียบแล้ว .apk ขาด 5 อย่าง — เพิ่มครบ
(กติกาและข้อความเดียวกับ `tools/pc_flasher/Shared/BoardScan.cs` / `EspFlash.cs`):
1. **🔍 สแกนบอร์ด** (แท็บแฟลช ใต้ช่องรุ่นบอร์ด): ช่องชื่อรุ่น / ลิงก์ร้าน + ปุ่ม → อ่านอย่างเดียว (log บูตเฟิร์มแวร์เดิม 8 วิ → โหมด ROM: ชิป, revision, MAC, eFuse,
   flash จริง (JEDEC), PSRAM, ล็อก Secure Boot / Flash Encryption, ขาที่มีตัวต้านทาน, ชิปบนสาย I2C → รีสตาร์ตกลับ) → การ์ดผล ✔ / ⚠ / ✖ (เขียว / ส้ม / แดง)
   + **📤 ส่งรายงาน** (LINE / อีเมล — ข้อความ) / 📋 คัดลอก / 📄 ดูทั้งหมด · บันทึก `ดาวน์โหลด/ESP32-AI-Flasher/board-scan-*.txt` (Android 10+ ผ่าน MediaStore
   ไม่ต้องขอสิทธิ์; BOM + CRLF ให้ Notepad อ่านไทยได้) · แถบบน "กำลังสแกนบอร์ด…" · ราว 1–2 นาที (ES3C28P 106 วิ, P4 10 วิ) · `BoardScan.kt`
2. **ถามชิปบนบอร์ดก่อนลบ** (`FlashJob`): ชิปของรุ่นนั้นบนขา I2C ของมัน (`BoardScanner.SIGNATURES`: ES3C28P ES8311 16/15 · ES3C35P ES8311 38/39 ·
   JC3248W535 ทัช 0x3B 4/8 · Waveshare 1.54 ES7210 42/41 · Watcher TCA9555 / ES8311 47/48 · XH-S3E-AI OLED 41/42 · Xmini-C3 3/4 หรือ 0/1) ไม่ตอบ = หยุดก่อนลบ ·
   "อัตโนมัติ": ขา pull-up ชี้ ชิปตัดสิน → **Waveshare 1.54 / XH-S3E-AI (ขาซ้ำกัน) และ SenseCAP Watcher ไม่ต้องเลือกรุ่นเองแล้ว** (เดิม .apk ขึ้น
   "เลือกรุ่นของบอร์ดเอง" และไม่ตรวจ Watcher เลย) · pull-up เดาผิดแต่ชิปตรงอีกรุ่น = เปลี่ยนไปรุ่นนั้น
3. **กันแฟลชเกินขนาด flash จริง** (JEDEC ก่อนเขียน): บอร์ด 8 MB + ไฟล์ 9 MB = หยุด (เดิมเขียนวนทับต้นชิป "สำเร็จ" แต่ไม่บูต)
4. **ESP32 รุ่นแรก / S2** รู้จากค่า magic (เดิม "อ่านชนิดชิปไม่ได้" แล้วใช้รุ่นที่เลือกแทน)
5. **บอร์ดที่ใช้ชิปแปลง USB-serial** (`UsbSerial.kt`, ไม่มีไลบรารี): CDC-ACM ทุกยี่ห้อ (CH342 / CH343 / CH9102 — เช่น SenseCAP Watcher), CH340 / CH341
   (คำสั่ง vendor ตามที่ไดรเวอร์ Linux ch341 อธิบาย: 115200 = 0xCC03 + bit 7 ส่งทันที, LCR 0xC3, DTR / RTS = บิต 5 / 6 กลับขั้ว), CP210x (Silicon Labs AN571:
   IFC_ENABLE, SET_BAUDRATE, SET_LINE_CTL 0x0800, SET_MHS พร้อม mask) · `EspLoader.connect` สลับ reset แบบ USB ในตัว / แบบคลาสสิก (DTR→GPIO0, RTS→EN) ทุกครั้งที่ไม่ติด
   · `device_filter.xml` + 1A86 / 10C4 · หน้าแฟลช "✔ พบพอร์ต USB-serial 1A86:7523 CH340 — บอร์ดที่ใช้ชิปแปลง" · console เชื่อมต่อเองเฉพาะ USB ในตัว (303A)
   เหมือน .exe — ชิปแปลงกด "เชื่อมต่อ" เอง · FTDI ยังไม่รองรับ
- ❔ วิธีใช้ เขียนใหม่: รุ่นที่รองรับครบ 8 รุ่น (เดิมเขียนไว้ 4) + ขั้นสแกนบอร์ด · สิทธิ์ของ .apk เท่าเดิม (INTERNET, ACCESS_NETWORK_STATE, REQUEST_INSTALL_PACKAGES)
- **ทดสอบ:** unit tests 100 ผ่าน — ใหม่ `ScanTest` 15 ข้อ (เคสเดียวกับ `ScanTests.cs`), `FlashJobTest` +3 (JC3248W535 ไม่ได้เฟิร์มแวร์ ES3C35P, หยุดที่ขนาด flash จริง,
  ESP32 รุ่นแรก) · `FakeRom` จำลองชิป I2C ระดับบิต + JEDEC + eFuse · **บนบอร์ดจริงจาก PC** ด้วย `tools/serial_tcp_bridge.py` (พอร์ต COM → TCP) + `RealScanTest`
  (`REAL_SCAN_BRIDGE=127.0.0.1:5599`, ทางเลือก `REAL_FLASH_APP` + `REAL_FLASH_BOARD`):
  - ES3C28P (COM3): สแกน 106 วิ — ✔ ชิปตรง ES3C28P, flash 16 MB Zbit, PSRAM 8 MB Octal 3.3V, I2C 16/15: 0x18 + 0x38, log บูตครบ ·
    **อัปเดต 4.9.21 ผ่านโค้ดแฟลชของแอป** แบบ "อัตโนมัติ" (pull-up → ES3C28P → ✔ ES8311 → JEDEC 16 MB) 5.17 MB 92 วิ บูตกลับ การตั้งค่าครบ
  - P4 (COM5): สแกน 10 วิ — ESP32-P4 rev v3.2, flash 16 MB Boya
- **ยังไม่ได้ลอง:** บนมือถือจริง (ไม่มีมือถือต่อ adb ตอนทำ) และชิป CH340 / CP210x / CH342 จริง (เขียนตามเอกสารชิป) · Waveshare 1.54 ไม่ได้เสียบอยู่ตอนทดสอบ → ผู้ใช้ลองแล้ว: สแกน / แฟลช S3 / C3 ติด แก้ใน T240

### ตรวจการ์ด SD + ปุ่มฟอร์แมต (T237, .exe 2.2.9 / .apk 2.1.8)

แท็บเครื่องมือ → 💾 ไฟล์ SD มีการ์ดสถานะด้านบน (ถามบอร์ดด้วย `sdinfo` ทุกครั้งที่เปิด หรือกด 🔍 ตรวจการ์ด):
- **✔ ใช้งานได้ — ไม่ต้องฟอร์แมต** (FAT32 • ขนาด • cluster • ที่ว่าง • 4-bit/1-bit)
- **⚠ ต้องฟอร์แมต** — การ์ดเป็น exFAT (การ์ด 64 GB ขึ้นไปจากโรงงาน) / NTFS / ยังไม่ได้ฟอร์แมต: บอร์ดอ่านได้เฉพาะ FAT (FatFs ไม่มี exFAT)
- **⚠ cluster เล็กเกินไป** — FAT32 บนการ์ด ≥ 32 GB ที่ cluster < 16 KB (ใช้ได้แต่ช้า)
- **✖ การ์ดมีปัญหา** (อ่าน/เขียนไม่ได้) · **ไม่พบการ์ด** (ใส่แล้วรีบูต — บอร์ดตรวจการ์ดตอนเปิดเครื่อง)
- เฟิร์มแวร์ก่อน T237 ไม่ตอบ `sdinfo` ใน 4 วิ → "อัปเดตเฟิร์มแวร์"

🧹 **ฟอร์แมต** (กดได้เมื่อมีการ์ดตอบ): ยืนยันก่อน (ลบทุกอย่างในการ์ด — ความจำ เพลง รายการวิทยุ log · Wi-Fi / API key ยังอยู่) → ส่ง
`sdformat confirm` → บอร์ดรีสตาร์ทแล้วฟอร์แมตตอนบูตเป็น FAT32 cluster 32 KB → แอปถาม `sdinfo` ทุก 3 วิ (สูงสุด 4 นาที) จนบอร์ดใหม่ตอบพร้อม
`formatted {ok, ms}` แล้วแสดง "✔ ฟอร์แมตเสร็จแล้ว (N วินาที)" · ทำงานกับการ์ดที่บอร์ดอ่านไม่ได้ด้วย (ฝั่งเฟิร์มแวร์: [[07-Troubleshooting-Log#T237 การ์ด SD 128 GB (exFAT) บอร์ดมองไม่เห็น + Flasher ตรวจการ์ด / ปุ่มฟอร์แมต]])
· โค้ด: `tools/pc_flasher/Shared/SdCheck.cs` + `Tools.cs` / `esp32/.../SdCheck.kt` + `ToolsPage.kt` (กติกาเดียวกัน, tests `SdCheckTests` / `SdCheckTest`)

### เขียนทีละ 1 MB — "ติดตั้งใหม่ทั้งหมด" ไม่ดูเหมือนค้าง (T234, .exe 2.2.7 / .apk 2.1.7 / Studio)

ROM ของชิปลบพื้นที่ทั้งหมดที่ `FLASH_DEFL_BEGIN` บอกก่อนตอบ: ไฟล์ factory ของ P4 15.8 MB = แถบนิ่ง 0 % 34 วิ (ไม่มีข้อความ) แล้ว MD5 ทั้งก้อนนิ่ง 100 % อีก 20 วิ — ผู้ใช้คิดว่าค้าง
(วัดบน P4 จริง: ทั้งหมด 175 วิ สำเร็จ) · .exe 2.2.7: `Loader.WriteFlash` แบ่งเป็นชิ้นละ 1 MB (ลบ ~2 วิ + เขียน + MD5) แถบขยับตั้งแต่วินาทีแรก
และสถานะบอก "กำลังลบ + เขียน … ราว N นาที — ห้ามถอดสาย" · เร็วขึ้นด้วย (app P4 6.4 MB: 66 → 46 วิ)
· .apk 2.1.7 (`EspLoader.writeFlash` → `writePiece`, `EspLoader.WRITE_CHUNK`) และ Studio (`esp_flash.Loader.write_flash` → `_write_piece`, `WRITE_CHUNK`) ทำแบบเดียวกัน
  + ข้อความเดียวกัน · tests ใหม่ `bigImagesGoOutInPieces` (Kotlin) / `test_big_images_go_out_in_pieces` (Python) · Studio ลองบน P4 จริง (app1 ที่ไม่ได้รัน: แถบเริ่มขยับวินาทีที่ 3, 6.4 MB 63 วิ, MD5 ผ่าน)
  · .apk ยังไม่ได้ลองกับมือถือจริง

### สแกนผ่านชิปแปลง USB-serial (T235, .exe 2.2.8)

บอร์ดที่ต่อ USB ผ่าน CH342 / CH340 / CP210x (เช่น SenseCAP Watcher) คุย ROM ที่ 115200 จริง — สแกน I2C คู่ละ ~1.5 วิ (USB ในตัว ~130 ms) ·
`BoardScanner.Pairs` ลองคู่ขาของบอร์ดที่รองรับ (`Signatures` ของชิปนั้น) ก่อนไล่ทุกคู่ — ไม่งั้น 30 วิหมดก่อนถึงคู่ของบอร์ด (Watcher 47/48: ลองได้ 19/90 คู่)
· การแฟลชบนบอร์ดแบบนี้ก็ช้ากว่า (ยังไม่ได้เพิ่ม CHANGE_BAUDRATE)

### แอปอัปเดตตัวเอง (T097)

Jarvis → ตั้งค่า → **อัปเดตแอป** (การ์ดเปิดเองเมื่อพบเวอร์ชันใหม่) · ตรวจเองวันละครั้งตอนเปิดแอป → แจ้งเตือน "มีแอปเวอร์ชันใหม่"
1. `releases/latest` ของ GitHub → ไฟล์ `PersonalAIBot-Mobile.json` ที่ `build_mobile_apk.py` สร้าง + `publish_release.py` แนบ
   (`versionName`, `versionCode`, `sha256`, `size`, `signerSha256` = SHA-256 ของใบรับรองที่เซ็น จาก `apksigner`) — tag ของ release เป็นเลขเฟิร์มแวร์ จึงอ่านเวอร์ชันแอปจากไฟล์นี้
2. เทียบ `versionCode` กับที่ติดตั้ง และ**กุญแจเซ็นก่อนดาวน์โหลด**: เซ็นจาก PC คนละเครื่อง = บอกให้ถอนแอปก่อน (ไม่โหลด ~215 MB เปล่าๆ)
3. ขอสิทธิ์ "ติดตั้งแอปที่ไม่รู้จัก" ก่อนดาวน์โหลด → สตรีมลง `cache/app-update/` พร้อมคำนวณ sha256 + เทียบขนาด (ยกเลิกได้)
4. `PackageInstaller` session → Android ถามยืนยัน (`AppUpdateReceiver` เปิดหน้ายืนยัน / รายงานผล) · ไฟล์ในแคชลบหลังติดตั้งและตอนเปิดแอป
- release ก่อน v4.4.2 ไม่มีไฟล์ json → การ์ดบอก "ยังไม่มีข้อมูลเวอร์ชันแอป" · โค้ด: `ui/AppUpdate.kt` (ตัดสินใจ, test `AppUpdateLogicTest`),
  `update/AppSelfUpdate.kt` (ดาวน์โหลด/ติดตั้ง), `AppUpdateSection` ใน `SettingsDialog.kt` · log tag `AppUpdate`
- ตรวจบนมือถือแล้ว (SM-S908E): ก่อน v4.4.2 → `latest v4.4.1: no PersonalAIBot-Mobile.json` · หลังออก v4.4.2 →
  `latest v4.4.2: app 2.1.2 (6), installed 2.1.1 (5) -> Available(…, sameSigner=true)` + แจ้งเตือนช่อง `app_update` ขึ้น
  (กุญแจที่แอปคำนวณ = `signerSha256` จาก apksigner) · **ขั้นดาวน์โหลด + ติดตั้งยังไม่ได้ลอง** (ต้องกดยืนยันบนมือถือ)

### บอร์ดที่รันเฟิร์มแวร์อื่น: "บอร์ดไม่รับคำสั่ง" แทนวนต่อ/หลุด (T207, Flasher 2.1.2)

เฟิร์มแวร์อื่น (เช่น XiaoZhi) ไม่อ่าน console ทาง USB → คำสั่งแรกของแอป (`config` / `options` / `diag`) เขียนไม่ออก
(USB ยังต่ออยู่) — เดิมถือว่า "การเชื่อมต่อหลุด" → ปิด → ต่อใหม่ → ส่งอีก → หลุดอีก วนไม่จบ ·
ตอนนี้ `UsbCdcPort.write()` แยก `BoardNotReadingException` (ยังอยู่บน USB) ออกจากสายหลุดจริง → `MainActivity.notReading`:
ค้างการเชื่อมต่อ (log ยังขึ้น), แถบบนขึ้น "● เชื่อมต่อแล้ว · บอร์ดไม่รับคำสั่ง", แจ้งครั้งเดียวให้ไปแท็บแฟลช, ไม่ส่งคำสั่งอีก ·
ลองคำสั่งใหม่ทุก 30 วิ / ได้ reply ที่มี tag = กลับเป็นปกติ · แฟลชกลับ: แท็บแฟลช (ถ้าไม่ผ่าน กด BOOT ค้าง แตะ RESET ปล่อย BOOT ก่อน)
· Windows Flasher (`Link.NotReading`) และ Studio (`SerialLink.not_reading`, เพิ่ม `write_timeout = 2` — เดิมไม่มี: เขียนถึงบอร์ด XiaoZhi
แล้ว Studio ค้างถาวร) แก้แบบเดียวกัน · ทดสอบ Studio link กับบอร์ด XiaoZhi จริง: ค้าง 2 วิครั้งเดียว ไม่หลุด log ยังมา; P4 เฟิร์มแวร์เรา ปกติ

**T227 (exe 2.2.2) — ของ Windows Flasher ไม่เคยทำงาน:** usbser.sys รายงานการเขียนที่บอร์ดไม่รับเป็น `IOException` "semaphore timeout"
(HRESULT `0x80070079`) ไม่ใช่ `TimeoutException` → ยังวนต่อ-หลุด และ `Send` เขียนบน UI thread → หน้าต่างค้าง 2 วิต่อคำสั่ง ·
ตอนนี้ `BoardConsole.IsWriteTimeout()` (121 / 1460) = ไม่อ่าน, `Link` เขียนผ่านคิวบน thread `board-link-out` (`SendNow` สำหรับอัปโหลดเพลง) ·
รายงานสแกนบอก "ℹ เฟิร์มแวร์ในบอร์ด: xiaozhi 2.0.5 · บอร์ด waveshare-s3-lcd-1.54" จาก log บูต (wiki 07 T227)

**T228 (exe 2.2.3) — สแกน I2C:** สายที่ใช้ได้ = SDA และ SCL อ่านได้ 1 หลัง recover (เดิมใช้ "ไม่มีใครตอบ 0x7E" ซึ่งชิปบน Waveshare 1.54 ตอบ → ทั้งสายถูกข้าม)
ใช้ทั้งตอนสแกนและตรวจก่อนแฟลช · ที่อยู่ต้องตอบ 3 ครั้งติด · `BoardScanner.KnownBoards` ตั้งชื่อบอร์ดที่รู้จักแต่ยังไม่รองรับจากชิปบน I2C ของมัน
(เพิ่มบอร์ดใหม่ที่ผู้ใช้ส่งรายงานมา = เพิ่มแถวที่นี่) · ผลสรุปแสดงชิปที่เจอเป็นคำ (wiki 07 T228)

**T229 (exe 2.2.4):** รอบสองลองคู่ขาที่ไม่มี pull-up บนบอร์ด (`-`) ด้วย pull-up อ่อนในชิป → สายแบบนี้ขึ้น "(ไม่มี pull-up บนบอร์ด — ใช้ pull-up ในชิป)" ·
เวลาต่อรอบ `BoardScanner.Budget` = คู่ขา × 250 ms (30–150 วิ) · แจ้งความคืบหน้าทุก 60 คู่ (wiki 07 T229)

**T233 (exe 2.2.6, apk 2.1.6):** บอร์ดใหม่ **SenseCAP Watcher** (`watcher`, ไฟล์ `-watcher`) — ลายเซ็น **TCA9555 0x21 หรือ ES8311 0x18 ที่ SDA 47 / SCL 48**
(expander ตอบเสมอ แม้รางไฟ codec ยังปิดตอนเสียบเข้าโหมดแฟลชตรงๆ) · สแกนเพิ่มที่อยู่ 0x21 / 0x53 ในรายการถามก่อน (เดิม 47/48 ที่มีแค่ 0x21 ตอบถูกข้ามทั้งคู่) ·
ชื่อชิป: 0x14 = GT911 / **ES7243E**, 0x21 = **TCA9555** / PCA9555, 0x53 = **ทัช SPD2010** / EEPROM · ไม่มีคู่ขา pull-up ของตัวเอง (knob 41/42 + ทัช 38/39
คล้าย XH-S3E-AI / Waveshare 1.54 / ES3C35P) → Windows: ถ้าเดาจาก pull-up อย่างเดียวแล้วชิปบนบอร์ดไม่ตรง แต่ตรงกับอีกรุ่น **เปลี่ยนไปรุ่นที่ชิปบอก** (เดิม: หยุดแล้วให้เลือกเอง)
· .apk: ไม่เดา Watcher เลย ผู้ใช้เลือกเอง แล้วข้ามการตรวจ pull-up (เพราะจะขัดกับบอร์ดอื่นเสมอ) — **T239: .apk ถามชิปบนบอร์ดเหมือน .exe แล้ว** · tests: C# 35 ผ่าน, Kotlin 76 ผ่าน · **ยังไม่ได้สแกนบอร์ดจริง** (wiki 28)

**T230 (exe 2.2.5, apk 2.1.5):** บอร์ดใหม่ **Waveshare 1.54** (`ws154`, ไฟล์ `-ws154`) — ลายเซ็น ES7210 0x40 ที่ SDA 42 / SCL 41 (สแกนบอร์ด: "✔ ชิปบนบอร์ดตรงกับ
Waveshare 1.54 — แฟลชรุ่นนี้ได้"; ไม่อยู่ในรายการ "บอร์ดที่ยังไม่รองรับ" แล้ว) · pull-up 41/42 ซ้ำกับ XH-S3E-AI: Windows ให้ชิปบนบอร์ดตัดสิน, .apk / Studio ขึ้น
"ขา I2C ของบอร์ดตรงกับ XH-S3E-AI / Waveshare 1.54 — เลือกรุ่นของบอร์ดเอง" และไม่ยอมแฟลชรุ่นอื่นนอกจากสองรุ่นนี้ (wiki 27) ·
แถบ "ความสว่างจอ" เริ่มที่ **0** (ไฟหลังจอดับ — เฟิร์มแวร์ 4.9.16 ขึ้นไปรับ 0; ผู้ใช้ขอเพื่อดูดำสนิท)

### แอปเล็ก 2.6.0: แท็บ "🎵 เพลง BT" — บอร์ด S31 สั่งเปิดเพลง YouTube ผ่าน Bluetooth (T277)

ผู้ใช้ขอ (2026-12-12): ให้แอปนี้เป็นตัวกลางให้บอร์ด S31 (โหมดรับเสียง "ESP32-AI DAC") สั่งเปิดเพลงจาก YouTube ทาง Bluetooth
- แท็บนำทางกลับมาในแอปเล็กเป็น **"🎵 เพลง BT"** (ข้อความแทนที่ใน `flasher/src/main/res/values/flasher.xml`): ปุ่ม "เริ่มลิงก์ Bluetooth กับบอร์ด",
  สิทธิ์ อุปกรณ์ที่อยู่ใกล้เคียง / แจ้งเตือน / แสดงทับแอปอื่น / แบตเตอรี่, ทดสอบ "🎵 เปิดเพลงด้วย YouTube Music" — ไม่มี GPS, Wi-Fi link, Maps
- manifest ของแอปเล็กเลิกลบ `NavService` (type `connectedDevice` อย่างเดียว), FOREGROUND_SERVICE, POST_NOTIFICATIONS, SYSTEM_ALERT_WINDOW,
  REQUEST_IGNORE_BATTERY_OPTIMIZATIONS, `<queries>` · ยังลบสิทธิ์ตำแหน่งทุกตัว · `NavService` ในแอปเล็ก = `BtBoardLink` อย่างเดียว
- เวอร์ชัน: flasher 2.6.0 (code 28), แอปใหญ่ 2.2.13 (code 20) · รายละเอียด protocol: [[18-Phone-Link-Navigation-Plan]] (T277)

### แอปเล็ก ESP32-AI Flasher + แฟลชได้ครบ 4 รุ่น (T195)

**ESP32-AI Flasher** (`tools/mobile_app/flasher`, ~0.8 MB) = หน้าบอร์ดของโมดูล `:esp32` เป็นแอปแยก สำหรับคนที่ไม่อยากลงแอปใหญ่ ~200 MB:
แท็บ บอร์ด (สถานะ + แชท) / Log / ตั้งค่า / แฟลช — **ไม่มี** Jarvis, แท็บนำทาง, GPS, NavService, phone link (`R.bool.esp32_lite` = true
→ `MainActivity.lite`) · สิทธิ์แค่ INTERNET + ACCESS_NETWORK_STATE (manifest ลบสิทธิ์ตำแหน่ง / overlay / foreground service ของ library ด้วย
`tools:node="remove"`) · applicationId `io.github.skyliner2008.pabflasher` เดิม (เวอร์ชัน 2.0.0 / code 10, `flasherVersion*` ใน gradle.properties)
แต่ Flasher 1.0.1 เดิมเซ็นด้วยกุญแจอื่น → ถอนแอปเดิมครั้งเดียว · build: `python tools/build_flasher_apk.py` → `dist/ESP32-AI-Flasher.apk`
(`publish_release.py` แนบทุก release) · ไม่เปิด R8 (โค้ดเหมือน library ที่ test แล้วทุกบรรทัด)

**แก้หน้าแฟลชให้รองรับบอร์ด mini (ทั้งแอปใหญ่และแอปเล็ก):** เดิม `Chip` มีแค่ S3 / P4 และข้อความหน้าแฟลชเขียนแต่ "ESP32-S3 / ESP32-P4"
(ผู้ใช้เสียบบอร์ด mini แล้วเห็นแต่ P4) — ที่อันตรายกว่า: XH-S3E-AI เป็น ESP32-S3 เหมือน ES3C28P แอปจะดาวน์โหลด `-factory.bin` ของ ES3C28P
ไปแฟลชลง XH-S3E-AI · Xmini-C3 (chip 5) ถูกปฏิเสธ
- `Chip` = **รุ่นบอร์ด** 4 ตัว (ชื่อเดิมเพื่อไม่ต้องแก้ทั้งโปรเจกต์): `S3` ES3C28P, `P4`, `XH_S3E_AI`, `XMINI_C3` + `configName` (`config` "chip") + `assetSuffix`
- เลือกรุ่น = ชิปจาก ROM + รุ่นที่เฟิร์มแวร์บอก (`config`) หรือที่ผู้ใช้เลือกในช่อง **"รุ่นบอร์ด"** (ใหม่ในหน้าแฟลช: อัตโนมัติ / 4 รุ่น)
  · ROM บอก S3 แต่ไม่รู้รุ่น → **ไม่เดา** ("ชิป ESP32-S3 มี 2 รุ่น … เลือกรุ่นบอร์ด") · เลือกรุ่นไม่ตรงกับที่เฟิร์มแวร์บอก / ชิปไม่ตรง → หยุดก่อนลบ
- ESP32-C3 ROM รุ่นแรกไม่ส่ง chip id ใน GET_SECURITY_INFO → อ่าน `CHIP_DETECT_MAGIC_REG` (0x40001000) แบบ esptool
- **อัปเดตต้องพอดีตารางพาร์ติชันในบอร์ด:** อ่าน MD5 ของ entry app0 (0x8040, 32 ไบต์) เทียบกับ 5 / 6 / 6.25 MB — P4 ที่ยังเป็น v4.9.3 มี app0 6 MB
  แต่ `-app-p4.bin` v4.9.4 ใหญ่ 6.30 MB (T193 ขยายพาร์ติชัน) → เดิมแอปเขียนทับเกินพื้นที่ (ไม่บูต) · ตอนนี้บอก "ใช้ ติดตั้งใหม่ทั้งหมด ครั้งเดียว"
  · บอร์ดเปล่า (ไม่มีตาราง) อัปเดตไม่ได้ ต้อง factory · `Chip.P4.appSize` = 0x640000
- กุญแจ OTA แยกต่อบอร์ด: `OTA_PUBKEY_PEM_XH` / `_C3` (จาก `firmware-s3-mini/`, `firmware-c3-mini/`)
- unit tests 70 (เพิ่ม: S3 สองรุ่น, รุ่นผิดชิป, C3 ROM เก่า, ตารางพาร์ติชันเก่า / บอร์ดเปล่า, ไฟล์ release ครบ 4 รุ่น) + ไฟล์ release v4.9.4 จริงทั้ง 4 บอร์ด
  (`REAL_RELEASE_DIR`, `_P4`, `_XH`, `_C3`: entry app0 ในไฟล์ factory ตรงกับที่แอปเทียบ)
- หน้าตั้งค่า: คีย์ `set` ทุกตัวที่แอปส่ง มีในเฟิร์มแวร์ทั้ง 4 บอร์ด (ตั้งค่าได้ทุกรุ่น)

**แท็บ 🧰 เครื่องมือ (T200, ทั้ง ESP32-AI-Flasher.exe และ .apk — ผู้ใช้ขอ):** 3 หมวด
  - **📺 หน้าจอ:** `screenshot` (RGB565 big endian + `\nEND\n`) แสดงภาพจอบอร์ด · แตะ/คลิก = `ui tap`, ลาก = `ui drag`, แตะค้าง/คลิกขวา = `ui long`
    · ปุ่ม 🏠 ↩ ☰ (`ui home|back|open menu`) · อัปเดตเองทุก 2 วิ · บันทึก PNG
  - **📻 วิทยุ / MP3:** ความดัง (`set volume`), รายการสถานี (`radiolist` → RADIOLIST) ▶ `radio N` ■ `radio stop` · เพลงในการ์ด SD
    (`musiclist` → MUSICLIST) ▶ `music N` ⏯ `music pause|resume` ⏭ `music next` 🗑 `musicdel N`
  - **แก้รายการวิทยุ + เพิ่มเพลง MP3 (T201, ผู้ใช้ขอ):** ✚ เพิ่ม / ✎ แก้ (ฟอร์มชื่อ + URL + แนว ตรวจกติกาเดียวกับ Studio) / 🗑 ลบ / ▲▼ เลื่อน / ↺ ค่าเริ่มต้น
    (`radioadd|radioedit|radiodel|radiomove|radioreset`) · ✚ ในหัว MP3 = เลือกเพลงหลายไฟล์ (.mp3 / .aac) ส่งลง `/sdcard/music` แบบ `musicput` / `musicdata`
    (base64 1 KB, window, go-back-N) / `musicend` sha256 พร้อมแถบคืบหน้า + ยกเลิก — `BoardMedia.cs` / `BoardMedia.kt` (+ tests: เส้นทางที่ส่งหาย) ·
    แก้บั๊ก: ACK ของบรรทัดที่ส่งซ้ำมาก่อน OK แล้วถูกนับเป็นคำตอบของ musicend (แก้ใน `music_upload.py` ของ Studio ด้วย) ·
    ลองจริง: ส่งเพลง 300 KB ลง ES3C28P 2.0 วิ (~150 KB/s) sha256 ตรง แล้วลบ · apk ยังไม่ได้ลองบนมือถือ
  - **💾 ไฟล์ SD:** `sdlist <path>` (SDLIST) เปิดโฟลเดอร์ / ขึ้น · ดาวน์โหลด `sdget` (SDGETFILE / SDGETDATA base64 / SDGETEND + sha256 ตรวจ;
    บรรทัดเหล่านี้ไม่ลง log) · ลบ `sddel` · โฟลเดอร์ใหม่ `sdmkdir` — บอร์ด mini ไม่มีการ์ด SD
  - Link ของทั้งสองแอปเก็บ byte ของ SCREENSHOT ไว้ส่งให้แท็บนี้ (เดิมข้ามทิ้ง) · ลองจริงบน exe + ES3C28P: ภาพจอ, 40 สถานี, รายการเพลง,
    เปิด /sdcard/agent และดาวน์โหลด radio_stations.json สำเร็จ (sha256 ตรง) · apk build + unit tests 72 ผ่าน **ยังไม่ได้ลองบนมือถือ**

- **อัปเดตแอปตัวเองจาก GitHub (T202, ESP32-AI Flasher .exe 2.1.0 + .apk 2.1.0):** แท็บแฟลช → การ์ด "แอป" (เปิดแอปแล้วตรวจเงียบๆ 1 ครั้ง ขึ้นแดงเมื่อมีใหม่)
  · release แนบ `ESP32-AI-Flasher.json` (`tools/flasher_manifest.py`: build_flasher_exe / build_flasher_apk เขียนส่วนของตัวเอง — เวอร์ชัน, sha256, size,
  signer ของ APK; publish_release แนบเฉพาะส่วนที่ sha256 ตรงกับไฟล์ที่แนบ) · **exe:** ดาวน์โหลด → ตรวจ sha256 → เปลี่ยนชื่อตัวที่รันอยู่เป็น `.old`
  (Windows ยอมให้เปลี่ยนชื่อ .exe ที่กำลังรัน) → วางตัวใหม่ → เปิดตัวใหม่ → ปิดตัวเก่า (ลบ `.old` ตอนเปิดครั้งถัดไป) · **apk:** เทียบ versionCode,
  ถ้า signer ต่างบอกให้ถอนก่อน, ขอสิทธิ์ติดตั้งแอปครั้งแรก, ดาวน์โหลด + sha256 → PackageInstaller (Android ถามผู้ใช้ทุกครั้ง, `FlasherUpdateReceiver`)
  — เฉพาะแอปเล็ก (แอปใหญ่มีตัวอัปเดตของมันเอง T097) · release v4.9.6 ยังไม่มี json → ขึ้น "ยังไม่มีข้อมูลเวอร์ชันแอป" · **ลองจริงบน release v4.9.7:** exe ตัวทดสอบ v2.0.9 เห็น v2.1.0 (การ์ดแดง) → อัปเดต → ไฟล์
  กลายเป็น v2.1.0 sha256 ตรงกับ release, `.old` ถูกลบ, เปิดใหม่แล้วต่อบอร์ดเอง · apk ยังไม่ได้ลองบนมือถือ

**🔍 สแกนบอร์ด ESP32 ทุกรุ่นเป็นไฟล์รายงาน (T220, ESP32-AI-Flasher.exe 2.2.0 — .apk 2.2.0 มีแล้ว T239):** แท็บแฟลช → ปุ่ม "🔍 สแกนบอร์ด" (บอร์ด CH340 / CP2102
ให้เลือกพอร์ต COM ด้านบนก่อน) · ไม่เขียนอะไรลง flash: รีสตาร์ตเก็บ log ตอนบูตของเฟิร์มแวร์เดิม → โหมด ROM อ่านชิป / revision / MAC / flash จริง (JEDEC) /
PSRAM ในตัวชิป / ล็อก Secure Boot-Flash Encryption / ขาที่มีตัวต้านทานบนบอร์ด + ชิปบนสาย I2C พร้อมชื่อที่น่าจะเป็น (S3, C3 — bit-bang จาก ROM
ดึงลงอย่างเดียว, `Loader.Batch`) → รีสตาร์ตกลับ · ช่องชื่อรุ่น / ลิงก์ร้านเหนือปุ่ม ติดไปในรายงาน · ผล ✔/✖/⚠ + ไฟล์
`Documents\ESP32-AI-Flasher\board-scans\board-scan-*.txt` ให้ลูกค้าส่งมา (`tools/pc_flasher/Shared/BoardScan.cs`, wiki 07 T220)
- **กันแฟลชเกินขนาด flash จริง** (exe): บอร์ด 8 MB + ไฟล์ factory 16 MB → หยุดก่อนลบ (เดิมเขียนวนทับต้นชิปแล้ว "สำเร็จ" แต่ไม่บูต)
- **ไม่แฟลชลงบอร์ดผิดรุ่น** (exe, S3 / C3): ก่อนลบถามชิปของรุ่นนั้นบนขา I2C ของมัน (ES3C28P: ES8311 ที่ 16/15 · ES3C35P: ES8311 ที่ 38/39 · XH-S3E-AI: OLED ที่
  41/42 · Xmini-C3: 3/4 หรือ 0/1) ไม่ตอบ = หยุด — ใช้กับรุ่นที่เลือก, โหมดอัตโนมัติ และรุ่นที่เฟิร์มแวร์เดิมบอก (เคสจริง: JC3248W535 / AXS15231B ได้เฟิร์มแวร์
  ES3C35P แล้วจอเป็นจุดสี — wiki 07 T220) · รายงานสแกนวินิจฉัย "ติดตั้งเฟิร์มแวร์ของ X แต่บอร์ดไม่ใช่ X" จาก banner + บรรทัด NOT found ใน log บูต
- ESP32 รุ่นแรก / S2 ถูกรู้จักจาก magic (เดิม = "ไม่รู้ชิป" แล้วใช้รุ่นที่เลือกแทน) · reset แบบคลาสสิกของบอร์ดชิป USB-UART สลับกับแบบ USB ในตัวทุกครั้งที่ไม่ติด
- unit tests 24 (ใหม่ 8 ใน `Tests/ScanTests.cs`, FakeRom มีชิป I2C จำลอง) + `REAL_SCAN_PORT=COMx` สแกนบอร์ดจริง (ทำแล้ว: ES3C28P — I2C 16/15: 0x18 ES8311 + 0x38 FT6336, P4)

**🌓 สลับสีจอบอร์ด (T222, exe 2.2.1 / apk 2.1.4):** แท็บตั้งค่า → หมวด "เครื่อง" ใต้ "หมุนจอ 180°" · กดแล้วส่ง `set invert 0/1` (กลับค่าจาก `invert`
ใน `config` แบบเดียวกับปุ่มใน Studio) → บอร์ดสลับทันทีและจำใน NVS · ใช้เมื่อพื้นหลังจอเป็นสีขาว / สีกลับด้าน — จอ IPS ของบอร์ดรุ่นเดียวกันบางล็อต
ต้องการ INVON ตรงข้ามกัน (ค่าเริ่ม `lcdInvert = true`) · บนบอร์ดเองก็มี: ⚙ → หน้าจอ & พักหน้าจอ → "สลับสีจอ (พื้นดำ/ขาว)" (wiki 07 T222)

**สแกนรุ่น ESP32-S3 ก่อนแฟลช (T198):** ES3C28P กับ XH-S3E-AI เป็นชิปเดียวกัน แต่สาย I2C อยู่คนละขาและมีตัวต้านทาน pull-up บนบอร์ด (ES3C28P: SDA 16 / SCL 15 — ทัช + codec · XH-S3E-AI: SDA 41 / SCL 42 — OLED) → ในโหมด ROM ตั้งขา 15, 16, 41, 42 เป็น input + pull-down อ่อนของชิป (WRITE_REG ที่ IO_MUX 0x60009004+4n) แล้วอ่าน GPIO_IN — ขาที่ยังเป็น 1 = มี pull-up บนบอร์ด · คู่ไหนเป็น 1 ทั้งคู่ (คู่เดียว) = รุ่นนั้น · **ไม่ส่งไฟออกขาใด** และคืนค่าขาเดิมหลังอ่าน · วัดจริงบน ES3C28P: 15=1 16=1 41=1 (SD_D1) 42=0 (LED RGB) → ES3C28P ✔
- "อัตโนมัติ" + บอร์ดเปล่า → ใช้ผลสแกน · เลือกรุ่นเองแต่สแกนได้อีกรุ่น → **ไม่แฟลช** (บอกให้เลือกตามที่สแกน) · รุ่นที่เฟิร์มแวร์ในบอร์ดบอก (`config`) ชนะผลสแกน (`trust_told` / `trustFallback`) · สแกนไม่ชัด (ทั้งสองคู่ / ไม่มีคู่ไหน) → ไม่เดา ให้เลือกเอง
- `esp_flash.py` (`Loader.probe_s3_board`) + `EspLoader.probeS3Board()` (แอปมือถือ) · tests: Python 15, Kotlin 72 · วัดจริงบน XH-S3E-AI: 15=0 16=0 (I2S ลำโพง) 41=1 42=1 (I2C ของ OLED) → XH-S3E-AI ✔ (ทั้งสองบอร์ดบูตกลับเฟิร์มแวร์เดิม การตั้งค่าครบ)

| | ES3C28P | JC4880P443C | XH-S3E-AI | Xmini-C3 |
|---|---|---|---|---|
| ชิป (id) | ESP32-S3 (9) | ESP32-P4 (18) | ESP32-S3 (9) | ESP32-C3 (5) |
| `config` "chip" | `esp32s3` | `esp32p4` | `xh-s3e-ai` | `xmini-c3` |
| bootloader / app0 | 0x0 / 5 MB | 0x2000 / 6.25 MB (v4.9.4+) | 0x0 / 5 MB | 0x0 / 5 MB |
| LittleFS | 0xD50000 | 0xF50000 | 0xD50000 | 0xA10000 (ไม่มี model) |
| ไฟล์ release | `-app.bin` | `-app-p4.bin` | `-app-xh-s3e-ai.bin` | `-app-xmini-c3.bin` |

**หน้าตาสะอาดขึ้น (ผู้ใช้ขอ, ทั้งสองแอป):**
- แถบบน (เชื่อมต่อแล้ว) แสดง **แค่ชื่อรุ่นบอร์ด** เช่น "● XH-S3E-AI (ESP32-S3 OLED)" — สถานะ / Wi-Fi / เฟิร์มแวร์ อยู่ในแท็บบอร์ดแล้ว
- แท็บตั้งค่า: ปุ่ม "↻ อ่านค่า" / "💾 บันทึก" ด้านบน + **แท็บหมวด** (Wi-Fi, API key, ผู้ช่วย, โมเดล, เครื่อง, การเงิน — `drawable/chip.xml`) ทีละหมวด
  จำหมวดล่าสุดไว้ · ตัดคำอธิบายยาว (วิธีหา API key, ระดับไมค์, ความไวคำปลุก)
- แท็บแฟลช: บอร์ด (สถานะ + ช่องรุ่นในการ์ดเดียว) → เฟิร์มแวร์ "ล่าสุด v4.9.4" → 3 ตัวเลือกสั้นๆ → ปุ่มแฟลช · คำอธิบาย / รุ่นที่รองรับ /
  แก้ปัญหา ย้ายไปปุ่ม **❔ วิธีใช้** (popup)
- การ์ดเฟิร์มแวร์ **เทียบเวอร์ชันบอร์ด (`config` "fw") กับ GitHub**: "✔ ล่าสุดแล้ว" (การ์ด**เขียว**) / "⬆ มีเวอร์ชันใหม่ … (บอร์ด v…)" (การ์ด**แดง** `card_update.xml` + ตัวอักษรแดง) /
  "บอร์ดใหม่กว่า GitHub" / ไม่ได้เชื่อมต่อ = "เชื่อมต่อบอร์ดเพื่อเทียบเวอร์ชัน" · บอก "release นี้ไม่มีไฟล์ของ <รุ่น>" · "ตรวจเมื่อ HH:mm"
  (แตะแล้วเวลาเปลี่ยน = ตรวจใหม่จริง — เดิมแตะแล้วข้อความเหมือนเดิมจนดูเหมือนไม่ทำงาน) · `Releases.compareVersions` (เทียบเป็นตัวเลข, unit test)

**ทดสอบบนมือถือจริง (Galaxy S22 Ultra, Android 16):** ติดตั้ง + เปิดได้ · ตรวจเจอทั้ง 4 บอร์ด · **แฟลช XH-S3E-AI แบบอัปเดตผ่านมือถือสำเร็จ**
(แอปเลือก `-app-xh-s3e-ai.bin` v4.9.4 เอง, บอร์ดกลับมาเป็น fw 4.9.4) · หน้าใหม่ + popup ดูบนเครื่องจริงแล้ว · ยังไม่ได้แฟลช Xmini-C3 / P4 ด้วยมือถือ

### สองบอร์ด: ESP32-S3 + ESP32-P4 (T155)

| | ESP32-S3 (ES3C28P) | ESP32-P4 (JC4880P443C) |
|---|---|---|
| chip id (ROM + header ของ image) | 9 | 18 |
| bootloader | 0x0 | 0x2000 (ไฟล์ factory เริ่มที่ 0x0 ด้วย 0xFF 8 KB) |
| app0 / ขนาด | 0x10000 / 5 MB | 0x10000 / 6 MB |
| LittleFS (factory ห้ามยาวเกิน) | 0xD50000 | 0xF50000 |
| ไฟล์ใน release | `-app.bin` / `-factory.bin` | `-app-p4.bin` / `-factory-p4.bin` |
| กุญแจ OTA | `src/app/OtaPublicKey.h` | `firmware-p4/src/app/OtaPublicKey.h` (`BuildConfig.OTA_PUBKEY_PEM_P4`) |

- โหมด **อัปเดต / ติดตั้งใหม่ทั้งหมด**: เข้าโหมดแฟลช → ถามชิปจาก ROM → **ดาวน์โหลดไฟล์ของบอร์ดนั้น** (ROM รอระหว่างดาวน์โหลด) · ROM ไม่บอก = ใช้ `chip` จาก `config` ของเฟิร์มแวร์
- ไฟล์ในเครื่อง / ไฟล์ release: header ของ image ต้องเป็นชิปเดียวกับบอร์ด — "บอร์ดนี้เป็น ESP32-P4 แต่ไฟล์เป็นของ ESP32-S3" หยุดก่อนลบอะไร (unit test ทั้งสองทาง)
- แท็บนำทาง: บอร์ด P4 ไม่มีระบบนำทาง (T151) → ขึ้นคำเตือน และแอปไม่ส่ง GPS/การนำทางทาง USB ให้ P4
- release ก่อน v4.9.1 มีแต่ไฟล์ S3 → P4 ขึ้น "Release … ไม่มีไฟล์ -app-p4.bin สำหรับ ESP32-P4" (ใช้ไฟล์ .bin ในเครื่องได้)

## ความปลอดภัยของไฟล์
- ดาวน์โหลดผ่าน HTTPS จาก GitHub API (`/releases/latest`) → ตรวจ **sha256** กับไฟล์ `.sha256` ของ release ก่อนเขียนทุกครั้ง (ไฟล์ที่ผ่านแล้วเก็บใน cache ของแอป)
- ถ้า `src/app/OtaPublicKey.h` มีกุญแจ (wiki 13) ตอน build แอป → แอปฝังกุญแจสาธารณะเดียวกัน (`BuildConfig.OTA_PUBKEY_PEM`) และ**ตรวจลายเซ็น `-app.bin.sig`**
  แบบเดียวกับบอร์ด (ECDSA P-256 / SHA-256, DER base64) — ไม่มีลายเซ็นหรือลายเซ็นผิด = ไม่แฟลช · ไฟล์ factory ไม่มีลายเซ็น (ตรวจ sha256 อย่างเดียว)
- ก่อนแตะบอร์ด: ตรวจ magic `E9`, chip id ใน header ของ image = 9 (ESP32-S3) หรือ 18 (ESP32-P4), ขนาด app ≤ partition ของชิปนั้น (5 / 6 MB),
  factory ต้องไม่ยาวเกิน LittleFS ของชิปนั้น (0xD50000 / 0xF50000 — ไม่ทับความจำ)
- หลังเข้าโหมดแฟลช: ถามชนิดชิปจาก ROM (`GET_SECURITY_INFO`) — ชิปอื่น หรือไฟล์ของอีกบอร์ด หยุดก่อนลบอะไร

## ทำงานอย่างไร (สำหรับแก้โค้ด)
```
MainActivity (แท็บ + สิทธิ์ USB + เจ้าของพอร์ต)
 ├ FlashPage ── ดาวน์โหลด + ตรวจ (Net, Releases) ── FlashJob ── EspLoader ── SerialPort ── UsbCdcPort (Android USB host)
 │                                              └ FlashPlan (ตำแหน่ง/ตรวจไฟล์)       └ Slip/Esp (โปรโตคอล ROM)
 └ BoardLink (thread อ่าน) ── LineStream (แยกบรรทัด, ข้ามไบนารี SCREENSHOT/RECORD) ── Console (TAG, สี, ซ่อนความลับ)
      ├ BoardPage (diag + ปุ่มด่วน + แชท)   ├ LogPage   └ SettingsPage ── BoardOptions / SettingsForm (ค่าที่ต้อง `set`)
```
- พอร์ต USB มีเจ้าของได้ทีละคน: ก่อนแฟลช `suspendLink()` ปิด console (รอ thread อ่านจบ) แล้วค่อยเปิดพอร์ตให้ FlashJob ·
  แฟลชเสร็จ `resumeLink()` ลองต่อใหม่ทุกวินาที 2–10 วิ (บอร์ดรีสตาร์ตแล้ว enumerate ใหม่) · สายหลุด = ลองต่อใหม่ 8 ครั้ง ทุก 1.5 วิ
- **ไม่ใช้ไดรเวอร์/ไลบรารีภายนอก:** พอร์ต USB ของ S3 (USB-Serial-JTAG) เป็น CDC-ACM → claim interface comm + data แล้วใช้ bulk endpoint ตรงๆ
  · DTR/RTS = `SET_CONTROL_LINE_STATE` (0x22)
- **โปรโตคอล ROM ของ ESP32-S3** (เขียนจากเอกสาร serial protocol ของ Espressif, เทียบค่ากับ esptool 5.6): SLIP, `SYNC` → `GET_SECURITY_INFO` →
  `SPI_ATTACH` (8 ไบต์) → `SPI_SET_PARAMS` (16 MB) → ต่อ region: `FLASH_DEFL_BEGIN` (5 words รวม flag encrypted, erase ปัดขึ้นทีละ 1 KB) →
  `FLASH_DEFL_DATA` บล็อกละ 1 KB (zlib level 9, checksum XOR 0xEF, ส่งซ้ำได้ 3 ครั้ง) → `SPI_FLASH_MD5` เทียบกับ MD5 ในเครื่อง
  · ไม่อัปโหลด stub (ROM ของ S3 รับข้อมูลบีบอัดได้เอง) · ไม่ส่ง `FLASH_DEFL_END` (ROM จะออกไปรันโค้ดทันที — แบบเดียวกับ esptool)
- **รีเซ็ต:** ลำดับ `usb_jtag_bootloader_reset` ของ esptool — (DTR,RTS) = (0,0) → (1,0) GPIO0 ต่ำ → (1,1) → (0,1) รีเซ็ต → (0,0) ปล่อย
  · จบงาน: RTS 200 ms (`hard_reset`) → บูตเฟิร์มแวร์ใหม่ · ถ้าบอร์ดหลุดจาก USB ตอนรีเซ็ตแล้วกลับมา แอปรอ/ขอสิทธิ์ใหม่แล้ว sync ต่อโดยไม่รีเซ็ตซ้ำ
- **timeout ตาม esptool:** ลบ 40 วิ/MB, MD5 8 วิ/MB, ขั้นต่ำ 3 วิ · timeout ของแต่ละบล็อกคิดจากขนาด**หลังแตก**ของบล็อกนั้น
  (บล็อก 1 KB ของช่องว่าง 0xFF ในไฟล์ factory แตกได้เกือบ 1 MB — ถ้าใช้อัตราบีบอัดเฉลี่ยจะ timeout ปลอม)
- **ทำไมไม่ทำเป็นเว็บ (Web Serial / WebUSB):** ไฟล์ release บน `release-assets.githubusercontent.com` ไม่ส่ง `Access-Control-Allow-Origin`
  (ตรวจแล้ว) → เว็บเพจโหลด .bin จาก GitHub เองไม่ได้ ต้องฝากไฟล์ไว้ที่ hosting แยกทุก release (GitHub Pages ก็อาจติด billing เหมือน Actions)
  + บนมือถือต้องพึ่ง polyfill WebUSB และใช้ได้เฉพาะ Chrome · แอป native ไม่ติด CORS และขอสิทธิ์ USB เองได้

## Build / ทดสอบ
```bash
python tools/build_mobile_apk.py                      # unit tests (esp32) + APK release → dist/PersonalAIBot-Mobile.apk (+ .sha256)
python tools/build_mobile_apk.py --debug              # APK debug (debuggable สำหรับทดสอบ)
python tools/build_mobile_apk.py --create-keystore    # ทางเลือก: keystore ของตัวเอง ~/.pab-esp32/flasher-release.jks (สำรองไว้!)
cd tools/mobile_app && ./gradlew :esp32:testDebugUnitTest   # test ของหน้าบอร์ด ESP32 (64 ข้อ, T155)
cd tools/mobile_app && ./gradlew :composeApp:testDebugUnitTest   # test ของ Jarvis (บางชุดต่อเน็ตจริง)
```
- ต้องมี JDK 17–24 (Gradle 8.14 ดาวน์โหลด JDK 21 ที่ใช้ build เอง) และ Android SDK (ลง Android Studio ได้ครบ) — หา SDK จาก `ANDROID_HOME` / `local.properties` / `%LOCALAPPDATA%\Android\Sdk`
- **ไม่ต้องมี keystore (v4.3.1, T084):** ไม่มี keystore ของตัวเอง → APK release เซ็นด้วย debug key ของ Android SDK (`~/.android/debug.keystore`
  SDK สร้างให้เอง) · `publish_release.py` build APK ให้ทุก release เมื่อเครื่องมี Android SDK · APK รุ่นใหม่ลงทับได้เฉพาะเมื่อเซ็นด้วยกุญแจเดิม
  → build บน PC เครื่องเดิมก็อัปเดตทับได้ตลอด; ย้ายไป PC เครื่องอื่น**หรือลง Windows ใหม่** = ถอนแอปบนมือถือครั้งเดียวแล้วลงใหม่
  (หรือคัดลอก `~/.android/debug.keystore` เดิมกลับมา — T092)
- "OpenJDK Platform binary" ใน Task Manager = Gradle daemon (~2.8 GB) + Kotlin daemon — `gradle.properties` ตั้ง
  `org.gradle.daemon.idletimeout=900000` ให้ปิดเองหลังว่าง 15 นาที (ค่าเดิม 3 ชม.) · ปิดทันที: `cd tools/mobile_app && gradlew --stop` (T092)
- build ไม่มี warning Kotlin (T092): API ที่ deprecated ใช้ตัว compat ตามรุ่น Android (`recycleCompat`, `LocationManagerCompat`, `GeocodeListener`)
- keystore ของตัวเอง (ถ้าสร้าง) อยู่**นอก repo** (สร้างเมื่อผู้ใช้สั่งเท่านั้น)
- **unit tests 58 ข้อ (JVM)** — console (T081): แยก TAG/สี/แชท, ซ่อน `set key`/`set pass`/`key=`, บรรทัดถูกตัดกลางตัวอักษรไทย, ข้ามภาพ/เสียงไบนารี
  และ resync เมื่อมีข้อความแทรก, ค่าตั้งที่ต้องส่ง (เปลี่ยนเฉพาะที่แก้, โปรไฟล์ก่อน, ค่าเป็นบรรทัดเดียว), การ์ดสถานะ/ผลทดสอบ key ภาษาไทย,
  `BoardLink` อ่าน/เขียนจริงผ่าน thread และ**ไม่แตะ DTR/RTS** · แฟลช (T080): `FakeRom` จำลองบอร์ดทั้งตัว — แอปเดิมที่ไม่สนใจโปรโตคอลจนกว่าจะได้ลำดับ DTR/RTS, ROM loader ที่ตรวจ checksum/ลำดับบล็อก/ขนาด
  พารามิเตอร์, แตก zlib ลง flash เสมือน 16 MB, ตอบ MD5 จากเนื้อจริง → ทดสอบว่าไฟล์ลงครบทุกไบต์, อัปเดตไม่แตะ NVS/LittleFS, บล็อกถูกปฏิเสธแล้วส่งซ้ำ,
  บอร์ดหลุดจาก USB ตอนรีเซ็ต, เข้าโหมดแฟลชด้วยมือ, บอร์ดไม่ยอมเข้าโหมด (ไม่แกล้งบอกว่าสำเร็จ), ชิปอื่นถูกปฏิเสธก่อนลบ, ลายเซ็น OTA
  · `REAL_RELEASE_DIR=<โฟลเดอร์ที่มี app.bin + factory.bin>` ตรวจกับไฟล์ release จริงด้วย (v4.2.0 ผ่าน: otadata ของแอปตรงกับ boot_app0 ในไฟล์ factory ทุกไบต์)
  · `REAL_RELEASE_DIR_P4=…` แบบเดียวกันสำหรับ P4 (T155: ไฟล์ v4.9.0 จาก `make_release.py --board p4` ผ่าน)

## ข้อจำกัด / ยังไม่ได้ทดสอบ
- ✅ ทดสอบบนบอร์ดจริง 2026-10-20 (มือถือ Android จริง, debug APK): โหมด "อัปเดต" → พบบอร์ด 303A:1001, ดึง v4.2.0 จาก GitHub, sha256 ✓, รีเซ็ตเข้าโหมดแฟลชเองได้ (ไม่ต้องกด BOOT), เขียน otadata + app 3,525,840 ไบต์, MD5 ตรง, รีสตาร์ต — ทั้งหมดไม่ถึง 4 นาทีรวมดาวน์โหลด
- ยังไม่ได้ลองกับบอร์ดจริง: โหมด "ติดตั้งใหม่ทั้งหมด" (factory) และไฟล์ .bin ในเครื่อง
- ยังไม่ได้แฟลชบอร์ด ESP32-P4 จากมือถือจริง (T155: ทดสอบด้วย `FakeRom` + ไฟล์ P4 จริง) — ROM ของ P4 ใช้คำสั่งชุดเดียวกับ S3 (esptool ไม่ใช้ stub ก็แฟลชได้)
- พอร์ต USB ของชิปเอง (VID 303A — S3 และ P4 เป็น 303A:1001 ทั้งคู่) + ตั้งแต่ T239 (.apk 2.2.0) บอร์ดที่ใช้ชิปแปลง CDC-ACM (CH342 / CH343 / CH9102), CH340 / CH341, CP210x
  (ยังไม่ได้ลองกับชิปแปลงจริง) — FTDI ยังไม่รองรับ
- ความเร็ว: ROM loader รับทีละ 1 KB และตอบทุกบล็อก — ไฟล์ factory 11 MB (บีบอัดแล้วเล็กลงมาก) คาดว่า 1–3 นาที
