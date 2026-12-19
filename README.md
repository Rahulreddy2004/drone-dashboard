# Drone Crop Monitoring: Cloud IoT Dashboard

**Live dashboard:** https://rahulreddy2004.github.io/drone-dashboard/
**ThingSpeak channel:** https://thingspeak.mathworks.com/channels/3623433

Course project for **26MAD1105: IoT Sensors and Its Applications** (Module 5: Cloud Based IoT Platforms Dashboard using ThingSpeak and Blynk).
**Author:** Rahul Reddy T (ENG26AID032)

A simulated multispectral survey drone flies a lawnmower pattern over a 250 × 125 m crop plot (10 × 5 cells of 25 m, 50 waypoints). At each waypoint it measures NDVI, soil moisture and canopy temperature, decides whether the cell is healthy, water-stressed or pest-affected, and sprays or flags it. Every reading goes to a real **ThingSpeak** channel and a real **Blynk** device, and this page displays the data live.

## Features

- **Live field map:** cells coloured by NDVI, soil moisture or canopy temperature (switchable), with the flight path, sprayed cells and water-stress markers.
- **Continuous drone animation:** the drone glides between waypoints, rotors spin, and a sync bar counts down to the next 20-second reading.
- **8 telemetry cards:** NDVI, soil moisture, canopy temperature, humidity, wind, battery, altitude and spray tank, each with a trend sparkline and a status tag.
- **ThingSpeak tab:** one chart per field, read straight from the public channel.
- **Blynk tab:** phone-style view with gauges (V0 to V2), Mission and Sprayer switches (V3, V4) and an event list.
- **Flight log:** latest readings in a table, with Copy as CSV.
- Light and dark themes, and a stale-data warning if the drone stops reporting.

## How it works

```
Cloudflare Worker (cron, every minute, 3 readings 20 s apart)
  |-- POST https://api.thingspeak.com/update ----> ThingSpeak channel 3623433
  |-- GET  blynk.cloud/.../batch/update ---------> Blynk V0-V2 (NDVI, battery, soil)
  |-- GET  blynk.cloud/.../get (V3, V4) <--------- Blynk switches (mission, sprayer)
  '-- GET  blynk.cloud/.../logEvent -------------> Blynk events

index.html (this repo, GitHub Pages)
  '-- GET /channels/3623433/feeds.json (every 15 s) --> map, charts, Blynk view
```

The drone logic runs serverless, so no laptop has to stay on. It rebuilds its state from the last readings on the ThingSpeak channel before each run, so it carries on where it stopped.

### Decision rule

| NDVI | Soil moisture | Diagnosis | Action |
|---|---|---|---|
| 0.55 or above | any | Healthy | None |
| below 0.55 | 25 % or above | Pest or disease | Spray (if sprayer switch is on) |
| below 0.55 | below 25 % | Water stress | Flag for irrigation, no spray |

NDVI = (NIR − Red) / (NIR + Red). Other behaviour: return home at 25 % battery and resume the survey later, hold position in wind above 8 m/s, and return home when the Mission switch is turned off in Blynk. The pest patch shrinks after missions where it was sprayed and grows when it was not.

### ThingSpeak channel fields

| Field | Name |
|---|---|
| 1 | NDVI |
| 2 | Soil moisture (%) |
| 3 | Canopy temp (C) |
| 4 | Humidity (%) |
| 5 | Wind speed (m/s) |
| 6 | Battery (%) |
| 7 | Altitude (m) |
| 8 | Spray tank (%) |

Each entry also carries latitude, longitude, elevation and a status text.

## Files in this repository

| File | Purpose |
|---|---|
| `index.html` | The whole dashboard (single file, no build step) |
| `snapshot.json` | Saved copy of channel data, shown if ThingSpeak cannot be reached |

## Run it yourself

Open `index.html` through any static server, for example:

```
python -m http.server 8000
```

then visit http://localhost:8000. To point it at your own channel, go to the **Connect** tab and enter the channel ID (and a read key if the channel is private). A Blynk token is optional and lets the two switches on the page control the drone; it is stored only in your browser.

## Notes

- The plot location is simulated; no real drone or sensors are used.
- ThingSpeak's free plan accepts one update every 15 seconds, so readings arrive every 20 seconds.
- Blynk's console cannot be shared publicly, so it is shown through the Blynk tab and screenshots.

## Tech

HTML, CSS and vanilla JavaScript (SVG charts and map), ThingSpeak REST API, Blynk HTTPS API, Cloudflare Workers with Cron Triggers, GitHub Pages.
