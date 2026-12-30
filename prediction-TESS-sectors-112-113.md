# Test of TIC 189531638 on data that nobody has seen yet

- **Written:** 2026-12-29, before any image of these dates was public in the cutout service we use
- **Status:** private. The rules below may not change after this date.

## The idea

All tests so far used the same eight sectors in which we found the signal. TESS is observing this star again: sector 112 runs from 22 December 2026 to 17 January 2027, and sector 113 from 17 January to 13 February. We state now where the dips must fall. Then nothing is searched and nothing can be tuned.

## Fixed values

| Value | Fixed at |
|---|---|
| Period | 2.8961393 days |
| Middle of a transit | BJD 2459954.774092 |
| Length | 1.36 hours |
| Expected depth | 0.16 % by this measure (all eight sectors: 0.158 to 0.173 %) |
| Light curve | our combined curve, 10-minute steps, version 6.2 without changes |
| Measuring program | `scripts/new_sectors.py`, SHA-256 `9beffdc637ca2ce68d130a126ae478a2f99b0b7eaf68b6537dfb0231f8dd9319` |
| Program state | commit `8defb309b5fab628c095ed55c8b6e6be5a8c25ef` |

## Data

Sectors 112 and 113 together. The end of sector 111, after 15 December 20:15 UTC, is also new; it is reported separately and does not count for the verdict.

## Verdict

| Strength in sectors 112 and 113 together | Verdict |
|---|---|
| 3 times the error or more | Passed: the signal is real |
| 1.5 to 3 | Undecided: wait for more data |
| Below 1.5 | Failed: we withdraw the candidate |

- A real signal should reach about 5 times the error.
- Noise reached 3 in 0.2 % of the trials on this star, and in 0.5 % on known planet stars.
- Of 7 known small planets with an expected strength of 4.5 to 6, six passed this test and one reached only 1.3. So a real planet can fail it.
- Sector 112 alone is reported when it arrives. It gives no verdict, because one sector should reach only about 3.5.
- If a sector is lost or badly disturbed, that is reported, and the other one gives no verdict alone.

## Predicted dips (UTC, within 3 minutes)

- **Sector 112:** 22 Dec 13:14, 25 Dec 10:44, 28 Dec 08:14, 31 Dec 05:45, 3 Jan 03:15, 6 Jan 00:46, 8 Jan 22:16, 11 Jan 19:47, 14 Jan 17:17
- **Sector 113:** 17 Jan 14:48, 20 Jan 12:18, 23 Jan 09:48, 26 Jan 07:19, 29 Jan 04:49, 1 Feb 02:20, 3 Feb 23:50, 6 Feb 21:21, 9 Feb 18:51, 12 Feb 16:22

These times are at the centre of the solar system. On Earth they differ by a few minutes.

## What it cannot show

A pass proves that the dips are real. It does not prove which star dims, and it gives no mass.
