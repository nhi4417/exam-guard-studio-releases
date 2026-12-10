# Channels

Each subdirectory holds the auto-update manifest for one environment:

- `development/latest.json`
- `staging/latest.json`
- `production/latest.json`

The file is written by the release tooling after the installer is attached to a GitHub Release. Its shape:

```json
{
  "version": "1.0.0",
  "notes": "Release notes",
  "pub_date": "2026-12-10T00:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "<contents of the .sig file>",
      "url": "https://github.com/nhi4417/exam-guard-studio-releases/releases/download/<tag>/<asset>"
    }
  }
}
```

The endpoint is baked into each Studio build, so a development build only reads `development/latest.json`, and so on.
