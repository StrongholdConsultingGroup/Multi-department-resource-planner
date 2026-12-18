# Resource Planner (Excel)

**Current version:** 3.2 (2026-12-17). Each file shows its version, release date and what changed on the ReadMe tab (VERSION section).

Free Excel tool for planning how your people's time and cost are split between operations and projects, quarter by quarter, for up to three years. From **[Stronghold Consulting Group](https://strongholdconsulting.group/)**.

Leaders set the Operations baseline first, then staff projects as a team by skill. The tool shows straight away who is over-allocated, where there is spare capacity, how much of the plan depends on hiring, and what it all costs.

No macros, works for any team, and licensed under CC BY 4.0: free to use and adapt, with credit.

---

## What's in this repository

| File | What it is |
|---|---|
| [`ResourcePlanner_BLANK.xlsx`](https://github.com/StrongholdConsultingGroup/multi-department-resource-planner/raw/main/ResourcePlanner_BLANK.xlsx) | Empty planner: start here |
| [`ResourcePlanner_EXAMPLE.xlsx`](https://github.com/StrongholdConsultingGroup/multi-department-resource-planner/raw/main/ResourcePlanner_EXAMPLE.xlsx) | The same file filled with a fictional IT department (22 people, 9 projects, 2 plan years), to explore |

Click a file name to download it. These links always give the newest version.

---

## Features

- **Resource Entry**: one row per person per year and one block of four quarters per project. You type each person's time as a % of a full-time person.
- **Capacity that reflects reality**:
  - **Availability %** for part-timers, secondments or leave.
  - **Start and end dates** for new hires, leavers and contractors.
  - **Planned hires** ("TBD – Developer") shown separately from named staff.
- **Over-allocation flags**: each person's total is compared with what they are available for. Green = matches, amber = spare time, red = over-allocated.
- **Heat Map**: person × quarter across all plan years, filterable by department, leader or type.
- **Workload**: planned FTE vs capacity for one person, a department, a leader's team or everyone, by quarter, project and person.
- **Capacity and Cost summaries**: by department, project, status and priority for every plan year.
- **Costs**: rates are company defaults (hourly or annual), by role, or per person, with a yearly uplift.
- **Project Labour Cost**: planned internal labour by project and month, ready to copy into the *Program & Project Status Report* tool.
- **Plan snapshots**: save the plan each quarter and see what changed since: project FTE and cost then vs now, and whose plan moved most.
- **Built-in guidance**:
  - a ReadMe and a step-by-step How To;
  - colour-coded columns (required, optional, if needed, automatic) and notes on every column heading;
  - a colour scheme you choose in Settings;
  - protected sheets, so only entry cells can be typed in.
- **Data tables**: the Data and Capacity Data tabs are flat tables for Power BI, PivotTables or a portfolio roll-up.

## Requirements

Microsoft 365, or Excel 2021 or later (Windows, Mac or web).

## Quick start

1. Download `ResourcePlanner_BLANK.xlsx` and save it where your leaders can open it (SharePoint, Teams or OneDrive).
2. Open it and follow the **How To** tab: guide A (setup, about an hour), then guide B (plan the year).
3. Review each quarter (guide C) and take a snapshot (guide E).

Anyone who can open the file can see the rates. Use role or default rates rather than salaries.

---

## Licence

© 2026 Stronghold Consulting Group. Created by Marshall Stawart.

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt these files, including commercially, if you credit Stronghold Consulting Group, link to the licence, and say if you made changes. The files are provided as is, without warranty.

## Version history

| Version | Date | Notes |
|---|---|---|
| 3.0 | December 2026 | First public release: availability, start/end dates, planned hires, heat map, project labour cost, plan snapshots, colour scheme |
| 3.1 | December 2026 | More colour choices in the colour scheme; removed the Theme Accent option (Excel blocks theme colour changes while tabs are protected). |
| update | December 2026 | Entry cells are now pale green instead of yellow. Safer totals formula (same results) for older Excel versions. |
| update | December 2026 | Resource Entry: a dark divider line between each 4-quarter block (totals, available and every project) so each project's quarters are easy to tell apart. |
| update | December 2026 | Settings: the "Alternate rows (reports)" colour now changes the striped rows on every report, and its preview sample updates. |
| update | December 2026 | Resource Entry: the "Totals for year" selector is gone. Row 5 now shows each project's planned labour cost across all plan years (matches Project Labour Cost); the per-year quarterly FTE row was removed. |
| update | December 2026 | Resource Entry: each project heading now shows its target start and end dates (from the Projects tab) under the ID and status. |
| update | December 2026 | Workload: a blank Year (tables) now shows this year (or the first plan year) instead of empty tables. New housekeeping flags on Resource Entry and Settings: rows for years no longer in the plan, and a reminder when the oldest plan year is over. |
| update | December 2026 | Resource Entry: help text moved under the title so the divider lines run to the top. Workload: the By project table stops after the last project instead of listing empty slot numbers. |

| 3.2 | 2026-12-17 | Resource Entry: divider line between each 4-quarter block and each project's target dates in its heading; labour cost per project for all plan years. Workload by-project table uses this year when none is chosen and stops at the last project. Housekeeping flags for past years. Alternate rows colour now works on every report. New VERSION section on the ReadMe. |