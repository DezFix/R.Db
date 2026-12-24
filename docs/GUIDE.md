# Guide

**English** · [Русский](GUIDE.ru.md)

How to set up the desk and what each part does.

## Bookmarks

| Way | What happens |
|---|---|
| Extension button | Adds the current tab. You can change the title and group |
| Right-click on a page or link | **Add page to R.Db desk** or **Add link to R.Db desk** |
| `Ctrl+V` on the desk | The link goes into the group under the cursor |
| Dragging | From the address bar or another page onto a group |
| **From browser bookmarks** in **Settings → Data** | Imports a whole folder |

The name and icon are chosen by the title, host name (`pve.lan`, `sonarr.home.example.com`) and default port: 8006 is Proxmox, 8123 is Home Assistant, 2283 is Immich. For public sites the title and description come from microlink. If there is no icon, the site's own one is used, then a colored letter.

## Groups and desks

- A group can look like tiles, a list with descriptions or compact rows. It takes one to three columns or the full width.
- Drag a group by its header. Drag its right edge to change the width. `Esc` cancels.
- Several desks appear as tabs above the grid. Move a group from its menu or by dragging it onto a tab.
- **Lock layout** in the settings protects from accidental moves. A deletion can be undone.

## Widgets

| Widget | What it shows |
|---|---|
| Server | CPU, memory, disks and uptime from Glances, Netdata or Proxmox |
| Weather | Hourly and daily forecast |
| Exchange rates | Rates and their change since yesterday, a week or a month ago |
| Crypto | Prices of the coins you choose |
| World clock | Time in several cities. Your own label: `Home=Europe/Kyiv` |
| Calendar, countdown | The month and the days left to your dates |
| RSS | News from an RSS or Atom feed |
| Page | Grafana, Uptime Kuma or another page. YouTube and Vimeo links become a player |
| GitHub releases | Latest versions of the programs you follow |
| Most visited | Frequent sites. Right-click one to pin it to a group |
| Notes, to-do | Text and a list of tasks |

**Proxmox.** Create a token in **Datacenter → Permissions → API Tokens**, the PVEAuditor role is enough. Paste it as `user@pam!name=secret`. The token stays only in this browser: it is not synced or exported, so enter it again on another device.

## Search and keys

| Key | Action |
|---|---|
| Any letter or `/` | Search in bookmarks, then in the web |
| `Space` | Letters on links: type one to open it, with `Shift` in a new tab |
| `Space`, then `1`–`9` | Another desk |
| `Shift+←`, `Shift+→` | Previous or next desk |
| `Ctrl+V` | Paste a link |

Search engines: Google, DuckDuckGo, Bing, Yandex, Brave, Startpage, Perplexity or your own address.

## Server status

A green dot means the server responds, a red one means it does not. It is checked every minute while the tab is visible. By default only local addresses are checked. In the settings you can choose **All links** or **Off**, and each bookmark has its own switch.

The background check is off by default. It shows the number of servers that are down on the extension icon or sends a notification.

A server with a self-signed certificate is shown as down until you open it once and accept the certificate.

## Permissions

| Permission | What it is for |
|---|---|
| `storage` | Your desk and settings |
| `activeTab` | Title and address of the tab when you press the extension button |
| `contextMenus` | Items in the right-click menu |
| `alarms` | Background server check, if you turn it on |
| `declarativeNetRequestWithHostAccess` | Shows pages that forbid embedding, and lets widgets reach your panels. Works only inside R.Db and only for sites you allowed |
| `webRequest`, `webRequestBlocking` | The same, only in Firefox |
| `bookmarks` (on request) | Import from browser bookmarks |
| `topSites` (on request) | The most visited widget |
| `notifications` (on request) | Messages about servers that are down |
| Access to a site (on request) | An RSS feed, page or server that you add |

Services the extension contacts:

| Service | What for |
|---|---|
| Open-Meteo | Weather |
| exchange-api (jsDelivr), open.er-api.com | Exchange rates |
| CoinGecko | Crypto |
| microlink | Titles of public pages |
| api.github.com | Releases |
| Unsplash, icon collections | Backgrounds and icons |

Weather, rates and icons are kept in the cache, so a new tab does not load them every time.
