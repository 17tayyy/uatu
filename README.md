<p align="center">
  <img src="docs/banner.png" alt="Sentinel-1 radar over the Strait of Gibraltar on 14 October 2026 at 06:26 UTC: the sea in navy, ships as white specks, the Bay of Algeciras full of them at anchor">
</p>

<h1 align="center">Uatu</h1>

<p align="center">
  <strong>The shadow fleet where it passes Spain.</strong>
  The tankers that carry Russian, Iranian and Venezuelan oil around sanctions, followed through the Strait of
  Gibraltar, the Alborán Sea and the waters of the Canary Islands, from public data only: AIS, sanctions lists and
  the Sentinel-1 radar satellites.
</p>

<p align="center">
  <a href="https://github.com/17tayyy/uatu/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/17tayyy/uatu/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <img src="https://img.shields.io/badge/Python-3.14-1f2328?style=flat-square&logo=python&logoColor=white" alt="Python 3.14">
  <img src="https://img.shields.io/badge/PostGIS-1f2328?style=flat-square&logo=postgresql&logoColor=white" alt="PostGIS">
  <img src="https://img.shields.io/badge/Sentinel--1-radar-1f2328?style=flat-square" alt="Sentinel-1 radar">
  <img src="https://img.shields.io/badge/React-TypeScript-1f2328?style=flat-square&logo=react&logoColor=white" alt="React and TypeScript">
</p>

<p align="center">
  <a href="#why-here">Why here</a> ·
  <a href="#what-it-has-found">What it has found</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#documentation">Documentation</a>
</p>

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
first days.

**Three tankers whose IMO numbers are on sanctions lists, through the Strait in two days.** Same
hulls, new names: the shadow fleet at work.

| Sailing as | Flag, length | IMO | Listed as | Listed by |
|---|---|---|---|---|
| *SPARTAN*, Vysotsk to Port Said | Oman, 273&nbsp;m | 9421972 | *SCF SAMOTLOR*, of Sovcomflot | EU, UK, Canada, Australia, Switzerland |
| *DERZHAVA*, for Murmansk | Russia, 274&nbsp;m | 9290385 | *ELBUS* | EU, UK, Canada, Switzerland |
| *FLEXI 2* | | 9246322 | *TEX* | US, Iran sanctions |

**And who runs them.** *FLEXI 2*'s ISM manager, Draco Buren Shipping of Singapore, is under US
sanctions itself, and 13 of the 14 vessels it is known to manage are too. Four more tankers and a
bulk carrier heard off the coast are on no sanctions list but on that of Ukraine's military
intelligence (GUR): *FENOR* and *CHEM NICHOLAS* as part of the Russian shadow fleet, *SUEZ PROTOPIA*
and *SIREN* for carrying Russian oil out of the Baltic, *PANOREA* for Russian coal from Taman to
Turkey.

**What the radar adds, so far.** On 14 October, 06:26 UTC over the Strait, the pass in the image
above: 132 ships detected; 36 paired with their AIS; 12 on fixed objects; 82 where aisstream hears
too little to say whether they were broadcasting; one candidate, a 338 m echo where a container ship
silent for 90 minutes could have been. No dark vessel confirmed yet. That is the honest result of
the first passes, and why the coverage test exists.

## What it does

| Question | How Uatu answers it |
|---|---|
| **Who is it, under its new name?** | Sanctions lists matched by IMO number, which stays with a hull through new names and flags. |
| **Who is behind it?** | Owners and managers from the same lists, from GUR and from port state control records, so a vessel off the lists but run by a sanctioned company, or by one whose fleet mostly is, is flagged too. |
| **Where does it stop?** | At a berth, at anchor or drifting at sea, named after the nearest port, and when it crosses the Strait. A sanctioned vessel alongside in a port is an alert. |
| **Is it hiding a cargo or a name?** | Ship-to-ship meetings away from the coast, transponders going silent where reception is good enough for silence to mean something, new names and IMO numbers, two transmitters on one identity, positions that jump or fall on land. |
| **Is it near what Spain must protect?** | Vessels idling over submarine cables and pipelines in water shallow enough for an anchor to reach them; foreign navies, coast guards and police staying in Spain's territorial sea or in the waters Spain and another state both claim, around Gibraltar, Ceuta, Melilla and the islands off Morocco. |
| **What does the radar see that AIS does not?** | Every Sentinel-1 pass: ships detected in the image, each AIS vessel placed where the radar saw it at that instant, the two paired, and the echoes left over named, separating those where AIS reception is too poor to judge. A wake gives course and speed without AIS, and past passes teach it what never moves (platforms, buoys, fish farms). |

It records AIS around the clock, about 1,300 vessels an hour, because free live feeds keep no
history and every day not recorded is lost. It tells through a map dashboard, phone notifications
for each alert and a weekly report in Spanish.

Its focus is where the report puts the shadow fleet: the Strait and the Alborán Sea, analysed
since October 2026, and the Canary Islands, recorded since 19 October and analysed next. The rest
of the Mediterranean coast and the Balearic Islands are recorded too.

## The dashboard

![The dashboard on the Strait of Gibraltar: a Sentinel-1 pass, each radar detection coloured by what AIS says about it, one of them open in the inspector](docs/dashboard.png)

## How it works

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
    <img src="docs/architecture.png" alt="Architecture: recorder and worker on a homelab, PostGIS in the middle, dashboard and phone notifications out">
  </picture>
</p>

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

| Read | For |
|---|---|
| [How it works, and why](docs/how-it-works.md) | The techniques, and what real data taught about them |
| [AIS](docs/ais.md) | The recorder, the data model, the detectors and their reference data |
| [Radar](docs/radar.md) | The Sentinel-1 pipeline, and the worker that runs it on every pass |
| [Dashboard](docs/dashboard.md) | Its sections, the radar and optical imagery, signing in |
| [Reports](docs/reports.md) | The weekly report, and how to write one by hand |
| [Operations](docs/operations.md) | Deployment, backups, development, configuration |
