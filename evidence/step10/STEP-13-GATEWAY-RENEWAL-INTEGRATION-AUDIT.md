# DARKNET 2.0 — Gateway Renewal and Integration Audit Checkpoint

Date: 2026-12-20
Status: Static review only; no source code changed and no workflow dispatched.

## Confirmed
- The Cloudflare Worker exists at `gateway/worker/src/index.js`.
- It supports one-device activation, 30-day bearer tokens, device-bound RSA request proofs, nonce replay protection, device revocation, private GitHub release lookup, manifest integrity checks, and Range-capable asset streaming.
- The Android client stores its token encrypted with Android Keystore-backed AES/GCM and uses a Keystore RSA key to sign protected requests.
- The deployment workflow requires Cloudflare API/account credentials, a read-only GitHub token, an HMAC signing secret, and an admin API key as GitHub environment secrets.
- The deploy workflow creates a one-device activation code and queues the unsigned build workflow.

## Blocking findings
1. **Token renewal is not implemented.** Tokens and device records expire after 30 days. The activation code is single-use; after the device record expires, the old activation code has already reached its activation limit. There is no `/v1/renew` route or client renewal call. A returning owner may be forced to request a new invite and reactivate.
2. **ResourceInstaller interface source is not present at the assumed Android integration path.** The compile workflows use a minimal stub declaring `ConnectionFactory.open(URL)`. The original app's actual ResourceInstaller definition/call contract must be verified against original Smali before claiming full runtime compatibility.
3. **Deployment has not been verified live.** The Worker URL and required GitHub environment secrets must be configured; no successful deployment or live health check was confirmed in this audit.
4. **Build/sign documentation is inconsistent.** The deployment README claims the signing workflow automatically signs after build, but `sign-drknet-2.0.yml` is manual-only and requires `audit_approved=true`. Signing remains blocked pending static audit and physical ARM64 acceptance.
5. **No production APK verification in this checkpoint.** No build, signing, installation, or device acceptance test was run.

## Safe next sequence
1. Add a device-authenticated renewal endpoint using the existing RSA proof and a narrowly scoped renewal policy; update Android client to renew before expiry and recover from 401 without prompting on every launch.
2. Verify the actual original ResourceInstaller method signatures and ensure the compiled factory matches them.
3. Run Worker unit/schema tests and Android integration compile.
4. Configure secrets and deploy Worker; verify live `/health`, activation, renewal, signed channel, manifest, and ranged asset delivery.
5. Run the unsigned APK build and require all Phase 6 gates to pass.
6. Perform physical ARM64 installation/launch/resource-download tests.
7. Only then obtain explicit approval to sign.

## Security constraints
- Never embed a GitHub PAT or shared gateway secret in the APK.
- Keep the original eFootball APK and database immutable.
- Do not issue third-party activation codes until redistribution rights for game-derived assets are confirmed.
