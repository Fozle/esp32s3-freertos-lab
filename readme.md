# ESP32-S3 FreeRTOS Lab

**Name:** Fozle Arafat
**Board:** ESP32-S3-DevKitC-1 v1.1  
**Sketch:** `esp32s3_freertos_demo.ino`  
**Libraries:** Adafruit NeoPixel, esp32 Arduino core (FreeRTOS built-in)

---

## ✅ Setup & Sanity Check
- Installed ESP32 board support via Board Manager.
- Installed Adafruit NeoPixel library.
- Uploaded basic "Hello from ESP32-S3" sketch and confirmed Serial Monitor output.

---

## 🖥️ Serial Monitor Screenshot
(serial_screenshot.png)

---

## 🔧 Task Descriptions
- **TaskLED (priority 3):** Cycles onboard RGB LED (Red → Green → Blue → Off) with fixed 400 ms period and 150 ms ON time.
- **TaskSerial (priority 2):** Prints free heap size and uptime every 1 s to Serial Monitor.
- **TaskCompute (priority 1):** Simulates light CPU load with arithmetic loop and runs every 200 ms.

---

## 🔬 Experiments & Observations

### 1️⃣ Priority Swap
- **Change:** TaskSerial priority → **1**, TaskCompute priority → **2**  
- **Observation:**  
  - ✅ Serial output became less regular (sometimes >1 s delay between prints).
  - ✅ LED still blinked on time (TaskLED unaffected by lower-priority tasks).

---

### 2️⃣ Heavier CPU Load
- **Change:** Increased TaskCompute loop from `50000` → `200000` iterations.  
- **Observation:**  
  - ✅ LED continued blinking at same rhythm (highest priority).  
  - ⚠️ With priority swap, Serial prints had more jitter and sometimes were late.  
  - ✅ Without priority swap, Serial remained fairly regular (FreeRTOS preempted compute correctly).

---

### 3️⃣ LED Period & Duty Cycle
- **Change:** TaskLED period → `200 ms`, ON time still `150 ms`.  
- **Duty Cycle:** `150 ms / 200 ms = 75 %`  
- **Observation:**  
  - ✅ LED blinked much faster and stayed ON most of the time.  
  - ⚠️ If ON time was set close to 200 ms, LED looked almost constantly ON (missed period boundaries).

---

## 📁 Files in This Repo
- `esp32s3_freertos_demo.ino` — final sketch
- `serial_screenshot.png` — Serial Monitor output screenshot

---

## 🛠️ Troubleshooting Notes
- If no COM port: check USB data cable, install CP210x driver, try other port.
- If upload hangs: hold **BOOT**, tap **EN**, release BOOT after ~1–2 s.
- Set Serial Monitor baud = 115200 to avoid garbled text.
