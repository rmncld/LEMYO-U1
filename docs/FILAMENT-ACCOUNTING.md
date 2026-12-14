# Filament inventory and estimated consumption

Revision 7 (Windows build 2.4.2.7), 14 December 2026.

## Starting a spool

Recognised nonzero RFID identities create one persistent inventory record per spool. Recognition does not prove that filament reaches the nozzle. A first-seen spool is not automatically considered full. Use **New spool** to start from its reported nominal mass, or enter an estimated remaining mass. Both values are editable. A manual correction becomes a new baseline; an adjustment during an active job is flagged rather than charging earlier extrusion again.

## Completed and interrupted jobs

Completed tracked jobs use the slicer's per-filament weight estimates and the physical head/RFID association observed during the job. For interrupted multicolour jobs, the analyser reads the exact G-code, pins its SHA-256, tracks tool changes, absolute/relative extrusion, G92 resets, flow scaling and retraction recovery. Saved byte-boundary checkpoints supply per-colour extrusion lengths, converted to grams using the corresponding G-code length/weight estimates.

Each job is identified by printer, history ID and start time. Its saved association, file fingerprint, checkpoints and already-applied deductions live in the application's persistent data directory. Re-reading history after restart does not charge it again. Prints made before initial accounting setup are not retroactively charged to today's spools.

## Limits and “Check estimate”

- Keep LEMYO running. The printer exposes the processed file offset, which may lead physically executed moves. Cancellation clears that offset; the last saved checkpoint is therefore an estimate, not an exact stop measurement.
- Current G-code retrieval requires the U1's local network, also for a Cloud session. Pure remote Cloud retrieval is not provided. Files over 64 MiB or unsupported extrusion modes do not produce a trusted prefix.
- Missing checkpoints, conflicting RFID/head assignments, changed G-code fingerprints, rewound file positions and gaps are not silently extrapolated. They require checking or a manual remaining-mass correction.
- Native purge, feeding and calibration procedures are not fully represented by explicit G-code moves. No spool scale or measured remaining mass is claimed.
- No printer operation or calibration is started by the accounting reader.

## Validation

Automated checks cover partial multicolour deductions, restarts, duplicate snapshots, mapping changes, manual corrections, mismatched totals/fingerprints and rewound positions. The Tsuki source fixture recovers 15,532.25 mm and 14,032.75 mm for its two used filament slots, matching the G-code totals. No physical print was launched for this verification.
