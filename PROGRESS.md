# DARKNET runner progress

## Step 09 — Original Smali audit

- Status: workflow execution succeeded on 2026-12-20.
- Run: https://github.com/drknet29-cell/darknetsighning/actions/runs/50580033059
- Job ID: `156070929741`
- Source APK SHA-256 verified: `237dcd34ededfcd1da4bf852ff5de41a238e595fdfe99f12b238b5260af178b8`
- Generated report: [ORIGINAL-SMALI-COMPONENT-AUDIT.md](evidence/step09/ORIGINAL-SMALI-COMPONENT-AUDIT.md)
- Report size: 83,591 bytes.
- Job log records evidence commit `5483da3`.

### Audit findings
- Full Smali bodies are present for GatewayBootActivity, EmbeddedGatewayService, ResourceDocumentsProvider, and EfootxiUpdateProvider.
- GatewayBootActivity references GatewayBootLifecycle, GatewayGuard, ResourceBootstrap, and GameProjectFiles.
- EmbeddedGatewayService references EmbeddedGateway.ensureStarted.
- Five synthetic lambda classes are present in DEX-wide scan.
- Report's dedicated lambda sections incorrectly report NOT FOUND because its filename patterns use one `$`, while actual baksmali filenames use `$$ExternalSyntheticLambda`. Their full bodies still need to be added to a corrected report.

### Next
1. Fix lambda filename patterns and regenerate the report.
2. Inspect bootstrap/runtime dependencies and provider authority/URI behavior.
3. Record a repair plan only after all references are mapped.

### Safety
No APK changes, signing, or installation. Phase 6 blockers remain unresolved.
