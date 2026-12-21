# The three tasks from the CubeSat final

[Project](../README.md) · [All 59 criteria](../review/README.md) · [Firmware walkthrough](telemetry.md)

The two pages handed to finalists describe three challenges worth up to 650 points together. This is an English account of those tasks and the surviving team work. The limits below are the judges’ published maxima.

The finalists’ document called for code and documentation in advance, followed by a demonstration. It recommended 20–30 minutes for each team, covering startup, the radio link indoors and outdoors, and any extra tasks. The weather ruled out flight evaluation. For sections E–G, showing code alone limited each criterion to half credit at most.

## 1. Fault detection, isolation and recovery · 50 points

**The brief.** Detect a frozen sensor, a lost link, a voltage spike or invalid readings. Use telemetry to tell which subsystem is responsible. Decide whether to reset a module, enter a restricted mode or switch to a backup. Record the event and the outcome. Demonstrate successful recovery from at least two different failures.

**The team approach.** The FDIR note proposes suspending the camera, keeping a short status beacon alive and trying to reinitialise the sensor. The payload sets a sensor-failure status if the barometer or motion sensor fails at startup. It includes that status in its telemetry.

**The open question.** The camera checks a safe-mode flag, but the archived sketch never sets that flag to true. Its periodic check clears the status after a temperature reading above −100 °C. A useful repeat demonstration would distinguish a recovered barometer from a motion sensor that still needs attention.

## 2. Getting a clean CSV from LoRa · 100 points

**The brief.** Accept packets from a LoRa receiver or simulator, check a checksum or CRC-8, discard damaged packets, suppress duplicate packet IDs and write valid rows to a CSV with headers. Keep the logger stable when file operations fail.

**The team approach.** The receiver checks type, packet size and CRC-8, then prints valid telemetry or image fragments. It acknowledges good telemetry. The sender assigns sequential IDs. The image reliability note also describes collecting JPEG fragments in order.

**The open question.** The supplied serial output is one step before a file. To verify the complete task, keep the logger, a sample CSV and a replay containing a duplicate, a corrupted packet and a write failure. [See the field list and proposed checks](telemetry.md).

## 3. Adapting the radio to the channel · 500 points

The most heavily weighted challenge asked teams to adjust a live radio link as noise, interference and packet loss changed. It also required a reason for each change.

| Area | What the team had to demonstrate |
| --- | --- |
| Four controls | Adjust spreading factor, bandwidth, coding rate and transmit power from measured conditions. |
| Link quality | Track packet delivery ratio, bit or packet errors, delay and the energy required per delivered bit. |
| Custom protocol | Handle positive and negative acknowledgements, retries, timeouts and ordering above LoRa. The brief called for a team-designed link layer. |
| Mission target | Optimise against a stated goal. Examples included delivering the most data in ten minutes or minimising energy while delivering at least 95% of packets. |
| Evidence | Preserve each setting change with a timestamp. Compare performance before and after adaptation and explain the decisions. |

The 95% threshold was an example target in the brief. The archive contains no measured result for it.

**The team approach.** The ground station reads signal strength and signal-to-noise ratio. An acknowledgement carries a suggested spreading factor back to the payload. The saved ground program keeps SF9 active. The report describes an alternative policy with three modes. Comparing the two would require the matching build and paired logs.

### A repeatable comparison

Use equal test windows and the same source data for both modes. Count unique accepted packets divided by unique packets sent. Record the time until a matching acknowledgement, total delivered image bytes and energy consumed during the window. Label the fixed baseline and the adaptive run separately. Include incomplete images in the results.

## How the rest of the rubric fits

A working system and its software could receive 200 points each. Documentation and the radio demonstration were worth 150 each. These four areas add up to 700 points. The three tasks add 650 and the bonus adds 50. The first tiebreaker was adaptive radio, followed by the working system.

[See the full evidence table](../review/README.md) · [Download the CSV](../review/criteria.csv)
