# Prediction locked on 30 December 2026, before the data exist publicly
TESS sector 112 (22 December 2026 to 17 January 2027, camera 2) looks at TIC 189531638 now. Its images are not public yet. Sector 113 (17 January to 13 February 2027) has the star at the very edge of two cameras and may miss it.

## TIC 189531638
Period 2.8961393 d, mid-transit BTJD 3339.96219 (uncertainty in January 2027: 6 minutes, 1 sigma). Window 1.32 h.
Predicted middles in sector 112, UTC at the barycentre: every 2.8961393 d, for example 2027-01-03 03:16, 01-06 00:47, 01-08 22:17, 01-11 19:48, 01-14 17:18.
Predicted dip in the light of both stars, in our own photometry (repeat.py, hard.py, same settings, transits masked in the cleaning): 590 +- 70 ppm. Typical noise of one sector: about 170 ppm.
Rule, with d the measured dip and s its scatter at other phases:
- passed: d/s at least 2 and |d - 590| at most 2 sqrt(s^2 + 70^2)
- failed: d lower than 590 by more than 2 sqrt(s^2 + 70^2)
- undecided: anything else, or fewer than 4 usable transits
Chance to pass if real: about 90 %. Chance to pass by luck: about 2 %.
Second rule, all nine sectors, blind: 2.8961 d must stay the strongest period and its strength must rise above 10.0.

## TIC 249236416
No TESS sector up to 121 (September 2027) sees it. Period 10.171536 d, mid-transit BTJD 2916.4047. Predicted middles, UTC at the barycentre, +- 6 minutes: 2027-03-28 11:48, 04-07 15:55, 04-17 20:02, 04-28 00:09. Depth 1.0 to 1.5 %, length 2.7 +- 0.2 h.
