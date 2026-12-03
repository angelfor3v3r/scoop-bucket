# AGENTS.md

## Repository purpose

This repository is a personal [Scoop](https://scoop.sh) bucket for Windows applications.

## Structure

* Scoop manifests belong in `bucket/`.
* GitHub Actions workflows belong in `.github/workflows/`.
* Keep `README.md` generic and user-facing.
* Keep repository text files using LF line endings.
* After editing the README or any code comments (workflows, manifests, scripts), do a humanizer pass on that text (the `humanizer` skill, where available) to remove AI writing patterns. Never run humanizer on agent-facing files such as `AGENTS.md`, `CLAUDE.md`, or other agent instruction files.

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

3. Perform a clean reinstall after clearing the Scoop cache:

   ```powershell
   scoop uninstall APP_NAME
   scoop cache rm APP_NAME
   scoop install .\bucket\APP_NAME.json
   ```

4. Test `checkver`:

   ```powershell
   & "$(scoop prefix scoop)\bin\checkver.ps1" -App APP_NAME -Dir .\bucket
   ```

5. Test `autoupdate`. This rewrites the manifest, so review the result:

   ```powershell
   & "$(scoop prefix scoop)\bin\checkver.ps1" -App APP_NAME -Dir .\bucket -Update -ForceUpdate
   ```

6. Review `git diff` and ensure only intentional changes remain.

7. Test the repository as an actual Scoop bucket before publishing.

For local bucket testing, do not use a filesystem path with `scoop bucket add`. Instead, clone the local Git repository into Scoop's bucket directory. The clone only contains committed changes, so commit locally first:

```powershell
git clone C:\path\to\scoop-bucket "$HOME\scoop\buckets\bucket-local"
```

Then test with:

```powershell
scoop install bucket-local/APP_NAME
```

Remove the test bucket when finished:

```powershell
scoop bucket rm bucket-local
```

## Git

* Keep commits focused and intentional.
* Name manifest commits like Excavator does: `APP_NAME: Add version X.Y.Z` for a new manifest, `APP_NAME: Update to version X.Y.Z` for an update.
* Do not rewrite published history unless explicitly requested.
* Never force-push without explicit approval. A ruleset on `main` blocks force-pushes and branch deletion.
* If rewriting published history is explicitly requested, prefer `--force-with-lease` over `--force`.
* Do not commit temporary test files, generated artifacts, or local configuration.
* Ensure the working tree is clean before publishing.

## GitHub Actions

This repository uses Excavator to keep manifests updated automatically.

* Keep workflow permissions minimal. The repository's default `GITHUB_TOKEN` is read-only, so a workflow must declare any write permission it needs.
* Each job declares its own permissions. `contents: write` on the Excavate job is required for automated manifest commits.
* The Keepalive job re-enables `excavator.yml` on every run, because GitHub disables scheduled workflows in public repositories after 60 days without repository activity. It needs `actions: write`. Keep it unless the schedule is removed, and update the file name in it if the workflow is renamed.
* Keep manual workflow dispatch available for testing.
* Prevent concurrent Excavator runs where practical.
* Pin every action to a full commit SHA with a `# vX.Y.Z` comment. Dependabot (`.github/dependabot.yml`) opens monthly PRs to update the pins.
* Repository settings only allow GitHub-owned actions and `ScoopInstaller/GithubActions`. A new third-party action must also be added to that allowlist, or the workflow fails.
* Do not modify automation or repository permissions unless required for bucket maintenance.

## README

The README is intended for users of the bucket.

* Keep it short and generic.
* Use the friendly bucket alias shown in the README.
* Do not expose internal maintenance instructions there.
* Do not mention `AGENTS.md` in user-facing documentation; agents that support it will discover it automatically.
* Avoid package-specific usage documentation in the README unless it is required for installation.
