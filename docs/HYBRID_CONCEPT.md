# Hybrid meter — concept and project handover

Goal: extend AI-on-the-Edge Device, not replace it. A single ESP32-CAM should continually count Reed contact pulses and periodically read the absolute mechanical counter via existing OCR. Home Assistant receives a locally fused meter value via MQTT; no HA automation or network connection is required to count or synchronize. Gas meters first; generic units may later support water or electricity pulse sensors.

Motivation: reed counting gives high temporal resolution but missed pulses or outages permanently bias the sum. OCR measures an absolute value but can misread digits (including persistent digit mistakes). Each sensor can improve the other without assuming either is infallible.

## Model
Define N as accepted cumulative pulse count, K as volume per pulse (e.g. 0.01 m³, example only), O as offset. Fused estimate V = K*N + O. At image capture time t_i, snapshot N_i (not the count when OCR finishes). Candidate offset O_i = OCR_i - K*N_i. The candidate offset sequence is stable even while the meter moves. At confirmed sync, adopt the accepted offset; calculate the present estimate with current N, retaining all pulses since capture. The raw count remains independently observable. Use integer meter subunits and explicit quantization/overflow rules.

Initial reference: require manual known meter reading or independently confirmed fresh OCR; until then no valid absolute hybrid total. Absolute OCR may have finer resolution than the pulse factor, so phase/quantization must be handled; avoid repeatedly correcting small disagreements in the same pulse phase. After power loss the gap is unknown: restore checkpoint as degraded, count new pulses, reconcile via OCR; never infer consumption during outage from time alone.

## Reconciliation
Capture OCR, e.g. every five minutes (existing configured OCR interval); evaluate candidate at each capture. Apply automatic correction no more than hourly by default, with configurable intervals or a daily/local-midnight policy (time zone and valid wall clock required). Consider a stable/no-pulse window, but no pulses alone do not prove standstill. Require multiple independent valid frames whose candidate offsets agree within tolerance; one-off or repeatedly wrong digits may still need manual review. Bound OCR changes by plausible maximum physical flow and elapsed time since last trusted absolute observation, with quantization margin. Reject stale, invalid, unknown-digit, fabricated/substituted or out-of-range readings; detect resets/rollovers explicitly. Near-zero differences should not cause jitter.

Prefer positive automatic corrections for lost pulses; allow negative corrections for extra pulses only with stronger evidence and explicit configurable policy (default manual confirmation). Mark corrections and timestamps as separate events; do not invent historical timestamps for the missing volume. Large or ambiguous discrepancies surface for user review.

Bidirectional fusion: use pulse prediction as a soft prior for ranking actual OCR alternatives if the inference path exposes reliable alternatives. Do not fabricate candidates or feed a pulse-derived prevalue back as independent evidence. Existing OCR digit consistency, max rate and previous-value logic requires careful integration so missed pulses can still be recovered. Stage 1 retains OCR, stage 2 may improve recognition.

Historical discussion for investigation: https://github.com/jomjol/AI-on-the-edge-device/discussions/864 (not evidence of an already implemented hybrid engine).
