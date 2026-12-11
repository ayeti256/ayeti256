# Ayebare Timothy

**Software architect and systems engineer. I build the digital infrastructure that governments run public
health on, and I build it end to end: the storage engine, the protocols, the field apps, the servers and
the release pipeline.**

Ministries of health in six countries screen travellers at their borders on systems I designed and wrote.
Assessment teams in 23 countries score their points of entry against WHO's International Health
Regulations on another. The Global Fund's PT Uptake Accelerator, for laboratories in 22 countries, runs on
a platform I architected, on a database engine I wrote from scratch in Rust. I'm also the one holding
the pager when any of it breaks.

The conditions shape everything I make. An officer at a land border can go hours without signal, a
district office may have one old laptop, and a lost record can mean a missed outbreak. So my systems work
offline first and sync without duplicates. They run on cheap hardware, keep every country's data apart
and prove their own correctness with tests before a human has to. When a number in a README is a model
estimate and not a measurement, the README says so.

| | |
|---|---|
| **Countries running my systems** | Rwanda, Zambia, Malawi, Mozambique, São Tomé and Príncipe, Uganda; IHR assessments in 23; PTUA built for 22 |
| **Languages** | Rust, Go, PHP, TypeScript/JavaScript, Python, SQL |
| **Data** | MySQL/MariaDB, PostgreSQL, SQLite, IndexedDB, Redis, and the Cell, my own replicated storage engine |
| **Range** | storage engines and replication, applied cryptography, Windows services and device agents, offline-first mobile apps, national web consoles, CI/CD and server hardening |
| **Shipped in** | English, French, Portuguese, Spanish and Russian |

## The Cell: a verified data engine, written from scratch in Rust

Health ministries can't afford a database that loses a record or leaks one, so I built one that is
designed around both problems. The Cell is a signed, hash-chained, encrypted append-only log with
everything else derived from it.

- **73 crates, about 290,000 lines of Rust, 1,826 signed commits.**
- Three-replica Viewstamped Replication; a write commits only when all three replicas have fsynced it.
- Capability tokens instead of passwords: attenuable public-key grants with five budgets, and no grant
  means no read.
- Post-quantum ready: hybrid ML-KEM-768 + X25519 key wrap, ML-DSA-65 + Ed25519 signatures.
- Wire fronts for Postgres clients; safe importers for SQLite and Parquet files (nothing in an imported
  file is ever executed); column export, vector, graph, search, time-series, geo and CRDT views.
- A deterministic simulator injects process, storage, network, compute, memory, clock and operator
  faults. One campaign: 2,000 seeds, 1.6 million steps, 1.3 million injected faults, zero invariant
  violations. Each fault family has a planted-bug switch proving the checker actually catches it.
- Kani proof harnesses and a Jepsen-style real-process harness on top of the unit and property tests.

The README states what isn't proved yet, with the model output beside it. I publish the durability
number the model gives, not the one that would look best.

Repository: `timothy-ayebare-cell` (private; walkthrough on request)

## PTUA: the Global Fund PT Uptake Accelerator platform

The digital platform for the Global Fund's PT Uptake Accelerator (RFP TGF-26-40) with ECSA-HC: it gets
medical laboratories in **22 countries** enrolled in external quality assessment (proficiency testing)
and keeps the whole chain honest, from a country's demand to the provider's results and the invoice.

- Five portals (country, provider, ECSA-HC desk, Global Fund and shipper views) on one Laravel + Vue app.
- The Cell is the only database. PostgreSQL on a separate server holds a continuous backup copy.
- A 14-state order machine where every status change, its ledger entries and its notifications commit
  in one transaction; nothing in the money or audit tables can ever be deleted, only corrected.
- Providers connect by portal, Excel/CSV upload with row-level checks, or API, and can mix all of them.
- Built for 22 countries and sized for 30 with ten-fold headroom; the country register takes all 55
  African Union states, 48 of them Global Fund eligible.
- Working-day clocks counted in each party's own calendar and public holidays, from Tanzania to Geneva.

## Thermal Bridge: fever cameras to a national system

The bridge family that brings fever-camera data from Rwanda's border posts into the national screening
system. It runs at the posts today.

- **ThermalBridge.exe** (Go, Windows): sits beside the camera vendor's software, reads its MySQL database
  through a read-only account, a SQL guard and READ ONLY transactions, and streams every screening out over
  HTTPS. Outbound only, no open ports, works behind NAT and on bad links without losing a record.
- **poe-ingest** (Go): the national receiver and fleet manager, with signed over-the-air releases rolled
  out to a share of the posts first. A bridge that can't run a new version rolls itself back within
  15 minutes, and the receiver pauses a release that gets rolled back.
- **camera-bridge** (Node): a Raspberry Pi or mini PC on the camera LAN for Hikvision/HIKMICRO (ISAPI)
  and ONVIF radiometry cameras. The cameras never touch the internet.
- A Laravel side that adjudicates thermal flags and turns them into screening records for the dashboards.

Repository: `ECSA-HC-rwanda-thermal-bridge` (private, kept in sync with the live Rwanda system)

## Baobab: integration that a village computer can run

African governments pay for integration over and over, system by system. Baobab is my answer: a
deterministic integration and product platform, free of any AI cost at runtime, where a trained ICT
officer connects systems through contracts and a UI without touching their code, on low-spec hardware.
Each product area is a module with its own `baobab.toml` contract and generated code; SLIPTA, IHR (Core,
EVD readiness, simulation exercises, Academy, cross-border planning) and AMR (LAARC, national and facility
AMS, IPCAT2, PPS) are being brought onto it as modules of one application. I wrote a 20,000-word thesis
on the design, with 120 references, before writing the code.

## Live national systems

| System | Who uses it | Live |
|---|---|---|
| **Rwanda PoE Health Screening System** | Ministry of Health and RBC officers at Rwanda's airports, land borders and lake ports | [rw-poe.ecsahc.com](https://rw-poe.ecsahc.com) |
| **Zambia POE Sentinel** | ZNPHI officers at Zambia's points of entry, and the national PHEOC | [poe-screening.znphi.co.zm](https://poe-screening.znphi.co.zm) |
| **Malawi POE Sentinel** | Malawi Ministry of Health border health teams | [poe.health.gov.mw](https://poe.health.gov.mw) |
| **Mozambique PoE** | MISAU and INS teams, in Portuguese and English | [mz-poe.ecsahc.com](https://mz-poe.ecsahc.com) |
| **São Tomé and Príncipe PoE** | STP Ministry of Health | [stppoe.ecsahc.com](https://stppoe.ecsahc.com) |
| **Uganda PoE screening** | Uganda Ministry of Health | [ug-poe.ecsahc.com](https://ug-poe.ecsahc.com) |
| **IHR PoE core-capacity assessment** | Assessment teams in 23 countries scoring 340 points of entry against WHO IHR (2005), in five languages | [ihr.ecsahc.com](https://ihr.ecsahc.com) |
| **AMR / IPC Toolkit** | Facility assessors running six WHO and partner instruments (IPCAF, IPCAT2, AMS, HAI-PPS, PPS-AMU, LAARC) | [amr.ecsahc.com](https://amr.ecsahc.com) |
| **eSLIPTA** | Laboratory auditors working through the WHO AFRO SLIPTA checklist | [slipta.ecsahc.com](https://slipta.ecsahc.com) |
| **PoE Ebola Response Tracker** | Regional Ebola preparedness follow-up across member states | [tracker.ecsahc.com](https://tracker.ecsahc.com) |

### What the border systems share

A health officer at a land border often has no signal for hours, so the phone is the first database.
The officer app saves every screening on the device with an ID made there, and a background engine sends
it once the network comes back; the server matches on that ID, so a retry can't create a duplicate and
nothing typed at the border gets lost. Travellers who self-screen arrive with a signed QR pass. Anyone
who looks unwell moves to secondary screening, which scores symptoms and exposures against the priority
diseases and raises an alert that district, provincial and national teams work through a console showing
each person only their own part of the country.

Every country has its own database, database user and keys, shared with no one. Where a country runs a
training system next to the live one, each app build declares which one it belongs to and the server
refuses a mismatch, so practice data never lands in the live records.

## How I build

- **Stack:** Laravel and PHP 8.3 on Octane; Go services and Windows agents; Rust for the data engine;
  Vue 3, React, Ionic and Capacitor on the front, Dexie (IndexedDB) on the device; Node tooling.
- **Fast, deterministic tests first:** domain, property-based, contract and database tests run in
  seconds; then DOM journeys, layout-geometry audits at ten screen widths, accessibility and mutation
  testing. Screenshots are the last resort, not the test.
- **Release gates that say no:** secret scanning on every commit, owner-signed commits only, dependency
  audits, and server-side release proofs that refuse an unsigned build.
- **Infrastructure I run myself:** a self-hosted GitLab with its own runners, pull-based deploys with
  per-server tokens, fail2ban and hardened TLS everywhere, and tested rollbacks.

Source belongs to the governments and organisations I build for, so most repositories here are private.
Ask me for a walkthrough of any of them.
