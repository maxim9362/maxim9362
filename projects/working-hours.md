# Working Hours Bot
[← Portfolio](../README.md) · Private source · Illustrative data

I built a Telegram bot to turn shift records into monthly reports. A user enters start and end times, adds an optional note and exports the result to Excel or PDF.

## Try a sample shift

A shift runs from 07:00 to 17:00. The configured break is 30 minutes. The first eight paid hours use the base rate and the next 90 minutes use 125%.

<details>
<summary>Show the calculation at a sample base rate of ₪60/hour</summary>

| Item | Time | Amount |
| --- | ---: | ---: |
| Regular hours | 8 h | ₪480.00 |
| Overtime | 1 h 30 min | ₪112.50 |
| **Total** | **9 h 30 min** | **₪592.50** |

These are personal settings for this example. A custom shift percentage overrides the standard split.

</details>

## Implementation

I use decimal arithmetic for pay, store shifts in SQLite and generate reports with separate totals for each rate.

**Tools** · Python · aiogram · SQLAlchemy · SQLite · openpyxl
