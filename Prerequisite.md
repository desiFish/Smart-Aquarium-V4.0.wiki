<div align="center">
  <h1>Project Mina Prerequisites</h1>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Arduino-IDE%202.3.6%2B-blue" alt="Arduino IDE">
  <img src="https://img.shields.io/badge/ESP32-DevKit%20V1-green" alt="ESP32">
  <img src="https://img.shields.io/badge/Hardware-Ready-success" alt="Hardware">
</div>

## 🛠️ Development Environment

### Arduino IDE
- Version: 2.3.6 or newer
- Download: [Arduino IDE](https://www.arduino.cc/en/software)

### ESP32 Board Support
1. Open Arduino IDE
2. Go to File → Preferences
3. Add ESP32 board URL to Additional Board URLs:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
4. Go to Tools → Board → Boards Manager
5. Search for "ESP32"
6. Install "ESP32 by Espressif Systems"

## 📚 Required Libraries

| Library | Purpose | Installation |
|---------|----------|-------------|
| [ESPAsyncWebServer](https://github.com/ESP32Async/ESPAsyncWebServer) | Async HTTP and WebSocket server | Library Manager |
| [AsyncTCP](https://github.com/ESP32Async/AsyncTCP) | Required by ESPAsyncWebServer | Library Manager |
| [RTClib](https://github.com/adafruit/RTClib) | RTC support by Adafruit | Library Manager |
| ArduinoJson | JSON parsing and creation | Library Manager |
| NTPClient | Network time synchronization | Library Manager |
| Preferences | Settings persistence | Built-in |
| WiFi | Network connectivity | Built-in |

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/me-no-dev/ESPAsyncWebServer/WebServer.png" width="300" alt="ESPAsync">
</div>

## ⚙️ Board Configuration

Set these options under Tools menu:

| Setting | Value |
|---------|--------|
| Board | ESP32 Dev Module |
| Upload Speed | 921600 |
| CPU Frequency | 240MHz |
| Flash Frequency | 80MHz |
| Flash Mode | QIO |
| Flash Size | 4MB (32Mb) |
| Partition Scheme | Default 4MB with spiffs |

## 📥 LittleFS Setup

1. Install LittleFS Uploader:
   - Download [ESP32 LittleFS Plugin](https://github.com/earlephilhower/arduino-littlefs-upload/releases)
   - Check Resources section for detailed installation guide

2. Install LittleFS Library:
   - See Resources section for setup details

<div align="center">
  <img src="https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2024/05/arduino-littlefs-upload-vsix-file.png?w=750&quality=100&strip=all&ssl=1" width="300" alt="LittleFS">
</div>

## 💾 Memory Requirements

Required free space:
- Program storage: TBD
- Dynamic memory: TBD

## 🔌 Hardware Compatibility

Currently tested on:
- ESP32 DevKit V1 (30-pin version)
- Other ESP32 boards may work but are untested

## 🔗 Resources

Essential documentation and guides:
- [ESP32 Arduino Core Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [ESPAsyncWebServer Wiki](https://github.com/me-no-dev/ESPAsyncWebServer/wiki)
- [RTClib Documentation](https://adafruit.github.io/RTClib/html/index.html)
- [Arduino IDE 2 Installation Guide](https://www.arduino.cc/en/Guide)
- [LittleFS Uploader Guide](https://randomnerdtutorials.com/arduino-ide-2-install-esp32-littlefs/)

## ⚠️ Common Issues

1. **LittleFS Upload Fails**
   - Close Serial Monitor
   - Restart Arduino IDE
   - Check correct COM port selection

2. **Library Conflicts**
   - Install AsyncTCP before ESPAsyncWebServer
   - Use compatible library versions

3. **Upload Errors**
   - Hold BOOT button while pressing and releasing the RESET/EN button
   - Check USB cable data capability
   - Verify board settings

<div align="right">
  <sub>Last updated: April 2025</sub>
</div>
