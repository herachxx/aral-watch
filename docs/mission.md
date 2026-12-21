# A flight plan for the Aral Sea region

[Project](../README.md) · [Telemetry](telemetry.md) · [Sources](sources.md)

## Why look above the ground?

Wind can lift fine sediment from the bed of the shrinking Aral Sea. In March 2020, NASA’s Aqua satellite observed a storm with dust apparently coming from the Aralkum Desert. [NASA Earth Observatory describes the event](https://science.nasa.gov/earth/earth-observatory/a-dusty-day-over-the-aral-sea-146487/).

Team AXIS wanted to compare local readings at different heights. A position, an altitude estimate, a timestamp and a calibrated dust measurement would make each sample useful. Repeated profiles could eventually support research on dust transport. Forecasting would require further work, including reference measurements and field validation.

## The first test we planned

The first flight would have taken place in Astana, with the cube attached to a drone throughout. The AXIS design specifies a 100 × 100 × 100 mm envelope, an 800 g mass limit, a one-hour target and an operating band of 500–1,500 m above ground. The competition cancelled flights because of the weather. All heights and times below belong to the mission plan.

| Planned time | Step |
| --- | --- |
| 5 minutes before take-off | Power up, check sensors and obtain a GPS fix. |
| 0–4 min | Climb through 500 m toward 1,000 m and stabilise. |
| 5–50 min | Collect readings, request images and transmit at altitude. |
| 50–55 min | Descend, continuing measurements and preparing the final transmission. |
| 55–60 min | Return to the ground and power down. |

## Building around airflow

The design puts the GPS antenna on top, aims the camera down and keeps the batteries near the centre. The side vents give the optical sensor access to air. The assembly drawings show two stacked boards in a vented case with metal standoffs.

<img src="../assets/top-view.png" alt="Overhead view of the planned electronics with GPS patch and gas sensor" width="490">

| Component in the team design | Intended use | What appears in the saved sketches |
| --- | --- | --- |
| ESP32-WROOM | Poll sensors, assemble packets, manage the radio and camera | Payload routines handle I²C, SPI, UART and analogue input. |
| ESP32-CAM | Take photos and pass frames over a serial link | The receiving side of the camera link is present. The camera program is separate. |
| BMP280 | Pressure, temperature and altitude estimate | The payload reads all three. The altitude call assumes 1013.25 hPa at sea level. |
| MPU6050 | Motion and orientation | The packet carries acceleration along three axes. |
| HMC5883L | Magnetic heading | Listed in the design. No heading field appears in the emitted serial record. |
| NEO-6M GPS | Location | The packet contains latitude and longitude. A valid location fix needs a separate check. |
| MQ-135 | Gas sensor response | The payload reads the raw analogue value. Converting it to a concentration would require calibration. |
| GP2Y1010 | Optical dust sensing | Included in the design. A dedicated dust reading is absent from the archived telemetry path. |
| RA-02 LoRa | Connect the payload and ground station | The sketches expose a radio on each board. The design also discusses a redundant channel. |

## Mass and energy assumptions

Two 2.5 Ah cells in series at a nominal 7.4 V give an 18.5 Wh nameplate budget. The design includes a 2S protection board and a 5 V converter. A measured operating time needs load, duty cycle and efficiency data.

The report estimates 741 g including a reserve. The component tables use different GPS and battery masses, so the decisive check would be a scale reading from the assembled unit. The 800 g figure is the design limit.

## A useful next experiment

Place the payload alongside a reference monitor. Record the raw sensor response, reference reading, timestamp and location for the same interval. Compare a stable interval with a changing one, then repeat while the radio is sending a photo. A field version would also need to account for airflow from the carrier drone.
