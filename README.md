# NER Logistics — enhanced recreation

A fresh React/Vite recreation based on the deployed-site screen recording and project description. It is not recovered original source code.

## Run
1. Install Node.js LTS.
2. In this folder run `npm install`.
3. Run `npm run dev` and open the Vite URL (normally http://localhost:5173).

## Integrations included
- **OpenStreetMap:** Leaflet map with OSM standard tiles and attribution. Follow the OSM tile usage policy; do not bulk-download tiles.
- **Open-Meteo:** browser fetch for current Guwahati temperature, humidity, precipitation and wind.
- **USGS Earthquake Hazards Program:** GeoJSON past-day feed filtered to a broad North-East India bounding area.
- **Risk score:** transparent heuristic from current rain, wind and recent regional earthquake magnitudes. This is a prototype advisory score, not a trained/validated ML model.
- **Voice alert:** browser SpeechSynthesis API, English (India), activated by the user's click. Browser/device must support speech synthesis.

## Still demo / not integrated
- Fleet positions and operational vehicles are sample values; no live GPS connection.
- Hazard/road closure register is not connected to an official road-closure feed.
- Route example is illustrative; this build does not yet calculate live A* routes on a routable road graph.
- Risk score is not validated against labelled historical disruption data and must not be used as a safety guarantee.
- Browser calls require internet access. API availability/CORS/network restrictions can affect live feeds.
