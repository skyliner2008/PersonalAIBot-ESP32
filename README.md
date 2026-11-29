<div align="center">

# 🤖 PersonalAIBot-ESP32

### A Thai-speaking, real-time voice AI assistant on an ESP32-S3 touch screen

**Gemini Live voice** · **on-device long-term memory** · **42 tools with on-screen cards** · **PC companion app**

[![ESP32-S3](https://img.shields.io/badge/ESP32--S3-N16R8-E7352C?logo=espressif&logoColor=white)](wiki/01-Hardware-ES3C28P-Pinout.md)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-Arduino%203.3.12%20%28IDF%205.5%29-F5822A?logo=platformio&logoColor=white)](platformio.ini)
[![Gemini Live](https://img.shields.io/badge/Gemini-Live%20API-4285F4?logo=googlegemini&logoColor=white)](wiki/05-Gemini-Live-API-Protocol.md)
[![Firmware](https://img.shields.io/badge/firmware-v4.9.4-3ddc84)](src/app/AppConfig.h)
[![Tests](https://img.shields.io/badge/host%20tests-4%2C348%20checks%20passing-3ddc84)](host_tests/)
[![Language](https://img.shields.io/badge/voice-ไทย%20%7C%20English-ffb020)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**English** · [ภาษาไทย](README.th.md)

<img src="wiki/images/readme-eyes.png" width="760" alt="Animated eyes: happy, love, thinking, surprised, wink, curious">

</div>

---

## ✨ What it does

Talk to it like a person — in Thai or English. It answers with natural speech, shows its mood with animated eyes,
remembers you across days, and pulls live data (weather, fuel prices, markets, news…) onto the screen while it explains.
Everything runs on the board itself: **no server, no Raspberry Pi, no vector database** — just Wi-Fi and a Gemini API key.

| | |
|---|---|
| 🎙️ **Real-time voice** | Full-duplex audio over a TLS-verified WebSocket (mic 16 kHz up, voice 24 kHz down). Local VAD + AGC, barge-in by tapping the screen. |
| 🤖 **Agent behaviour** | Voice first, no need to read the screen: complete answers with the exact figures (2 decimals), long when the topic needs it. Talks like a person with feeling, explains what the numbers mean, calls its tools on its own and chains them ("will it rain tomorrow? if so remind me to take an umbrella at 7" → weather → reminder), answers every part of a question. On Gemini 3.8 Live it says "let me check" while an Internet lookup runs instead of going silent. Gold questions also get an estimated Thai gold-bar price per baht weight. |
| 🧠 **Long-term memory** | Facts, a small knowledge graph (GraphRAG-lite, BM25 search) and a daily conversation log stored on MicroSD — or internal flash when there is no card. Background consolidation with Flash-Lite. |
| 🧑‍💼 **Personalities** | 8 ready-made profiles, 30 voices, 7 personalities, male/female Thai politeness (ค่ะ / ครับ). Change them by touch or just by asking. |
| 👀 **Expressive face & Smartwatch UI** | Cozmo-style eyes with 14 emotions, Thai subtitles, crisp anti-aliased icons (mic button bottom-left), even status bar with a Wi-Fi fan and Oswald clock, automatic `USB ⚡` / `%` battery detection (T170: USB vs battery from the plug / unplug voltage step and the PC's USB link, a percent that moves at most 1 % a minute - up only on USB, down only on battery - and `% ⚡` while charging; console `bat`), bottom-right shortcut buttons for both the **Radio/MP3 player (`♫`)** and **Vehicle Dash**, and a **Smartwatch-style settings launcher** (8 colourful icon cards across 2 swipeable pages). After a while asleep it turns into a **dim screensaver clock** with **7 selectable themes** (*Modern Weather Hub*, *Smartwatch Ring*, *Cyber Flip Cards*, *Classic Minimal*, *Analog*, *Big-digit desk clock*, *Sun & Moon* sky arc) in one of **9 neon colours** (cyan, green, pink, orange, yellow, purple, red, warm white or the eye colour), the clock as big as the screen allows showing time, Thai date, and live weather + PM2.5 for your chosen province, and wakes up — full brightness — when it hears the wake word ("Jarvis" / "Hi ESP"; at the clock only the word wakes it, since T120 in the default "both" mode too) or when you tap it. |
| 📊 **Live data cards** | Weather + PM2.5, Thai fuel prices, stocks / gold / crypto / FX, technical analysis, market scanner, economic calendar, news, Wikipedia — drawn as graphics while the AI talks. |
| 📻 **Internet radio** | A radio-app screen with 16 tested Thai stations (up to 40; `python tools/radio_check.py` checks a station export the way the board plays it): swipe and tap a station, ± volume, ⏸ pause, a red ⏻ button to switch the radio off, and tap the middle of the screen to talk to the assistant as usual. Say "play the luk thung station" or "station 4" and the assistant picks from your list. Edit the list (add, edit, delete, reorder, test URL) in ESP32-AI Studio. MP3/AAC via the Helix decoder; the radio dips to 12 % while you talk. Volume buttons and "turn it down" change the radio only — the assistant's voice stays at its own level (80 by default, `set aivolume`). After "play the radio" the assistant names the station and goes to sleep at once (it never answers the DJ), and "play the radio" with no station resumes the last one. Asking for a lookup with the radio on (weather, news ...) keeps the session open until the answer is spoken (T119). **MP3 from the SD card (T122):** a [วิทยุ | MP3] switch on the radio screen plays the songs in the card's `music` folder (and one level of sub-folders) with the song name and artist from the ID3 tag (Thai tags included) or the file name; next song at the end, pause resumes where it stopped; say "play the song ...", "next song" / "previous song" / "random song", or use `music` in the console. If the card stops answering, the board mounts it again by itself (T125). **Add songs from the PC (T123):** ESP32-AI Studio → 🎵 เพลง (SD) sends MP3s to the card through the USB cable (sha256-checked, ~140 KB/s ≈ 1 min for an 8 MB song), lists, plays and deletes them. It uses the radio's decoder, so it needs no extra RAM. [wiki/12](wiki/12-Internet-Radio.md) |
| 🏁 **Vehicle dash** (new, **ES3C28P only** — not in the P4 or mini-board firmware) | A dash for a car or motorcycle in three styles — **racing** (rpm bar), **round digital sport** (LED ring) and **classic needles** (tachometer + speedometer) — with shift light, speed, gear, engine / battery / intake readouts that turn yellow / red. Open it with the gauge button at the bottom right of the home screen or by saying "open the dash" (with no data source set up yet it starts the simulator); tap the header to switch styles. Data from **Honda K-Line** (Wave 110i / 125i, Click, PCX ... through an L9637D-type adapter), OBD-II through a wired ELM327, text lines from another board, or the built-in simulator (finger = throttle). An ELM327 Bluetooth LE (or dual-mode) adapter needs the separate firmware `pio run -e esp32s3-ble -t upload` (not in the release since T192 - its ~23 KB of RAM go to the live market stream): since T113 Bluetooth OBD and the voice assistant run together (buffers and objects moved to PSRAM, NimBLE's pools in PSRAM, one wake word while Bluetooth is in use; Bluetooth is on only while the dash is open, closing it gives the RAM back). **AI language lock (T116):** settings "ภาษาที่ AI พูด" - Thai (locked, default) / English / follow the user (`set language th` / `en` / `auto`, Studio). **OBD log + replay (T115; first real-car logs checked in T117: VIN "response pending" handled):** every adapter command and reply, status, events, values (each second), codes and health go to the SD card (`agent/obdlog`, synced every 2 s); `python tools/obd_log.py` (`pull`, `summary`, `csv`, `replay`) brings them to the PC, and the dash source "replay" plays a recorded drive back through the same ELM327 driver — OTA updates install the normal firmware, without Bluetooth. The assistant reads the live values ("what's the engine temperature?") and warns out loud when the engine overheats or the battery stops charging. **Smart OBD-II (T112):** finds the car's protocol (remembers it, tries each one when the adapter's auto search fails) and the adapter's baud rate by itself; reads every PID the car has, most needed first (fast while a gauge shows it, slow with the dash closed); **trouble codes with their meaning** (stored / pending / permanent), freeze frame, VIN, readiness and clearing the codes; a **health check** from the live values (engine temperature rising fast, not charging, weak battery parked or at the start, lean / rich fuel trims or an air leak, rough idle, fuel low) and the **trip with km per litre** (fuel-rate PID, MAF or MAP); the phone's GPS speed for a bike ECU without one; a fourth style **"vehicle data + analysis"** (nine values, the codes, the worst finding) and an amber engine icon when the check-engine light is on. Ask "how is the car?", "scan the car", "what does P0420 mean?" (no car needed) or "clear the codes" — the built-in simulator has codes too, so it all works without a car. Not yet tested on a real vehicle. [wiki/16](wiki/16-Vehicle-Dash.md) |
| 🧭 **Navigation with the phone** (new, not yet tried in a car) | ⚠️ **Phone app 2.2.0 and later no longer send the turns to the board** (T182: reading Google Maps' notification was taken out, Play Protect blocks an APK with that permission) — still working: the phone's GPS on the dash, "where am I", "navigate to …" opens Google Maps. The original design: Google Maps on your Android phone works out the route; the board shows each turn (arrow, distance, street, arrival) on its own screen or as a strip on the dash, and the assistant **says the turn ~20 s before it** ("อีก 300 เมตร เลี้ยวขวาเข้า ถ.พระราม 4"). Say "นำทางไปเซ็นทรัลเวิลด์" and the phone starts Google Maps; ask "อีกไกลไหม", "ถึงกี่โมง", "ตอนนี้อยู่ไหน". The phone's GPS can also be the dash's speed source (any vehicle). Over the phone's Wi-Fi hotspot or USB, paired once over USB, both sides prove the pairing (HMAC, the board first) and every Wi-Fi line after that carries an HMAC seal, so nobody on the same Wi-Fi can inject one. [wiki/18](wiki/18-Phone-Link-Navigation-Plan.md) |
| ⏰ **Personal assistant** | Timers, reminders (daily / weekdays / weekly), to-do list, notes, price alerts that speak up, calculator, unit & world-time conversion. |
| 🔁 **Self-healing** | Automatic model fallback, quota-aware back-off, Google Search pause on quota (if enabled), session resumption, Wi-Fi reconnect — and it **remembers up to 6 Wi-Fi networks** it joined before, switching to the strongest one in range when the configured one is gone, and to a remembered network that is clearly stronger (≥ 10 dB) when one comes back; the Wi-Fi menu shows which network is really joined. |
| 🖥️ **ESP32-AI Studio** | Dark-mode PC app: all settings (the form reads the board on connect / after saving only, T185), live debug log, chat, remote screen with touch, mic recorder, tool runner, build & flash. |

## 🖼️ Screenshots

<div align="center">

**Live data cards** — the AI fetches, the board draws, the AI summarises out loud

<img src="wiki/images/readme-cards.png" width="900" alt="Weather, fuel price, gold, market overview, technical analysis and economic calendar cards">

**ESP32-AI Studio** — the PC companion app

<img src="wiki/images/pc-studio-screen.png" width="440" alt="Remote screen tab"> <img src="wiki/images/pc-studio-log.png" width="440" alt="Debug log tab">

</div>

## 🔧 Hardware

| Part | Details |
|---|---|
| **Board** | **ES3C28P** — ESP32-S3R8 (dual-core 240 MHz, 16 MB flash, 8 MB PSRAM) with 2.8" 320×240 IPS (ILI9341V) and capacitive touch (FT6336G) |
| **Audio** | ES8311 codec, on-board MEMS mic, FM8002E amplifier → **a small 4–8 Ω speaker on the 2-pin JST connector** (required) |
| **Extras** | WS2812 RGB LED · MicroSD slot (FAT32, optional) · LiPo connector with battery gauge · BOOT button used as a push-button |
| **Network** | 2.4 GHz Wi-Fi (5 GHz is not supported by the ESP32) |
| **Other supported boards** | • **LCDWIKI ES3C35P (env `es3c35p`, same source)**: ESP32-S3-N16R8 + 3.5" 320×480 ST77922 QSPI IPS, built-in touch, ES8311 — the 320×240 UI rotated and scaled 4:3 in software; built, not yet tested on the board (T205, [wiki/25](wiki/25-ES3C35P-3.5inch.md))<br>• **ESP32-P4 (`firmware-p4/`)**: Guition JC4880P443C 4.3" 480×800 MIPI-DSI ([wiki/19](wiki/19-ESP32-P4-JC4880P443C.md))<br>• **SparkleIoT XH-S3E-AI_V1.0 (`firmware-s3-mini/`)**: MINI ESP32-S3-N16R8 + 0.96" 128×64 OLED + NS4168 digital amp + MEMS mic, stricter mic gate against room noise / speaker tail (T179), tool cards laid out for 128×64 with auto paging (T180), no speech subtitles, notices scroll in the status bar (T183), double-click BOOT mutes / unmutes the mic (T184) ([wiki/22](wiki/22-Mini-OLED-Boards-XHS3E-XminiC3.md))<br>• **Xmini-C3 (`firmware-c3-mini/`)**: ESP32-C3 16 MB Flash (No PSRAM) + 0.96" 128×64 OLED + ES8311 + NS4150B, auto-detects V1/V2 & V3 — voice chat + TradingView investment tools work on real hardware (T181); with no PSRAM a web lookup closes the Live session, fetches, then reconnects (~3–5 s slower), no radio/music, no speech subtitles (two-colour OLED, T183); water level / rain (one province at a time), economic calendar, economy overview, strategy signals and chart compare now fit its RAM, stock fear & greed is not offered (T203) ([wiki/22](wiki/22-Mini-OLED-Boards-XHS3E-XminiC3.md)) |

Pinout, board photos and connector guide → [wiki/01-Hardware-ES3C28P-Pinout.md](wiki/01-Hardware-ES3C28P-Pinout.md) · Mini OLED boards → [wiki/22-Mini-OLED-Boards-XHS3E-XminiC3.md](wiki/22-Mini-OLED-Boards-XHS3E-XminiC3.md)

## 🚀 Quick start

> **No passwords or keys ship with this project.** You only need your own **2.4 GHz Wi-Fi** and a free
> **Gemini API key** from **[aistudio.google.com/api-keys](https://aistudio.google.com/api-keys)** — both are entered on the
> device after flashing and stored encrypted on *your* board.

### Option A — ready-made firmware (no programming tools)

1. Download `PersonalAIBot-ESP32-v…-factory.bin` from **[Releases](https://github.com/skyliner2008/PersonalAIBot-ESP32/releases)**.
   Other boards have their own files (from the next release): `-factory-p4.bin` (ESP32-P4), `-factory-xh-s3e-ai.bin`
   (XH-S3E-AI), `-factory-xmini-c3.bin` (Xmini-C3) — each board also updates over Wi-Fi only from its own `-app-….bin`.
2. Open **[espressif.github.io/esptool-js](https://espressif.github.io/esptool-js/)** in Chrome or Edge, plug the board in with USB-C and press **Connect**
   (if it is not found: hold **BOOT**, tap **RESET**, release BOOT, then connect again).
3. Flash address **`0x0`** → choose the `.bin` file → **Program**. When it finishes, press **RESET**.

Command-line alternative: `esptool.py --chip esp32s3 write_flash 0x0 PersonalAIBot-ESP32-v4.9.4-factory.bin`

**📱 Small flasher app (T195):** **`ESP32-AI-Flasher.apk`** from the release (~0.8 MB, internet permission only) does just this: tells which of the four boards is plugged in, flashes its firmware from the latest release, edits its settings and shows its log (`python tools/build_flasher_apk.py`). An old Flasher 1.0 must be uninstalled once. A board running other firmware (e.g. XiaoZhi) that does not read commands now shows "board does not take commands" and stays connected instead of connecting / dropping in a loop (Flasher 2.1.2, T207); to flash it, use the Flash tab — if that fails, hold BOOT, tap RESET, release BOOT first.

**📱 From an Android phone (no computer):** install the phone app **Personal AI Bot** (`PersonalAIBot-Mobile.apk` — not in the releases from v4.9.6 (T196, ~225 MB):
build it: `python tools/build_mobile_apk.py`), open the **ESP32 board** screen (chip icon on the top bar), plug the board into the phone
with a USB-C cable (USB OTG) and tap **แฟลชลงบอร์ด**.
It downloads the latest release itself and checks its sha256 (and the release signature). **อัปเดต** writes the `-app.bin` and keeps
settings and memory; **ติดตั้งใหม่ทั้งหมด** writes the factory image; a `.bin` on the phone works too. Android 8+ only — iOS does not let apps
use USB serial. The same app is also a pocket **ESP32-AI Studio** over that cable: live status with quick buttons
(mic / sleep / wake / reconnect / new conversation / reboot), text chat with the assistant, the live log (filter, share,
console commands) and the settings (Wi-Fi scan, API key + test, profile, voice, models, volume, brightness …).
The app **updates itself** from the releases: Settings → **อัปเดตแอป** (checked once a day; the download is sha256-checked
and Android asks before installing; app data is kept). It needs releases that carry `PersonalAIBot-Mobile.json` (from v4.4.2).
See [wiki 17](wiki/17-Mobile-Flasher.md).

> The factory image starts at `0x0`, so it also **clears saved settings** on that board (a clean install).
>
> **Already running v3.5.0 or later?** Update over Wi-Fi instead: Settings → **อัปเดตเฟิร์มแวร์** (firmware update). The board downloads the latest release's `-app.bin`, checks it (sha256, image header, version marker, and the release signature once a signing key is set up) and keeps your settings and memory; if the new version fails to start properly it goes back to the old one by itself. The check also works with the radio playing or the AI talking (T121: the TLS handshake to GitHub runs at a higher priority — before, it ran too slowly and GitHub dropped it, "ติดต่อ GitHub ไม่ได้ (HTTP -1)"). See [wiki 13](wiki/13-OTA-Update.md).

### Option B — build from source (maintainer only)

> **The source code is not published.** This GitHub repository holds the documentation (README, `wiki/`) and the
> **[Releases](https://github.com/skyliner2008/PersonalAIBot-ESP32/releases)** (firmware for every board + the phone app).
> Use Option A, the phone app or the Wi-Fi update. The steps below are for the maintainer's own copy (T178).

```bash
pio run -t upload
pio device monitor
```

Needs [PlatformIO](https://platformio.org/install) (VS Code extension or `pip install platformio` on **Python 3.10–3.14**: the ESP32 platform refuses 3.15); libraries download automatically.
Host tests need the Visual Studio 2022 C++ Build Tools (or g++/clang++).
Updating this way keeps your saved Wi-Fi / API key.

> **Optional:** pre-fill Wi-Fi and the API key at build time by copying `include/secrets.example.h` to `include/secrets.h`
> (it is git-ignored). Never publish a firmware image built that way — `tools/make_release.py` refuses to.

### First boot — enter your own Wi-Fi and API key

1. **Touch calibration** — tap the three targets.
2. Tap ⚙ (or hold **BOOT** for 1.5 s) → **Wi-Fi** → scan and pick your network → type the password with the on-screen Thai/English keyboard.
3. **API key** → type the key → **Test API key** shows which models your key can use.
4. When the screen says **"พร้อมคุย" (ready)** — just start talking.

**Or set it up from a PC with the SD card:** copy [`tools/sd_card/ai-setup.txt`](tools/sd_card/ai-setup.txt) to the root of the
micro SD card (FAT32), fill in `WIFI_SSID`, `WIFI_PASSWORD` and `GEMINI_API_KEY`, put the card in the board and power it on.
The board imports the file, stores the values encrypted in `agent/secrets.json` on the card and deletes the plain file.
(The Studio's **💾 SD card file…** button writes this file for you.)

Prefer a keyboard? Use the PC app instead (step below) — every setting is there.

### ESP32-AI Flasher for Windows (easiest)

**`ESP32-AI-Flasher.exe`** from the [latest release](https://github.com/skyliner2008/PersonalAIBot-ESP32/releases/latest) — one ~100 KB file for Windows 10/11, nothing to install (T199). Plug the board in with USB and it connects by itself; five tabs like the phone Flasher: board status + chat, log, settings (Wi-Fi, API key, assistant, models, device), **tools** (the board's screen with touch, radio / MP3, SD card files) and **flash** — the latest release into any of the four boards, a brand-new one too ("install all"; the two ESP32-S3 boards are told apart by their I2C pull-ups). If SmartScreen asks: *More info → Run anyway*.

### ESP32-AI Studio (PC app, optional)

**No Python needed (T194):** download **`ESP32-AI-Studio.exe`** from the [latest release](https://github.com/skyliner2008/PersonalAIBot-ESP32/releases/latest) and double-click it (Windows 10/11; one portable file, nothing to install — if SmartScreen asks: *More info → Run anyway*). Everything works except Build / Upload / host tests, which need the source code. **🔧 → Flash over USB (T197)** writes the latest release into any of the four boards — a brand-new one too ("install all"; it tells the two ESP32-S3 boards apart by their I2C pull-ups, T198) — and the 🔧 tab also updates the board over Wi-Fi. Recordings go to `Documents\ESP32-AI Studio\recordings`.

From source (not published with this repository, T178) — on the maintainer's PC: Python 3.9+ (the python.org installer includes Tkinter), then:

```bash
pip install -r tools/pc_app/requirements.txt
python tools/pc_app/esp32_ai_studio.py
```

On Windows you can double-click `tools\pc_app\run_studio.bat`; `python tools/build_studio_exe.py` builds the .exe into `dist/` (`publish_release.py` attaches it to every release). Close the Studio (or press **Disconnect**) before flashing from another tool — or flash from the Studio's **🔧 Firmware** tab, which releases the port for you.

## 💬 Using it

| Do this | What happens |
|---|---|
| Speak when the screen shows **พร้อมคุย** | Voice answer + subtitles (and a data card when relevant) |
| Tap 🎤 (bottom-left) | Mute / unmute the mic |
| Tap 🔔 (next to Wi-Fi) | All reminders, timers, price alerts, active `market_anticipation` watches, and on-screen **Market Anticipation History** (`ประวัติคาดการณ์`) — statistics dashboard with period filter (Today / 7d / 30d / All), separated NOTIFY and SKIP lists, trade tracking (TP / SL / open / P&L in R), and detailed reasons |
| `market_anticipation` NOTIFY (signal card) | Pops up over any screen: BUY / SELL, confidence, entry + RR, TP / SL and a one-line reason — closes itself after 1 min untouched; tap it to keep it until you tap ✕ |
| Tap the screen or press BOOT while it speaks | Stop talking (barge-in) |
| Tap while asleep / paused | Wake up / reconnect immediately |
| Say the **wake word** while asleep | Offline wake word (ESP-SR WakeNet after our echo removal, works over the radio and on the rest-screen clock, in every wake mode). **Pick one of 9 words** (T145) — Jarvis, Hi ESP, Alexa, Hi M Five, Hey Gigi, Computer, Sophia, Mycroft, Hey Willow — in ⚙ "เสียง & ไมโครโฟน" → "คำปลุก", Studio or the phone app; it switches at once, no reboot. "ความไวคำปลุก" (0.40-0.70) trades waking by itself against missed calls; asleep, the log shows every loud sound that was not the word (level, clipped samples). ⚙ "ปลุกด้วยเสียง" picks where loudness wakes it too · `set wakeword alexa`, `set wakethreshold 0.6`, `set wake level\|word\|both` |
| Say the **wake word** while the assistant is talking | It stops and listens to you at once - the speaker is removed from the mic first, so its own voice cannot interrupt it |
| "turn on the fan", "dim the desk lamp to 30", "is the door closed?" | Your own relays, dimmers, buttons/sensors and analog inputs on the free pins, listed by name in `agent/devices.json` on the SD card — see [wiki 15](wiki/15-Expansion-Ports.md) for the free ports and what they can drive |
| Long-press the screen 1.5 s | Fresh conversation (long-term memory stays) |
| Silent for 3 min → asleep (closed eyes); 5 more min → **dim clock** | Speak or tap to wake: full brightness + eyes open (times: ⚙ menu / Studio / by voice) |
| "turn it down a bit", "brighter", "rest the screen", "mute the mic" | Volume / brightness up-down, dim clock right away, mic off by voice — turning the mic **on** is only possible with the 🎤 button (the mute survives reboots) |
| Tap a data card | Close it (cards also close after ~30 s) |

**Things to try** *(Thai shown, English works too)*

```text
"จำไว้นะว่าฉันแพ้กุ้ง"                    → saves a memory          ("Remember I'm allergic to shrimp")
"อากาศที่เชียงใหม่วันนี้เป็นยังไง ฝุ่นเยอะไหม" → weather + PM2.5 card
"ราคาน้ำมันดีเซลวันนี้เท่าไหร่"               → Thai fuel price table
"วิเคราะห์ทองคำทุกกรอบเวลา"                 → multi-timeframe gauge card
"หุ้นไทยตัวไหนขึ้นแรงวันนี้"                  → SET top gainers
"สัปดาห์นี้มีข่าวเศรษฐกิจอะไรสำคัญ"            → economic calendar in Thai time
"เตือนฉันถ้าบิทคอยน์ต่ำกว่า 80,000"           → spoken price alert (checked every 2 min)
"เตือนกินยาทุกวันสองทุ่ม"                    → daily reminder that rings
"เปลี่ยนเป็นเสียงผู้ชาย" / "ราตรีสวัสดิ์"         → change voice / go to sleep
```

## 🛠️ Tools

The model calls these by itself. Data tools run in a background task and draw a card while the AI keeps talking. Ask for several things at once ("gold price, today's weather and the news") and the cards queue up: each comes to the front when the voice gets to it, and the AI's words reach the screen as the speaker says them, not when they arrive (T210). The same lookup asked again within its refresh time (weather 10 min, fuel 30 min, news 5 min, quotes 1 min) is answered from memory - no new HTTPS round trip. Weather for any of the 77 Thai provinces takes ~3 s: their coordinates are built in (no geocoding request), and a lookup someone is waiting for runs above the screen animation.

**Interpreter and meeting notes (T212, ES3C28P + ESP32-P4).** "Be my Japanese interpreter" switches the board to a Gemini 3.5 Live Translate session: it speaks the translation of every sentence it hears, with captions of both sides; a tap swaps the direction, "หยุดแปล" brings the assistant back with the same conversation. "Take the meeting notes" switches to Gemini 3.5 Transcribe Live: live captions, the text saved under `agent/meetings/`, and the assistant summarises it afterwards (`meeting_notes read`). Stock fundamentals now cover debt, cash, margins, ROE and the analysts' target, converted to the quote's currency (TradingView reports Thai companies' statements in USD) (T211).

**Japanese, Chinese, Korean and accented Latin / Cyrillic on the screen (T213, ES3C28P / ES3C35P).** The interpreter's captions and the cards now show the language's own characters (they were blanks): Japanese (kana + 4,425 kanji), Simplified Chinese (the 3,755 common characters), Korean (2,350 Hangul syllables), French, German, Spanish, Italian, Portuguese, Vietnamese, Turkish, Polish, Russian, and pinyin / romaji readings - mixed with Thai on one line. The Chinese and Korean fonts are subsets of the /efont/ bitmap fonts that ship with LovyanGFX ((c) 2000-2003 /efont/ The Electronic Font Open Laboratory, BSD-style licence), the Latin and Cyrillic letters are rendered from Noto Sans ((c) 2012 Google Inc., Apache License 2.0), Japanese uses LovyanGFX's IPA Gothic unchanged. Cost: +534 KB of flash (253 KB left). Not on the ESP32-P4 yet.

**Anticipation results in US dollars (T225, ES3C28P + ESP32-P4).** `market_anticipation` now keeps an account — balance, spread in points, lot size and leverage (defaults 1000 USD, 32 points, 0.01 lot, 1:2000; change with `config` `set: "balance=…,spread=…,lot=…,leverage=…"`). The summary gives the finished trades' total in USD after the spread and the balance it leaves, each trade's dollars beside its R; `analyze` adds what the stop would cost, what the target would pay, the spread, the margin and the risk as a percent of the balance; a NOTIFY says the same in one line. The 30-day record (`antic_track.json`, now v2) also keeps each day's price move, filled in once from the kept views, so the summary adds `history_usd`: the last 7 days (or the period asked, up to 30) day by day in R and USD with the total and the balance. Counted for gold, silver, BTC/ETH and USD forex pairs; anything else stays in R (no guessed contract size or rate).

**The interpreter now starts when the assistant says it has (T251, ESP32-S3 boards).** A user's log showed the request misheard ("แอดมินเพจภาษา"). The assistant answered "I've turned on the interpreter, Thai to English", the same words it had used a minute earlier after a real tool call, but this time it never called `live_translate`, so nothing was translated. At the end of each reply, the board now checks for such a claim. If the interpreter is neither on nor about to start, the board starts it with the languages the reply named (or the last pair, or Thai to English), as if the tool had been called. The message the assistant gets when the interpreter ends also tells it to call the tool every time. The console command `live said <text>` tries the check without the model. The ESP32-P4 has its own copy of this code and is not changed yet.

**Spotpear 1.54: two BOOT presses on the home face open the settings window (T250).** Until now, only a voice command opened the one-key settings window. One press on the home face now waits 0.4 s for a second press before it talks or wakes the assistant. It still acts at once while an alarm rings or the assistant is speaking, so stopping them is not held back. Checked on the board with the new console command `keys press [1-3]`, which stands in for the key.

**The assistant knows what the screen shows and can change every setting (T248, ESP32-S3 boards).** Asked to close a window, the assistant sometimes said it had, while the window stayed open: it had no way to see or change the screen. Two new tools fix that. `screen` tells it what is showing, closes it (back to the home face) or opens settings, the radio player or the language window. `settings` reads every setting with the values each one takes and changes one at a time, through the same checks ESP32-AI Studio uses: the assistant's voice volume, the model, the language, clock themes, the home face, the wake word, Google Search and more. It refuses the Wi-Fi network / password and the API key, and a word where a number belongs. On the Spotpear 1.54 without touch, "เปิดหน้าต่างตั้งค่า" opens a settings window worked with the BOOT key alone, as on the Xmini-C3: press once for the next item, twice to change it (saved at once), hold to leave. It has 14 items: radio and voice volume, brightness, mic and its sensitivity, home face, wake word, assistant profile, language, screen rest, clock theme, rotation and device info. Checked on the board from the console, and the user has tried the keys by hand: they work.

**Spotpear 1.54: the interpreter on the BOOT key, more ways to say "stop" (T247).** On a board without touch, the interpreter now runs on the BOOT key. While it translates, one press swaps the languages and two quick presses stop it. The assistant comes back, ready for a command such as "translate to Japanese" or "close the interpreter". Once stopped, one press goes back to the home face and closes the mode. Before, a press only closed the window while the interpreter kept translating. Spoken "หยุดแปล" was heard as "หยุดแป๊บ" ("hold on a second"). That counts as stop now when it is all that was said, along with "ปิดโหมดแปล", "ปิดโหมดล่าม" and "Turn off the mode". The on-screen buttons read "กด1 สลับ" / "กด2 หยุด". The radio once said something that sounded like the wake word and woke the assistant: on this board the wake word is not taken while a station plays (use BOOT).

**Spotpear 1.54: volume steps you can hear (T246).** At 20 % you had to put your ear to the speaker, at 50 % it was faint at 30 cm, and 70–100 % all sounded the same. The amplifier was not the problem. The volume mapped straight onto the codec's 0.5 dB steps from −95 to +32 dB (20 % = −70.5 dB, 50 % = −32 dB), and the radio could never be louder than the assistant's voice volume (70). On this board the codec now stays at −4 dB, and the voice and the radio are separate software gains on one curve: 100 / 70 / 50 / 20 % = −4 / −8 / −12 / −22 dB, measured on the board. The board's own mic can't find where the speaker starts to distort (the mic saturates first, right next to the speaker), so tell us if 100 % sounds distorted. The other ES8311 boards keep the old curve for now.

**Spotpear 1.54: the assistant hears you while the radio is on (T245).** With no touch screen the player is run by voice. But once the radio was on, the wake word never worked, and a BOOT press woke the assistant without it hearing a word. The speaker sits right next to the mic in the small box: the radio clipped the mic (0.93 of full scale), and even ducked to 12 % it read 0.58 against 0.04 for a voice in the room. The firmware ignores clipped audio while the radio plays, so every word was dropped. On this board the radio now goes silent while the assistant is awake, it listens for 10 s after the press (was 6 s), and one BOOT press on the player screen wakes it (it used to go back to the home face first). Then say "ปิดวิทยุ", "เพลงถัดไป", "เบาเสียงลง" and so on. The wake word still cannot be heard over the radio on this board (the mic clips), so use BOOT then.

**New board: Spotpear ESP32-S3-LCD-1.54 "muma", the little-horse desk toy (T244).** It has its own firmware (`pio run -e sp154`; release files `-factory-sp154.bin` / `-app-sp154.bin` from the next release). The Flasher's board scan used to say the board was not supported. Its pins come from xiaozhi's board file for it, and they match every pull-up and the I2C chip the scan found. It uses the Waveshare 1.54's 240x240 smartwatch screens (sound-wave or eyes face). The ES8311 is both the speaker and the microphone, as on the ES3C28P. Touch works on the "-Touch" units only; the board checks at boot and leaves the touch bus alone when there is none. The one BOOT key does everything: press to talk (or go back), hold 1.5 s for the mic on / off (the settings menu on touch units), hold 5 s to turn the board off (it lets go of the power latch on GPIO 3). With no touch, the "not set up" message says to set Wi-Fi and the API key from Studio or the Flasher app over USB. Battery level and charging come from GPIO 1 / 41. No car dash. The Flasher .exe 2.3.1 / .apk 2.2.2 and Studio name the board by its ES8311 on SDA 15 / SCL 14. Its pins 41 / 42 read pulled up like the XH-S3E-AI / Waveshare 1.54 pair, so before this the flasher would have offered those two (and the Waveshare firmware would be the wrong one); its touch-bus and SD pull-ups (11 / 7 / 21) now win. Flashed on the user's board after a full backup of its XiaoZhi 2.4.2: it boots, the codec, mic and battery read right; the panel colours, speaker and key are still to be checked by eye (wiki 29).

**Zigbee 3.0 on the ESP32-P4: experiment, not in a release (T243).** The P4 board's ESP32-C6 only gives the P4 Wi-Fi (ESP-Hosted over SDIO); Zigbee needs an 802.15.4 radio co-processor on a separate UART (an ESP32-H2 module, or the C6 with new firmware). `firmware-p4-zigbee/` builds the P4 firmware with Espressif's own Zigbee stack (esp-zigbee-lib 2.1.0) as a coordinator: 6.8 MB, in a partition table of its own with one 12.5 MB app slot (so no OTA updates for it, USB only; settings and LittleFS stay where they are) and a 64 KB `zb_storage` partition taken from the speech-model partition, console `zigbee start|open|close`. It is a firmware of its own: the coordinator code is a library of that folder, and the normal P4 firmware builds exactly as before (the same size as v4.9.24). The onboard C6 can be the radio with two jumpers on JP1 (pins 19-20 and 21-22), but only with new C6 firmware: the factory one has the radio co-processor part turned off. `firmware-c6-rcp/` is that firmware: ESP-Hosted 2.12.13 (the same Wi-Fi for the P4 as before) plus the 802.15.4 radio co-processor on the C6's UART pins, started at boot (1.3 MB of the board's 1.5 MB slot). It installs through the P4's USB with `tools/p4_c6_update.py`, and the normal P4 firmware works with it too. Both are on the test board: Wi-Fi and the AI work through the new C6 firmware; the Zigbee radio itself waits for the two jumpers. Device control by voice (`smart_home`) and a screen come later. Thread and Matter are not planned.

**Zigbee on the ESP32-P4 without wires: the coordinator runs on the C6 (T249, experiment, not in a release).** Instead of the JP1 jumpers, `firmware-c6-zigbee/` puts Espressif's Zigbee stack (esp-zigbee-lib 2.1.0) on the C6's own 802.15.4 radio, next to ESP-Hosted 2.12.13 (the P4's Wi-Fi as before). The P4 sends it text commands and gets JSON events back through ESP-Hosted's custom-data channel on the SDIO link it already has. So the P4 side needs no Zigbee stack: env `esp32p4-r3-zigbee` in `firmware-p4/` is the normal firmware with the stock libraries, the normal partition table and OTA, plus a `zigbee` console command (status, open/close for joining, list, on/off/level/colour, read, name, remove, reset). The C6 forms its own network, asks each new device what it is, binds it and sets up reporting, and keeps its network and device list in free flash after its factory partitions. The stack starts only when the P4 asks, so with the normal P4 firmware the C6 stays a plain Wi-Fi co-processor. The board's C6 has 1.5 MB app slots, so Bluetooth is off in this C6 firmware (the P4 never uses BLE). On the test board it forms a network, comes back to the same one after a reboot, and the AI keeps working while Zigbee runs. Because Wi-Fi and Zigbee share one radio, the C6 gives Zigbee priority only for the second or so it takes to form a network; a raised priority for a whole joining window cut the P4's Wi-Fi. Pairing a real device is not tested yet.

**The assistant pairs and controls the Zigbee devices: tool `zigbee` (T252, same experimental env).** Zigbee has no "scan for devices" the way Bluetooth does: the board opens its network for a while and a device in pairing mode (new out of the box, or reset) joins by itself. So "scan for Zigbee and connect" makes the assistant open the network (120 s by default) and tell you how to put the device in pairing mode. When the C6 has read what joined, the assistant says so by itself (maker, model, what kind of device) and asks what to call it. It also says when the window closed with nothing new, and it speaks a sensor's alarm (water leak, smoke, and so on). The tool lists the devices by kind, with their last values in plain units, and can switch, dim and colour them (`color` takes words such as red or warm, or a value like 2700K), read them, rename them, remove them, and turn a sensor's spoken alarms on or off. Names are kept on the P4, so Thai names fit; the C6 has room for only 31 bytes. Battery sensors sleep and don't answer a read, so the assistant answers from the last value the sensor reported. The console command `zigbee inject <json>` feeds a fake C6 event into the same code path, so the flow can be tested without a device. On the board, the assistant opened and cancelled pairing on request, kept answering while the network was open, and announced the empty window. With injected events it announced a plug, named it in Thai, read its 35 W, and spoke a water-leak alarm. Real devices are not tested yet. The normal P4 firmware does not change.

**Smart Life (Tuya) Wi-Fi switches, plugs and lights: tool `smart_home` (T253 on the P4 board, T254 on every ESP32-S3 board; ESP32-AI Flasher .exe 2.4.0 / .apk 2.3.0 set the keys in Settings > Smart Life, no commands).** The board cannot pair a Wi-Fi device itself: pairing gives the device the home Wi-Fi password and ties it to a Tuya account, so it stays the Smart Life app's job. The board then controls the devices through the Tuya Cloud OpenAPI, using the user's own free cloud project at iot.tuya.com. Thai accounts use the Singapore data center (since June 2025; older accounts may still be in Western America). The project needs the IoT Core API and the Smart Life account linked by scanning a QR code. The project's Access ID and Access Secret go in with the console command `tuya set <id> <secret> sg`. The secret is sealed with the board's SecretBox and never printed back. The tool is declared only once the keys are set. It lists the account's devices (name as in the app, type, online, number of channels, state), switches them on, off or toggles them, on one channel or all, and can set any other function by its code. After a command it reads the state back to confirm, and it reads a device's state on request. Requests are signed with HMAC-SHA256 as Tuya specifies, and the host tests check the signer against both worked examples in Tuya's documentation. On the board, a well-formed fake key reached the cloud over TLS and the board read Tuya's error correctly; the assistant told the user. The tool appears and disappears with the keys. A real account and switch are not tested yet. The free trial plan allows 26,000 API calls a month and 10 controllable devices. With this tool the experimental Zigbee env fills its app slot (160 B left).

**The screen dims by itself on the home face only (T242, every board).** Left untouched, the screen used to dim on any page: the interpreter, the meeting notes, menus, with the mic on or off. Now only the home face turns into the dimmed clock face. Other pages stay bright, and the clock comes back once you return to the face. A screen that opens by itself over the clock (a market signal card) is shown bright. While the radio player page is open, the screen no longer dims.

**Meeting notes on the screen, deletable, no repeats; interpreter captions in sentences (T241, ESP32-S3 boards + ESP32-P4).** The saved meeting notes repeated every sentence several times: in SMART mode, Gemini Transcribe Live sends the paragraph so far each time (sometimes re-worded), and the board appended each one. Now a new final that is the same paragraph again replaces it in the file, and each paragraph gets its own line with a blank line between paragraphs. On the language screen, "รายการประชุม" opens a list of the saved meetings (date, size). Tap one to read its text as written: the times are in colour, and you drag to scroll. From there, "สรุปให้ฟัง" asks the assistant for a summary and "ลบ" deletes the meeting (it asks first, and the meeting being recorded cannot be deleted). The assistant can delete too (`meeting_notes` action `delete`, one or all). The interpreter's captions now have a space where two English words, or Thai and English, meet. A new line starts where a sentence ends or the speaker starts again after a pause, so Thai no longer runs on as one line. Lines no longer start with a letter silenced by ์ ("ศุก" + "ร์"). Tested on an ES3C28P with typed transcripts and screenshots, but not yet with real speech.

**Phone scan / flash fixed (T240, ESP32-AI-Flasher.apk 2.2.1, .exe 2.3.0).** On a phone, the 2.2.0 board scan called an Xmini-C3 or an ES3C28P "not this board", and flashing an ESP32-S3 / C3 stopped at "the board does not answer" before anything was erased: Android reads the USB only when asked, so of a batch of I2C commands only the first reply came back. The app now sends them one at a time, and a scan that breaks off says so instead of judging the board.

**The Android Flasher does what the Windows one does (T239, ESP32-AI-Flasher.apk 2.2.0).** The flash tab has the "🔍 Scan board" button now: it reads the chip, flash, PSRAM, pins, I2C chips and boot log without writing anything, then shows the verdict and lets you send, copy or save the report (Downloads/ESP32-AI-Flasher). Before erasing, the app asks the board's own chips which model it is, so the Waveshare 1.54, XH-S3E-AI and SenseCAP Watcher no longer need picking by hand and a JC3248W535 never gets the ES3C35P firmware. It also stops when the image is bigger than the board's real flash, knows the original ESP32 / S2, and talks to boards behind a USB-serial chip (CH342 / CH343 / CH9102, CH340 / CH341, CP210x). Tested from the PC against a real ES3C28P and ESP32-P4; not yet on a phone.

**Interpreter fixes + a language screen (T238, ESP32-S3 boards + ESP32-P4; the screen on the S3 boards).** The interpreter's voice cut in and out (each piece played as it came, with no buffer), it sometimes repeated an old sentence (the mic still fed the model while it spoke: tested against the model, even its own voice 26 dB down was heard as Thai and translated again, over and over), and "หยุดแปล" did not stop it (the model heard a short "หยุดแปล" as "You" + "แปล"). Now the voice has a fixed 0.4 s buffer, the device interprets in turns (the translation waits until you stop talking and nothing goes to the model while it speaks), and it stops on the wake word (calling the assistant's name), on the stop phrase heard or translated ("Stop translating"), or on a button. The new language screen (💬 on the home face, or Settings → page 3) has the interpreter (pick the two languages, start, swap, stop, captions of both sides and who is talking), language lessons (start / pronunciation / review / end, asked of the assistant) and meeting notes (start / stop with the live text, summary / list); it opens by itself when a mode starts by voice. Slow and broken translations on a phone hotspot came from the network: the interpreter streams audio both ways without a break, and the framework's 5.7 KB TCP window carries only ~30 KB/s per direction at a hotspot's 150–200 ms round trip. While the speaker talks, the board now sends silence to the model (it only moves on while audio comes in). When the upload falls behind, the board starts a new session with the mic at 8 kHz. An experimental build with a 28 KB window (`firmware-s3-tcp/`, same sources) kept to real time on home Wi-Fi with 3–4× faster reads and writes and no loss of internal RAM. It has not been tried on a hotspot yet and is not part of the release. The stutter that came and went (smooth at first, then halting with captions a word or two at a time) came from the USB serial port, on every board. When the board was plugged into a PC with no program reading the port, Arduino 3.3's USB serial driver made each log line wait up to 400 ms, and the interpreter logs every second. In a measured test the assistant's loop stalled for up to 1.6 s; now log lines are dropped at once while nobody reads (21 ms), and Studio transfers are unaffected. Also new: you can talk over the translation (it pauses and takes your words, which used to be lost), it waits 1.2 s of quiet before speaking, and its buffer grows by itself when the network stalls. The interpreter sometimes failed to start ("could not connect to the model"): the board counted its own planned reconnect (entering the mode, swapping, switching the mic to 8 kHz) as a failure, so a single real drop made it give up. Planned reconnects no longer count. The switch to an 8 kHz mic now needs the upload to stay behind for a full second. On the screen, Start no longer waits for the assistant to answer first (it waited 14 s), and buttons next to the screen edge can be tapped right up to the edge. Swipe left or right on the language screen to move between the interpreter, lessons and meeting notes: the page follows your finger and three bars under the title show which mode you are on. The ESP32-P4 now has this screen too, sized for its 480x800 display and opened from a new "โหมดภาษา" icon in the settings carousel. The Waveshare 1.54 skips the three-tile page and uses shorter button words.

**SD card check and Format button in the Flasher (T237, ESP32-S3 boards + ESP32-P4; Flasher .exe 2.2.9 / .apk 2.1.8).** A 64–128 GB SDXC card comes formatted exFAT, which the board cannot read (its FatFs is built without exFAT; the card size itself is fine — FAT32 goes to 2 TB), and the board used to say only "no SD card". The firmware now reads the card's boot sector even when it does not mount and answers the new console command `sdinfo` (state ok / none / unreadable / error, file system, size, cluster size, free space). Tools → 💾 SD files in the Flasher shows it as "usable — no format needed", "needs a format: the card is exFAT", "no card" or "card problem", and the 🧹 Format button (after a confirmation) sends `sdformat confirm`: the board restarts and formats the card at boot as FAT32 with 32 KB clusters — also a card it could not read — keeping Wi-Fi and the API key, then the Flasher shows the result. Not yet tried with an exFAT card on a real board.

**Pick the home face: sound wave or eyes (T236, SenseCAP Watcher + Waveshare 1.54).** Settings → Display → Home face switches between the sound-wave circle and the animated eyes at once (console: `set facetheme wave` / `eyes`). Both are in the same firmware — the eyes add about 6 KB and the app still has ~210 KB free in its 5 MB slot. On the 240×240 screen the eyes are drawn at 0.72 size so they stay inside the Watcher's round panel; with the eyes a tap in the middle is the usual tap (stop / wake), and a red mic under the eyes shows the mic is off. Not yet run on a real board.

**SenseCAP Watcher checked against a customer's board scan; Flasher .exe 2.2.8 (T235).** The Watcher's Type-C port reaches the ESP32-S3 through a CH342 USB-serial chip, not the S3's own USB: the Watcher firmware now talks on UART0 (115200), so Studio and the Flasher can see it and set Wi-Fi / the API key over the cable. The USB-power signal from its I/O expander is low when USB is in (it was read the wrong way round). The Flasher's board scan tries the I2C pins of the boards it knows first: through a USB-serial chip each try takes ~1.5 s, and the Watcher's own pins came last, after the 30 s had run out, so the report said the board did not match. Chip, 32 MB flash, 8 MB PSRAM and every pin in the scan match the firmware. Not yet run on a real Watcher.

**ESP32-P4 without its SD card; Flasher .exe 2.2.7 / .apk 2.1.7 / Studio (T234).** With an SD card in the P4, the Wi-Fi password and API key are kept on the card (encrypted). Take the card out and the board has only the Wi-Fi name: it now says so on the screen ("the Wi-Fi password and API key are on the SD card that was taken out — put it back and restart, or tap the gear to enter them again"), and in the Wi-Fi menu the saved network shows "no password yet, tap to enter" and asks for it (before, tapping it just retried with an empty password). Without the card (or without `avatar/robot.pak`) the home screen shows the bouncy eyes of the other boards in your eye colour instead of the robot, with a note saying why. The Flasher .exe, the Flasher .apk and Studio now erase, write and check the flash 1 MB at a time: the bar moves from the first second (the P4's 15.8 MB "install all" used to sit at 0 % for 34 s and looked stuck) and writing is faster.

**New board: Seeed SenseCAP Watcher W1-A, 1.45" 412x412 round screen (T233).** It has its own firmware (`-factory-watcher.bin` / `-app-watcher.bin`). It uses the same 240x240 smartwatch screens as the Waveshare 1.54 (the sound-wave circle face instead of the eyes), drawn larger in the middle of the round panel. Turn the knob to change the assistant's volume in 5 % steps. Press the knob to talk (or go back), hold it 1.5 s for the settings menu, hold it 5 s to turn the board off. ES8311 speaker, ES7243E microphone, microSD, RGB LED and battery level work as on the other boards. No car dash, and the Himax camera is not used yet. **It builds but has not been run on a real board yet**; its touch screen is untested (the knob does everything). The board scan of Flasher .exe 2.2.6 names it (from its TCA9555 I/O expander / ES8311 codec on pins 47 / 48), and the .apk 2.1.6 lists it (wiki 28).

**Waveshare 1.54 firmware review & optimisation (T232).** Unused car-dash, `Eyes` and 320x240 UI code are omitted from `ws154` (flash drops from 98.0% to 94.0%, +212 KB headroom), and the unused RGB LED task is no longer started (+7 KB internal RAM). Waking from the dim clock face now takes a single tap anywhere on the screen without toggling the mic; holding PWR closes the Live session, flushes SD/NVS memory and puts the display, touch, IMU and audio chips to sleep cleanly before cutting power or entering USB deep sleep, with hardware key hints shown over every screen. Key interrupts are now IRAM-safe, `audioIn` idle CPU load is nearly halved (21.3% → 11.0%), nebula boot generation is ~3.6× faster (2.36 s → 0.65 s), IMU tilt rotates with the screen, and the 240x240 layouts for anticipation history, signal cards and navigation no longer overflow (wiki 27).

**Smartwatch-style music player on the Waveshare 1.54 (T231).** The radio / MP3 player on the 240x240 board is now laid out like a smartwatch app. A big round play button sits in the middle inside a ring. The ring fills as an MP3 song plays, and 40 ticks around it move with the sound: cyan on the left, magenta on the right, like the home screen. Previous and next are round buttons on either side. The volume has − / + buttons and a bar you can tap or drag. At the top are back, the time and radio off. Below them are the list button, a [วิทยุ | MP3] switch and an AI button that changes colour while the assistant listens, thinks or speaks. Tap the name to talk to the assistant. Swipe up or tap ☰ for the list page, with rounded two-line rows you drag to scroll; tap a row to play it. While the player is open, shake or flick the board to the left or right for the previous or next song (or station): the new name slides in from that side. The 320x240 boards keep their player (wiki 27).

**New board: Waveshare ESP32-S3-Touch-LCD-1.54 (240x240 screen) with a sound-wave circle face (T230).** It has its own firmware (`-factory-ws154.bin` / `-app-ws154.bin`). Instead of the eyes, the home screen shows a microphone in a glowing circle, with a burst of light around it and flowing waves out to both edges: cyan on the left, magenta on the right, over a dim nebula with twinkling stars. The panel runs with gamma curve 2.5 (the factory 2.2 looked pale; console `lcd test` shows a test pattern for comparing panel settings). When you talk, the left side swells; when the assistant talks, the right side swells. Tap the microphone to turn the mic off and on. The board's QMI8658 motion sensor turns the picture the way the board stands, a shake works like a tap, and picking the board up wakes the clock screen. The keys: VOL− and VOL+ change the voice volume (hold VOL− for the menu, hold VOL+ for the mic). PWR taps, and holding it 3 s turns the board off. The circle nearly fills the 240x240 panel and there are no conversation subtitles on this board (the board's own messages still show). The icons are hidden: tap the screen and four curved tabs appear in the corners for 5 seconds — Wi-Fi, settings, battery and alerts. The PWR key also turns the mic off and on (everything goes grey and the mic gets a red slash while it is off), and a sideways swipe opens the music / radio player. This board has no car dash / OBD-II. Every screen is drawn at the panel's own 240x240 size in a smartwatch style: a grid of big round icons for the settings, two-line rows for the menus, and seven full-screen watch faces for the clock. The menus and cards are shown scaled down. The Flasher .exe 2.2.5 and .apk 2.1.5 know the board (wiki 27).

**Board scan: I2C without pull-up resistors, time by the pins (T229, Flasher .exe 2.2.4).** The scan now also tries the pins that have no pull-up on the board, with the chip's own weak pull-up, so a board whose firmware relies on the internal pull-ups still shows its I2C chips (marked "no pull-up on the board"). Each pass gets 250 ms per pin pair, from 30 s to 150 s (it was a fixed 60 s, too short for 20 or more pulled-up pins), and the status shows how far it has got.

**The board scan finds the chips and names boards we do not support yet (T228, Flasher .exe 2.2.3).** On a Waveshare ESP32-S3-Touch-LCD-1.54 the scan reported no I2C chips: one of its chips answers the reserved address the scan used to rule out a line held low, so the whole bus was skipped. A bus is now one whose two lines rest high, and each address must answer three times. The report lists the chips found in words (codec, mic ADC, touch, IMU …) and names boards we know but have no firmware for yet (this one: ES8311 + ES7210 on SDA 42 / SCL 41), even after their first firmware is gone. The same check guards flashing, so a board of ours with such a chip is no longer refused.

**Flasher no longer freezes on a board with other firmware (T227, Flasher .exe 2.2.2).** With a board running another firmware (XiaoZhi on a Waveshare ESP32-S3-Touch-LCD-1.54) that never reads the USB console, the Windows Flasher froze for 2 s at each command and kept connecting and dropping. It now stays connected, shows "● เชื่อมต่อแล้ว · บอร์ดไม่รับคำสั่ง" (the board's log still comes) and sends commands from a background thread, so the window never waits on the port. The board scan also names the firmware already on the board and the board it says it is (e.g. "xiaozhi 2.0.5 · บอร์ด waveshare-s3-lcd-1.54").

**Floating number box (T226, ES3C28P / ES3C35P + ESP32-P4).** When the AI says a figure that matters — dollars or baht, a percent, R, a TP / SL count, degrees, a distance, minutes, litres, a clock time — the board picks it out of the spoken words itself (no extra tool, no extra tokens) and shows it in a see-through box under the eyes with a drawn icon (coin, arrow, target, stop sign, thermometer, clock …), green for a gain and red for a loss. It stays 9 s after the last new number, then fades out; one at a time: while the box is up the subtitle steps aside (the box takes its place, clear of the eyes) and comes back when the box has gone (on the P4, which shows no subtitles, the box floats over the robot). So a number missed by ear can still be read without asking again.

**Anticipation sees the day and its own record (T217, ES3C28P + ESP32-P4).** When the chart watch wakes the AI it is now shown the daily bars (TradingView D1, read once a day), today's high / low with where the price sits in today's range, the previous day's and week's highs and lows (PDH / PDL / PWH / PWL) with their distance in ATR, and its own results: the last 24 hours (with how many stops it has just hit in a row) and 30 days (kept by day in `antic_track.json`), with the app's line "if stops have been hit often lately, be more careful". The live stream also wakes the AI when the price touches PDH / PDL / PWH / PWL. This brings the board close to the Android app's watch.

**The anticipation history no longer freezes (T218, ES3C28P + ESP32-P4).** The history's statistics card re-read the whole history file from the SD card on every frame, which made the screen lag and could starve the network of memory (the price stream dropped with `esp-aes: Failed to allocate memory`). The board now reads the file again only when it has changed. The full reason shows on each card, and on the 2.8" screen the win / loss boxes, the NOTIFY badge and the entry / SL / TP row no longer overlap.

**Asking the AI for its forecast results no longer drops the network (T219, ES3C28P + ESP32-P4).** The results summary used to load all 240 of the AI's reasons into internal RAM at once (~51 KB per question, the same memory the encrypted connections need). It now tallies the reasons one at a time and keeps only the few it reads out; the summary text is unchanged, word for word.

**ESP32-AI Flasher scans any ESP32 board (T220, Windows .exe 2.2.0).** If a board you bought does not work, press "🔍 Scan board" on the flash tab (the board's name or shop link can go in the box above it). Without writing anything to the board, the app reads the chip, the real flash size, the PSRAM, which pins have circuits on them, the chips on its I2C buses (audio codec, touch, OLED, power chip ...), and the boot log of the firmware already on it. It then says whether our firmware fits and why, and saves a report in `Documents\ESP32-AI-Flasher\board-scans` to send us so the firmware can be made for that board. The Flasher also refuses an image larger than the board's flash (an 8 MB board used to "flash fine" and then never boot), and it now recognizes the original ESP32 and boards with a CH340 / CP2102 USB chip. Before flashing, it also asks for the chip that board model must have on its own pins, and stops if it does not answer: another 3.5" board with an AXS15231B screen chip once took the ES3C35P firmware and showed coloured noise. The scan report now says when the firmware of a different board is installed.

**New board: Guition JC3248W535 (ESP32-S3, 3.5" AXS15231B screen) (T221).** It has its own firmware now (`-factory-jc3248w535.bin` / `-app-jc3248w535.bin`): screen, touch, speaker, SD card and battery. The board has **no microphone**; for voice, connect an I2S mic (INMP441) to IO15 (SCK) / IO16 (WS) / IO7 (SD). Without one it still does typed chat from the app, radio and the info screens. The Flasher picks this board by its touch chip. Not yet tested on a real board (wiki 26).

**Lessons in Thai, word cards on time (T224, ES3C28P + ESP32-P4).** For a learner who is new or at A1–A2, the tutor now explains, praises and asks in Thai and uses the language being learned only for the words and sentences it teaches (B: short simple sentences, explained in Thai; C: mostly the language learned). A new word goes on the screen before the tutor says it (the card used to show up a turn late, after the learner had repeated it).

**Interpreter and lessons stay on (T223, ES3C28P + ESP32-P4).** A language lesson's teaching rules now sit in the assistant's system prompt for as long as the lesson runs (they used to come with a tool result that the context window's sliding window dropped a few minutes in, so the assistant stopped teaching); starting or ending a lesson opens a new session with the recent conversation carried over. The context is compressed at 15,500 tokens down to 12,500 (was 13,000 → 10,000, which left only a few hundred tokens of conversation above the ~9.8k-token prompt). After the interpreter ended, a short leftover of its voice could stay below the playback buffer and leave the board "speaking" with the mic shut; that tail now plays out, and translations play as they arrive. The serial log shows what each mode heard and said.

**Inverted colours / a white background (T222, Flasher .exe 2.2.1 / .apk 2.1.4).** Some batches of the same board have a screen that needs the opposite colour setting. On the settings tab, under "เครื่อง", press "🌓 สลับสีจอบอร์ด": the colours flip at once and the board keeps the setting (on the board itself: ⚙ → หน้าจอ & พักหน้าจอ → สลับสีจอ).

**Anticipation audit (T216, ES3C28P + ESP32-P4).** Each time the chart watch wakes the AI, a board with an SD card adds one line to `agent/antic_audit/YYYY-MM-DD.jsonl` (kept 30 days): the events that woke it, every timeframe's trend, range position and levels as the AI saw them, which of those levels the stop and target sit on, and the AI's full reasoning - so an alert such as "sell at resistance" can be checked against the chart afterwards (`antic_audit.py` on the PC joins it with the TP / SL outcomes).

**Larger text + colourful lesson cards (T215, ES3C28P).** The 2.8" screen's Thai UI font is now TH SarabunPSK Bold 24 / 28 px (was TH Sarabun New 20 / 26 px, whose small text had a 7 px x-height), with crisper edges; Latin-extended / Cyrillic letters follow in Noto Sans Bold. The language lesson has its own cards: the word in a coloured panel (Japanese / Chinese / Korean drawn twice the size) with its reading, meaning and review dots; the drill with a progress bar, a pulsing mic and a score ring; the level medallion with icon tiles (streak, words, due, pronunciation); a summary with stars and a score per sentence. The P4 keeps its text cards.

**Language lessons (T214, ES3C28P + ESP32-P4).** "Teach me Japanese": the assistant is the teacher and the board keeps the learner's profile on the SD card - level (A1-C2), study streak, up to 300 saved words with a spaced-review schedule (1, 2, 4, 8, 16 days). New words and sentences appear on a card (in their own script on the ES3C28P, as the reading on the P4); a word quiz moves each word along the schedule; a **pronunciation drill** switches the board to Gemini 3.5 Transcribe Live in that language, shows one sentence at a time and scores what it heard against the sentence (two tries, a tap skips), then the assistant gets the scores and teaches the sentences that scored low. Listening practice hides the assistant's captions. The score says how much of the sentence came across, not how native the accent was. Not yet tried with real speech.

<details>
<summary><b>All 42 tools</b> (36 without the optional finance pack)</summary>

| Group | Tools |
|---|---|
| **Memory** | `save_memory` · `save_relation` · `recall_memory` · `forget_memory` · `recall_conversation` |
| **Time & tasks** | `set_timer` · `set_reminder` · `list_reminders` · `cancel_reminder` · `add_task` · `list_tasks` · `update_task` |
| **Assistant & device** | `about_me` (who it is + everything it can do, built at call time from its real tools; 3.5 MB PSRAM playback buffer + TCP flow-control backpressure lets it speak 2–3 min replies cleanly to the end) · `get_device_status` · `configure_assistant` · `list_assistant_options` · `set_volume` · `set_brightness` (level or +/- change) · `configure_device` (mic, sleep, clock mode) · `rest_screen` (clock now) · `play_radio` / `stop_radio` (Internet radio) · `mute_microphone` · `control_led` · `go_to_sleep` · `device` (only with `agent/devices.json`) · `vehicle` (dash open / close, live values, health + trip, `scan` / `explain` / `clear_codes` trouble codes) |
| **Live data** 🖼️ | `get_weather` (Open-Meteo + PM2.5, IP location by default) · `get_oil_price` (Bangchak) · `get_market_quote` (TradingView) · `convert_currency` · `get_news` (Google News) |
| **Utilities** 🖼️ | `calculate` · `convert_units` (incl. Thai ไร่/งาน/ตารางวา, บาททอง) · `get_world_time` (DST-aware) · `get_location` · `search_knowledge` (Wikipedia th/en) · `notes` |
| **Water** 🖼️ | `water` — measured river level per province (bars by % of the bank, a 2-day graph for one station), 24 h / 3 / 5 / 7-day rain, the top 8 provinces nationwide for rain or river level, storms near Thailand, from ThaiWater (คลังข้อมูลน้ำแห่งชาติ); `set water 0` turns it off |
| **Finance pack** 🖼️ | `market_overview` (+ crypto Fear & Greed) · `market_analysis` (RSI, MACD, EMA, ADX, multi-timeframe, P/E, dividend) · `market_chart` (candlestick chart from real history: trend, support / resistance, EMA, RSI, MACD, ATR, Bollinger; `compare` = correlation; `view: smc` = order blocks, FVG, liquidity, BOS / CHoCH from the author's own SMC indicator; `view: signals` = a five-strategy vote on 1-4 timeframes) · `market_sentiment` (US stock fear & greed computed on the board, crypto Fear & Greed + Binance long / short, US / Thai inflation, rates, jobs, GDP) · `market_scan` (gainers / losers / volume / RSI, TH-US-crypto) · `economic_calendar` (ForexFactory, Thai time) · `position_size` · `price_alert` (price, RSI level, MACD / EMA cross, SMC CHoCH) · `market_anticipation` (anticipation watch, like the phone app's `trading_signal_anticipation`: real-time: one TradingView websocket kept open gives the live price and M1 bars; 62 factors across 15 groups on M1 / M5 / M15 / H1 / H4 plus live events between candle closes (a key level reached, a fast move) wake an analyst on the Gemini Live model (function call, no request budget) that answers NOTIFY / SKIP with stop + target; a told signal reaching TP / SL is announced at once; the board re-checks the rules (stop ≥ 1 ATR, reward : risk ≥ 1:1, never against H4 / H1 / M15), speaks only a NOTIFY, tracks whether target or stop came first, and shows active watches + full anticipation history via the 🔔 button — ES3C28P + ESP32-P4) |
| **Web search** | No general web search by default: Google Search grounding needs a key with a Search allowance (free-tier projects have none — `set search 1` to enable on a paid key). Current events go through `get_news` (Google News, last 7 days first), facts through `search_knowledge`. DuckDuckGo was evaluated and is not usable (no free search API; the HTML page blocks automated requests). |

All data sources are free and key-less; every HTTPS connection is certificate-verified.
Results say **when** a figure is valid, so the assistant does not call old data "today": `as_of` on every live-data result, the fuel price's effective date, market open/closed + quote time, news publish time.
Market data comes from TradingView's public scanner endpoint (unofficial) and is **read-only** — the assistant cannot place trades or connect to a broker. **For information only, not investment advice.**

Details and timings → [wiki/11-Data-Tools-and-Cards.md](wiki/11-Data-Tools-and-Cards.md) · [wiki/09-Assistant-Profiles-and-Tools.md](wiki/09-Assistant-Profiles-and-Tools.md)

</details>

## 🏗️ Architecture

```mermaid
flowchart LR
    MIC[🎙️ MEMS mic<br/>ES8311] -->|I2S 24 kHz → 16 kHz<br/>VAD + AGC| AG
    subgraph ESP32-S3
        AG[AgentController<br/>state · fallback · tools]
        IO[geminiIO task<br/>WebSocket + TLS]
        WT[webTools task<br/>HTTPS data tools]
        MEM[(Memory<br/>BM25 + graph<br/>SD / LittleFS)]
        UI[UI task<br/>eyes · cards · menus]
        AG <--> IO
        AG <--> WT
        AG <--> MEM
        AG --> UI
        WT --> UI
    end
    IO <-->|wss://| GEM[☁️ Gemini Live API]
    WT -->|https://| DATA[☁️ Open-Meteo · Bangchak<br/>TradingView · Wikipedia ...]
    AG -->|24 kHz PCM| SPK[🔊 Speaker]
    UI --> LCD[📱 2.8″ touch LCD]
    PC[🖥️ ESP32-AI Studio] <-->|USB serial<br/>TAG + JSON| AG
```

- **Models:** preferred Live model → `gemini-3.8-live` → `gemini-3.8-live-extended-thinking` (its tool calls currently fail on Google's side) → `gemini-3.1-flash-live-preview`; text tasks use `gemini-3.5-flash-lite` → `gemini-3.1-flash-lite`. Quota / overload / auth errors are classified and each model cools down separately.
- **Memory budget:** audio rings, the LCD sprite, WebSocket frames and all TLS buffers live in PSRAM, keeping ~85 KB of internal RAM free under full load. Since T119 every TLS object goes to PSRAM when internal RAM drops under 32 KB, the JSON parsed during a session and the long-lived queues live in PSRAM, a PSRAM allocation never falls back into the last 24 KB of internal RAM, and the daily update check waits for room (`[Health]` and `diag` show the largest free block).
- **Tokens:** local VAD, context compression and auto-sleep keep usage well under the 65k tokens/min Live limit.

Full design → [PROJECT_ARCHITECTURE_SPEC.md](PROJECT_ARCHITECTURE_SPEC.md)

## 🖥️ ESP32-AI Studio

| Tab | Highlights |
|---|---|
| 📜 Debug log | Colour-coded live log, regex filter, copy/save, console with history |
| 💬 Chat | Type to the assistant; it answers through the board's speaker |
| ⚙️ Settings | Wi-Fi scan, API key + self-test, profile / voice / personality, models, Search, mic sensitivity, finance tools, import/export (no secrets) |
| 🧰 Tools | Record what the AI hears (waveform + WAV), speaker test, run any of the AI's tools, eye emotions, memory tools |
| 🖥️ Screen | Live mirror of the LCD — click to tap, drag to swipe, right-click to long-press |
| 📊 Status | Session, models & cool-downs, tokens/min graph, RAM, storage, battery |
| 🔧 Firmware | Build, build + upload, host unit tests, update over Wi-Fi, **create / back up / restore the release signing key** (one button each) |
| 📻 Radio | Station list: play / stop, add, edit, delete, reorder, reset to defaults, test a stream URL from the PC |

Copy/paste works with both Thai and English keyboard layouts. Docs → [wiki/10-PC-Studio-App.md](wiki/10-PC-Studio-App.md)

## 🧪 Tests

Portable modules (memory, tools, scheduler, tasks, personas, model fallback, calculator, units …) are tested on the PC:

```bat
host_tests\run_tests.bat
```

77 suites · 2,945 checks · needs Visual Studio Build Tools (`cl.exe`) and one `pio run` first (for ArduinoJson).
Linux / macOS / CI: `bash host_tests/run_tests.sh` (g++ or clang++).

The phone app has its own JVM tests (58: the console parser and settings, the phone link incl. a real Wi-Fi handshake, Google Maps parsing, and the flasher against a simulated ESP32-S3 ROM bootloader with a virtual 16 MB flash):
`cd tools/mobile_app && ./gradlew :esp32:testDebugUnitTest`. The app builds without Kotlin warnings. A new PC or a fresh Windows install gets a new
debug signing key, so uninstall the old app from the phone once, or copy back the old `~/.android/debug.keystore` ([wiki 17](wiki/17-Mobile-Flasher.md)).
The Gradle daemon ("OpenJDK Platform binary" in Task Manager) exits after 15 idle minutes; `gradlew --stop` ends it at once.

## 📁 Project layout

Only the documentation is on GitHub; these folders stay on the maintainer's PC (T178).

```text
src/agent      AgentController (the brain: setup/loop) + AgentSession (Wi-Fi, Live session, fallback, tool calls),
               AgentMic (VAD/AGC), AgentRoutines (sleep, reminders, consolidation), AgentDevice (status, device, radio),
               AgentTools, WebTools + WebToolsExtra (data tools), Personas, Scheduler, TaskList
src/ai         GeminiLiveClient (geminiIO task), TextModelClient, ModelFallback, root CAs
src/ui         Eyes, FaceScreen, CardScreen (data cards), menus, Thai keyboard
src/audio      AudioManager (I2S), ES8311 driver, resampler
src/memory     MemoryStore (BM25 + graph), EpisodicLog
src/display    LovyanGFX config, touch driver, Thai fonts 26/20 px
src/system     I2C bus, storage (SD / LittleFS) · src/util  UTF-8, calculator, units, time, JSON helpers
src/phone      phone app link: GPS, Google Maps turn-by-turn, spoken turns (USB / Wi-Fi, paired over USB) + src/ui/NavScreen
src/vehicle    vehicle dash: readings, dash model, simulator, ELM327, Honda K-Line, UART / BLE links (+ src/ui/DashScreen)
tools/pc_app   ESP32-AI Studio (Python + Tkinter + pyserial)
tools/mobile_app  Phone app "Personal AI Bot": the Jarvis assistant (composeApp, from the PersonalAIBot project; TradingView only, no MT5; on-device wake word "Hey Jarvis" or your own word, e.g. Thai "จาวิส", trained with your voice, that lets go of the mic when another app opens the camera or records;
               Always Live = the 3D avatar only, no drive / control mode, no Accessibility or notification listener since 2.2.0 / T182, so Play Protect lets the APK install) + the ESP32 board screen
               (esp32 module: USB OTG flasher, Studio-like status, log, settings, chat, GPS for the board)
tools/         gen_thai_font.py, gen_root_ca.py
host_tests/    PC unit tests
wiki/          Obsidian knowledge base (Thai): hardware, setup, protocol, UI, memory, troubleshooting log
media/video-series  The promo / teaching video series (not firmware): PLAN.md, one folder per episode (clip + title / SEO /
               voice-over text), the Remotion project that renders the clips, the narrator robot renderer (tools/make_avatar.py)
```

## 📚 Documentation

| | |
|---|---|
| [00 Home dashboard](wiki/00-Home-Dashboard.md) | Index and change log |
| [01 Hardware](wiki/01-Hardware-ES3C28P-Pinout.md) · [02 Installation](wiki/02-Installation-and-Setup.md) · [03 Libraries](wiki/03-Libraries-and-Dependencies.md) | Board, setup, dependencies |
| [04 Architecture](wiki/04-System-Architecture.md) · [05 Gemini Live protocol](wiki/05-Gemini-Live-API-Protocol.md) | How it works |
| [06 Eyes & Thai UI](wiki/06-Avatar-and-Thai-UI.md) · [08 Long-term memory](wiki/08-Long-Term-Memory-GraphRAG.md) | Face, menus, memory design |
| [09 Profiles & tools](wiki/09-Assistant-Profiles-and-Tools.md) · [11 Data tools & cards](wiki/11-Data-Tools-and-Cards.md) · [20 Tool & command list](wiki/20-Tool-Command-Reference.md) | What the assistant can do (every tool with example phrases and console calls) |
| [10 PC Studio](wiki/10-PC-Studio-App.md) · [07 Troubleshooting log](wiki/07-Troubleshooting-Log.md) | Tools and 40+ solved problems |
| [12 Internet radio](wiki/12-Internet-Radio.md) | Streaming, mixing/ducking, voice wake over music |
| [13 Firmware update (OTA)](wiki/13-OTA-Update.md) | Over Wi-Fi from GitHub Releases, verified, automatic rollback |
| [16 Vehicle dash](wiki/16-Vehicle-Dash.md) | OBD-II (wired ELM327; Bluetooth LE in the release firmware since T118), Honda K-Line, simulator; wiring, layouts, the `vehicle` tool, RAM budget |
| [19 ESP32-P4 firmware](wiki/19-ESP32-P4-JC4880P443C.md) | Separate firmware for the Guition JC4880P443C (ESP32-P4 + C6, 4.3" MIPI-DSI): `pio run -d firmware-p4`; the assistant sees through the OV02C10 camera (tool `camera`, T133), RS485 Modbus RTU tool (T131); first run on the board (rev v3.2 → default env `esp32p4-r3`, ESP32-C6 radio firmware update over USB: `tools/p4_c6_update.py`, T147); volume 100 % = −6.5 dB, no more DAC boost past 0 dB, radio and voice volumes independent, `sdformat` (T148); now a full assistant: no vehicle dash, portrait 480x800 UI, the phone app's pet robot (pre-rendered with Godot, live eyes; `tools/p4_avatar/`), a 90s-style radio / MP3 player, tool results as the phone app's scene: the robot raising a hologram window, its words in a bubble, on black (T149); bigger text everywhere (34 / 26 px), the finance cards in the same style, ten review fixes (T150); a `day_trade` tool on TradingView candles (opening-range breakout with entry / stop / target / size, a replay of past sessions + a simulation, daily chart setups; ideas from day-trader-skill, MIT, rewritten) and no phone navigation (T151); no subtitles on the home screen, only system notices (T152); the mic no longer feeds the room to the AI (a stricter VAD, speech held back until it is clearly a nearby voice, no blind follow-up streaming, no forced answers to noise or its own echo) and the "Hi ESP" wake word measured on the board (T153); a short wake chime the moment "Hi ESP" is heard instead of a spoken greeting, so a false wake no longer makes the AI talk (T154); ESP32-AI Studio and the phone app work with both boards: the firmware names its chip in `config`, Studio builds / uploads the right project and mirrors the 480x800 screen, the phone app flashes the P4 (bootloader 0x2000, 6 MB app) and picks its files, and one release carries both boards (`-factory-p4.bin` / `-app-p4.bin`, which the P4 updates itself from) (T155); the 7 clock faces of the S3 on the P4's power-save screen, laid out again to fill the 4.3" portrait panel (Oswald 180/120/64 px digits, Thai text in the largest size that fits) (T156); the clock face in 3 bands: tap the middle to wake the assistant, tap or swipe the top / bottom band to cycle through the faces (T157); the home screen in 3 bands: the status bar (no gear, battery at the right) opens the settings as a 3D carousel of picture icons over the home screen (tap or pull down, drag to turn, tap to open), the robot in the middle, a mini music player at the bottom that expands to the full player (T158), with the robot standing in front of it on the info cards (T159); the missing tools as a few combined ones (+2.5 KB of declarations): chart patterns (harmonic, Elliott, deep score), squeeze / breakout scans, a combined verdict, a signal journal with chart watches, reminders that give the AI a job, and background research jobs on the text model (T160); a boot splash of the "AI / GEMINI LIVE" picture with light moving over it (rings, sparkles, a loading light) at 20 fps while the system starts (T161); a 16 KB stack for the web tools task, which the new finance tools needed (T162); a richer get_weather - wind direction, UV, sunrise/sunset, moon phase, the next 12 hours' rain, the place's own time zone, the last good answer when a lookup fails - and a six-box weather card (T163); a review of the P4 firmware with all ten findings fixed - background jobs that cannot hang or crowd out the conversation's lookups, no duplicate signals in the journal, a size limit on it, and smaller UI fixes (T164); everything left untested checked on a steady network - watches that fire, candle cards (an EMA line no longer runs past the chart), the journal trim (T165); `wifi off` / `wifi on` console test for stale weather cache (T166); Wi-Fi RF diagnosis verified on the board (the `CA-C03` ceramic antenna sits behind the 4.3" LCD steel backplate: `-60 dBm` front vs `-45 dBm` rear) plus six deep-review fixes across `about_me` hardware identity / opt-in `control_led`, CPU-to-PSRAM cache sync before hardware JPEG DMA, shared JPEG decoder for `ui open splash`, atomic `TextModelClient` queue busy state + background-job isolation from consolidation, `Camera`/`WakeWord` error-path cleanup & `MAP_FAILED` check, and recursive I2C bus locking across GT911 touch and camera SCCB (T167); fixed a permanent board freeze during stalled nationwide ThaiWater gzip streams (`TINFL_FLAG_HAS_MORE_INPUT` zero-padding infinite loop in ESP32 ROM `miniz` at priority 4), rejected truncated station arrays instead of caching partial rankings, aborted in-flight web lookups immediately on server tool cancellation / sleep, and suppressed false 8 s no-reply warnings & idle auto-sleep while a web tool is running (T168, both P4 and S3); a new battery gauge: the P4 no longer shows "USB" after the cable is pulled, the percent no longer jumps on plug / unplug (T170, both boards) |
| [21 2D / 3D animation on the ESP32-P4](wiki/21-P4-2D-3D-Animation-Research.md) | Research notes: what the PPA can and cannot do, the hardware JPEG decoder, software 3D (a3d, tgx), LVGL, Lottie, and why the pre-rendered robot is the best value |
| [18 Phone link & navigation](wiki/18-Phone-Link-Navigation-Plan.md) | Phone GPS on the dash, Google Maps turn-by-turn on the board, the assistant says each turn, "navigate to …" by voice (Wi-Fi / USB) |
| [17 Phone app](wiki/17-Mobile-Flasher.md) | Android app over a USB-C cable: flash (update keeping settings, verified downloads), status, log, settings, chat |
| [23 Video series](wiki/23-Video-Series-Plan.md) | The promo / teaching series (v2, 2026-11-07): 51 vertical episodes (34 + a TOOL playlist of 11 that follows one investing tool of the phone app from the question to the spoken answer, in 7 stages; TOOL-11 is a 2:55 deep dive into the anticipation alert: 5 timeframes, 115 factors, the AI woken to decide; CORE-10 is a 2:56 deep dive into the wake word on the board and the phone, also cut without the voice-over plus a timed `.srt` script for the user's own voice; CORE-11 is a fair in-depth review against xiaozhi-esp32, plus a voice-free motion graphic of both circuits), all rendered with an AI voice-over (Gemini Live through `scripts/make-vo.mjs`, each take checked against the script; sound effects, no music; 45 of them generated from data files by `media/video-series/remotion/src/engine/`) in 6 playlists (shared AI deep dives · Android app · ESP32-S3 · ESP32-P4 · mini boards · investing tools), the origin story (the PersonalAIBot investing assistant → voice with Gemini Live → real-data tools → the board), the P4 avatar robot as narrator, `media/video-series/` |

## 🔒 Security & privacy

**Where your Wi-Fi password and API key live**

| Place | Contains secrets? |
|---|---|
| Source code in this repo | **No.** Secrets are typed on the device (touch menu or Studio), never into the code. |
| `include/secrets.h` (optional build-time defaults) | Only if you fill it in — it is **git-ignored**, so it is never uploaded. `secrets.example.h` holds placeholders only. |
| Firmware binary (`.pio/`) | Only if you used `secrets.h`; the build folder is git-ignored. |
| The SD card — `agent/secrets.json` (or the board's NVS flash when no card is inserted) | **Yes, encrypted** — AES-256-GCM with a key derived from this chip's factory MAC + unique-ID eFuses (`src/app/SecretBox.*`). The file opens only on the board that wrote it (moving the card to another board = set up again with `ai-setup.txt`); reading the card on a PC shows no secrets. A plain `ai-setup.txt` is overwritten and deleted right after import. Older plain-text copies are wiped automatically once (including the Wi-Fi driver's own copy, now disabled with `WiFi.persistent(false)`). |

- This is not full flash encryption: someone who has your board **and** this firmware could still derive the key. Use a dedicated API key and rotate it if the board is lost.
- Neither the firmware nor the Studio ever prints the API key or Wi-Fi password; `config` shows only a masked hint and `secretsSealed`. Exported settings files contain no secrets; voice recordings (`recordings/`) are git-ignored.
- Audio is streamed to Google's Gemini API while the mic is open. Memory and notes stay on the board's SD card / flash.
- The Gemini key is sent in the `x-goog-api-key` header (never in a URL). Data tools only use certificate-verified HTTPS; plain `http://` is refused.

## 🧑‍💻 For developers

- **Fork & build:** `pio run` builds from a clean clone — no `secrets.h` needed. Settings live in NVS (`src/app/Settings.*`), so your own keys never touch the source tree.
- **Add a tool:** declare it in `AgentTools::addDeclarations` (`src/agent/AgentTools.cpp`); network tools go in `src/agent/WebToolsExtra.cpp` and draw a `CardData` (see [wiki/11](wiki/11-Data-Tools-and-Cards.md)).
  A rarely used tool can be added with `box(...)` instead of `declare(...)` (same arguments): it becomes one short line in the description of the `use_tool` toolbox, about a third of what a full declaration costs on every turn, and the model calls it as `use_tool {name, args}` (T209, ES3C28P + ESP32-P4 — [wiki/09](wiki/09-Assistant-Profiles-and-Tools.md)).
- **Test without a board:** `host_tests\run_tests.bat`; on a board, every tool can be called from the Studio's 🧰 tab or the serial console (`tool <name> {json}`).
- **See the Live API conversation:** `trace on` on the serial console prints one `[Trace]` line per server event (transcripts, tool calls, `generationComplete` / `turnComplete`; audio chunks only counted) and per JSON message the board sends (`trace off` to stop, not saved) — how a doubled answer after tool calls was tracked down ([T071](wiki/07-Troubleshooting-Log.md)).
- **Publishing a release:** bump `FIRMWARE_VERSION` in `src/app/AppConfig.h` and `firmware-p4/src/app/AppConfig.h` (the same version: one release carries both boards, T155) → commit → `git push` → `python tools/publish_release.py`. The script builds the factory image (`tools/make_release.py`), creates the GitHub Release as a draft, uploads the factory image and the OTA `-app.bin` (each with a `.sha256`) and the Android phone app `PersonalAIBot-Mobile.apk` (built automatically when an Android SDK is installed; no keystore needed — it is signed with the SDK's debug key unless you made your own with `--create-keystore`), publishes it and re-downloads it to check the sha256. The host tests run before anything is published (`--skip-tests` only on a PC without a compiler). Releases here are **immutable**: a published version can never get new files or reuse its tag, so every release needs a new version number. (`--dry-run` only checks.) Wi-Fi password and API key need no release keys at all: they stay on the board's SD card, sealed with a key derived from that board's chip (another card or another board = set them again), and OTA updates keep them. **Optional — signed OTA updates:** ESP32-AI Studio → 🔧 Firmware → **🔑 สร้างกุญแจ** (or `pip install cryptography` → `python tools/ota_keygen.py`) → commit `src/app/OtaPublicKey.h` and back up the private key it prints (outside the repo) — boards built with that key install only updates signed with it ([wiki 13](wiki/13-OTA-Update.md)).
- **CI:** [`.github/workflows/firmware.yml`](.github/workflows/firmware.yml) does the same on GitHub Actions but is manual-only for now (*Actions → Firmware → Run workflow*); the release job waits for the host-tests job. `tools/make_release.py` refuses to run while `include/secrets.h` holds real values and scans the image for API-key-like strings.
- **Docs:** the `wiki/` folder is an Obsidian vault; please add problems you solve to [wiki/07-Troubleshooting-Log.md](wiki/07-Troubleshooting-Log.md).

Pull requests and issues are welcome.

## 📄 License

[MIT](LICENSE) © 2026 skyliner2008 — free to use, modify and share; keep the copyright notice. Third-party fonts, libraries and data services keep their own licenses/terms (see [LICENSE](LICENSE)).

## 🙏 Credits

- [Google Gemini Live API](https://ai.google.dev/gemini-api/docs/live) · [LovyanGFX](https://github.com/lovyan03/LovyanGFX) · [ArduinoJson](https://arduinojson.org/) · [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel)
- Thai font: **TH Sarabun New** (SIPA, Thai national font) · MP3/AAC decoding: **RealNetworks Helix** (RPSL, `lib/helix-*`) — `noiseless.c` patched: a damaged AAC frame is rejected instead of looping forever (a station rebooted the board) · default station list checked with the help of [Radio Browser](https://www.radio-browser.info)
- Data: [Open-Meteo](https://open-meteo.com/) · [Bangchak](https://www.bangchak.co.th/) · [TradingView](https://www.tradingview.com/) · [Wikipedia](https://www.wikipedia.org/) · [ForexFactory](https://www.forexfactory.com/) · [alternative.me](https://alternative.me/crypto/fear-and-greed-index/) · [ipwho.is](https://ipwho.is/) · Google News
- Tools and finance features ported from the **PersonalAIBot** Android app

<div align="center">

Made with ❤️ in Thailand · ⭐ Star the repo if it helped you

</div>
