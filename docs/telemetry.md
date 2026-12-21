# From the camera to the ground station

[Project](../README.md) · [Judging criteria](../review/README.md) · [Sources](sources.md)

The two Arduino sketches describe both ends of the radio link. These notes follow the branches present in the saved files. A working hardware demonstration would also need the matching shared definitions, camera firmware and host program.

## 1. Making a measurement

In `esp32sat_new.ino`, lines 40–100, the payload starts the sensors and serial links, assigns a packet ID and records milliseconds since boot. It reads temperature, pressure, estimated altitude, three acceleration components, latitude, longitude and a raw gas sensor value. The packet also carries a status code and the radio spreading factor.

The radio receiver checks the packet type and expected size. For telemetry it compares the CRC-8 and prints a row on success. The first output character distinguishes a reading from a piece of a picture.

| Prefix | Order of fields after the prefix in the receiver’s serial output |
| --- | --- |
| `T` | timestamp, packet ID, temperature, pressure, altitude, acceleration X, Y, Z, latitude, longitude, gas reading, fault status, spreading factor |
| `I` | image ID, fragment ID, data length, fragment bytes in hexadecimal |

The table follows the print statements in `esp32earth_new.ino`, lines 29–78. These are serial fields. The complete binary packet layout depends on `SharedConfig.h`.

## 2. Sharing the link with images

1. The payload watches a second UART for a camera frame. It reads a two-byte marker followed by a four-byte image length.
2. It accepts lengths between 1,024 and 20,000 bytes inclusive. A wait for a fragment times out after three seconds.
3. Each fragment carries an image ID, a sequence number, a total count and a data length. The reliability note sketches a 64-byte data area. The original header would establish the compiled size.
4. During transfer, the sender checks whether more than 2,000 ms have elapsed since the previous telemetry insertion. When due, it calls `sendTelemetry(false)` and resumes image handling.
5. The ground station checks each received fragment and prints valid bytes in hex. The host would have to group them by image, restore order and check completeness.

The normal loop calls `sendTelemetry(true)` and waits up to 800 ms for a reply. That difference is visible in the saved payload at lines 102–122, 135–155 and 187–197. Timing depends on radio and camera work, so the threshold alone cannot establish a guaranteed update rate.

<img src="../assets/ground-station.png" alt="The team's ground station interface waiting for a signal, with telemetry at left and the image area at right" width="710">

*Team pitch, slide 5. The interface is waiting for a signal in this screenshot.*

## 3. When a valid packet still needs a second look

A checksum can catch transmission errors, but a duplicate can pass it twice. A sensor can also get stuck at a plausible value while the rest of the packet updates normally. Those are separate questions for a data logger.

| Example for a repeat demonstration | Observation to record |
| --- | --- |
| Send two valid readings with the same ID within one session. | A duplicate counter changes and the file contains one row for that ID. |
| Supply a damaged test frame. | The receiver records an error and the measurement stays out of the file. |
| Hold one sensor value constant while a reference changes. | Capture the detection time, status change and recovery event. |
| Request a frame with a length that is an exact multiple of the fragment size. | Compare the declared fragment count with the number actually sent. |
| Send one large frame while sensors are active. | Plot the gaps between unique telemetry arrivals and track missing image fragments. |

These are proposed checks. No synthetic readings have been mixed into the project record.

## 4. The radio feedback path

The receiver returns the acknowledged ID, received signal strength (RSSI), signal-to-noise ratio (SNR) and a suggested spreading factor. The sender contains a branch for suggestions from 7 through 12. The saved ground sketch sets SF9 and keeps it there. Its two signal-level thresholds are commented out.

The report describes trying SF7 for a strong link above −70 dBm, SF9 in the middle and SF12 for a weak link below −110 dBm. To compare modes, retain the same payload, observation period and channel profile for both runs, then report delivery, delay, energy and every parameter change. The missing source version and raw logs leave the draft’s speed claims unresolved.

## 5. Why the design document reads differently

The design includes a proposed 64-byte record, CRC-16, a Unix timestamp, local storage and a slower schedule. The later sketches call CRC-8, use milliseconds since boot and interleave sensor readings with images. The distinction matters when writing a decoder or comparing saved files. The firmware pair is the reference for this walkthrough.
