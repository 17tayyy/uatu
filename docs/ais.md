# AIS: recording and analysis

## AIS recorder

```
aisstream.io ──websocket──▶ parse ──▶ bounded queue ──batches──▶ PostGIS
                              │
                              └──────▶ bounded queue ──batches──▶ raw archive (.jsonl.gz)
```

- Subscribes to every zone in `uatu/config.py` (the Strait: lat 35.5–36.7, lon -6.5 – -4.5).
- Reconnects with exponential backoff and jitter, and also when an open connection goes
  silent (`STALE_TIMEOUT_S`).
- Buffers in memory and writes in batches. If Postgres goes down, the batch is retried
  until it comes back; messages keep accumulating up to `QUEUE_MAX`.
- Records every connection in `ingest_sessions`. The `ingest_gaps` view lists the periods
  when Uatu was blind, so that missing AIS there is not mistaken for a vessel going dark.
- Archives every raw message (all types, not only the parsed ones) to hourly gzipped JSON
  Lines files for reprocessing.
- Logs JSON lines, with a `stats` event every minute; drains its buffers on `SIGTERM`.

### Data model

| Table             | Contents                                                                     |
| ----------------- | ---------------------------------------------------------------------------- |
| `positions`       | One row per position report (AIS types 1, 2, 3, 18, 19, 27), with a PostGIS `geography` point |
| `static_reports`  | Every static/voyage report (types 5, 19, 24): history of names, callsigns, dimensions |
| `vessels`         | Latest known static data per MMSI, including `length_m`/`beam_m` for matching radar detections |
| `ingest_sessions` | Websocket connections to aisstream.io; see the `ingest_gaps` view               |

The schema is declared in [`src/uatu/db/models.py`](../src/uatu/db/models.py) (SQLAlchemy +
GeoAlchemy2) and versioned with Alembic in [`migrations/`](../migrations/).

## AIS analysis

Every 10 minutes the worker runs detectors ([`src/uatu/ais/events.py`](../src/uatu/ais/events.py))
over the last 6 hours of AIS and stores what they find in `ais_events`:

| Event | What | Notable when |
|---|---|---|
| `ais_gap` | a vessel stops transmitting for 1 h+ while vessels around it are still heard | under way, at sea, and vessels are also heard where it was heading (so it did not just sail out of the area, into port, or into a hole in aisstream's coverage), and Uatu itself heard that whole hour (no outage of its own), and not where 5+ other vessels went quiet within 5 km in the last week (where aisstream stops hearing ships, west of Tarifa above all) |
| `encounter` | two vessels within 500 m, both under 2 kn, for 2 h+ (ship-to-ship transfers) | > 5 km from the coast |
| `loitering` | nearly stopped for 3 h+ | > 5 km from the coast |
| `infrastructure_loitering` | under 3 kn for 30 min+ within 1 km of a submarine cable or pipeline | where an anchor can reach the seabed, ≤ 200 m deep (alert) |
| `sanctioned_vessel` | a vessel on a sanctions list, by IMO (or listed MMSI) | always (alert) |
| `sanctioned_owner` | a vessel off the lists whose owner or manager is on one | always (alert) |
| `listed_stop` | a sanctioned or watchlisted vessel at a berth, at anchor or lying still for an hour or more | always; alert alongside in a port if sanctioned or run by a sanctioned company |
| `watchlisted_vessel` | off the lists, but run by a company with a mostly sanctioned fleet (2+ vessels, half or more), on GUR's lists (shadow fleet, vessels working for Russia), banned from European ports (Paris MoU) or insured by a sanctioned club | always |
| `identity_change`, `shared_imo` | new name / IMO / callsign / type; two MMSIs with the same valid IMO | name or IMO changes to a value the vessel had not used, held for an hour (two transponders on one MMSI flip between names; a corrupt message makes one up); a name corrected by a letter or two is informative |
| `position_jump` | positions further apart than any ship could sail (spoofing, broken GPS) | informative |
| `shared_mmsi` | one MMSI jumping back and forth 3+ times between places no ship could sail between: two transmitters on one identity | always (its jumps are then not told one by one) |
| `position_on_land` | 3+ reports over 2 km inland (ESA WorldCover land mask, 100 m blocks, harbours and wide rivers staying water) | 5 km inland or more (GPS spoofing, as off the Baltic and Black Sea coasts); nearer, informative: canals the mask can't see (Empuriabrava's) or a boatyard |
| `odd_mmsi` | a vessel transmitting with an MMSI that cannot be a ship's: a flag no country was allocated, a placeholder (123456789), a coast station's or a group's | under way, over 2 km from the coast |
| `emergency_beacon` | an AIS-SART, man-overboard or EPIRB-AIS beacon | over 2 km from the coast; in port, most likely a test |
| `watched_vessel` | a vessel on your own watch list (dashboard, or `uatu-ais watch`), by IMO, MMSI or name | always (alert), once per visit; never in the reports |
| `state_vessel` | a foreign state vessel (AIS type military or law enforcement, or named as one: NAVY, HMS, COAST GUARD, GENDARMERIE...) staying 10 min+ in Spain's territorial sea or in waters Spain and another state both claim (Gibraltar, Ceuta, Perejil, Melilla, the Chafarinas, Alhucemas, Vélez de la Gomera), at sea (not berthed) | in claimed waters, or nearly stopped 30 min+ in Spain's own; passing through is a right (innocent and transit passage), informative; and so is what a vessel does there on 3+ other days of the week (patrols) |

Gaps and encounters within 2 km of the coast are not kept at all: in a harbour, vessels lie side
by side for days and go quiet at their berth (Barcelona's marinas alone made ~2,000 "encounters" a
day). Anything happening where 4+ vessels have sat stopped within 8 km over the last 7 days (an
anchorage or waiting area, learnt from the record itself) is routine and only informative. Alerts with severity 3 are
pushed to the phone at once; notable ones (2) go into a summary at 08:00 and 20:00 UTC.

Reference data, refreshed by the worker:

- **Sanctions, and who owns and manages vessels**: [OpenSanctions](https://www.opensanctions.org)
  (CC BY-NC 4.0), daily: the `sanctions` collection (EU, UK, US, CH, CA, AU... lists, with the
  companies they tie vessels to); Ukraine's GUR "War & Sanctions" (the shadow fleet and other
  vessels working for Russia, with their owners and their commercial and ISM managers); the Paris
  MoU's ban list; Tokyo and Black Sea MoU detentions of the last 3 years (the ISM company then).
  OpenSanctions resolves a company across sources to one id, which is what joins them. Vessels
  are keyed by IMO number throughout, which stays with a hull through renames and new flags.
- **Water depth**: [EMODnet Bathymetry](https://emodnet.ec.europa.eu/en/bathymetry) DTM (~115 m,
  CC BY 4.0), downloaded once for the area: a vessel over a cable can only harm it by anchoring.
- **Infrastructure in Spanish waters**: [EMODnet Human Activities](https://emodnet.ec.europa.eu/en/human-activities)
  (telecom cables from Spain's CICA, pipelines, platforms, ports) and
  [TeleGeography](https://www.submarinecablemap.com)'s submarine cable map (CC BY-NC-SA), weekly.
- **Ports**: the [World Port Index](https://msi.nga.mil/Publications/WPI) (NGA Pub. 150, public
  domain), 3,800 ports worldwide, weekly: to name where vessels stop.
- **Spain's waters**: its territorial sea and the waters it and another state both claim, from
  [Marine Regions](https://www.marineregions.org)' Maritime Boundaries Geodatabase (Flanders Marine
  Institute, CC BY 4.0), weekly. Warships need not broadcast AIS, and Morocco's navy and
  gendarmerie were never heard in the first week: what `state_vessel` tells is only what broadcasts.

**Where vessels stop, and when they cross the Strait.** Each analysis also finds the vessels that
stay put for an hour or more, at a berth, at anchor or lying still at sea, drifting with the
current. A stop survives a few hours unheard if the vessel is found where it was, or where drifting
could have taken it: at anchor in the Bay of Algeciras, aisstream may hear it once an hour. What kind of stop it is comes from the vessel's own AIS status ("at anchor",
"moored") when it gives one, else from where it is. Each stop is named after the nearest port
("fondeado frente a Ceuta"). Passages through the Strait's narrows are counted east or west: from
west of Tarifa (5°36' W) to east of 5°27' W or the other way. The Tarifa–Tangier and
Algeciras–Tanger Med ferries and the ships manoeuvring off Tanger Med never count. Westbound
passages are undercounted: aisstream hears little west of Tarifa, where they are confirmed. A sanctioned or watchlisted vessel stopping is an event (`listed_stop`): an
alert if it is alongside in a port and sanctioned or run by a sanctioned company, notable otherwise.
A vessel's card shows its last 30 days of stops and crossings.

```sh
uv run uatu-ais around 36.10 -5.40 --at 2026-10-13T18:25Z   # who was there: AIS, events, radar
uv run uatu-ais events --hours 24
uv run uatu-ais stops --listed --days 7                     # where sanctioned and watchlisted vessels stopped
uv run uatu-ais watch add --imo 9384447 --note "Russian oil, seen off Ceuta"   # as "Vigilar este barco" on the dashboard
uv run uatu-ais watch list                                   # and watch remove ID
```
