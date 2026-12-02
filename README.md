# Scoop bucket

Personal [Scoop](https://scoop.sh) bucket for Windows apps.

## Add the bucket

```powershell
scoop bucket add dexxi https://github.com/angelfor3v3r/scoop-bucket
```

## Install an app

```powershell
scoop install dexxi/APP_NAME
```

## Update an app

```powershell
scoop update APP_NAME
```

A scheduled GitHub Actions job checks upstream releases and updates the manifests in `bucket/`.
