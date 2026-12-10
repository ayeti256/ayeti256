# Ayebare Timothy

I build national health software for governments in East, Central and Southern Africa, mostly for the
East, Central and Southern Africa Health Community (ECSA-HC) and the ministries of health it works with.
Every system below is in daily use; I lead the design and build of each one and run them in production.

## Live systems

| System | Who uses it | Live |
|---|---|---|
| **Rwanda PoE Health Screening System** | Ministry of Health and RBC officers at Rwanda's airports, land borders and lake ports | [rw-poe.ecsahc.com](https://rw-poe.ecsahc.com) |
| **Zambia POE Sentinel** | ZNPHI officers at Zambia's points of entry, and the national PHEOC | [poe-screening.znphi.co.zm](https://poe-screening.znphi.co.zm) |
| **Malawi POE Sentinel** | Malawi Ministry of Health border health teams | [poe.health.gov.mw](https://poe.health.gov.mw) |
| **Mozambique PoE** | MISAU and INS teams, in Portuguese and English | [mz-poe.ecsahc.com](https://mz-poe.ecsahc.com) |
| **Uganda PoE screening** | Uganda Ministry of Health | [ug-poe.ecsahc.com](https://ug-poe.ecsahc.com) |
| **IHR PoE core-capacity assessment** | Assessment teams in 23 countries scoring 340 points of entry against WHO IHR (2005), in five languages | [ihr.ecsahc.com](https://ihr.ecsahc.com) |
| **AMR / IPC Toolkit** | Facility assessors running six WHO and partner instruments (IPCAF, IPCAT2, AMS, HAI-PPS, PPS-AMU, LAARC) | [amr.ecsahc.com](https://amr.ecsahc.com) |
| **eSLIPTA** | Laboratory auditors working through the WHO AFRO SLIPTA checklist | [slipta.ecsahc.com](https://slipta.ecsahc.com) |
| **PoE Ebola Response Tracker** | Regional Ebola preparedness follow-up across member states | [tracker.ecsahc.com](https://tracker.ecsahc.com) |

## What the border systems have in common

A health officer at a land border often has no signal for hours, so the phone is the first database. The
officer app saves every screening to the device, gives each record an ID made on the phone, and a
background engine sends it once the network is back; the server matches on that ID, so a retry can't
create a duplicate, and nothing typed at the border gets lost. Travellers who self-screen before the trip
arrive with a signed QR pass. Anyone who looks unwell moves to a secondary screening that scores symptoms
and exposures against the priority diseases and raises an alert, which district, provincial and national
teams then work through a web console that only shows each person their own part of the country.

Each country has its own database, database user and keys, and none of them are shared. Where a country
runs a training system next to the live one, every app build declares which of the two it belongs to and
the server refuses a mismatch, so practice data never lands in the live records.

## How I work

- Laravel 13 and PHP 8.3 on Octane for the APIs; Vue 3, Ionic and Capacitor for the apps, with Dexie
  (IndexedDB) on the device.
- Fast tests first: domain, property-based, contract and database tests run in seconds, then DOM journeys,
  layout geometry checks at ten screen widths, accessibility and mutation testing. Browser screenshots are
  a last resort.
- Releases go through gates that run before anything reaches a server: secret scanning, signed commits,
  dependency audits and, for some systems, a release proof on the server that refuses an unsigned commit.
- CI/CD runs on a self-hosted GitLab. This GitHub account holds read-only copies.

Source code belongs to the governments and organisations I build for, so most repositories here are
private. If you'd like a walkthrough of one, get in touch.
