# Development status — 2026-12-25

Phase: concept handover only. Fork Protarios/AI-on-the-edge-device, development branch hybrid-meter. Initial upstream-derived baseline 8ce759f0a46720eef8f2eb4df372d2af752ee3bc; main kept untouched. This documentation captures the Home Assistant discussion; no functional code changes.

Verified by reading repository files: default build is esp32cam ESP-IDF / PlatformIO espressif32 6.11.0, firmware under code/, SD UI/config under sd-card/, existing GPIO handler/queue, OCR pipeline with PreValue, MQTT publishing and NVS startup. Initial map in HYBRID_ARCHITECTURE.md. Not verified: compiled baseline, exact resolved SDK/PCNT API, viable GPIO on actual hardware, complete upstream diff, OCR candidate availability, device or HA tests.

Open questions: exact ESP32-CAM board and camera, gas meter model and approved reed pickup, impulse factor, pulse duration and max flow, available pins/SD requirements, unit precision, intended correction policy and acceptable delay/flash checkpoint risk. No real meter information or secrets recorded.

Next Codex task: read AGENTS.md + all documents, checkout hybrid-meter, inspect source and nested instructions, run baseline build per code/README.md. Record exact result and map initialization, pin ownership, PCNT vs ISR, OCR capture timing and independent postprocessing evidence, MQTT and config. Do not implement beyond baseline analysis until it is clear which changes are safe; report blockers with evidence and propose phase 1. No push to main or upstream.
