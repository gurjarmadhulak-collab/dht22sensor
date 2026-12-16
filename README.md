🌡️ Sensor Monitor – Temperature & Humidity Monitoring System

📌 Project Overview

The Sensor Monitor is a simulated IoT project developed using an ESP32-S2 microcontroller and a DHT22 temperature and humidity sensor in Wokwi.

The project monitors temperature and humidity readings and displays the environmental condition based on programmed sensor logic.

🎯 Project Objectives

- Monitor temperature using the DHT22 sensor.
- Measure relative humidity.
- Process sensor readings using ESP32-S2.
- Identify environmental conditions.
- Display sensor readings and condition messages.

🛠️ Components Used

- ESP32-S2 Development Board
- DHT22 Temperature and Humidity Sensor
- Wokwi Online Simulator
- Arduino IDE-compatible code
- DHT Sensor Library

💻 Software and Technologies

- C++ / Arduino Programming
- ESP32-S2
- Wokwi Simulator
- WiFi Library
- WebServer Library
- DHT Library

⚙️ Working Principle

1. The DHT22 sensor measures temperature and humidity.
2. The ESP32-S2 receives sensor readings.
3. The program checks whether readings are valid.
4. The sensor logic evaluates temperature and humidity.
5. The system displays readings and environmental conditions.

📊 Sensor Logic

The program uses the following visible conditions:

Condition| Sensor Logic
Cool / Cold| Temperature below 15°C
Pleasant / Clear| Temperature up to 26°C and humidity up to 60%
Hot| Temperature above 32°C
Humid| Humidity above 70%
Warm| Other valid readings

The conditions are evaluated in the order written in the program.

🧪 Simulation Example

Example output from the Wokwi simulation:

- Temperature: 24.0°C
- Humidity: 40.0%
- Condition: Pleasant / Clear

🧰 Testing and Validation

The project can be tested using different simulated temperature and humidity values.

Testing should include:

- Normal temperature and humidity.
- Low temperature.
- High temperature.
- High humidity.
- Invalid sensor readings.
- Boundary values.

Actual test results should be recorded before marking the tests as passed.

📚 Project Tasks

- Task 3: Test Sensor Logic
- Task 4: Document Prototype

🚀 Simulation Platform

This project was developed and simulated using Wokwi.

Wokwi Project Link: [Add your public Wokwi project link here]

⚠️ Limitations

- This project uses a simulated sensor.
- Real-world sensor accuracy has not been verified.
- Physical hardware testing is not included in the current evidence.
- Sensor thresholds may require adjustment for practical applications.

👨‍💻 Author

Created as part of the SWYNEX Internship Project.

📄 License

Use only project materials and inputs that you own or are licensed to use.
# dht22sensor
my project
#include <WiFi.h>
#include <WebServer.h>
#include <DHT.h>

#define DHTPIN 15
#define DHTTYPE DHT22

// Wokwi simulator ka built-in Wi-Fi
const char* ssid = "Wokwi-GUEST";
const char* password = "";

DHT dht(DHTPIN, DHTTYPE);
WebServer server(80);

float lastTempC = NAN;
float lastHumidity = NAN;
unsigned long lastReadTime = 0;

String getCondition(float t, float h) {
  if (isnan(t) || isnan(h)) return "Reading...";
  if (t < 15.0) return "Cool / Cold";
  if (t <= 26.0 && h <= 60.0) return "Pleasant / Clear";
  if (t > 32.0) return "Hot";
  if (h > 70.0) return "Humid";
  return "Warm";
}

void readSensor() {
  float h = dht.readHumidity();
  float t = dht.readTemperature();
  if (!isnan(h) && !isnan(t)) {
    lastHumidity = h;
    lastTempC = t;
  }
}

void handleRoot() {
  String html = "<!DOCTYPE html><html><head>";
  html += "<meta charset='UTF-8'>";
  html += "<meta http-equiv='refresh' content='5'>";
  html += "<meta name='viewport' content='width=device-width, initial-scale=1'>";
  html += "<title>DHT22 Weather Monitor</title></head>";
  html += "<body style='font-family:sans-serif;text-align:center;margin-top:40px;'>";
  html += "<h2>DHT22 Live Weather (Wokwi Wi-Fi)</h2>";

  if (isnan(lastTempC) || isnan(lastHumidity)) {
    html += "<p>Waiting for DHT22 reading...</p>";
  } else {
    html += "<p style='font-size:24px;'>Temperature: <b>" + String(lastTempC, 1) + " &deg;C</b></p>";
    html += "<p style='font-size:24px;'>Humidity: <b>" + String(lastHumidity, 1) + " %</b></p>";
    html += "<p style='font-size:20px;'>Condition: <b>" + getCondition(lastTempC, lastHumidity) + "</b></p>";
  }

  html += "<p style='color:gray;font-size:12px;'>Auto-refreshes every 5 seconds</p>";
  html += "</body></html>";
  server.send(200, "text/html", html);
}

void setup() {
  Serial.begin(115200);
  dht.begin();

  Serial.print("Connecting to Wokwi WiFi");
  WiFi.begin(ssid, password, 6);  // Channel 6 fast connection ke liye

  while (WiFi.status() != WL_CONNECTED) {
    delay(100);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected!");
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());

  server.on("/", handleRoot);
  server.begin();
}

void loop() {
  server.handleClient();

  if (millis() - lastReadTime >= 2000) {
    lastReadTime = millis();
    readSensor();

    if (isnan(lastTempC) || isnan(lastHumidity)) {
      Serial.println("Failed to read from DHT22 sensor!");
    } else {
      Serial.print("Temp: ");
      Serial.print(lastTempC, 1);
      Serial.print(" °C  |  Humidity: ");
      Serial.print(lastHumidity, 1);
      Serial.print("%  |  Condition: ");
      Serial.println(getCondition(lastTempC, lastHumidity));
    }
  }
}
DHT sensor library
Adafruit Unified Sensor
{
  "version": 1,
  "author": "Wokwi User",
  "editor": "wokwi",
  "parts": [
    {
      "type": "board-esp32-devkit-c-v4",
      "id": "esp",
      "top": 0,
      "left": 0,
      "attrs": {}
    },
    {
      "type": "wokwi-dht22",
      "id": "dht1",
      "top": -134.1,
      "left": 205.8,
      "attrs": {}
    }
  ],
  "connections": [
    [ "esp:TX", "$serialMonitor:RX", "", [] ],
    [ "esp:RX", "$serialMonitor:TX", "", [] ],
    [ "dht1:VCC", "esp:3V3", "red", [ "v0" ] ],
    [ "dht1:SDA", "esp:15", "green", [ "v0" ] ],
    [ "dht1:GND", "esp:GND.2", "black", [ "v0" ] ]
  ],
  "dependencies": {}
}
