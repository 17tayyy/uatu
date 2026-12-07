# Uatu

[![CI](https://github.com/17tayyy/uatu/actions/workflows/ci.yml/badge.svg)](https://github.com/17tayyy/uatu/actions/workflows/ci.yml)

**The shadow fleet where it passes Spain**: the tankers that carry Russian, Iranian and Venezuelan
oil around sanctions, followed through the Strait of Gibraltar, the Alborán Sea and the waters of
the Canary Islands. Who they are under their new names, who runs them, where they stop and whom
they meet, from public data only: AIS, sanctions lists and the Sentinel-1 radar satellites.

![The dashboard on the Strait of Gibraltar: a Sentinel-1 pass, each radar detection coloured by what AIS says about it, one of them open in the inspector](docs/dashboard.png)

## Why here

Spain's National Security Report for 2025 places the shadow fleet's activity in Spain near the
Canary Islands and in transit through the Alborán Sea and the Strait of Gibraltar: tankers moving
Russian crude and products, Venezuelan and Iranian too, from smaller ships to larger ones before
they go on to Asia; five times as many Russian vessels passing near the Canaries as a year before;
an average of 50 EU-sanctioned vessels a week followed by the Navy's maritime surveillance centre,
the COVAM ([the report](https://www.dsn.gob.es/sites/default/files/2026-05/Informe%20Anual%20de%20Seguridad%20Nacional%202025%20-%20Accesible.pdf),
pp. 147–148, in Spanish). It names what makes their cargoes hard to trace and their owners hard to
identify: ship-to-ship transfers, manipulated AIS, opaque company structures. Those are what Uatu
looks for.

## What it has found

From public data only (AIS as received by aisstream.io, sanctions lists via OpenSanctions), in its
first days:

- **Three tankers whose IMO numbers are on sanctions lists, through the Strait in two days.**
  *SPARTAN* (Omani flag, 273 m) is IMO 9421972, listed as *SCF SAMOTLOR* of Sovcomflot by the
  EU, UK, Canada, Australia and Switzerland, declaring Vysotsk to Port Said. *DERZHAVA* (Russian
  flag, 274 m, for Murmansk) is IMO 9290385, listed as *ELBUS*. *FLEXI 2* is IMO 9246322,
  listed as *TEX* under US Iran sanctions. Same hulls, new names: the shadow fleet at work.
- **And who runs them.** *FLEXI 2*'s ISM manager, Draco Buren Shipping of Singapore, is under US
  sanctions itself, and 13 of the 14 vessels it is known to manage are too. Four more tankers and
  a bulk carrier heard off the coast are on no sanctions list but on GUR's: *FENOR* and *CHEM
  NICHOLAS* as part of the Russian shadow fleet, *SUEZ PROTOPIA* and *SIREN* for carrying Russian
  oil out of the Baltic, *PANOREA* for Russian coal from Taman to Turkey.
- **What the radar adds, so far**: on 14 October, 06:26 UTC over the Strait, 132 ships detected;
  36 paired with their AIS; 12 on fixed objects; 82 where aisstream hears too little to say
  whether they were broadcasting; one candidate, a 338 m echo where a container ship silent for
  90 minutes could have been. No dark vessel confirmed yet. That is the honest result of the
  first passes, and why the coverage test exists.

## What it does

- **Knows who a vessel is, and who is behind it.** Sanctions lists are matched by IMO number,
  which stays with a hull through new names and flags. Owners and managers come from the same
  lists, from Ukraine's military intelligence (GUR) and from port state control records, so a
  vessel off the lists but run by a sanctioned company, or by one whose fleet mostly is, is
  flagged too.
- **Follows them along the coast**: where they stop, at a berth, at anchor or drifting at sea,
  named after the nearest port, and when they cross the Strait. A sanctioned vessel alongside in
  a port is an alert.
- **Watches for what hides a cargo or a name**: ship-to-ship meetings away from the coast,
  transponders going silent where reception is good enough for silence to mean something, new
  names and IMO numbers, two transmitters on one identity, positions that jump or fall on land.
- **Watches the seabed and Spain's waters**: vessels idling over submarine cables and pipelines
  in water shallow enough for an anchor to reach them, and foreign navies, coast guards and police
  staying in Spain's territorial sea or in the waters Spain and another state both claim, around
  Gibraltar, Ceuta, Melilla and the islands off Morocco.
- **Reads every Sentinel-1 pass**: detects ships in the radar image, places every AIS vessel
  where the radar saw it at that instant, pairs the two, and names the echoes left over,
  separating those where AIS reception is too poor to judge. A wake, which the radar does not
  shift as it shifts a moving ship's echo, gives course and speed without AIS. Past passes teach
  it what never moves (platforms, buoys, fish farms), so they are not flagged.
- **Records AIS around the clock**: free live feeds keep no history, so every day not recorded
  is lost. About 1,300 vessels an hour.
- **Tells**: a map dashboard, phone notifications for each alert, and a weekly report in Spanish.

Its focus is where the report puts the shadow fleet: the Strait and the Alborán Sea, analysed
since October 2026, and the Canary Islands, recorded since 19 October and analysed next. The rest
of the Mediterranean coast and the Balearic Islands are recorded too.

## How it works

![Architecture: recorder and worker on a homelab, PostGIS in the middle, dashboard and phone notifications out](docs/architecture.png)

The techniques (CFAR detection, Doppler shift, pairing by the Hungarian method, local AIS
coverage, fixed objects), why each is needed and what real data taught about them are in
[docs/how-it-works.md](docs/how-it-works.md). The diagram is an
[Excalidraw](https://excalidraw.com) file: [docs/architecture.excalidraw](docs/architecture.excalidraw).

Python 3.14 for all but the dashboard: asyncio, SQLAlchemy 2 + GeoAlchemy2 on PostGIS (Alembic migrations),
numpy, scipy and rasterio for the radar, [ArdiQ](https://github.com/17tayyy/ardiq) (Rust core)
on Redis for tasks, FastAPI; the dashboard in TypeScript, React and MapLibre GL; Docker Compose on a Proxmox LXC.
CI runs the linters, the migrations on an empty PostGIS and 140+ tests on every change.

## What it cannot tell

- **Missing AIS is not hiding.** Small craft often carry no AIS; aisstream.io is a volunteer
  network with holes the size of a bay (vessels in the Strait's lanes are heard 10–20 times in
  4 hours, those anchored behind the Rock of Gibraltar about once); and it passes on about one
  position per vessel per minute. A detection with no AIS is a candidate only where reception
  around it is measured to be good.
- **Sentinel-1 sees ships, not who they are**, roughly from 25–30 m long, once every day or two
  per zone, and only the part of the coast its frame covers.
- **A listed IMO is a lead, not proof**: lists lag reality, and IMO numbers can be misreported.

## Responsible use

Reading the dashboard needs no sign-in, so it stays on the local network. Nothing here publishes
live positions: migrant boats are a humanitarian matter, and tracking smugglers in real time
can put people at risk. Findings are written up aggregated and after the fact.

## Where it stands, and what comes next

It ran 24/7 on a homelab for several weeks from 13 October 2026. Next:

- **An analyst agent**: each alert handed to an agent that looks into it with Uatu's own data,
  through an MCP server (the vessel's track, stops and crossings, its owners and managers, the
  radar passes that saw it), and writes a short brief citing that data, for a person to confirm
  or correct. Measured against cases whose answer is known.
- **A monthly public report** on the shadow fleet past Spain, aggregated and after the fact.

## Documentation

- [How it works, and why](docs/how-it-works.md): the techniques, and what real data taught about them
- [AIS](docs/ais.md): the recorder, the data model, the detectors and the reference data they use
- [Radar](docs/radar.md): the Sentinel-1 pipeline, and the worker that runs it on every pass
- [Dashboard](docs/dashboard.md): its sections, the radar and optical imagery, signing in
- [Reports](docs/reports.md): the weekly report and how to write one by hand
- [Running and operating it](docs/operations.md): deployment, backups, development, configuration
