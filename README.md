# DatAfri Protocol

**An open data protocol family for African digital infrastructure.**

DatAfri is a lightweight, modular protocol designed to make African-built apps interoperable by default. It solves four foundational problems that every digital system in Africa runs into: 
- Unique identity across offline devices
- Sync and conflict resolution in low-connectivity environments
- Privacy handling aligned with the African Union Malabo Convention
- Reliable deletion that cannot be reversed by a late-syncing device.

### Structure
The protocol is structured in two layers:

- **DatAfri Base** is the foundation. Every record in any DatAfri-compatible system follows this structure.
- **DatAfri Domain Protocols** sit on top and define what goes inside records for specific use cases.

The first published domain is **DatAfri Health**. **DatAfri Learn** and **DatAfri Watch** are in development.

---

## Why this exists

Africa has no shortage of EdTech, health tech, and surveillance tools. What it has lacked is a common substrate that lets these tools talk to each other without custom integration work every time. 

Existing global standards like xAPI, FHIR, and Caliper were designed for environments with reliable connectivity, mature legal frameworks, and English-first metadata. 

DatAfri does not replace these standards. It complements them by adding the layer that African deployment realities actually require: offline-first sync, multilingual record handling, and Malabo-aligned privacy by construction.

---

## Repository contents

```
README.md               # This file
BASE-PROTOCOL.md        # DatAfri Base specification v0.1
DOMAIN-HEALTH.md        # DatAfri Health domain specification v0.1
LICENSE                 # CC BY 4.0 for specifications, MIT for code

```

---

## Reference implementations

| Application | Description | URL |
|---|---|---|
| Asibi | Offline-first community health triage PWA | https://asibi.vercel.app |
| BorderHealth | Point-of-entry health screening | https://borderhealth.vercel.app |
| EpiRadar | Outbreak intelligence dashboard | https://epiradar.vercel.app |
| EpiSitRep AI | AI-assisted situation report generator | https://episitrepai.vercel.app |

---

## Design values

**Lean.** The base layer is small. It solves only what every domain needs. Domain extensions add domain-specific content. Implement only what you need.

**Open.** CC BY 4.0 for specifications. MIT for code. Use it, modify it, build commercial products with it.

**Ridiculously easy to adopt.** An intermediate developer should be able to produce a valid record within fifteen minutes of first reading.

**Built for Africa, compatible with the world.** Addresses African deployment realities while maintaining documented compatibility with FHIR, xAPI, and IDSR.

---

## Getting started

- Full specifications: `BASE-PROTOCOL.md` and `DOMAIN-HEALTH.md`

---

## Authorship

DatAfri Protocol is developed by **Anthony E. Areghan**, an independent developer based in Nigeria.
GitHub: https://github.com/nero1

---

## License

Specifications: Creative Commons Attribution 4.0 (CC BY 4.0).
Code: MIT License.
