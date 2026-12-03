# dbaas-sos-site

DBAAS drone SOS prototype, hosted on Firebase Hosting (project `dbass-606c6`).

- `public/index.html`: public SOS page.
- `public/operator.html`: operator console. Until the mission is uploaded it uses the Jetson's telemetry (Firestore `status/drone01`). After upload it relies on the RadioMaster Boxer, read over USB in the page (Web Serial, Chrome/Edge, **Connect Boxer**).
- Prototype only, not flight-tested.
- Never commit `drone.env`, service-account keys or passwords.
