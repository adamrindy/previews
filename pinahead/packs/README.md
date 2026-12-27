# Pin Ahead camera packs

The Pin Ahead app checks these files once a day and updates its built-in camera packs from them.

| File | What it is | Source |
|---|---|---|
| `la-speed-cameras.kml` | City of Los Angeles speed safety cameras, with street, speed limit and status | LADOT Speed Safety System map |
| `flock-cameras.kml` | License plate reader cameras (Flock and other brands) in Southern California | OpenStreetMap |

To update: run `python3 build_la_cameras.py` or `python3 build_flock_cameras.py` in the app's `camera-data` folder,
then replace the file here with the new copy from `PinAhead/Packs/`.

## License
`flock-cameras.kml` is built from OpenStreetMap data, © OpenStreetMap contributors, and is available under the
Open Database License (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/
The data is mapped by volunteers, so some cameras are missing and some locations may be out of date.
