# payload-cache

Small static assets pulled by clients at startup and cached locally.

| file | what |
|---|---|
| `assets.bin` | packed asset bundle (binary, do not edit by hand) |

Served directly from `raw.githubusercontent.com` and the jsDelivr mirror, so
there is no build step: replace a file, commit, done.

```
main/
  assets.bin
  README.md
```
