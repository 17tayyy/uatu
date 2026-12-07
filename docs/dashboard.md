# Dashboard

A map with a sidebar of sections and their list at `http://<host>:8000` (the `web` service), in
Spanish, over the whole coast or one zone at a time (the switcher at the top of the sidebar). What is
picked on the map or in a list opens in an inspector beside the map. `[` folds the sidebar to its icons
and `]` hides the list, for a bigger map (the browser remembers). `⌘K` (or `Ctrl+K`) finds any
vessel, goes to a pass or a section, switches a layer or the zone. The look follows Linear's: dense
rows, hairlines, one accent; data in Geist Mono.

- **Pasadas**: every Sentinel-1 pass since AIS recording began, with the radar image laid on
  the map and each detection coloured by what AIS says about it (paired, where AIS is barely
  received, a fixed object, or a candidate with no AIS). Candidates come first, with the vessel
  that went silent and could be there; each paired echo has a dashed line to its AIS position.
- **Revisar**: what is left to review across every pass of the last 30 days. Signed in, you give
  each detection a verdict in the inspector (a vessel without AIS, a vessel with AIS, a reception
  gap, not a vessel; then which vessel and a note), with the mouse or the keyboard: `1`–`4` give a
  verdict and move on, `J`/`K` move along the list, `Esc` closes. The verdicts are stored
  (`detection_reviews`) as the labels of a future classifier, and survive processing a scene again.
- **Eventos**: the AIS events (gaps, encounters, loitering, vessels over cables, sanctioned
  vessels...) of the last 24 h to 7 days.
- **Barcos**: the vessels heard in the last hour (sanctioned and watchlisted ones first), search
  by name or MMSI, and a vessel's card: track, events, sanctions, owners and managers, what the
  lists say about it and the passes that saw it. A company's card lists its known fleet, with the
  vessels Uatu has heard first.
- **Vigilancia**: your own watch list.
- **Capas**: radar, AIS and context layers in groups, each with its legend under its switch: live
  vessels, infrastructure and AIS reception quality, refreshed every minute, and traffic density
  (vessel-hours per ~2 km cell over the last week, a vessel counting once per hour however often it
  reports).
- **Máquina del tiempo**: the AIS record played back. A time bar sets any moment since recording
  began, or plays it at 10 s to 30 min a second. Every vessel is drawn where it was then,
  interpolated between reports, with its last hour behind it, along with the events going on at
  that moment and the radar pass of the moment, if a satellite passed within 45 minutes: "Ir al
  instante" goes to the second the radar looked. Passes are marked on the bar. Each event can be
  replayed from a little before it began. When Uatu itself was not recording (its
  connection down), the bar says so: what is missing then is not a vessel gone quiet. Reports
  come an hour at a time, and the browser keeps past hours.

The radar image of each pass is kept at 20 m (the sensor's actual resolution) as a tiled
Web Mercator GeoTIFF with overviews (`radar.tif`, ~17 MB a frame), and served as map tiles: the
whole frame from afar, each ship's echo when zoomed in. It is despeckled (Lee filter) and
coloured from both polarisations: dark navy where the sea is calm, white where something returns
strongly in VV and VH alike, as ships do. It covers the sea only: land comes from optical imagery,
[MapTiler](https://www.maptiler.com)'s satellite tiles with a key (`MAPTILER_KEY`, sent to the
browser: restrict it to the dashboard's origin), else [Sentinel-2 cloudless](https://s2maps.eu) by
EOX (10 m, CC BY-NC-SA 4.0). A "recent radar" layer mosaics the passes of the last week, newest on
top, so the whole coast shows its latest radar image at once.

Each detection's popup can lay **a Sentinel-2 photo of its place** on the map, where it belongs,
to zoom into and fade against the radar: the closest scene in time, within 3 days, with the spot
mostly free of cloud (by the scene's own classification), as a 5 km chip read straight from the
Cloud Optimised GeoTIFFs of Element 84's [Earth Search](https://element84.com/earth-search/)
catalogue on AWS, without downloading the scene. Sentinel-2 passes around 11:00 UTC, hours from the radar: anchored ships, platforms and
fish farms show where the radar saw them, moving ships do not. Chips are kept in the `webcache`
volume; "none found" is looked up again after 6 hours, as scenes keep arriving.
It draws its own base map with MapLibre GL, no third-party tiles: land from the SAR land mask in
the watched area (its edge dashed), and from [Natural Earth](https://www.naturalearthdata.com)
(public domain) around it. The radar image, land included, covers the part of the area inside the
satellite's frame, which is tilted (Sentinel-1 flies a near-polar orbit and looks sideways): a pass
can leave part of the area without image. It is saved in Web Mercator, the projection web maps draw
in, so that each ship's echo lands under its detection.
The API behind it is read-only, under `/api/v1` (documented at `/docs`), but for the verdicts and
your watch list, which need you signed in ("Entrar" in the header), and only from the dashboard's
own page (the Origin header). A user and its password (argon2) are set on the server, and setting
a new one signs that user out everywhere:

```sh
docker compose exec web uatu-web set-password            # user oscar; --user NAME for another
```

A session lasts 30 days in an HttpOnly, SameSite=Strict cookie; the database keeps only a hash of
it. Ten sign-in attempts per 10 minutes from one address, right or wrong.

**Reading needs no sign-in: keep the dashboard on the local network, never forward the port.** It
is served over plain HTTP there, so the password crosses the local network unencrypted.

Scenes processed before the dashboard existed have no radar overlay
(`backscatter.png` + `backscatter.json` in the scene's output folder); the worker writes it for
every new pass.
