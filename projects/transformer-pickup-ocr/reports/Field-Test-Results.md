# Transformer Pickup OCR field test results

**Work in progress · Results from two supplied pickup-session exports**

| Measure | Cloud OCR field batch | Difficult-nameplate batch |
| --- | ---: | ---: |
| Photo records | 20 | 4 |
| Records reviewed | 16 | 4 |
| Reviewed records confirmed without field edits | 6 | 0 |
| Average logged processing time per record | 19.2 s | 18.9 s |

## Difficult-nameplate results

| Record | Manufacturer | Reviewed rating | Processing time | Field corrected |
| --- | --- | ---: | ---: | --- |
| 1 | ERMCO | 25 kVA | 19.7 s | Serial |
| 2 | Howard | 10 kVA | 17.9 s | Serial |
| 3 | ERMCO | 25 kVA | 21.1 s | Serial |
| 4 | Howard | 10 kVA | 16.9 s | Serial |

Targeted serial recovery ran on all four records. The driver retained the manufacturer and kVA values and corrected the serial each time.

Processing times are from the exports. The reviewed-without-edits count uses the recorded review outcome and field-change flags. These sessions used different photos and builds, so the counts describe each session and cannot establish a change in accuracy. The results do not measure total driver time. The summary omits serial numbers, customer and location details, and session identifiers.
