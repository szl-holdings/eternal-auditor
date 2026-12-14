# eternal-auditor (GitHub backing repo: WIRED)

Operational GitHub-side source mirror of the Hugging Face Space [SZLHOLDINGS/eternal-auditor](https://huggingface.co/spaces/SZLHOLDINGS/eternal-auditor), wired by the estate wiring lap on 2026-12-08. This repo carries the Space frontend, backend and Dockerfile so the app builds and runs from GitHub, aligned with the live Space.

## Scope and data boundary

Whether the repository is non-clinical and whether it accepts patient data or PHI are UNKNOWN; the excerpt states no such boundary. Each cycle reads the commit list of SZLHOLDINGS/frontier-54-runs, samples 40 public SZLHOLDINGS Spaces rather than private Spaces or the full catalog, and writes one JSON record to that dataset under officers/ only when a write token is configured.

## Run it

- ```bash
docker build -t eternal-auditor . && docker run -p 7860:7860 eternal-auditor
## What this is NOT

- It is not an estate-wide audit or sweep; it performs only the two stated checks.
- It does not audit code, models, data, security, or the rest of the estate.
- Its records are unverifiable logs, not receipts.
- A missing AUDITOR_SECRET causes a fallback to a fixed default visible in app.py, so a signature made that way proves nothing about who wrote the record.
- Its hash chain is not persistent and resets on every restart or rebuild.
- Its hourly loop runs only while the Space is awake.

```
- Live instance: https://huggingface.co/spaces/SZLHOLDINGS/eternal-auditor

## Alignment facts

- Text files mirrored from the Space tree: 11
- Skipped (binary or >256KB): Dockerfile. Binaries remain on the Space; nothing was fabricated to fill them.
- Alignment receipt: SZLHOLDINGS/wave-logs mesh/2026-12-08/ouroboros/github-wiring-lap/

## Original backing README (verbatim, preserved)

> # eternal-auditor
> Backing repo for HF Space SZLHOLDINGS/eternal-auditor (szl-holdings estate alignment, LAP133 fire)

## Space card (from the Space README)

---
title: SZL Eternal Auditor
emoji: 🔍
colorFrom: indigo
colorTo: green
sdk: docker
pinned: false
license: apache-2.0
short_description: "Bounded sample of 40 public Spaces, not the full estate."
---

<!-- SZL-ESTATE-CARD:v2:START -->
<p align="center"><a href="https://a-11-oy.com/"><img src="https://huggingface.co/spaces/SZLHOLDINGS/README/resolve/main/assets/estate-banner-v2.svg" alt="SZL Holdings — governed, receipted, verifiable" width="100%"></a></p>

**Control before action. Evidence after.**

[Product](https://a-11-oy.com) · [Proof](https://a11oy.net) · [GitHub](https://github.com/szl-holdings) · [HF org](https://huggingface.co/SZLHOLDINGS)
<!-- SZL-ESTATE-CARD:v2:END -->

# SZL Eternal Auditor
<!-- HOLO3D:v1 -->
## SZL Holo-Stats 3D

![SZL Holo-Stats 3D](assets/holo_stats_3d.svg)

*Live hub metrics, isometric holo render, geometrically non-overlapping, 2026-11-26T23:33Z. Receipts: SZLHOLDINGS/wave-logs mesh/2026-11-26/ouroboros/holo3d-cards/*

<p align="center"><img src="https://huggingface.co/spaces/SZLHOLDINGS/eternal-auditor/resolve/main/holo/banner.svg" alt="SZL Holo Banner"></p>


A background loop that runs once an hour while this Space is awake. It does not sweep the estate.

## What each cycle does

- Reads the commit list of the dataset SZLHOLDINGS/frontier-54-runs and records the age of the newest commit (PASS if 24 hours or less, otherwise FAIL).
- Takes a bounded sample of 40 public SZLHOLDINGS Spaces (not the full catalog, and not private Spaces) and counts how many report the RUNNING stage.
- Writes one JSON record to SZLHOLDINGS/frontier-54-runs under officers/ (only when a write token is configured).

## What it does not do

It does not audit code, models, data, security or the rest of the estate. The two checks above are all it measures.

## Records and limits

- Records are HMAC-SHA256 signed with a secret read from the AUDITOR_SECRET setting. If that setting is missing, the current code falls back to a fixed default value that is visible in app.py, so a signature made that way proves nothing about who wrote the record.
- The hash chain is kept under /data. This Space has no persistent storage, so the chain resets on every restart or rebuild.
- Treat these records as unverifiable logs, not as receipts.

---

**Status:** this Space is a live hourly loop when it is awake. For the current cycle number, chain state, and how many records this process still holds, use [/api/live](https://szlholdings-eternal-auditor.hf.space/api/live). History counts are for the current process only: the on-disk chain resets on restart or rebuild, so a smaller history than an earlier report is not proof that older cycles did not happen.

## Estate provenance

🜂 **SZL Holdings estate artifact** — *the estate that receipts its own thinking.*

- Front door: <https://a-11-oy.com> · org: <https://huggingface.co/SZLHOLDINGS> · source: <https://github.com/szl-holdings>
- Doctrine v11 · Λ = Conjecture 1 (advisory) · estate honesty bus: <https://a-11-oy.com/api/a11oy/healthz>

## Honest limitations

- Shared `cpu-basic` hardware. No GPU or performance claims.
- This card describes function and measured status only — it is not itself a receipt. Verified estate receipts live on the tamper-evident chain and public datasets, not on this page.


---

## SZL estate showcase card

# eternal auditor

A cycle log from a bounded sample. Each cycle records the receipts-dataset commit age and the RUNNING count for 40 public Spaces. It does not audit models, data, security, or the rest of the estate.

- **Repo:** [SZLHOLDINGS/eternal-auditor](https://huggingface.co/SZLHOLDINGS/eternal-auditor)
- **Canonical source:** https://github.com/szl-holdings (org)

<p><img src="assets/szl-card/mesh-receipts.svg" alt="Receipt families" width="720" /></p>

<!-- szl:showcase-card v1 generated 2026-11-20T06:21:39Z by szl-holdings/estate-cards weaver v0.1.0 -->

<sub>Generated by the [estate-cards weaver](https://github.com/szl-holdings/estate-cards) (stdlib Python, deterministic SVG, KANCHAY palette). Numbers labeled MEASURED/REPORTED/UNKNOWN with capture time 2026-11-20T06:21:39Z UTC; verify at source. Card id f4cad048fb52de34.</sub>
