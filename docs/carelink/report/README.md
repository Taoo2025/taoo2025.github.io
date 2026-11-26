# CareLink interactive project report

Public presentation: https://taoo2025.github.io/carelink/report/

An English-default, Chinese-switchable walkthrough of the existing Nigeria/FCT prototype. Seven chapters total **15 minutes of suggested speaking and interaction time**; this is a guide, not a timed usability-study result. Reading mode shows all chapters, focus mode hides the chapter rail, and the product can be operated inside the page or opened separately. A laptop or desktop is recommended for the three-panel map workspace; the narrative also adapts to narrow screens.

## Presentation sequence

| Chapter | Time | Operation and evidence |
|---|---:|---|
| Purpose | 1:30 | Explain facility-to-facility planning and the Nigeria/FCT pilot. |
| Data and methods | 2:00 | Show the six-source table; distinguish national browsing from FCT integrated calculations. |
| Place and population | 2:00 | Filter Abaji (47 facilities), inspect Odu's registered-versus-coordinate LGA conflict, reset and toggle WorldPop. The PDP context panel is available for historical survey figures. |
| Higher-level road routes | 3:00 | Search Oripisaka, inspect the three candidates, select Rubochi. Rubochi is the **second** candidate for cross-LGA illustration, not the nearest or a clinical recommendation. |
| DIOS evidence | 3:00 | Inspect the Gwarinpa article; separate program scope, mentioned hospital and meeting location. Show the 12 outside-FCT clues and 79 source-limited records. |
| Plans and handoff | 2:00 | Preserve the selected route, enter author and rationale, save, review with evidence, export JSON and demonstrate importing in another browser. Only use clearly labelled test planning records; never enter patient identities. |
| Results and future | 1:30 | Explain delivered functions, evidence limits, and future validation/data requirements. |

The step buttons display instructions; **they do not automatically operate the embedded product**. Users click the actual controls in the product. Hospital state is retained between chapters 3, 4 and 6; DIOS has a separate persistent frame. The presentation does not inject a pre-saved clinical or QA record.

## Source and implementation

The report is static HTML/CSS/JavaScript in this directory, served by the existing GitHub Pages site. `evidence.json` is a small derived snapshot of the existing published public datasets at product baseline `73d891fd57053c1be24d5697692345370802a02c`. Source hashes and consistency results are in [DATA_CHECKS.json](DATA_CHECKS.json). The source-derived SVG maps simplify administrative outlines for an overview; the actual Leaflet product supplies interactive detail. They are not risk maps or an independent routing engine.

Runtime data, product code and full method documents remain in their existing locations. No new hosting service or API credential is required. The six-source table links HDX, Geofabrik, GRID3/ArcGIS, WorldPop, organizer PDP export and DIOS dashboard. Public raw article texts are not bundled.

## Integrity boundaries

- 46,146 facility records support national browsing. Integrated administrative, population and road analysis covers FCT. Of 576 FCT-registered facilities, 570 match the working LGA boundaries, 2 conflict internally and 4 fall outside. This is a consistency check, not a field survey or proof of positional error.
- Routes connect source coordinates to nearby motor-vehicle graph nodes and compare **registered higher levels**. Primary goes to Secondary/Tertiary; Secondary goes to Tertiary. Hospital services, current acceptance, entrances and clinical suitability remain unverified. Minute estimates use stated speed assumptions and are not actual journey observations; 7 unsupported turn relations and unknown gates remain limitations.
- Population figures are modelled 2025 counts at grid centres and straight-line proximity, not pregnant-women counts, patient demand or driving-time coverage. Each grid cell is counted once for each threshold. Model years differ across sources.
- PDP supplies historical FCT survey context (DHS 2018 / MIS 2015), not hospital capacity or a ranking variable.
- The 262 Nigeria-tagged DIOS records have access checks and AI-assisted review of principal passages. The 183 readable, 76 unavailable and 3 mismatched/insufficient records describe the existing review snapshot, not 262 independently verified facts. All await human confirmation. No patient coordinates or confirmed FCT LGA case events are invented.
- Browser-local plans and JSON handoff do not implement a shared database, hospital acceptance, continuous surveillance, DIOS/PDP+ write-back, clinical validation or validated future-site optimization. These remain future work.

## Verification

See [TEST_REPORT.md](TEST_REPORT.md). Testing exercises the actual published product bundle in an isolated preview, then checks the deployed report publicly. It does not establish clinical safety or certify every possible interaction/data record. Source/body access results from 13 November are kept distinct from this report's 26 November consistency and UI review.
