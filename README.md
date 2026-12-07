# @pckgs/ccs

Static assets of [`onegbnet/ccs`](https://github.com/onegbnet/ccs) (Common Components).

**The browser modules (JS / CSS) are not in this package** — they are served from
GitHub, see the [`onegbnet/ccs` README](https://github.com/onegbnet/ccs#readme).
This package holds only what is too large, or not code, to live there.

| Folder / file | Contents |
|---|---|
| `tex-engine/` | In-browser XeLaTeX: WebAssembly engine, trimmed TeX Live data, fonts |
| `tex-templates/` | Third-party (La)TeX résumé classes and styles, with their fonts |
| `fonts/` | Latin Modern web fonts |
| `brand/` | Site logo and icons |
| `gaobo.png` | Footer avatar |

Reference a file through jsDelivr with a pinned version:

```
https://cdn.jsdelivr.net/npm/@pckgs/ccs@<version>/<folder>/<file>
```

Each folder keeps the licenses of the files in it.
