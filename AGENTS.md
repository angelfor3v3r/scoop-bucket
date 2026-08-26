# AGENTS.md

## Repository purpose

This repository is a personal [Scoop](https://scoop.sh) bucket for Windows applications.

## Structure

* Scoop manifests belong in `bucket/`.
* GitHub Actions workflows belong in `.github/workflows/`.
* Keep `README.md` generic and user-facing.
* Keep repository text files using LF line endings.

## Manifest guidelines

* Follow current Scoop manifest conventions.
* Use SHA256 hashes.
* Never commit `"hash": "skip"`.
* Prefer official upstream release artifacts.
* Support Windows architectures provided by upstream when practical.
* Use the upstream project's declared license identifier in the manifest.
* Use `checkver` and `autoupdate` when upstream releases have a predictable structure.
* Do not repackage upstream binaries unless explicitly necessary.

## Validation

Before adding or modifying a manifest:

1. Install the manifest directly:

   ```powershell
   scoop install .\bucket\APP_NAME.json
   ```

2. Verify the executable and version.

3. Perform a clean reinstall after clearing the Scoop cache.

4. Test `checkver`.

5. Test `autoupdate` using `-ForceUpdate`.

6. Review `git diff` and ensure only intentional changes remain.

7. Test the repository as an actual Scoop bucket before publishing.

For local bucket testing, do not use a filesystem path with `scoop bucket add`. Instead, clone the local Git repository into Scoop's bucket directory:

```powershell
git clone C:\path\to\scoop-bucket "$HOME\scoop\buckets\bucket-local"
```

Then test with:

```powershell
scoop install bucket-local/APP_NAME
```

## Git

* Keep commits focused and intentional.
* Do not rewrite published history unless explicitly requested.
* Never force-push without explicit approval.
* If rewriting published history is explicitly requested, prefer `--force-with-lease` over `--force`.
* Do not commit temporary test files, generated artifacts, or local configuration.
* Ensure the working tree is clean before publishing.

## GitHub Actions

This repository uses Excavator to keep manifests updated automatically.

* Keep workflow permissions minimal.
* `contents: write` is required for automated manifest commits.
* Keep manual workflow dispatch available for testing.
* Prevent concurrent Excavator runs where practical.
* Prefer pinning third-party GitHub Actions to immutable full commit SHAs when practical.
* Do not modify automation or repository permissions unless required for bucket maintenance.

## README

The README is intended for users of the bucket.

* Keep it short and generic.
* Use the friendly bucket alias shown in the README.
* Do not expose internal maintenance instructions there.
* Do not mention `AGENTS.md` in user-facing documentation; agents that support it will discover it automatically.
* Avoid package-specific usage documentation in the README unless it is required for installation.
