# Level 3 – Resilient MQTT sensor node (ESP32)

Reads a sensor every 5 s and publishes JSON to an MQTT broker. If WiFi/MQTT drops, readings
are buffered and sent once the connection is back.

## What it does
| Requirement | How |
|---|---|
| Data over WiFi/MQTT | `PubSubClient` → `broker.hivemq.com:1883`, topic `melfi/iot/level3/readings`, payload `{"seq":12,"ts":1766..., "value":2048}` |
| Reconnect logic | Non-blocking; retries WiFi then MQTT with exponential backoff (1 s → 30 s), reset on success |
| Offline buffering | 100-entry RAM ring buffer; flushed oldest-first on reconnect; `seq` numbers show nothing was lost |

## Run it (Wokwi, no hardware)
1. Create a new ESP32 project at wokwi.com, paste `src/main.ino` and `diagram.json`, add `PubSubClient` in the Library Manager.
2. Run `python subscriber.py` on your PC (or open the HiveMQ web client and subscribe to the topic).
3. Start the simulation: readings appear every 5 s.
4. Type `o` in the Serial Monitor to simulate an outage: output switches to "buffered". Wait ~30 s, type `o` again: buffered readings arrive in a burst.

Real hardware: same code, set your own `WIFI_SSID`/`WIFI_PASS`, wire a sensor to GPIO34.

## Decisions
- **Public HiveMQ broker**: free, no account. Anyone can read the topic, so no private data; I used a unique topic name.
- **RAM buffer, not flash**: simplest thing that meets the brief. Limit: data is lost on reboot, and the oldest readings are dropped if the outage exceeds ~8 min.
- **Potentiometer as sensor**: stand-in so the project focuses on networking; swap `analogRead` for any sensor.
- **Outage via serial key**: WiFi can't be unplugged in a simulator, so `o` forces the offline path for testing.

## Evidence
`evidence/` contains screenshots / `evidence.log` showing messages arriving, including the gap and the burst after reconnect.
