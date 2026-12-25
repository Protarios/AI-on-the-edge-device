# Roadmap — gated development

0. Source checkout and baseline: select hybrid-meter, initialize submodules per code/README.md, record upstream revision, resolved IDF/toolchain, compile unmodified esp32cam using platformio run --environment esp32cam from code/. Map startup, GPIO, camera, OCR, publishing and config. Record output and blockers; no claims without execution.
1. Pulse-only: confirm board/meter specs; implement optional safe PCNT/ISR capture, debounce, count and rate, conflict validation, diagnostics; test concurrent OCR, bounce, overflow, reconnect, reboot; no fusion yet.
2. Persistence: implement versioned checkpoint and migration/validation, safe restore, bounded flash writes, power cut/erase behavior; keep raw count diagnostics.
3. Fusion: deterministic testable core using timestamped observations, multiple candidate offset confirmations and physical plausibility, initialization, positive correction, manual negative/large correction, degraded status and explicit reset/rollover policy. Test simulated timelines before device integration.
4. Integration: hook independent OCR evidence, scheduler and MQTT/HA discovery; preserve existing interfaces; authenticated REST status and configuration, sample config and web UI round-trip, param docs.
5. Validation: build regression tests, OCR-only and pulse/hybrid device test, HA statistics and data continuity, resource use, release/OTA compatibility. Document wiring only after actual hardware verified.
6. Optional improved OCR candidate scoring and other meter types only after baseline hybrid is stable.

Each gate: record code/test evidence in DEVELOPMENT_STATUS.md, commit minimal logical changes, do not proceed blindly past failures. Use local testing or CI where feasible; separate user hardware testing from simulator results.
