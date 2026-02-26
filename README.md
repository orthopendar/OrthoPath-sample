# OrthoPath — Sample & Documentation

**Assistive-only clinical decision support (CDS) for orthopaedics.** OrthoPath does not autonomously diagnose, prescribe, order tests, or guide discharge. All outputs require independent clinical review by a qualified clinician.

---

## Live application

- **Web:** [https://pendarlink.com](https://pendarlink.com) — OrthoPath CDS modules (Ottawa Rules, Regional Anesthesia Anticoagulation, Open Fracture Management, Pathologic Fracture Risk).

---

## What is in this repository

This repository is for **discovery and sample content only**. It contains:

- **README** (this file) — project description, disclaimer, and links.
- **[REPOSITORY_STRUCTURE.md](REPOSITORY_STRUCTURE.md)** — high-level overview of the full OrthoPath monorepo layout and tech stack (documentation only; no source code).
- **sample_protocol/** — one sanitized protocol pack (Ottawa Ankle & Knee Imaging Rules) showing the shape of a protocol: `protocol.yaml`, `rules.yaml`, `rationales.md`, `ui_copy.md`, `evidence_manifest.json`. The full system includes additional modules and internal tooling not included here.

Full source is maintained in a **private** repository. This repo is curated for public visibility and sample use only.

---

## Authorship and contact

- **System developer:** Dr. Ehsan Pendar, MD — Clinical Informatics Lead and System Architect.
- **Contact:** [orthopendar@gmail.com](mailto:orthopendar@gmail.com), [info@pendarlink.com](mailto:info@pendarlink.com)
- **LinkedIn:** [linkedin.com/in/orthopendar](https://www.linkedin.com/in/orthopendar/)

OrthoPath is developed as an assistive, evidence-anchored CDS reference. It has not undergone regulatory clearance (e.g. FDA 510(k), CE marking). Use is at the clinician’s responsibility.
