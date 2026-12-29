# RustBIMRvt — public version matrix and limits

*Last checked: 2026-12-29. Reference tests, not a compatibility guarantee.*

![Version matrix](vp-matrix-en.svg)

## Read / audit

- **2011–2027** are read/audited.
- **2026 and 2027 are sources**, not write targets. The 2027 schema is rule-derived; there is no ODA 27 oracle.
- This is our reader's result; open-test results are separate (see below).

## Conversion targets

| Capability | 2022 | 2024 | 2025 | 2026 / 2027 |
|---|---|---|---|---|
| Upgrade target | reader-checked only | opens in Autodesk® Revit® | opens in Autodesk® Revit® | not a target |
| Downgrade from 2025 | unverified; failed the Revit® 2024 open test | opens in Autodesk® Revit® | — | — |

- **2024 / 2025** reference outputs open in Autodesk® Revit®.
- **2022** target is reader-checked only, not Autodesk® Revit®-verified.
- **2025 → 2022** is unverified and did not pass our Autodesk® Revit® 2024 open test. Treat it as unsupported.
- **2026 / 2027** sources convert to 2022/2024/2025 with partial Autodesk® Revit® acceptance: 2026 — 4/4 files; 2027 — 35/39 in Revit 2024 and 34/39 in Revit 2025.
- Writing **2026 / 2027** as a target is not supported.
- Each conversion returns a **loss report** and is re-read by our reader.

## Export

- **GLB**: default 3D view; visibility rules applied (explicit hidden list, element-table membership, geometry presence). Worksets, crop regions, design options and per-view overrides are not evaluated. No textures; UVs are exported (TEXCOORD_0). Tessellation covers Plane, CylSurf and ConeSurf faces; other surfaces are skipped and counted. GLB must stay below 4 GiB.
- **Properties**: visible geometry elements of the default 3D view; 17 columns; views, levels, grids and schedules are not listed.
- **Schedules**: schedule-check add-in for Autodesk® Revit® 2024/2025; the Rust extractor reads 2011–2027. Formula text and conditional formatting are not exposed by the Autodesk® Revit® API and are declared unavailable. The stored table is a cache, not live evaluation.

## Audit

Audit checks seven violation families with documented exceptions. It is **semantic self-consistency**, not proof that Autodesk® Revit® opens the file.

## Limits

- Private alpha. No public download, no source release, no license file. Nothing in this repository grants rights to the toolkit.
- Not an editor or renderer; not official Autodesk validation.
- No SLA; "verified" refers to the described reference tests, not a guarantee.
- 2027 schema is rule-derived; Autodesk® Revit® acceptance of 2026/2027 conversion outputs is partial.
- Do not send client or NDA models; the toolkit runs locally and does not upload files.

## Source of truth

- https://rustrevit.online/status/ — full status (registered users).
- https://rustrevit.online/facts.json — machine-readable capability matrix.
- https://rustrevit.online/contracts.json — operation contracts.

Independent project, not affiliated with Autodesk, Inc. Autodesk® and Revit® are registered trademarks of Autodesk, Inc.
