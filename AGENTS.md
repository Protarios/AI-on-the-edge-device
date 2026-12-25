# Codex development instructions: Hybrid meter

Read docs/HYBRID_CONCEPT.md, HYBRID_ARCHITECTURE.md, HYBRID_REQUIREMENTS.md, HYBRID_ROADMAP.md, HYBRID_TESTPLAN.md and DEVELOPMENT_STATUS.md before changing firmware. All six are in docs/.
- Work on hybrid-meter, not main. Keep upstream jomjol/AI-on-the-edge-device as the reference; small, reviewable commits, no force push, no unrelated refactoring. Preserve licenses and existing features.
- First inspect actual source and reproduce an unmodified build using code/README.md. Record baseline hash, toolchain, exact commands, outcomes and blockers. Never claim a build or hardware test that was not run.
- Hybrid mode must be opt-in and disabled by default; existing configurations, MQTT, REST, OCR, GPIO, web UI, OTA and SD-card behavior must not regress. Preserve established outputs initially; add explicit hybrid outputs.
- Keep pulse capture independent of OCR, networking and storage; avoid blocking or non-ISR-safe work in interrupt context. No hardcoded GPIO or pulse factor until hardware verified; validate pin ownership and boot behavior.
- Keep sensor fusion as deterministic, host-testable C++ logic, with timestamped observations, explicit validity/quality and fixed-point volume arithmetic. Do not silently clamp or accept dubious OCR values or treat reed prediction as independent OCR evidence.
- Prefer incremental changes and unit/regression tests at every phase. Add configuration documentation with each new parameter (param-docs/parameter-pages), keep config parser, sample config and web editor synchronized.
- Do not overwrite locally changed files, existing working code, or reset user measurements. Avoid committing credentials, actual meter readings, private photographs or WLAN/MQTT configuration.
- Update docs/DEVELOPMENT_STATUS.md after each milestone; distinguish verified source findings, design proposals, implemented features and tests.
- Scope first to one gas meter sequence on an existing supported ESP32-CAM; architecture can later generalize. Hardware testing and actual gas-meter mounting require user confirmation of board, meter, pulse rating and safe approved external sensing; do not modify sealed meter or gas system.
