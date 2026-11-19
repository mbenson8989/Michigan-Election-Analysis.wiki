# Michigan Election Analysis

County-level analysis of all 83 Michigan counties, governor 2022 vs 2026, with president 2020/2024 checks.

> **Caveats:** Michigan has **no party registration**; the Democratic "registration share" is a stand-in, the **August 2024 Democratic primary share** per county. **All 2026 numbers are UNOFFICIAL** (uncertified as of Nov 2026), and **27 counties (including Wayne, Oakland, Washtenaw) use NBC News county estimates** scaled to the official statewide total. Ottawa uses its county canvass. Muskegon, Ogemaw and Wexford carry data-quality flags. Model residuals are not by themselves evidence of fraud.

## Contents
- [[Reverse-Math]]: the original reverse-factoring step, and why it is unnecessary for Michigan
- [[Locked-Michigan-Formula]]: the forward surplus equation and Michigan's fitted constants
- [[Floor-and-Ceiling]]: floor (most Republican baseline) and ceiling counties
- [[Graphs]]: every chart
- [[Michigan-County-PDF-Information|Michigan County PDF Information]]: 83-county data PDF (registration stand-in, votes, and ballots, 2022 vs 2026)

## Headline findings
- Fitted surplus constants (`S = m × (D/100) + b`): 2022 m = -42.40, b = +21.57; 2026 m = -37.79, b = +18.81. These sit far outside the Nebraska/Iowa/Kansas/South Dakota band, mostly because the primary stand-in is not real registration.
- Republican governor votes rose 6.8% statewide (1,960,635 to 2,093,435) and fell in only 6 small Upper Peninsula counties (412 votes total). The Republican-trimming hypothesis does not hold.
- The +7.5% Democratic gain is concentrated: Wayne produced 38% of it, the top 10 counties 93%. Outside Wayne and Oakland, both parties grew almost equally (D +95,810, R +95,689).
- No county's 2026 midterm turnout reached its 2024 presidential turnout. No county's 2026 Democratic share matched Harris 2024 within 0.10 points; all ran 1.4 to 9.2 points above.
- No voting-equipment vendor effect once region and county size are controlled.

Related: [Nebraska Cedar Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)

Data and charts: [repository](https://github.com/mbenson8989/Michigan-Election-Analysis)
