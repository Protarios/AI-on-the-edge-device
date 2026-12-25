# Test plan

Use deterministic simulated time, fixed-point values and synthetic observations. Example pulse factor 0.01 m³, not hardware specification. Use a host harness for logic and actual board for timing/pin tests.

| ID | Scenario | Expected |
|---|---|---|
| T01 | Hybrid disabled, existing config without new section | OCR, GPIO, web, OTA, MQTT and HA discovery same behavior as baseline. |
| T02 | No reference; pulses arrive | Raw count increases, hybrid absolute unavailable until confirmed reference. |
| T03 | Reference 1234.560, 7 accepted pulses | Fused 1234.630, no correction when OCR agrees. |
| T04 | Capture at N=7, OCR finishes at N=9 | Candidate based on N=7, published value includes two additional pulses exactly once. |
| T05 | Reed misses 3 pulses; repeated independent OCR candidate offset +0.03 | Confirmed positive correction +0.03 once; raw count unchanged, diagnostic event. |
| T06 | OCR +50 m³ isolated erroneous frame | Reject by physical bound/consistency, maintain pulse estimate. |
| T07 | OCR plausible but wrong repeated digits; stale or N-substituted readings | No automatic acceptance from stale/substituted data; ambiguous systematic disagreement flagged; acknowledge residual risk of consistent wrong OCR. |
| T08 | OCR unavailable for hours; pulse count healthy | Corrected estimate continues, quality reflects OCR unavailability; reacquire with proper elapsed bound. |
| T09 | Reed stuck open or closed; OCR advances | Recover missed volume when corroborated; no fabricated pulse rate, no assumption of standstill. |
| T10 | Reed bounces, active at boot, valid fast pulses | Exactly one accepted pulse per valid cycle without startup phantom or legitimate loss; correct both polarity options. |
| T11 | Excess pulses and negative correction | Manual by default; if enabled, evidence confirmed and HA total behavior tested. |
| T12 | Pulse after snapshot during checkpoint/publish; counter wrap | Coherent count, no lost/duplicated increments. |
| T13 | Sudden power loss, corrupt NVS, NVS erase, config factor changed | Restore valid checkpoint or degraded/uninitialized, no silent false zero; OCR allows reconciliation; migration explicit. |
| T14 | Wi-Fi/MQTT down and reconnect | Pulse/fusion unaffected; current state published on reconnect, diagnostics retained appropriately. |
| T15 | Invalid pin conflicts with camera/SD/LED/strapping/UART; SD boot | Reject unsafe config; no pin conflicts. Verify cold boot and reboot with reed open and closed on real board. |
| T16 | Time unsynced, clock jumps, DST/midnight | Monotonic interval logic correct; daily scheduler safe without valid wall time. |
| T17 | OCR and fused sensor fail; meter replacement/rollover | Explicit quality/reset workflow, no unbounded jump. |
| T18 | HA statistics positive correction, optional negative correction and restart | Correct total model; no bogus reset/consumption; correction attributed at sync time, not historical outage. |
| T19 | UI/config read/write and auth | New params preserved, invalid input rejected, unauthorized writes denied, old configs work. |
| T20 | Long-running board with highest expected pulse frequency during OCR/flash/network | No missed valid pulses; bounded CPU/heap/flash writes, watchdog and image pipeline healthy. |

For each case record exact input, expected, actual, environment, commit, test status. Physical meter specs and reference measurements required before validating real accuracy.
