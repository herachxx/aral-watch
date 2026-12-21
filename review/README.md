# The 59 judging criteria

This retrospective review pairs the February 2026 CubeSat finalists’ rubric with the surviving AXIS materials. The maximum points come from the rubric. The evidence and suggested checks were added for this portfolio. The team’s individual marks are unknown.

[Spreadsheet version](criteria.csv) · [Final tasks](../docs/final-tasks.md) · [Source notes](../docs/sources.md) · [Project](../README.md)

“Payload” and “ground” refer to the original Arduino sketches. Line numbers follow the copies saved by the team. “Design” refers to the AXIS document dated 3 February. The proposed checks describe a possible repeat demonstration.

The eight sections offer 1,350 base points and 50 bonus points. Working demonstrations were essential in sections E, F and G. Without them, the maximum was half of each criterion. The tiebreakers were G, then A.

## A · Working system · 200 points

| ID | Criterion | Max | What the files show | Suggested check |
|---|---|---:|---|---|
| A1 | Assembly, dimensions and mass | 40 | Design §§2, 4–5 and CAD show the 1U layout. | Record the measured dimensions and mass of the built unit. |
| A2 | Cold start and module setup | 30 | Payload L40–61 initialises buses, sensors and LoRa. | Save the complete startup output from both boards. |
| A3 | Sensor acquisition | 40 | Payload L62–84 collects temperature, pressure, acceleration, GPS and raw gas input. | Compare readings with a reference and verify which sensors are populated. |
| A4 | Radio downlink | 40 | Payload L86–99 and ground L29–56 implement complementary telemetry paths. | Match one transmitted packet to its received record. |
| A5 | Continuous operation | 30 | Payload loop and image routines contain scheduling and timeouts. | Run the full demonstration interval and count stalls or reboots. |
| A6 | Power and protection | 20 | Design §§3.5, 4.2 describes two cells, protection and voltage conversion. | Measure battery voltage under load and check low-voltage reporting. |

## B · Software · 200 points

| ID | Criterion | Max | What the files show | Suggested check |
|---|---|---:|---|---|
| B1 | Software architecture | 40 | The payload separates telemetry, fault checking, ACK handling and image transfer. | Trace dependencies through the shared header and the host application. |
| B2 | Readability and organisation | 30 | Both sketches group named routines and comments by function. | Compare comments with the final serial field order and active settings. |
| B3 | Error handling | 30 | Ground L35–75 checks size and CRC. Payload L167–205 checks image size and timeout. | Record outcomes for short reads, serial interruption and malformed frames. |
| B4 | Onboard modes and scheduling | 40 | Payload L102–130 prioritises the camera and checks status. | Demonstrate a full safe-mode entry and exit. |
| B5 | Ground software | 30 | Ground L29–78 prints data. Pitch slide 5 shows the interface in its waiting state. | Show live plots and the path for a command and response. |
| B6 | Version history and README | 15 | This portfolio organises retrospective documentation. | Recover dated competition commits if available. |
| B7 | Tests | 15 | Notes discuss failure handling, packet integrity and radio feedback. | Keep reproducible test cases with expected and observed output. |

## C · Technical documentation · 150 points

| ID | Criterion | Max | What the files show | Suggested check |
|---|---|---:|---|---|
| C1 | Mission and expected result | 25 | Design §1 links airborne monitoring to dust from the Aral Sea region. | Specify the measurement and a success condition for a field test. |
| C2 | System architecture | 25 | Design §2 and pitch slide 5 describe the sensor, camera and ground links. | Annotate a final wiring diagram with the actual radio count. |
| C3 | Components and wiring | 20 | Design §§2–3 and both sketches identify modules and pins. | Check the wiring against the assembled hardware. |
| C4 | Protocols and processing | 25 | Design §6.2 and the firmware show different revisions of the packet format. | Retain the matching shared definitions and a decoded example. |
| C5 | Resource budgets | 20 | Design §4 contains mass and power estimates. | Reconcile component totals and document link and thermal budgets. |
| C6 | Risks and mitigations | 15 | The fault-handling note covers sensor and camera failures. | Rank issues by likelihood and impact with a test for each mitigation. |
| C7 | Document quality | 10 | The AXIS design file includes a contents page, tables and CAD. The pitch has seven slides. | Check consistency of units, revision names and diagrams. |
| C8 | Development log | 10 | The design, schedule and draft report have dates. | Add decisions, trade-offs and dated evidence for each revision. |

## D · Radio demonstration · 150 points

| ID | Criterion | Max | What the files show | Suggested check |
|---|---|---:|---|---|
| D1 | Indoor link | 35 | Both sketches contain the radio path. | Record separation, obstacles and packet counts indoors. |
| D2 | Outdoor link | 40 | The design sets a range goal. | Record actual distance, interference and delivery outdoors. |
| D3 | Data quality | 30 | Ground L33–75 checks lengths and CRC for two packet types. | Compare sent and accepted IDs and calculate the observed loss. |
| D4 | Live display | 25 | Pitch slide 5 shows fields and a camera feed area. | Capture an interval with changing values and source timestamps. |
| D5 | Two-way control | 20 | Ground L81–116 returns ACKs carrying a radio suggestion. | Document a ground-initiated command and its matched response. |

## E · FDIR · 50 points

| ID | Criterion | Max | What the files show | Suggested check |
|---|---|---:|---|---|
| E1 | Detect failures | 15 | Payload L47–48 flags failed startup of the BMP280 or MPU6050. | Test frozen readings, lost link, voltage changes and invalid values. |
| E2 | Detection method | 10 | Payload L125–130 checks a single temperature bound to clear status. | Explain how repeated plausible readings are distinguished from a stuck sensor. |
| E3 | Isolate a failed module | 5 | Payload L107 gates the camera. The note describes isolation. | Identify the failed module and show unaffected telemetry continuing. |
| E4 | Recover automatically | 10 | The FDIR note describes retries and a restricted mode. | Show reinitialisation and return to normal service in the active build. |
| E5 | Fault log | 5 | Telemetry includes a status byte. | Keep time, failing component, action and outcome together. |
| E6 | Two live recoveries | 5 | The rubric specifies at least two recovery demonstrations. | Keep evidence for two separate faults and successful recoveries. |

## F · Telemetry to CSV · 100 points

| ID | Criterion | Max | What the files show | Suggested check |
|---|---|---:|---|---|
| F1 | Receive and parse packets | 25 | Ground L29–78 branches on telemetry and image type. | Capture a complete incoming frame and the corresponding serial output. |
| F2 | Integrity check | 20 | Both sketches call calculateCRC8. The reliability note gives an example. | Recover the header and check the same test frame at both ends. |
| F3 | Drop damaged packets | 15 | Ground L42–56 guards valid telemetry and reports CRC ERROR on failure. | Show that a corrupted sample produces no logged measurement. |
| F4 | Filter duplicate packet IDs | 15 | The payload numbers packets and the receiver prints IDs. | Show one stored row for two copies of a valid frame. |
| F5 | Write a CSV with headers | 15 | The receiver prints comma-separated lines on the serial port. | Keep a sample file with header, field units and serial-to-file code. |
| F6 | Handle storage errors | 10 | The saved receiver ends at serial output. | Document recovery after an unavailable file or a failed write. |

## G · Adaptive radio · 500 points

| ID | Criterion | Max | What the files show | Suggested check |
|---|---|---:|---|---|
| G1 | Adjust spreading factor | 50 | Payload L135–155 accepts a suggested SF. Ground L81–116 currently requests SF9. | Record matching changes at both ends as the channel changes. |
| G2 | Adjust bandwidth | 40 | No dynamic bandwidth rule appears in either sketch. | Trace a bandwidth decision to a measured channel condition. |
| G3 | Adjust coding rate | 40 | No coding-rate controller appears in the pair. | Compare redundancy, throughput and delivery across settings. |
| G4 | Adjust transmit power | 40 | No power-control loop appears in the pair. | Measure current and delivery while transmit power changes. |
| G5 | Explain adaptation logic | 50 | The draft proposes received-power thresholds. Ground L92–96 comments these out. | Show an active policy using measured link performance. |
| G6 | Packet delivery ratio | 30 | Packet IDs are available for counting. | Log unique delivered packets and total sent per window. |
| G7 | Bit or packet error rate | 25 | Receiver CRC failures can inform an error count. | Report error counts with a denominator and explain the decision they inform. |
| G8 | Latency | 20 | The payload has a fixed wait for an ACK. | Measure round-trip time for matched IDs and report the distribution. |
| G9 | Energy per delivered bit | 25 | Design §4 models the power supply. | Measure energy over a run and divide by successfully delivered payload bits. |
| G10 | Positive and negative acknowledgements | 30 | Ground L81–116 sends a positive telemetry ACK. | Check matching IDs, explicit negative responses and loss handling. |
| G11 | Retries and backoff | 25 | The normal telemetry path waits once for a response. | Document retry limits, backoff and the eventual delivery outcome. |
| G12 | Adaptive timeouts | 15 | Payload L135–155 uses a fixed 800 ms window. | Show how the timeout would track observed delay. |
| G13 | Ordering and reassembly | 15 | Image packets carry image and chunk IDs. The reliability note describes ordering. | Replay reordered chunks and verify a complete reconstructed image. |
| G14 | Mission objective | 35 | The task sheet offers a time-limited objective and an energy-limited alternative. | Choose one measurable goal and show the trade-off against a baseline. |
| G15 | Log parameter changes | 20 | Payload L149 prints a new SF when it changes. | Save a timestamp, previous setting, new setting and reason for each change. |
| G16 | Before and after comparison | 25 | The report includes example timings and signal values. | Pair comparable runs with the exact software version and raw logs. |
| G17 | Custom link layer | 15 | The sketches define explicit application packet types and ACK handling on LoRa. | Retain shared packet definitions and describe the complete protocol. |

## H · Bonus · 50 points

| ID | Criterion | Max | What the files show | Suggested check |
|---|---|---:|---|---|
| H1 | Originality | 15 | Payload L187–197 inserts telemetry during image transfer. | Compare sensor update gaps with and without insertion. |
| H2 | Presentation and team discussion | 15 | The original seven-slide pitch sets out the mission and system. | Provide presentation footage or judges’ notes if available. |
| H3 | Supporting material | 10 | The team kept multiple CAD views, the award and event photographs. | Connect each item to the corresponding requirement. |
| H4 | Mission realism | 10 | The design sets a size, mass cap, energy budget and drone test profile. | Separate design assumptions from measured performance under real conditions. |
