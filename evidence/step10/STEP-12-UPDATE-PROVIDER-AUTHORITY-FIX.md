# Step 12 — Update provider authority contract correction

Date: 2026-12-20

## Finding

The original `EfootxiUpdateProvider` implementation validates the authority as:

`getPackageName() + ".efootxi.update"`

The `ApkUpdater` implementation also retains the `.efootxi.update` authority suffix. However, `scripts/apply-darknet-branding.py` was assigning the manifest authority as `<applicationId>.update`. This would cause a provider authority mismatch when the renamed provider attaches or when updater URIs are constructed.

## Change made

Updated `scripts/apply-darknet-branding.py` on main:

- `org.darknet.bootstrap.DarknetUpdateProvider` authority is now `<applicationId>.efootxi.update`.
- The final manifest authority assertion now expects the same exact suffix.
- Documents provider authority remains `<applicationId>.documents`.

Commit: `ecc1797510441904864e0dde8a6942d7f6582f49`.

## Validation status

- Change committed.
- No APK build or signing workflow was triggered by this commit.
- No APK, DEX, Smali, manifest binary, resources, or release assets were modified.
- Runtime provider attachment and URI tests remain pending.
- Do not claim the authority correction is build-verified until the independent build script is run and the resulting APK manifest/DEX are audited.

## Next implementation gate

The next safe step is a controlled candidate build using `scripts/build-drknet-2.0.sh`, not the legacy Phase 5 workflow. Before using it, confirm that the build input is the immutable original decoded tree and that all required tools/assets/secrets are available. Then rerun manifest-to-DEX linkage, provider authority checks, private-resource access, and ZIP alignment. Signing remains blocked until all gates pass.
