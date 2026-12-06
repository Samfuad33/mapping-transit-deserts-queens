# Mapping Transit Deserts in Queens, NYC

**Headline: 27 transit deserts, home to 103,211 people** — threshold-conditional: a census tract counts as a transit desert when it is beyond a 400-metre walking bus catchment and beyond a 0.5-mile walking cutoff to the subway, and meets the high-need test. The study covers 689 census tracts and 2,323,036 people in Queens, NYC.

## Live dashboard

[Mapping Transit Deserts in Queens — Tableau Public](https://public.tableau.com/app/profile/samuel.fuad/viz/MappingTransitDesertsinQueens/MappingTransitDesertsinQueens)

## Method

Walking-network distances (not straight-line distances) from each census tract centre to the nearest bus stop and subway station, using MTA GTFS scheduled service and ACS 2024 data. A tract is a transit desert when it is beyond a 400 m walking bus catchment and beyond a 0.5-mile walking cutoff to the subway, and it meets the high-need test (one or more of: household poverty, no-vehicle households, age 65+ or youth under 18, disability, or limited English proficiency, by the quartile rule). Baseline is weekday daytime (weekday, 07:00-19:00), with sensitivity checks by time of day and day of week, a second router, and a majority-block rule.

## Key findings

- **27 transit deserts, 103,211 people** (threshold-conditional; weekday daytime baseline).
- **Only 9 of the 27 deserts are firm** once ACS survey uncertainty is propagated; the desert count ranges from **9 to 60**, with 27 as the point estimate.
- A second router, **OSRM, keeps 23 of the 27** deserts; 4 flip to at risk.
- The count is a weekday daytime result: on **Sunday late night (23:00-05:00) there are 104 deserts, home to 370,995 people**.
- The 27 is a tract-centre classification; only 12 of the 27 stay deserts under the majority-block rule.

## Review

ChatGPT review of v17 scored **100/100** (provisional, dashboard PDF fully inspected).

## About this project

This is an **independent portfolio project**, not a submitted capstone. The submitted capstone is the NYC 311 project.

## Files

- `TRANSIT_DESERTS_V17_YARISH_APPLIED.md` — full v17 project note: headline, method, findings, sensitivity checks, and limitations.
- `MFuad_C672_CapstonePaper_v17.docx` — paper (v17).
- `MFuad_C672_ExecSlides_v17.pptx` — executive slides (v17).
- `verification_appendix_v17.pdf` — verification appendix (v17).
- `dashboard_sheets_v16.pdf` — dashboard sheets. Note: the v16 sheets PDF is retained as the v17 sheets file (a pre-publication snapshot; v17 adds no new sheet).
