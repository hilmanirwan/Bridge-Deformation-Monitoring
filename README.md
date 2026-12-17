<h1 align="center">🌉 Bridge Deformation Monitoring</h1>
<p align="center"><strong>Surveyor & Cartographer · Indonesia · June–July 2023</strong><br>Robotic Total Station</p>

<p align="center"><a href="Methods.txt">📖 Method guide</a> · <a href="example.csv">📊 Practice data</a></p>

## My role

I monitored bridge elements during box tunnel jacking. I used a robotic total station to observe the same targets over successive survey rounds, then compiled the readings for technical review.

## 📷 Field photos

| Tripod setup | Observation from the bridge deck | Positioning the survey staff |
|:---:|:---:|:---:|
| [![Tripod setup](assets/instrument-setup.jpg)](assets/instrument-setup.jpg) | [![Observation from the bridge deck](assets/staff-observation.jpg)](assets/staff-observation.jpg) | [![Positioning the survey staff](assets/staff-positioning.jpg)](assets/staff-positioning.jpg) |

| Overhead work inside the tunnel | Interior of the box tunnel |
|:---:|:---:|
| [![Overhead work inside the tunnel](assets/overhead-work.jpg)](assets/overhead-work.jpg) | [![Interior of the box tunnel](assets/tunnel-interior.jpg)](assets/tunnel-interior.jpg) |

<details>
<summary>Briefing and field team photos</summary>

| Crew briefing | Field team at the excavation |
|:---:|:---:|
| [![Crew briefing](assets/team-briefing.jpg)](assets/team-briefing.jpg) | [![Field team at the excavation](assets/field-team.jpg)](assets/field-team.jpg) |

</details>

*Original field photographs, cropped or redacted for privacy. Location metadata removed.*

## How much did a target move relative to the baseline?

> **Simulated example** · All values below are invented for practice. The project description above reflects my field experience.

| target | round | easting m | northing m | height m | delta e mm | delta n mm | delta h mm | horizontal mm |
|---|---|---|---|---|---|---|---|---|
| T01 | 0 | 100 | 200 | 10 | 0 | 0 | 0 | 0 |
| T01 | 1 | 100.003 | 200.004 | 10.003 | 3 | 4 | 3 | 5 |
| T01 | 2 | 100.006 | 200.008 | 10.002 | 6 | 8 | 2 | 10 |

Target T01 rose 3 mm and shifted 5 mm horizontally in this example. A height difference alone would miss the horizontal movement.

## Try it yourself

Open [example.csv](example.csv) in a spreadsheet and follow [Methods.txt](Methods.txt) to reproduce the calculations. The guide explains which checks require additional field records.

## What to deliver

A displacement table by target and round, plus a log of any observations requiring review.
