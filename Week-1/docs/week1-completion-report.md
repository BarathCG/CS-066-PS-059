# Week 1 design completion report — PS-059

**Date:** 10 December 2026  
**Status:** Design documentation complete for review; policy clarifications and official sample files remain open. No production Java implementation was started.

## Final deliverables

| Artifact | Status |
|---|---|
| `design-document.docx` | Primary editable Word document; opened, repaginated and saved in Microsoft Word. |
| `design-document.pdf` | Exported directly from the final Word document; 17 A4 pages. |
| `design-document.md` | Synchronized design content in Markdown. |
| `business-rules.md`, `test-plan.md`, `requirements-traceability-matrix.md` | Rule source, edge-case classification, expanded specifications and traceability present. |
| `decision-log.md`, `clarification-register.md`, `module-ownership.md`, `implementation-roadmap.md`, `viva-preparation.md` | Supporting Week 1 documents present. |
| `diagrams/` | Six Mermaid source files and six PNG renderings present; six high-resolution figures embedded in Word/PDF. |

## Corrections completed

1. Reflowed and sized the tables; shaded headers and repeated header rows remain. The official edge-case table now begins with its heading and first row on the same page. The blank contents page and sparse closing page were removed. The final document was visually inspected after export.
2. Reproduced BR-01 through BR-12 verbatim from the supplied project brief in the business-rule register and Markdown design; verified their operative lines in Word. Summary and lookup tables are explicitly non-normative.
3. Marked D-10 as a supplied requirement about interface and prohibited technologies. D-11 separately records the team's proposed in-memory repository and adapter architecture.
4. Recorded the eight official mandatory edge-case **categories** as O-01–O-08, based on the project owner's confirmation. All T01–T30 expanded scenarios remain: 11 map directly to the eight categories and 19 are additional team-defined boundary and validation tests. None are reported as implemented or passed.
5. Aligned the conceptual entity model, UML class view and lifecycle figure with their Mermaid sources. Trip origin and destination are separate City references; claims per trip are provisionally 0..* (CL-23); claim lines and optional settlements have consistent cardinalities. The no-advance and late-rejection transitions are labeled as proposed/open rather than confirmed policy.
6. Refreshed Word's table of contents and page numbers. PDF was exported from that same Word revision.

## Verification

| Check | Result |
|---|---|
| Word open/save and PDF export | Passed in Microsoft Word. |
| PDF pagination and page size | 17 pages, A4. |
| Word package integrity | Passed ZIP integrity check; six embedded PNG figures. |
| Business-rule source comparison | BR-01–BR-12 source block matches both Markdown rule records; all non-heading source lines occur in Word. |
| Test inventory | O-01–O-08 present; T01–T30 present without deletion. |
| Supporting documentation and diagrams | 11 required primary/supporting files, six `.mmd` and six `.png` files found. |
| Production tests | Not run; Week 1 contains specifications only. |

## Unresolved issues

The 23 entries in `clarification-register.md` remain open. The most consequential are FX rate/input precision (CL-01), date-line and day-bucket interpretation (CL-02/10/21), international lodging and multi-night allocation (CL-03/04), advance estimates and settlement interactions (CL-08/14/22), approval thresholds and override scope (CL-12/13), rejected-claim and no-advance lifecycle branches (CL-11/18), and whether multiple claims per trip are permitted (CL-23). These are explicitly provisional in the design. Official command grammar, sample inputs and expected outputs are still needed before implementation and golden-output testing. Proposed module ownership also awaits team confirmation.

## Read-only laptop tool check

| Tool | Observed result |
|---|---|
| Java 17 | Not found on `PATH` or in the checked `C:\Program Files\Java` installation directory. The available `java` and `javac` report **27.0.1.0.3**; `JAVA_HOME` is unset. This does not prove Java 17 is absent elsewhere on the laptop. |
| Maven | `mvn` is not available on `PATH`; no Maven installation was identified in the checked standard location. |
| Git | Available: **2.55.0.windows.5** at `E:\Github\Git\cmd\git.exe`. |

No software was installed or changed. No production Java code was written, and nothing was pushed to GitHub.
