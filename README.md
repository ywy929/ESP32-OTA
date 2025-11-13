# ESP32 OTA Update System

An ESP32-based Over-The-Air (OTA) firmware update system that uses MQTT to trigger remote firmware updates. This project allows you to remotely update ESP32 devices by publishing firmware URLs to an MQTT topic.

## Features

- **MQTT-Triggered Updates**: Initiate firmware updates by publishing to an MQTT topic
- **WiFi Connectivity**: Automatic WiFi connection and reconnection
- **Persistent Configuration**: Stores WiFi and MQTT credentials using ESP32 Preferences
- **HTTP Binary Download**: Fetches firmware binaries from HTTP servers
- **Update Validation**: Verifies content type and length before applying updates
- **Auto-Restart**: Automatically reboots after successful firmware update

## Hardware Requirements

- ESP32 DOIT DevKit v1 (or compatible ESP32 board)
- USB cable for initial programming
- WiFi network connection

## Software Dependencies

This project uses PlatformIO and requires the following libraries:

- `PubSubClient` - MQTT client library
- `HTTPUpdate` - HTTP-based OTA update library
- Arduino framework for ESP32

## Configuration


### Runtime Configuration

WiFi and MQTT settings can be stored in ESP32 Preferences and will override the defaults:

- `WIFI_SSID` - WiFi network name
- `WIFI_SECRET` - WiFi password
- `MQTT_SERVER` - MQTT broker IP address

## Installation

1. Clone this repository
2. Open the project in PlatformIO
3. Update credentials in [main.cpp](src/main.cpp) lines 11-15 or use Preferences
4. Build and upload to your ESP32:
   ```
   pio run --target upload
   ```

## Usage

### Triggering an OTA Update

1. Ensure the ESP32 is connected to WiFi and MQTT broker
2. Publish a message to the MQTT topic `mqtt/AC_Monitoring_OTA`
3. Message format: `hostname/path/to/firmware.bin`

   Example: `192.168.1.100/firmware/esp32_v2.bin`

4. The ESP32 will:
   - Parse the hostname and binary file path
   - Connect to the HTTP server
   - Download the firmware binary
   - Validate the download
   - Apply the update
   - Reboot with new firmware

### Update Process Flow

```
MQTT Message → Parse URL → HTTP Connect → Download Binary → Validate → Flash → Reboot
```

## MQTT Topic

- **Subscribe Topic**: `mqtt/AC_Monitoring_OTA`
- **Message Format**: `<hostname>/<path-to-binary>`
- **Example**: `192.168.1.100/firmware/new_firmware.bin`

## Serial Monitor

Connect to the serial port at 9600 baud to monitor:

- WiFi connection status
- MQTT connection status
- OTA update progress
- Error messages

## Project Structure

```
ESP32_OTA/
├── src/
│   └── main.cpp          # Main application code
├── include/
│   └── README            # Include directory info
├── lib/                  # Local libraries
├── test/                 # Test files
├── platformio.ini        # PlatformIO configuration
└── README.md            # This file
```

## Key Functions

- `connectToWiFi()` - Establishes WiFi connection
- `reconnect()` - Reconnects to MQTT broker
- `callback()` - Handles incoming MQTT messages
- `update()` - Downloads and applies firmware update
- `getHostName()` - Extracts hostname from URL
- `getBinName()` - Extracts binary filename from URL

## Update Requirements

For successful OTA updates, ensure:

1. Firmware binary is accessible via HTTP (port 80)
2. Content-Type header is `application/octet-stream`
3. Content-Length header is present
4. ESP32 has sufficient free space for the update
5. Network connection is stable during download
