# ARAL WATCH

**Team AXIS · 2nd place, Alem CubeSat Challenge · World Space Olympiad 2026**  
Alem Tech Fest, Astana, Kazakhstan · February 2026

We went to Astana with a question about the Aral Sea. Could a 10 cm cube carried by a drone measure how the air changes with height over the dried lakebed?

We built the physical prototype. Weather grounded the planned flight, so the final moved to ground demonstrations. One of the most interesting problems fit right on the workbench. When a photo takes dozens of packets to send, how do you stop it from holding up every sensor reading behind it?

[Read the illustrated project book](docs/ARAL-WATCH-Technical.pdf) · [See the team award](assets/award.jpg) · [Explore the 59 judging criteria](review/README.md)

<p>
<img src="assets/enclosure.png" width="49%" alt="Team AXIS CAD rendering of the vented enclosure with GPS antenna and gas sensor">
<img src="assets/sensor-layout.png" width="47.5%" alt="Open assembly showing the optical dust sensor, MQ-135, GPS antenna and ESP32 board">
</p>

*The enclosed and open 1U design. The [overhead view](assets/top-view.png) shows how the components fit on the board.*

To explore the CAD views and filter the rubric offline, download [index.html](index.html) and open it in a browser. All illustrations are embedded.

## My part on Team AXIS

I’m Aruzhan Maratova. I helped source materials, compared prices at two suppliers in Astana and helped assemble our technical documentation. I also went through the scoring sheet to see where we might lose points.

One rule put that in perspective. The extra tasks were worth up to 650 points, but code alone could earn at most half the marks for each criterion. The judges wanted to see the system respond when something went wrong.

Team AXIS built the prototype and produced the CAD models and firmware. The [criterion-by-criterion review](review/README.md) is a retrospective for this portfolio.

## What happened to the photo?

The payload sends it in numbered pieces. During the transfer, the sketch checks the time between pieces. After roughly two seconds, it inserts a fresh telemetry packet and goes back to the image without waiting for an acknowledgement. The normal sensor loop waits up to 800 ms for a reply.

That trade-off leaves a useful test for the next bench session. How often does the receiver get a fresh reading during a long image transfer, and how many fragments make it through?

## Explore the project

| If you’re interested in | Start here |
| --- | --- |
| The Aral Sea, the drone test plan, the air sensors and the 1U enclosure | [Mission and hardware](docs/mission.md) |
| Sensor readings, camera frames, packet checks and radio feedback | [Firmware walkthrough](docs/telemetry.md) |
| The three finalist tasks and what a repeat demonstration would need | [Competition brief](docs/final-tasks.md) |
| Every judging criterion, its maximum and the evidence behind it | [Review](review/README.md) · [CSV](review/criteria.csv) |
| The event, the result and project records | [Sources and scope](docs/sources.md) |

This documentation covers the archived design and sketches. A matching shared header and the host application are missing from the project archive. There are no flight measurements or verified adaptive-radio benchmarks here.
