# Yehi AI Releases

Version manifest for [Yehi AI](https://yehi.ai) app updates.

## Usage

Apps check for updates by fetching:

```
https://raw.githubusercontent.com/r10xai/yehi-releases/main/releases.json
```

## Schema

```jsonc
{
  "latest": { "version": "1.0.0", "date": "2026-02-08" },
  "platforms": {
    "macos": { "version": "", "downloadUrl": "", "sha256": "" },
    "windows": { "version": "", "downloadUrl": "", "sha256": "" }
  },
  "history": [{ "version": "", "date": "", "changes": [] }]
}
```
