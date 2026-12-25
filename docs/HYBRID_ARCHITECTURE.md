# Architecture and initial source review

Baseline: 8ce759f0a46720eef8f2eb4df372d2af752ee3bc (fork main at branch creation). Source files below inspected via GitHub; no complete local checkout, compile or board test yet.

## Confirmed source entry points
| Layer | Existing implementation | Proposed integration |
|---|---|---|
| Build | code/platformio.ini, code/CMakeLists.txt, code/main/CMakeLists.txt | Main env esp32cam uses ESP-IDF with PlatformIO espressif32 6.11.0; dev env uses 5.2.0. Determine resolved IDF versions before choosing PCNT API; preserve supported configurations. |
| Boot | code/main/main.cpp, Init_NVS_SDCard(), app_main() | Initialize persistent state and pulse capture after config/pin ownership validation, independently of image loop. Existing NVS init can erase NVS on ESP_ERR_NVS_NO_FREE_PAGES; account for this explicitly. |
| GPIO | code/include/defines.h; code/components/jomjol_controlGPIO/server_GPIO.{h,cpp} (GpioPin, GpioHandler) | Centralize pin ownership. Existing ISR queues GPIO level events; gpioHandlerTask drains queue then delays 1000 ms, no guaranteed loss-free pulse counting. Reuse management where appropriate, not queue as sole counter. |
| OCR | code/components/jomjol_flowcontroll/ClassFlowTakeImage, ClassFlowCNNGeneral, ClassFlowPostProcessing.{h,cpp} | Snapshot count at exposure/capture, pass observation ID/timestamp through flow; analyze actual exposure boundary and uncertainty. |
| Processing | ClassFlowControll.cpp, MainFlowControl.cpp (same component) | Hook lifecycle around doFlow and explicit hybrid observation evaluation. ClassFlowPostProcessing::doFlow generates ReturnRawValue, substitutes N from PreValue, checks consistency and negative/max rate; keep independent evidence before substitution, avoid modifying PreValue as polling mechanism. Existing preValueMutex and SavePreValue/LoadPreValue need review. |
| MQTT | ClassFlowMQTT.cpp, code/components/jomjol_mqtt/interface_mqtt.cpp and server_mqtt.cpp | ClassFlowMQTT::doFlow publishes value/error/rate/raw/timestamp/json per number, discovery already exists. Add separate hybrid namespace and independent rate-limited publish from task, audit thread safety/reconnection. |
| REST | MainFlowControl.cpp, code/main/server_main.cpp | Existing /setPreValue and readout APIs; introduce explicit hybrid status/calibration route with existing auth, do not hijack PreValue. |
| Config | code/components/jomjol_configfile/configFile.{h,cpp}, sd-card/config/config.ini, sd-card/html/readconfigparam.js, edit_config_template.html, edit_config_raw.html, readconfigcommon.js | Add optional section and validation; confirm round-trip preservation, document in param-docs/parameter-pages. |

## Hardware and concurrency
AI Thinker is default in esp32cam. defines.h enables one-line SD mode (CLK14, CMD15, D0=2); D3=13 still explicitly pulled up in main.cpp, D1=4 is flash LED, D2=12 is a boot-strapping candidate, camera and UART consume other pins. GPIO13 is a candidate only after examining schematic, SD/card startup requirements, existing GPIO config and boot tests. No fixed free pin is claimed. Verify external pull-up, input voltage, pin levels at reset and sensor pulse timing. Do not connect electrical circuitry to the sealed gas meter or interfere with it; confirm approved external pickup and installation constraints.

Design interfaces (names provisional):
- PulseCounter: PCNT if available and suitable, otherwise ISR counter. Single selected edge per complete contact cycle, robust reed bounce handling beyond short hardware glitches; software state machine or safe external conditioning as needed. Derive minimum valid interval from K and max flow, preserve fast legitimate pulses. Confirm correct rollover handling, atomic 64-bit snapshots and boot contact already closed behavior.
- FusionEngine: pure C++ accepting immutable pulse snapshots and validated OCR observations, returns a coherent reading and quality plus candidate/rejection events. Single writer or explicit synchronization; no filesystem or MQTT calls in critical section.
- PersistentState: versioned record (count, offset, reference, last trustworthy sync metadata, correction counters, config fingerprint and integrity check); atomic checkpoint, avoid flash writes each pulse; configurable bounded checkpoint interval/count; restore or report uninitialized/degraded. Never claim zero loss across hard power cut.
- HybridService: timer/task schedules OCR reference acceptance and publishing, decoupled from capture and MQTT. Rate estimate based on actual accepted pulse intervals/timeout; corrections are not instantaneous flow. Use monotonic time for live intervals, validate wall-clock after reboot; handle time jumps/DST.
- Read-only hybrid snapshot to HTTP/UI/MQTT; explicit authenticated initialization and correction approval. Do not publish uninitialized totals as zero.

## Output contract (proposed)
Under existing meter-specific MQTT base add /hybrid/value, /hybrid/status, /hybrid/offset, /hybrid/difference, /hybrid/last_sync, /hybrid/corrections, /hybrid/corrected_volume, /hybrid/pulse/count, /hybrid/pulse/value, /hybrid/pulse/rate, /hybrid/ocr/value and /hybrid/json. Separate raw/validity timestamps, correction amount, last rejection and health. Retain appropriate totals; publish availability and discovery only when valid/configured. Keep existing /value untouched initially; offer explicit later opt-in routing if needed. Home Assistant device_class gas, m³; choose state_class total without last_reset if negative corrections allowed, otherwise assess total_increasing. Test actual HA statistics (negative drops may be interpreted as resets under total_increasing). Corrections are assigned when observed, not when unknown pulses occurred.

## Follow-up analysis
Trace startup/reconfiguration/deinit precisely; inspect actual PCNT driver support and free peripheral units, existing IDF component requirements, frame capture timing, raw OCR quality/candidate APIs, per-number configuration, persistence and MQTT discovery topic construction. Verify build and hardware before committing implementation decisions.
