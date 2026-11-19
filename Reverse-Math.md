# Reverse Math

> **Caveats:** Michigan has **no party registration**; the Democratic "registration share" is a stand-in, the **August 2024 Democratic primary share** per county. **All 2026 numbers are UNOFFICIAL** (uncertified as of Nov 2026), and **27 counties (including Wayne, Oakland, Washtenaw) use NBC News county estimates** scaled to the official statewide total. Ottawa uses its county canvass. Muskegon, Ogemaw and Wexford carry data-quality flags. Model residuals are not by themselves evidence of fraud.

## Original reverse-factoring step
Gap = (Democratic votes / total ballots cast) - Democratic registration share. The original method then subtracted the expected loss from registration-share decline and solved backward for injected or offset votes.

## Why the reverse step is unnecessary for Michigan
Per Morissa's instruction, the reverse step is **unnecessary** and has been dropped. Michigan uses only the two shares and delta-G (see [[Locked-Michigan-Formula]]).

Supporting result from the first run: the expected-loss term did nothing in Michigan. A change in the primary share predicted almost no change in the general-election share (slope 0.02, p = 0.68). Residuals from one cycle barely predicted the other (r = 0.15), and Wayne flipped from +2.07 points (governor) to -3.38 points (president), which is not a fixed pattern.

## Regional constants from the first run (governor 2022 to 2026, president 2020 to 2024 in brackets)
| Region | Governor | President |
|---|---|---|
| Metro Detroit | -1.95 | -2.50 |
| Mid-Michigan | -1.72 | -1.20 |
| Northern Lower Peninsula | -2.24 | -0.78 |
| West Michigan | -0.55 | -0.74 |
| Upper Peninsula | +0.02 | -1.04 |

Regional constants beat one statewide constant (RMSE 1.42 vs 1.61, p = 0.0001), but the regions reorder between cycles. Eleven counties were narrowed out of that fit: Muskegon, Ogemaw, Wexford (data quality); Keweenaw, Luce, Ontonagon, Baraga (under 4,000 ballots); Washtenaw, Ingham, Isabella, Houghton (college counties).
