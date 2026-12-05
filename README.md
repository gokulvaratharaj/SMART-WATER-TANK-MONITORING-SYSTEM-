/*
  Smart Rainwater Tank Monitor
  Board : ESP8266 (NodeMCU / ESP8266MOD)
  Parts : HC-SR04 ultrasonic sensor, 5V relay module

  Wiring (GPIO numbers, so it works on any ESP8266 board setting):
    HC-SR04 VCC  -> 5V (VIN)
    HC-SR04 GND  -> GND
    HC-SR04 TRIG -> GPIO14 (D5)
    HC-SR04 ECHO -> GPIO12 (D6)  THROUGH A VOLTAGE DIVIDER (5V -> 3.3V)
    Relay   VCC  -> 5V (VIN)
    Relay   GND  -> GND
    Relay   IN   -> GPIO5  (D1)

  Open the Serial Monitor (115200) to see the IP address, then type that
  IP into a phone/laptop browser on the same Wi-Fi.
*/

#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>

// ---------- USER SETTINGS ----------
const char* WIFI_SSID = "GOKULPC";
const char* WIFI_PASS = "123454321";

// Measure these on your tank:
const float SENSOR_TO_BOTTOM_CM = 30.0;  // sensor face to tank bottom (reading when tank is empty)
const float FULL_DISTANCE_CM    = 5.0;   // sensor face to water when "100% full" (keep >= 3 cm)

// Pump thresholds (hysteresis)
const float PUMP_ON_LEVEL  = 80.0;       // pump starts at/above this %
const float PUMP_OFF_LEVEL = 20.0;       // pump stops at/below this % (dry-run protection)

const int TRIG_PIN  = 14;                // D5
const int ECHO_PIN  = 12;                // D6
const int RELAY_PIN = 5;                 // D1
const bool RELAY_ACTIVE_LOW = true;      // most 5V relay modules turn ON when IN is LOW
// -----------------------------------

ESP8266WebServer server(80);

float levelPct = 0;
float distanceCm = 0;
bool pumpOn = false;
bool autoMode = true;
unsigned long lastRead = 0;

const char PAGE[] PROGMEM = R"rawliteral(
<!DOCTYPE html><html><head>
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Rain Tank</title>
<style>
body{font-family:sans-serif;text-align:center;margin:20px}
.tank{width:140px;height:220px;border:4px solid #333;margin:auto;position:relative;border-radius:8px;overflow:hidden}
#fill{position:absolute;bottom:0;width:100%;background:#2d9cdb;height:0;transition:height .5s}
button{padding:10px 16px;margin:4px;font-size:16px}
</style></head><body>
<h2>Rainwater Tank Monitor</h2>
<div class="tank"><div id="fill"></div></div>
<h1 id="lvl">--%</h1>
<p id="info"></p>
<button onclick="cmd('/pump?state=on')">Pump ON</button>
<button onclick="cmd('/pump?state=off')">Pump OFF</button>
<button onclick="cmd('/auto')">Auto</button>
<script>
function cmd(u){fetch(u).then(update)}
function update(){
  fetch('/data').then(r=>r.json()).then(d=>{
    document.getElementById('fill').style.height=d.level+'%';
    document.getElementById('lvl').textContent=d.level.toFixed(0)+'%';
    document.getElementById('info').textContent=
      'Distance: '+d.dist.toFixed(1)+' cm | Pump: '+(d.pump?'ON':'OFF')+' | Mode: '+(d.auto?'Auto':'Manual');
  });
}
setInterval(update,2000);update();
</script></body></html>
)rawliteral";

void setPump(bool on) {
  pumpOn = on;
  bool pinHigh = on ^ RELAY_ACTIVE_LOW;
  digitalWrite(RELAY_PIN, pinHigh ? HIGH : LOW);
}

float readDistanceCm() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long us = pulseIn(ECHO_PIN, HIGH, 30000);   // 30 ms timeout
  if (us == 0) return -1;
  return us * 0.0343 / 2.0;
}

// Median of 5 readings to ignore noise from ripples/splashes
float readMedianCm() {
  float v[5];
  int n = 0;
  for (int i = 0; i < 5; i++) {
    float d = readDistanceCm();
    if (d > 0) v[n++] = d;
    delay(30);
  }
  if (n == 0) return -1;
  for (int i = 0; i < n - 1; i++)
    for (int j = i + 1; j < n; j++)
      if (v[j] < v[i]) { float t = v[i]; v[i] = v[j]; v[j] = t; }
  return v[n / 2];
}

void handleRoot() { server.send_P(200, "text/html", PAGE); }

void handleData() {
  String json = "{\"level\":" + String(levelPct, 1) +
                ",\"dist\":" + String(distanceCm, 1) +
                ",\"pump\":" + (pumpOn ? "true" : "false") +
                ",\"auto\":" + (autoMode ? "true" : "false") + "}";
  server.send(200, "application/json", json);
}

void handlePump() {
  autoMode = false;
  setPump(server.arg("state") == "on");
  server.send(200, "text/plain", "ok");
}

void handleAuto() {
  autoMode = true;
  server.send(200, "text/plain", "ok");
}

void setup() {
  Serial.begin(115200);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(RELAY_PIN, OUTPUT);
  setPump(false);

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  Serial.print("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println();
  Serial.print("Open in browser: http://");
  Serial.println(WiFi.localIP());

  server.on("/", handleRoot);
  server.on("/data", handleData);
  server.on("/pump", handlePump);
  server.on("/auto", handleAuto);
  server.begin();
}

void loop() {
  server.handleClient();

  if (millis() - lastRead >= 1000) {
    lastRead = millis();
    float d = readMedianCm();
    if (d > 0) {
      distanceCm = d;
      levelPct = (SENSOR_TO_BOTTOM_CM - d) / (SENSOR_TO_BOTTOM_CM - FULL_DISTANCE_CM) * 100.0;
      levelPct = constrain(levelPct, 0, 100);

      if (autoMode) {
        if (levelPct >= PUMP_ON_LEVEL) setPump(true);
        else if (levelPct <= PUMP_OFF_LEVEL) setPump(false);
      }
      // Dry-run protection in every mode
      if (levelPct <= PUMP_OFF_LEVEL && pumpOn) setPump(false);
    }
    Serial.printf("Distance: %.1f cm | Level: %.0f%% | Pump: %s\n",
                  distanceCm, levelPct, pumpOn ? "ON" : "OFF");
  }
}

