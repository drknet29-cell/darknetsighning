# DARKNET runner progress

## Step 09 — Original Smali audit
- Status: corrected workflow completed successfully on 2026-12-20.
- Corrected run: https://github.com/drknet29-cell/darknetsighning/actions/runs/50580588580
- Job ID: `156072644905`; all 8 workflow steps passed.
- Audited commit: `5c33be44b85769e791429192aa8d56e5d41c412b`.
- Immutable source APK SHA-256: `237dcd34ededfcd1da4bf852ff5de41a238e595fdfe99f12b238b5260af178b8`.
- Pinned disassembler: baksmali 3.0.10.
- Report: [ORIGINAL-SMALI-COMPONENT-AUDIT.md](evidence/step09/ORIGINAL-SMALI-COMPONENT-AUDIT.md).

## Step 10 — Dependency inventory and provider authority review
- Status: initial inventory and authority mapping completed; implementation-body tracing remains open.
- The original class inventory confirms these dependencies exist in the immutable original APK:
  - `GatewayBootLifecycle`, `GatewayGuard`, `ResourceBootstrap` and its inner/lambda classes, and `GameProjectFiles` (classes8).
  - `EmbeddedGateway` and its generated lambda classes (classes7).
- Therefore, the Phase 6 missing-component result is a namespace/manifest-to-DEX mismatch in the rebranded APK, not proof that the original application lacks these implementations.
- `GatewayBootActivity` calls `ResourceBootstrap.intercept`, then starts a background bootstrap sequence: `GatewayGuard.prepare`, `start`, `health`, and `GameProjectFiles.prepare`; failures are routed to `GatewayGuard.showFailure`.
- `EmbeddedGatewayService` delegates to `EmbeddedGateway.ensureStarted`.
- Original update-provider `attachInfo` checks that the provider is not exported, has URI grants enabled, and that its authority equals the installed package name plus `.efootxi.update`. For package `jp.darknet.efootball`, that contract implies `jp.darknet.efootball.efootxi.update`.
- The original documents-provider authority is package-derived with the `.documents` suffix. Its manifest flags and exact attachInfo predicate still require a line-by-line reconciliation before changing the manifest.
- The source repository's `android-integration/src/org/darknet` paths noted in earlier investigation could not be fetched at the expected paths/refs; do not treat those source files as verified evidence.

### Remaining Step 10 work
1. Extend the extraction report to include full bodies of the five dependency classes and nested classes.
2. Trace all provider authority strings, URI builders, callers, exported/grant flags, and manifest declarations.
3. Produce a repair matrix only after those checks.

### Safety
Evidence-only. No APK, DEX, Smali source, or manifest changes; no signing or installation. Phase 6 blockers remain unresolved.
