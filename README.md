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
