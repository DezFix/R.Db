# Development

**English** · [Русский](DEVELOPMENT.ru.md)

What the files do and how to make packages for the browsers.

## Files

| File | What it does |
|---|---|
| `index.html`, `style.css`, `app.js` | New tab page |
| `core.js` | Data, storage, sync, migration from 1.x, choice of icons, interface strings |
| `icons-index.js` | List of icons that works offline |
| `popup.html`, `popup.js` | Window of the extension button |
| `bg.js` | Right-click menu and background checks |
| `tools/build-release.py` | Packages for Firefox and Chrome |
| `tools/build-icon-index.py` | Updates `icons-index.js` |

In Chrome you can load the project folder as it is. After a change, press the reload button on `chrome://extensions`.

## Build

```bash
python tools/build-release.py
```

The command creates `release/firefox`, `release/chrome` and zip archives ready to upload. The manifests differ: Firefox uses a background script and Chrome uses a service worker. The `release` folder is not committed.

## Permanent install in Firefox

1. Build the packages.
2. Upload `release/rdb-<version>-firefox.zip` to [addons.mozilla.org](https://addons.mozilla.org/developers/).
3. Choose **On your own**: the add-on will not be listed publicly.
4. Download the signed `.xpi` and open it in Firefox.
