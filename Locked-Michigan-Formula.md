# Locked Michigan Formula

> **Caveats:** Michigan has **no party registration**; the Democratic "registration share" is a stand-in, the **August 2024 Democratic primary share** per county. **All 2026 numbers are UNOFFICIAL** (uncertified as of Nov 2026), and **27 counties (including Wayne, Oakland, Washtenaw) use NBC News county estimates** scaled to the official statewide total. Ottawa uses its county canvass. Muskegon, Ogemaw and Wexford carry data-quality flags. Model residuals are not by themselves evidence of fraud.

## Formula
- G = (Democratic governor votes / total ballots cast) - D, where D = Democratic % of major-party votes in the August 2024 U.S. Senate primary (stand-in for registration).
- delta-G = G(2026) - G(2022). Because D is the same number in both years, delta-G equals the plain 2022-to-2026 Democratic share change.
- Forward surplus fit, least squares across all 83 counties: `S = m × (D/100) + b`.

## Final fitted equation (Michigan)

Michigan has no party registration, so the equation runs on the **Democratic governor share of total ballots cast**, compared year over year (2022 vs 2026), against a fixed stand-in D.

- **S** = Democratic governor votes ÷ total ballots cast (in %) − D, in percentage points
- **D** = county Democratic % of major-party votes in the **August 2024 U.S. Senate primary** (one fixed value per county, used for both years)

**2022 (all 83 counties):**

```
S = -42.40 × (D/100) + 21.57
```

**2026 (all 83 counties, unofficial 2026 results):**

```
S = -37.79 × (D/100) + 18.81
```

Fit quality: R² 0.69 (2022) and 0.61 (2026); residual SD 4.12 and 4.42 points; RMSE 4.07 and 4.36.

Because D is the same number in both years, the year-over-year change is simply delta-G = S(2026) − S(2022) = Democratic share of ballots 2026 − Democratic share of ballots 2022 (statewide 54.01% to 53.95%; county median −1.16 points).

## Fitted constants (D = Aug 2024 primary share)
| Year | m (SE) [95% CI] | b (SE) [95% CI] | R² | Residual SD |
|---|---|---|---|---|
| 2022 | -42.40 (3.16) [-48.70, -36.11] | +21.57 (1.26) [19.05, 24.08] | 0.69 | 4.12 |
| 2026 | -37.79 (3.39) [-44.54, -31.04] | +18.81 (1.36) [16.11, 21.51] | 0.61 | 4.42 |

Dropping Muskegon, Ogemaw and Wexford barely changes the fit (2022 m -42.66, b +21.79; 2026 m -38.26, b +19.13).

Sensitivity, same-year August primary as D: 2022 m -27.02, b +18.74 (R² 0.53, SD 3.07); 2026 m -11.77, b -0.58 (R² 0.33, SD 1.89).

## Compared with sister states
The same equation fit on Nebraska, Iowa, Kansas and South Dakota (real party registration) gives m from -11.3 to +67.6 and b from -0.9 to +16.4. **Michigan's m is far outside that band** (its whole CI is below -31) and its b is at or above the top. The likely cause is the stand-in: Democratic primary share is more lopsided than the November vote, which forces m negative. Michigan's residual spread (SD 4.1 to 4.4) is inside the band (3.3 to 6.9). Michigan's geographic neighbors (Ohio, Indiana, Wisconsin) also lack party registration, so no true neighbor band exists.

Comparison with Iowa's median +19.4 delta-G: Michigan's median delta-G was -16.6 with the same-year primary stand-in and -1.2 with the 2020 baseline, so Michigan does not follow Iowa's pattern.
