<div align="center">

<img src="icons/icon128.png" width="120" alt="R.Db logo">

# R.Db

**Homelab dashboard on your new browser tab**

[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Chrome%20%7C%20Edge%20%7C%20Brave%20%7C%20Firefox-blue)

**English** · [Русский](README.ru.md)

[Website](https://dezfix.github.io/rdb/) · [Guide](docs/GUIDE.md) · [Report a bug](https://github.com/DezFix/R.Db/issues)

</div>

R.Db replaces the new tab with a desk for your servers, services and bookmarks. It is similar to Homepage, Homarr and Dashy, but it is a browser extension: no Docker, no server and no account.

![R.Db desk](assets/shot1.png)

## Features

- **Icons and names by themselves.** Paste `http://192.168.1.10:8096` and get *Jellyfin* with its logo. The extension knows about 4,300 services.
- **Bookmarks in one step.** Add them with the extension button, the right-click menu, `Ctrl+V` or by dragging.
- **Several desks.** Keep home, work and media on separate tabs.
- **13 widgets.** Servers, weather, exchange rates, clock, calendar, RSS, GitHub releases, notes and others.
- **Server status.** A dot on the icon shows whether a service responds. You can get a notification when it goes down.
- **Your own look.** Themes, 90+ photos or your own background, colors, density and width.
- **Sync and backup.** Through your browser account or a JSON file.

| Widgets | Adding a bookmark |
|---|---|
| ![Widgets](assets/shot-widgets.png) | ![Window for adding a bookmark](assets/shot-add.png) |

## Install

First download the project: **Code → Download ZIP** on GitHub, then unpack it.

| Browser | What to do |
|---|---|
| Chrome, Edge, Brave | Open `chrome://extensions`, turn on **Developer mode**, press **Load unpacked** and choose the folder |
| Firefox 121 or newer | [Build the Firefox version](docs/DEVELOPMENT.md#build), open `about:debugging`, then **This Firefox → Load Temporary Add-on** and choose `release/firefox/manifest.json` |

Firefox removes a temporary add-on after a restart. For a permanent install, [sign it for yourself](docs/DEVELOPMENT.md#permanent-install-in-firefox), it is free.

## Quick start

1. Open a new tab.
2. Copy the address of a service and press `Ctrl+V` on the desk. The name and icon appear by themselves.
3. Right-click an empty place to add a group or a widget.
4. Start typing to search your bookmarks and the web.

If you used R.Db 1.x, your folders, links and widgets carry over by themselves.

## Limitations

- **Sync holds about 100 KB.** A large desk or icons uploaded as files may not fit, and then the desk stays only on this device. Use links to icons instead of files.
- **A background uploaded as a file is not synced.**
- **Self-signed certificates.** Open the address once and accept the certificate, otherwise the server is shown as down.

## Privacy

Your links, notes and settings stay in the browser. There is no telemetry. The network is used only for backgrounds, icons, page titles and the widgets you add. The list of services and permissions is in the [guide](docs/GUIDE.md#permissions).

## Documentation

| Document | What it covers |
|---|---|
| [Guide](docs/GUIDE.md) | Bookmarks, widgets, keys, server status, permissions |
| [Development](docs/DEVELOPMENT.md) | Files, release build, install in Firefox |

## Build

There is no build step for Chrome: it is plain HTML, CSS and JavaScript. Packages for both browsers are made with one command, you need Python 3:

```bash
python tools/build-release.py
```

## Support

R.Db is free. If you find it useful, you can support it on [Ko-fi](https://ko-fi.com/dezfix).

## License

[GPL-3.0](LICENSE). Service icons: [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0) and [selfh.st/icons](https://github.com/selfhst/icons) (CC BY 4.0). Photos: Unsplash.
