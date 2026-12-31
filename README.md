# Cycle Explore Beta 0.1

Web-first prototype for bicycle tourism. Independent original UI, intended for small-group testing.

## GitHub Pages
1. Create a dedicated public GitHub repository (e.g. cycle-explore-beta). Upload index.html, manifest.webmanifest, sw.js, and this README in the root. Do not upload credentials or actual trip data.
2. Settings → Pages → deploy from a branch → main / root. Open the HTTPS URL GitHub reports.
3. For testing locally: python -m http.server 8000, open http://localhost:8000. Map needs an internet connection. GPS/mic need HTTPS (localhost also supported).

## Routes
Select 2+ points on the OSM map or enter lat,long. Set preferences then calculate. In Settings, enter your own GraphHopper key (used in browser memory only). Check GraphHopper plan supports custom_model, and restrict quota. Calls are sent directly to the provider; do not share a privileged secret or add it to the source. A custom model uses an existing bike profile and cannot turn prohibited roads into permitted routes. Road types may be incomplete. Gravel as a surface is not yet independently filtered; the TRACK setting refers to road class. Canal paths not specifically identified yet. This prototype computes route alternatives by three preset requests rather than guaranteed distinct routes. The provider may reject some road values/custom model; errors are shown, not silently ignored. Test route and road class accuracy before real use.

## Group test
Create Firebase project, enable Anonymous authentication, set up Realtime Database, use firebase-rules.json as a starting point AFTER reviewing it. Add the GitHub Pages hostname to Firebase authorized domains as needed. Paste Firebase web config JSON into Settings; each tester must do this for v0.1. Create room and send 16-character code privately. This is bearer-code access for trusted beta testers, NOT hardened production authentication; anyone with code and a Firebase account can read room info. Keep room codes private, opt in to share location, delete room data using Firebase console after the test. No history cleanup automation. Roles are self-selected and not authority-enforced.
- Test on 2–5 phones. GPS active only with explicit sharing, or local recording.
- Distance gap is straight-line to nearest rider, not actual position along route. The trial formula is average moving speed × 1 minute × percentage (default 30%). This is an assumption requiring review; change threshold in Group.
- Meeting ETA is approximate straight-line distance/current speed, not route ETA. Stale locations marked after 30 s. Gap warnings on screen only.
- Intercom: open mic in all phones, allow browser permission and audio. WebRTC mesh max 5 active voice participants; Firebase exchanges signaling, STUN attempts direct connectivity. A valid short-lived TURN service may be needed. Configure ICE list in Settings; no default TURN credential. Audio tracks are not recorded. Basic retry after connection failure; recovery across network changes/background unverified.
- Emergency: hold red button 2 seconds; sends alert with latest fresh available location. Online listeners get in-app visual alert and audio if browser has allowed playback. Does not work as guaranteed background/push/emergency-service notification. Do not depend on it for safety, and stop riding before interacting with screen. Current design supports sender resolution; other status buttons are group events. No emergency services integration.

## Data & limitations
Local trips stored in localStorage, GPX export available. No Google Drive sync yet. Shell cache only; offline map tiles not downloaded. Web installer behavior varies; no app icons yet. MapLibre was planned; this small prototype uses Leaflet with OSM standard tiles for basic interactive viewing, no prefetch/offline caching. Attribution shown.
Tests: JavaScript syntax and JSON parsing passed. Browser smoke test could not run because the local Chromium installation is missing its executable. Live GraphHopper/Firebase/WebRTC and physical GPS require tester credentials/devices.
