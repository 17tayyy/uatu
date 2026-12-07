# Reports

`uatu-report` writes a report of the last whole days, in Spanish, as Markdown with figures and as one
self-contained HTML file, for reading anywhere or passing on:

```sh
uv run uatu-report --days 7                    # data/reports/informe-<last day>/informe.md, .html, figures
uv run uatu-report --days 7 --until 2026-10-21 --zone estrecho
```

It has seven parts:
1. **Sanctioned and watchlisted vessels heard:** why each is listed, when it was heard, its Strait crossings and stops, and a map of their tracks.
2. **Foreign state vessels in Spain's waters:** per vessel and waters, stays, hours and how much
   of them nearly stopped, routine patrols marked; and the radar's echoes with no AIS to explain
   them in the claimed waters.
3. **Radar passes:** a table of the passes; where, per zone, aisstream hears too little to call any
   echo dark (off which ports); the candidates; what the verdicts given found them to be; and the
   clear wakes, in aggregate, checked against AIS (course within 20°, speed): a weekly check of the method.
4. **Notable AIS behaviour:** each vessel once per kind; loitering in one paragraph (mostly ships
   waiting for a berth). Events are judged as Uatu would today, knowing the whole week: one found
   before Uatu had learnt a waiting area, or a place where receivers stop hearing ships, is left out.
5. **Traffic:** crossings per day, a density map, and where vessels stop.
6. **What Uatu heard:** per zone, with its own outages.
7. **The limits:** what the numbers can and cannot say.

The hours of the period that Uatu was recording count from when it began, less its outages.
Unidentified radar detections, which may be small boats, are given to ~10 km only.

Every Monday at 05:00 UTC the worker writes the report of the week before into the `reports`
volume and announces it through ntfy, with a link when `DASHBOARD_URL` is set. The dashboard
links the latest report under its status.
