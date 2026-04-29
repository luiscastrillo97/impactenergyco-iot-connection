# impactenergyco-iot-connection

Arduino sketches for connecting an ESP32 with a BME280 environmental sensor and sending telemetry to a ThingsBoard-compatible IoT platform.

The repository includes two connection examples:

- `HTTPBME280`: sends telemetry with HTTP POST requests.
- `MQTTBME280`: sends telemetry over MQTT.

Both sketches read temperature, relative humidity, and atmospheric pressure from a BME280 sensor, add an epoch timestamp from NTP time, and publish the values every 60 seconds.

## Repository Structure

```text
.
+-- HTTPBME280/
|   +-- HTTPBME280.ino
+-- MQTTBME280/
|   +-- MQTTBME280.ino
+-- LICENSE
+-- README.md
```

## Hardware

- ESP32 development board
- BME280 sensor module using I2C
- Jumper wires

Typical ESP32 I2C wiring:

| BME280 | ESP32 |
| --- | --- |
| VIN / VCC | 3V3 |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

The sketches use the BME280 I2C address `0x76`. If your module uses `0x77`, update `ID_BME` in the sketch.

## Arduino Dependencies

Install the ESP32 board package and these Arduino libraries:

- `Adafruit BME280 Library`
- `Adafruit Unified Sensor`
- `ESP32Time`
- `PubSubClient` only for the MQTT sketch

The ESP32 core provides these libraries:

- `WiFi`
- `HTTPClient`
- `Wire`
- `time`

## Configuration

Before uploading a sketch, replace the placeholder credentials with your WiFi and device credentials.

### HTTP Sketch

File: `HTTPBME280/HTTPBME280.ino`

```cpp
const char* WIFI_SSID = "YOUR SSID";
const char* WIFI_PASSWORD = "YOUR PASSWORD";
const char* IP_SERVER = "iot-impact.anh.gov.co:8080";
const char* ACCESS_TOKEN = "YOUR DEVICE ACCESS TOKEN";
```

The HTTP sketch posts telemetry to:

```text
http://<IP_SERVER>/api/v1/<ACCESS_TOKEN>/telemetry
```

### MQTT Sketch

File: `MQTTBME280/MQTTBME280.ino`

```cpp
const char* WIFI_SSID = "YOUR SSID";
const char* WIFI_PASSWORD = "YOUR PASSWORD";
const char* IP_BROKER = "iot-impact.anh.gov.co";
const int PORT = 1883;
const char* MQTT_USER = "YOUR DEVICE ACCESS TOKEN";
const char* MQTT_PASSWORD = "";
const char* DATA_TOPIC = "v1/devices/me/telemetry";
```

For ThingsBoard MQTT telemetry, the device access token is used as the MQTT username.

## Telemetry

The sketches publish these BME280 values:

- `temperature`: temperature in degrees Celsius
- `relative_humidity`: relative humidity percentage
- `atmospheric_pressure`: pressure in hPa

The timestamp is generated from NTP using `pool.ntp.org`.

Example HTTP payload:

```json
{
  "ts": 1764090000000,
  "values": {
    "temperature": 25.34,
    "relative_humidity": 62.18,
    "atmospheric_pressure": 1012.85
  }
}
```

## Uploading

1. Open the desired `.ino` file in Arduino IDE.
2. Select your ESP32 board and serial port.
3. Install the required libraries.
4. Update WiFi credentials, server or broker settings, and the device access token.
5. Upload the sketch.
6. Open the Serial Monitor at `115200` baud to inspect WiFi connection and publish logs.

## Runtime Behavior

- Telemetry is sent once during startup.
- New readings are sent every `60000` ms.
- The onboard LED on GPIO `2` briefly changes state after a successful publish.
- Time is synchronized using NTP before telemetry is sent.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
