# Radar: Sentinel-1 ship detection

```sh
uv run uatu-sar search                 # Sentinel-1 passes over the area in the last week
uv run uatu-sar download --latest      # needs CDSE_USERNAME / CDSE_PASSWORD
uv run uatu-sar detect data/sar/<scene>.zip --ais [--wakes]
```

`detect` writes `detections.geojson`, `ais.geojson` and `quicklook.png` next to the scene.
Scenes are processed tile by tile (20 km tiles with a 1.6 km halo, so CFAR windows and the
coastal buffer see past tile edges): a frame takes ~15 s and ~0.75 GB of RAM.

1. **Calibration**: digital numbers to backscatter, sigma0 = DN² / A², with A interpolated
   from the product's calibration look-up table.
2. **Geocoding**: warped to a 10 m UTM grid from the product's tie points (thin plate
   spline). No terrain correction, which is exact at sea level.
3. **Land mask**: ESA WorldCover 2021 (10 m), read remotely from its Cloud Optimised
   GeoTIFFs, plus a 300 m coastal buffer: harbours and breakwaters look like ships.
4. **Detection**: two-parameter CFAR on VV (pixels more than k standard deviations above
   the surrounding sea), hits grouped into objects. Then dropped: faint objects (speckle in
   calm water near the noise floor), objects standing < 12 dB above the surrounding sea
   (rough sea at low incidence), objects dark in VH (ships return in cross-polarisation
   too) and the sidelobes of very bright targets.
5. **AIS at acquisition time**: each vessel's track is interpolated (or dead-reckoned from
   its speed and course) to the instant the radar looked at that spot, from the per-line
   azimuth times in the product annotation.
6. **Moving-target shift**: a ship's motion along the radar's line of sight shifts it along
   the track by -(R/V) * range rate, ~110 s x range rate for Sentinel-1, often hundreds of
   metres. Expected AIS positions get the same shift.
7. **Pairing**: one-to-one assignment (Hungarian method) minimising distances measured in
   units of each vessel's tolerance: 1 km, plus a share of how far the vessel travels
   between its nearest AIS report and the acquisition. Vessels just outside the searched
   sea can still pair; if they don't, they count as not imaged rather than missed.
8. **AIS coverage**: an unpaired detection is a **dark vessel candidate** only where
   aisstream.io was receiving AIS right there: at least 3 other vessels heard within 3 km
   and ±2 h, each heard 3+ times on average. Coverage has holes at the scale of a bay: in the
   strait's lanes vessels are heard 10-20 times in 4 h, in the anchorages behind the Rock of
   Gibraltar about once, so it is measured locally and by quality, not just presence.
   Elsewhere the detection is `no_coverage`: nothing can be said about it.
9. **Who is the dark vessel?** Unpaired detections are paired in turn, the same way, with
   vessels heard within 3 h of the acquisition but silent around it, placed across their
   silence (interpolated, or dead-reckoned from the last report) with a tolerance growing
   with how long they had been silent. Most turn out to be reception gaps (silent < 1 h:
   aisstream.io hears many vessels only every few minutes); a match after a longer silence
   names a vessel that may have switched its transponder off.
10. **Fixed objects**: detections of all passes are clustered (PostGIS `ST_ClusterDBSCAN`,
    150 m); a place detected in 3+ passes and in at least half of the passes covering it is a
    fixed object (platform, buoy, fish farm, long-term mooring), not a candidate. Historical
    passes, processed without AIS, teach this from the start (`uatu-sar backfill <zone> --days 90`).
11. **Wakes** (live passes only, a few seconds per detection): behind each detection but those of
    vessels AIS says were still, the line that best fits a wake starting where the ship would be
    for some course and speed up to 45 kn, scored against the other lines of the sea around and
    against the best line where no ship could be (it would need a negative speed). From a margin
    of 2.5 over that, wakes were right every time in a blind test on 83 AIS ships under way
    (course within 16°, speed within 2 kn) and never appeared behind the 41 still ones; the
    dashboard shows those, as possible wakes, unless over less than 20 m of water (EMODnet
    bathymetry), where the seabed shows through the sea and passes for wakes. All are stored, faint ones too, to calibrate on
    as passes accumulate. See `uatu.sar.wake` and [docs/how-it-works.md](how-it-works.md).

Missing AIS does not mean a vessel is hiding: small craft often carry none, aisstream.io
coverage has gaps (see `ingest_gaps`), and it delivers about one position per vessel per
minute.

## Worker

`worker` ([`src/uatu/worker.py`](../src/uatu/worker.py)) runs the same pipeline on
[ArdiQ](https://github.com/17tayyy/ardiq) with Redis:

- `sar.discover`, every 10 minutes: Sentinel-1 frames over each zone acquired since AIS
  recording began there (frames covering under 10% of the zone's sea are skipped), recorded in
  `sar_scenes` and queued.
  The catalogue can omit fresh products for a few minutes; a later run finds them.
- `sar.process_scene`: download, detect, pair, link suspects, store, rebuild fixed objects;
  retried 3 times 10 minutes apart, then marked `failed`. Two at a time (~0.8 GB of RAM each).
  Products are deleted once processed. Each live pass ends with a notification: candidates
  where AIS is received, split into reception gaps, vessels that went silent (high priority
  if sanctioned) and unidentified ones.
- `sar.backfill`: on demand, queues a zone's historical passes on a low-priority lane.

Everything runs zone by zone (`ANALYSIS_ZONES`): each zone has its own radar grid (in its UTM
zone), land mask, coast distance and bathymetry. A frame over two zones is analysed for each
(a scene per zone) but downloaded once. A zone's passes are paired with AIS only from the moment
the recorder first subscribed to it (`recorded_zones`).

Results land in `sar_detections` (one row per ship, with `status` matched / dark /
no_coverage and the time the radar saw it) and `sar_ais_checks` (each AIS vessel the scene
should have shown, detected or not), plus GeoJSON and a quicklook in the `sardata` volume.

```sh
uv run uatu-sar candidates --days 7    # dark vessel candidates of recent passes
uv run uatu-sar reprocess --days 7     # after a change to the pairing: the worker downloads and pairs again,
                                       # without announcing the passes again
```

```sql
-- Dark vessel candidates, latest first
SELECT s.acquired_from, d.lat, d.lon, d.length_m, d.suspected_mmsi, d.suspect_silent_minutes
FROM sar_detections d JOIN sar_scenes s ON s.id = d.scene_id
LEFT JOIN sar_fixed_objects f ON f.id = d.fixed_object_id
WHERE d.status = 'dark' AND f.fixed IS NOT TRUE
ORDER BY d.seen_at DESC;
```
