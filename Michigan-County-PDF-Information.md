# Michigan County PDF Information

> **Caveats:** Michigan has **no party registration**; the Democratic "registration share" is a stand-in, the **August 2024 Democratic primary share** per county. **All 2026 numbers are UNOFFICIAL** (uncertified as of Nov 2026), and **27 counties (including Wayne, Oakland, Washtenaw) use NBC News county estimates** scaled to the official statewide total. Ottawa uses its county canvass. Muskegon, Ogemaw and Wexford carry data-quality flags. Model residuals are not by themselves evidence of fraud.

## Download

- **[Michigan 83-county data PDF](https://raw.githubusercontent.com/mbenson8989/Michigan-Election-Analysis/main/data/Michigan_83_County_Democratic_Registration_and_Vote_Change.pdf)** (3 landscape pages)
- Matching table: [Michigan_83_County_Democratic_Registration_and_Vote_Change.csv](https://raw.githubusercontent.com/mbenson8989/Michigan-Election-Analysis/main/data/Michigan_83_County_Democratic_Registration_and_Vote_Change.csv)

All 83 counties, sorted by 2026 Democratic share of "registration" (highest first), plus a statewide totals row that sums the county counts and recomputes the share and percent changes from those sums.

Michigan has no party registration, so the "registration" columns are Democratic primary stand-ins, named exactly below. 2026 results are unofficial. Starred counties use NBC News estimates scaled to the unofficial SOS statewide total; Ottawa (‡) uses its county canvass; Muskegon, Ogemaw and Wexford (†) have data-quality issues. The floor county is **Missaukee** (lowest 2022 Democratic share of ballots) and the ceiling county is **Berrien** (largest 2022-to-2026 Democratic share gain).

## Columns

- **Dem Reg Share 2026 %** — the locked stand-in D used for 2026 in the existing analysis: the county **Democratic percent of major-party votes in the August 2024 U.S. Senate primary**. This is one fixed value per county, not a 2026 registration file.
- **Dem Reg 2022** and **Dem Reg 2026** — the registration-*count* stand-in used in the stacked-chart work: **Democratic votes in the August 2022 and August 2026 gubernatorial primaries**. No county lost Democratic primary ballots.
- **Reg Change # / %** — 2026 minus 2022 primary count, and that change as a percent of the 2022 count.
- **Dem Gov Votes 2022 / 2026\*** — votes for the Democratic governor candidate in the November general election (2022 certified; 2026 unofficial).
- **Vote Change # / %** — 2026 minus 2022 Democratic governor votes, and that change as a percent of the 2022 total (the 2022 base).
- **Total Ballots 2022 / 2026\*** — official Michigan Secretary of State turnout (total ballots cast). 2022 is certified; 2026 is unofficial.
- **Ballot Change # / %** — 2026 minus 2022 ballots, and that change as a percent of the 2022 total.

The statewide Democratic registration share is the statewide August 2024 U.S. Senate primary Democratic share of major-party votes (not an average of the county shares). The statewide 2026 Democratic governor vote total in the table is the sum of the county figures (2,613,240). That can differ by a couple of votes from the unofficial SOS statewide headline (2,613,238) because 27 counties are scaled NBC estimates rounded to whole votes.
