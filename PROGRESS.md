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
- Status: dependency call-chain and provider validation predicates traced; full dependency-body expansion and all external URI callers remain open.
- Original dependency classes confirmed in the immutable APK:
  - `GatewayBootLifecycle`, `GatewayGuard`, `ResourceBootstrap` and nested/lambda classes, and `GameProjectFiles` (classes8).
  - `EmbeddedGateway` and generated lambda classes (classes7).
- `GatewayBootActivity.onCreate` calls `ResourceBootstrap.intercept(Activity)`; a true result exits the activity path. Its background runnable calls `GatewayGuard.prepare(Context)`, `start(Context)`, `health()`, and `GameProjectFiles.prepare(Context)`; exceptions are routed to `GatewayGuard.showFailure(Activity, Throwable)`.
- `EmbeddedGatewayService` invokes `EmbeddedGateway.ensureStarted(Context)` from its background runnable.
- `ResourceDocumentsProvider` extends Android `DocumentsProvider`; it implements `onCreate`, `queryRoots`, `queryChildDocuments`, `queryDocument`, and document file operations. Its `notifyChildren` method dynamically builds the authority as `getPackageName() + ".documents"` before calling `DocumentsContract.buildChildDocumentsUri`. No provider-specific `attachInfo` override appears in the extracted class.
- Step 08 original-manifest inventory records this documents provider as exported, protected by `android.permission.MANAGE_DOCUMENTS`, and URI-grant-enabled. The class body does not establish a contradictory custom attachInfo predicate; final manifest/provider contract still needs Android manifest and caller reconciliation.
- `EfootxiUpdateProvider.validateUri` requires scheme `content`, authority `getPackageName() + ".efootxi.update"`, encoded path exactly `/update.apk`, and no query or fragment.
- Its `attachInfo` requires `exported == false`, `grantUriPermissions == true`, and authority exactly `getPackageName() + ".efootxi.update"`; otherwise it throws `SecurityException`. For package `jp.darknet.efootball`, expected authority is `jp.darknet.efootball.efootxi.update`.
- The source repository's previously noted `android-integration/src/org/darknet` paths could not be fetched at the expected paths/refs and remain unverified.

- URI-call-site scan of the extracted Step 09 report found two `DocumentsContract.buildChildDocumentsUri` calls, both inside `ResourceDocumentsProvider.notifyChildren`; this is the provider's own change-notification path, not an external caller. The method constructs the authority dynamically from `getPackageName() + ".documents"` and calls `ContentResolver.notifyChange`.
- The extracted report contains no `buildDocumentUri`, `buildRootsUri`, or external update-provider URI builder occurrence. This is a bounded report finding only, not proof that no such caller exists elsewhere in the full DEX set; the DEX-wide caller scan remains required.

### Remaining Step 10 work
1. Extract and trace complete method bodies for the five dependency classes and nested classes.
2. Find every update/document provider URI builder and consumer across the DEX set; reconcile with manifest authorities and flags.
3. Produce the class/manifest repair matrix only after those checks.

### Safety
Evidence-only. No APK, DEX, Smali source, or manifest changes; no signing or installation. Phase 6 blockers remain unresolved.
