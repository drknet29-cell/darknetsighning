# DARKNET runner progress

## Step 09 — Original Smali audit

- Status: corrected workflow completed successfully on 2026-12-20.
- Corrected run: https://github.com/drknet29-cell/darknetsighning/actions/runs/50580588580
- Job ID: `156072644905`; all 8 workflow steps passed.
- Audited commit: `5c33be44b85769e791429192aa8d56e5d41c412b`.
- Immutable source APK SHA-256 verified: `237dcd34ededfcd1da4bf852ff5de41a238e595fdfe99f12b238b5260af178b8`.
- Pinned disassembler: baksmali 3.0.10.
- Corrected report: [ORIGINAL-SMALI-COMPONENT-AUDIT.md](evidence/step09/ORIGINAL-SMALI-COMPONENT-AUDIT.md), 90,249 bytes.

### Confirmed evidence
- Full Smali bodies are present for GatewayBootActivity, EmbeddedGatewayService, ResourceDocumentsProvider, and EfootxiUpdateProvider.
- All five synthetic lambda classes have dedicated report sections with full bodies:
  - GatewayBootActivity$$ExternalSyntheticLambda0
  - GatewayBootActivity$$ExternalSyntheticLambda1
  - GatewayBootActivity$$ExternalSyntheticLambda2
  - GatewayBootActivity$$ExternalSyntheticLambda3
  - EmbeddedGatewayService$$ExternalSyntheticLambda0
- The previous report-generation mismatch (one dollar vs. two dollars in baksmali filenames) is resolved.
- GatewayBootActivity references GatewayBootLifecycle, GatewayGuard, ResourceBootstrap, and GameProjectFiles.
- EmbeddedGatewayService references EmbeddedGateway.ensureStarted.

### Next investigation
1. Map and inspect implementations/dependencies for GatewayBootLifecycle, GatewayGuard, ResourceBootstrap, GameProjectFiles, and EmbeddedGateway.
2. Trace ResourceDocumentsProvider and EfootxiUpdateProvider authority, URI, manifest, and caller contracts.
3. Produce a dependency/manifest repair plan only after all references are mapped.

### Safety
Evidence-only. No APK, DEX, Smali source, or manifest changes; no signing or installation. Phase 6 blockers remain unresolved.
