# Requirements

## Must have
- H01 opt-in disabled by default; OCR-only behavior and config compatibility unchanged.
- H02 continuous pulse counting even during OCR/Wi-Fi/MQTT interruptions; no network dependency.
- H03 configurable eligible GPIO, edge, contact polarity, pull mode, debounce and volume-per-pulse; reject conflicts and invalid config.
- H04 independently exposed raw pulse count/volume, fresh OCR value/status, fused total, rate and correction diagnostics.
- H05 manually initialized or independently confirmed absolute baseline; no false zero before valid anchor.
- H06 timestamp-aligned snapshots; no double counting while inference or publication is in progress.
- H07 robust OCR validation: multiple agreeing candidate offsets, physical rate bounds, freshness, tolerance and configurable correction interval (hourly default; daily/local midnight option).
- H08 positive automatic correction with conservative configured bounds; negative/large corrections require manual approval by default; optional validated policies. Maintain actual correction events and monotonic raw pulse count.
- H09 versioned persistent checkpoint and recoverable degraded state on power failure or corrupt/missing storage; no silent resets or excessive flash wear.
- H10 MQTT integration and Home Assistant Discovery, legacy compatibility, offline operation, reconnection publishing, authenticated REST/Web configuration and diagnostics.
- H11 unit tests for deterministic fusion plus firmware/regression/build tests. No feature loss on subsequent iterations.
- H12 explain estimated versus exact quantities, delayed attribution and reset/rollover behavior; do not modify sealed gas-meter hardware.

## Proposed configuration (not existing parameters)
[HybridMeter]: Enabled=false; MeterSequence=main; GPIO=unset; PulseVolume=unset (m³ for gas); Edge/ActiveLevel/PullMode; DebounceMs (100 ms illustrative only); SyncIntervalMin=60; SyncSchedule=interval|midnight; Tolerance (derived from meter/quantization; 0.02 m³ illustration only); MaxFlow (from meter/appliances; 6 m³/h illustration only); Confirmations=3; CorrectionMode=positive|both|manual; MaximumAutoCorrection; MaxOcrAge; CheckpointInterval/CheckpointPulses. Validate all with consistent units, reject changes to pulse factor without explicit recalibration/migration. Exact names/defaults to settle after source and hardware review.

## Later
Soft OCR candidate ranking with independent evidence, other meter units, multiple sequences/pulse inputs, optional migration to fusion-backed legacy output, more boards. Do not scope-creep into a rewrite.
