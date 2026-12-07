# AGENTS.md

Persistent knowledge for this repo — read before touching release/build/F-Droid flows.

## What this is
Vanilla-JS calculator web app (`index.html`, `calc.js`, `style.css`, `calculator.json`,
`assets/`, `th-kit/`) + a minimal Android WebView shell (`android/`, package
`com.quadrantcalc`). No network access, no tracking, MIT.

## Release model (one signed APK, two channels)
- A single release-key-signed APK is published on **both** channels:
  - GitHub: release asset `QuadrantCalcPro-release.apk` on tag-based releases —
    the `android-release` workflow builds the unsigned APK from the tagged
    source and signs it in CI from the release keystore stored in **repo
    secrets** (see "CI (GitHub)"), then attaches it to the release
  - F-Droid main: metadata `Binaries:` downloads that exact asset
    (URL uses `%v` == tag == versionName)
- F-Droid does **not** produce its own differently-signed APK — it hosts ours.
  No version/signature drift by construction.
- Updates flow via new tags (`1.0.1`, …): GitHub release (CI-signed) + fdroiddata
  metadata bump (new `Builds` entry + `CurrentVersion`/`CurrentVersionCode`).
  F-Droid's `checkupdates` follows git tags.
- `releases/QuadrantCalcPro-release.apk` (committed) is now a snapshot of the
  last signed build only — CI no longer verifies against it.
- `AllowedAPKSigningKeys` = SHA-256 of the release certificate
  (`9320b2f4f465d195b48a2770d7156509b9f79f5abf40397dd44f72e357de2275`).
  Never rotate the release key without updating that value.

## APK layout: zipflinger-compatible (do not regress)
`android/build.sh`'s assembly step writes the APK in a zipflinger-style layout:
stored entries, 1980-01-01 dates, names sorted, data offsets 4-byte aligned via
a `0xd935` extra field (size `n >= 2`, `n ≡ needed (mod 4)`), central directory
with the local-header offset field before the file name.

**Why:** F-Droid's `fdroid build` CI job verifies reproducibility by copying the
signature block from the signed reference APK onto the unsigned source build
(apksigcopier), then running `apksigner verify`. The v3 CHUNKED_SHA512 digest
covers the local-entry byte region; apksigner preserves that region byte-for-byte
**only** when the input already has this layout. Any other layout (plain Python
`zipfile` output, `zipalign` output, …) fails with
`APK Signature Scheme v3 … CHUNKED_SHA512 digest mismatch`.

If you change the assembly step, verify locally before pushing:

```bash
ANDROID_KS= ANDROID_OUT=/tmp/unsigned.apk ./android/build.sh
# sign /tmp/unsigned.apk with the release key (apksigner, --v1-signing-enabled false)
# then simulate F-Droid's check:
python3 - <<'EOF'
import importlib.util, subprocess
spec = importlib.util.spec_from_file_location("akc", "apksigcopier.py")  # fetch from fdroidserver
akc = importlib.util.module_from_spec(spec); spec.loader.exec_module(akc)
akc.do_copy("/tmp/newref.apk", "/tmp/unsigned.apk", "/tmp/sigcp.apk", v1_only=None, exclude=akc.exclude_meta)
r = subprocess.run(["<sdk>/build-tools/37.0.0/apksigner", "verify", "/tmp/sigcp.apk"])
assert r.returncode == 0, "F-Droid sig-copy check would fail"
EOF
```

`android/verify-repro.py <unsigned> <release>` compares entry hashes only — it
does **not** catch layout regressions; use the simulation above for that.

## Toolchain (byte-stability matters)
- Build with **build-tools 37.0.0 + platform android-37.0**
  (`ANDROID_BUILD_TOOLS` / `ANDROID_JAR`). F-Droid's build VM installs these via
  `sdkmanager` inside the metadata `build:` commands; the commands pin them
  explicitly.
- javac: JDK 17 and 21 produce identical dex for this source (verified).
  F-Droid CI uses JDK 21; GitHub CI uses JDK 17 — both fine.
- aapt2/d8 come from build-tools 37.0.0; changing the build-tools version
  changes APK bytes → must reissue the release APK and keep F-Droid metadata in
  sync.

## Release key (backup off-machine!)
- The release key (RSA-4096, alias `quadrantcalc`, CN=Quadrant Calc Pro)
  lives in two places:
  - **GitHub repo secrets** (used by CI to sign): keystore base64 in
    `RELEASE_KEYSTORE_B64` (or `KEYSTORE_BASE64`), passwords in
    `RELEASE_KEYSTORE_PASS` / `KEYSTORE_PASSWORD` / `KEY_PASSWORD`, optional
    alias hint in `KEY_ALIAS`. The pipeline discovers type/alias/passwords,
    so exact secret roles don't have to match.
  - Local files for off-machine backup: `android/release.keystore` +
    `android/.release-key-pass` (both gitignored; docs in `android/RELEASE_KEY.txt`).
- Sign with `apksigner sign --v1-signing-enabled false` (v2+v3 only — v1 JAR
  signing adds META-INF entries that break entry-identical comparison).

## F-Droid submission (GitLab, not GitHub)
- Authoritative `fdroiddata` repo: **gitlab.com/fdroid/fdroiddata** (GitHub
  copy is a read-only mirror; PRs there → 403).
- In-repo copy of the metadata: `fdroiddata/metadata/com.quadrantcalc.yml` —
  keep it in sync with the fork branch. Its content must stay at F-Droid's
  canonical (rewritemeta fixed point). If the `fdroid rewritemeta` CI job
  fails, download that job's `tmp/com.quadrantcalc.yml` artifact and apply it
  verbatim.
- Fork: `qasimali9263/fdroiddata`, branch `com.quadrantcalc`.
  RFP tracking issue `!4691` on `fdroid/rfp`.
- **Status (2026-10-29): MR `!54799` CLOSED by a F-Droid maintainer (linsui):**
  1. "Merge Request template is not followed" — the MR description must follow
     fdroiddata's new-app template (Abstract + full Checklist + `Closes rfp#…`).
  2. "Doesn't meet the policy that it needs to be maintained for more than
     3 months" — our app was developed/released in the last ~48h (repo created
     2025-09-07 but all 21 commits are from 2026-10-27+). Not appealable on
     the facts.
- **Resubmission plan:** keep the app actively maintained (regular releases:
  1.0.1, 1.1, … over the next ~3 months), then open a fresh MR with:
  template-compliant description (fdroiddata Default template), `Closes rfp#…`
  footer, full-hash `commit:` field (done — branch metadata now uses
   `0daa329b…`, not the tag), and all 9 CI jobs green. The branch
   `com.quadrantcalc` on the fork is kept resubmission-ready.
- **Status (2026-12-07): 1.0.1 released on GitHub (CI-signed from repo
   secrets).** The 1.0.1 metadata (new `Builds` entry + `CurrentVersion`/
   `CurrentVersionCode`) is committed to `main`. **PENDING (later step):**
   push that metadata update to the `qasimali9263/fdroiddata` branch to run
   F-Droid CI — deferred until the resubmission timing is decided.
- YAML traps in F-Droid metadata:
  - a plain-scalar `build:` command containing `: ` (colon+space) is parsed as a
    mapping and mangles the command — keep `: ` and ` #` out of build lines
  - build commands run via `bash -e -u -o pipefail -c` joined with `; ` —
    guard errexit hazards (`|| true`, `if` conditions, `done || true` in
    `$(...)` substitutions)
  - `output:` flag makes the build method "raw" (skips `android update`/`ant`
    steps) and tells F-Droid where to find the built APK
- The `fdroid build` job checks out the metadata `commit:` (our tag). After
  changing `android/build.sh`, move the tag to the new commit
  (we moved `1.0.0` → `0daa329` in 2026-10-29).

## Release procedure (future versions, e.g. 1.0.1 → 1.0.2)
Signing happens **in CI from repo secrets** — no local keystore needed.
1. Bump `versionCode`/`versionName` in `android/src/main/AndroidManifest.xml`.
2. Commit + push to `main`.
3. `git tag <ver>` and push the tag → the `android-release` workflow builds the
   unsigned APK from the tagged source, signs it with the release keystore
   from the repo secrets, verifies the signature + pinned cert SHA-256, and
   attaches `QuadrantCalcPro-release.apk` to the GitHub release.
4. Update `fdroiddata/metadata/com.quadrantcalc.yml`: new `Builds` entry
   (versionName/versionCode/commit = **full SHA of the tag's source commit**,
   never a tag) + `CurrentVersion`/`CurrentVersionCode`, keeping canonical
   formatting. Commit to `main`.
5. Push the metadata update to the `qasimali9263/fdroiddata` branch → F-Droid
   CI.

## CI (GitHub)
- `.github/workflows/android-release.yml` (on tag): build the unsigned source
  APK, decode the release keystore from repo secrets and sign it (v2+v3). The
  pipeline discovers the keystore type (jks/pkcs12), its private-key aliases,
  and the working store/key password by searching the password secrets, then
  signs. It verifies `CN=Quadrant Calc Pro` **and** that the cert SHA-256
  matches the pinned `9320b2f4…` before attaching the asset to the release.
  Secrets used: `RELEASE_KEYSTORE_B64`/`KEYSTORE_BASE64`,
  `RELEASE_KEYSTORE_PASS`/`KEYSTORE_PASSWORD`/`KEY_PASSWORD`, `KEY_ALIAS`.
- `.github/workflows/pages-deploy.yml`: static site → Pages.

## Security notes
- The GitLab personal access token used for the F-Droid API work was exposed in
  session logs — rotate it. Never commit tokens, keystores, or passwords.
