# Step 3 — Phase 6 compatibility repair matrix (review only)

Date: 2026-12-20

## Scope and evidence baseline

This is a repair-planning checkpoint based on the immutable original APK and completed Step 10 extraction. It does not modify APK, DEX, Smali, manifest, resources, signing configuration, or release assets.

- Original APK release: `efootxi-reference-v2.1`
- Original APK SHA-256: `237dcd34ededfcd1da4bf852ff5de41a238e595fdfe99f12b238b5260af178b8`
- Original DEX files extracted: 8
- Disassembler: baksmali 3.0.10
- Step 10 workflow run: [50581713486](https://github.com/drknet29-cell/darknetsighning/actions/runs/50581713486) — success
- Full Step 10 evidence: [DEX-wide URI and dependency audit](https://github.com/drknet29-cell/darknetsighning/blob/main/evidence/step10/STEP-10-DEX-WIDE-URI-AND-DEPENDENCY-AUDIT.md)
- Original component/manifest contract: [Step 08](https://github.com/johntezali56/-Darknet-Football/blob/verification/docs/audits/verification/STEP-08-ORIGINAL-COMPONENT-INVENTORY-AND-MANIFEST-CONTRACT.md)
- Phase 6 linkage failure: [manifest-to-DEX audit](https://github.com/johntezali56/-Darknet-Football/blob/main/docs/audits/phase6-presigning/MANIFEST-DEX-LINKAGE.md)
- Phase 6 private resource failure: [private resource audit](https://github.com/johntezali56/-Darknet-Football/blob/main/docs/audits/phase6-presigning/PRIVATE-RESOURCE-ACCESS-AUDIT.md)

## A. Repair matrix

| Gate / area | Evidence-backed defect or contract | Recommended repair direction | Validation required before release |
|---|---|---|---|
| Manifest-to-DEX linkage | Manifest names four `org.darknet` classes absent from all DEX. Original counterparts exist under `org.efootballrevival`. All eight DEX files were byte-identical between original and Phase 5. | Prefer restoring manifest component class names to the exact original descriptors unless a complete, buildable relocation implementation is proven. Do not rename only the manifest or only selected Smali strings. | Rebuild DEX; verify each manifest component resolves to an exact class definition; inspect superclass, constructor, annotations, nested/lambda references and reflection strings. |
| Launcher activity | Original class is `org.efootballrevival.runtimeprobe.GatewayBootActivity`; it is the exported MAIN/LAUNCHER activity and has theme `@0x7f0f0121`. | Preserve original class descriptor and launcher contract. If a namespace relocation is chosen, relocate the full dependency/reference closure, including all generated lambda classes. | Parse final manifest; DEX class lookup; launch smoke test; verify MAIN/LAUNCHER intent and theme. |
| Embedded gateway service | Original class is `org.efootballrevival.runtimeprobe.EmbeddedGatewayService`; original manifest marks it non-exported. | Preserve original descriptor and `exported=false`; retain startup delegation into `EmbeddedGateway`. | DEX linkage, service instantiation, lifecycle/startup and failure-path tests. |
| Documents provider class | Original class is `org.efootballrevival.runtimeprobe.ResourceDocumentsProvider`; it implements the DocumentsProvider contract and exposes roots, children and document queries. | Preserve exact class descriptor unless complete relocation is implemented. Keep permission, exported status, provider action and grant behavior consistent with the original contract. | DEX linkage; provider attach/registration; SAF root/child/document queries; read/write/rename behavior and URI grants. |
| Documents provider authority | Provider implementation derives authority as `getPackageName() + ".documents"`. Original manifest authority `com.efootxi.game.documents` matches the original package. DEX scan found package-derived construction in provider and explicit construction in `DocumentProviderChecks`. | For the DARKNET application ID, set manifest authority to the exact application ID plus `.documents`; verify every caller/check uses the same value. Do not retain the old package authority if application ID changed. | Assert manifest authority equals runtime package-derived authority; run all `DocumentProviderChecks`; exercise SAF tree and document URI flows. |
| Update provider class | Original class is `org.efootballrevival.bootstrap.EfootxiUpdateProvider`; Phase 6 manifest instead declares missing `org.darknet.bootstrap.DarknetUpdateProvider`. | Preserve original descriptor unless a complete class relocation is supplied. Do not rename provider independently of its callers and updater implementation. | DEX linkage; provider attach; update query/type/openFile tests. |
| Update provider authority/security | Provider code requires non-exported, URI grants enabled, authority `getPackageName() + ".efootxi.update"`, and validates content scheme, exact `/update.apk` path, no query/fragment, read-only mode. `ApkUpdater` also contains the authority suffix. | Manifest authority must be application ID plus `.efootxi.update`; retain `exported=false` and `grantUriPermissions=true`. Keep exact URI validation and read-only semantics. | Assert manifest/runtime authority agreement; test valid and invalid URI cases; verify grant delivery and read-only descriptor. |
| Dependency startup chain | Step 10 extracted full class families for `GatewayBootLifecycle`, `GatewayGuard`, `ResourceBootstrap`, `GameProjectFiles`, and `EmbeddedGateway`, including nested/generated classes. Existing call graph routes launcher through resource interception and background gateway preparation/start/health and game-file preparation. | Preserve the complete dependency closure and startup order. No class-family deletion or namespace-only rewrite. | Static descriptor/reference closure check; cold-start test; gateway success/failure paths; resource bootstrap interception. |
| DEX-wide URI callers | Scan covered all 8 DEX. Counts include DocumentsContract 122, ContentResolver calls 55, ContentProviderClient calls 7, Uri.parse 137, Uri.Builder 300, buildChildDocumentsUri 12, buildDocumentUri 15, buildTreeDocumentUri 4. AndroidX document-tree helpers and app-specific `DocumentProviderChecks` are present. | Do not globally rewrite URI strings or treat every AndroidX hit as an app-owned provider reference. Trace app-specific call sites and authority values; leave unrelated platform/library providers unchanged. | Re-run DEX-wide scan after repair; compare app-specific caller set; execute document provider checks. |
| APK ZIP alignment | Phase 6 presigning audit reports 4KB and 16KB ZIP-entry alignment failures. Native ELF PT_LOAD alignment at 0x4000 is already present and is a separate property. | Fix APK ZIP entry alignment in the packaging/signing pipeline, not by modifying native libraries. | Run ZIP alignment checks for both 4KB and 16KB on the final unsigned/signed APK; verify signature after final alignment/signing sequence. |
| Private resource access | Phase 6 audit reports unauthenticated channel.json HTTP 404, private release inaccessible without credentials, missing `PrivateGatewayConnectionFactory`, and no demonstrated app-safe authorization flow. GitHub Actions secrets are not available inside an installed APK. | Design an app-safe authenticated gateway/proxy or a public, integrity-verified distribution path. Never embed a PAT or other long-lived secret in the APK. This requires an explicit architecture decision before implementation. | Test unauthenticated and authenticated flows; verify token is not embedded in APK; verify release access, integrity/hash checks, failure handling and rotation/revocation. |

## B. URI scan interpretation

The scan reports many AndroidX helper and framework API occurrences. These are not all direct references to the app's two custom providers. The app-specific authority-sensitive evidence is:

- `ResourceDocumentsProvider` constructs its documents authority from the runtime package plus `.documents`.
- `DocumentProviderChecks` also constructs a package-derived documents authority and creates child/document URIs.
- `EfootxiUpdateProvider` validates package plus `.efootxi.update`.
- `ApkUpdater` contains the same update authority suffix.
- `ResourceDocumentsProvider` exposes `queryRoots`, `queryChildDocuments`, and `queryDocument`; its child-change path calls `ContentResolver.notifyChange`.

The scan's zero hits for `withAppendedPath` and `buildRootsUri` do not mean there are no document URI callers; other builder APIs and AndroidX compatibility wrappers are present.

## C. Execution order

1. Resolve manifest component class names and package-derived provider authorities together.
2. Build and verify DEX linkage and reference closure.
3. Run provider/SAF and startup lifecycle tests.
4. Resolve private resource distribution/authentication architecture.
5. Correct APK ZIP-entry alignment and rerun all presigning gates.
6. Only after every gate passes: sign, verify signature identity, and produce a release artifact.

## D. Explicit hold points

- Do not sign or install while any Phase 6 gate remains failed.
- Do not embed GitHub credentials or private tokens in the APK.
- Do not change original DEX/Smali until the implementation path is selected and backed by complete source/build evidence.
- The matrix is a recommendation, not proof that any repair has been applied.

## Result

Step 3 repair matrix prepared from Step 08, Step 10, and Phase 6 reports. No APK, DEX, Smali, manifest, resource, or signing changes were made. Awaiting user review before implementation of any code or architecture change.
