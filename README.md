# Scoop Bucket

Personal [Scoop](https://scoop.sh) bucket for Windows apps.

## Add

```powershell
scoop bucket add dexxi https://github.com/angelfor3v3r/scoop-bucket
```

## Install

```powershell
scoop install dexxi/APP_NAME
```

## Update

```powershell
scoop update APP_NAME
```

## Local testing

Clone the local repository into Scoop's buckets directory:

```powershell
git clone C:\path\to\scoop-bucket "$HOME\scoop\buckets\bucket-local"
scoop install bucket-local/APP_NAME
```

Remove the local bucket when finished:

```powershell
Remove-Item "$HOME\scoop\buckets\bucket-local" -Recurse -Force
```

## Packages

Manifests are stored in:

```text
bucket/
```

## Updates

Package manifests may be updated automatically using GitHub Actions.
