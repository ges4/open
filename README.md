# open

Clickable "open in app" links, hosted on GitHub Pages.

GitHub (and many other sites) won't render custom-scheme links such as
`unigetui://…` as clickable. This repository serves one small static page that
turns an ordinary `https://` link into the app link and opens it.

## UniGetUI

```
https://ges4.github.io/open/unigetui?manager=<manager>&source=<source>&id=<package>
```

| Parameter | Short | Required | Default |
|-----------|-------|----------|---------|
| `manager` | `m`   | no       | `scoop` |
| `source`  | `s`   | no       | the manager's default source (see below) |
| `id`      | `i`   | yes      | — |
| `version` | `v`   | no       | latest |
| `name`    | `n`   | no       | — (only shown while UniGetUI looks the package up) |

The handler name (`unigetui`) is case-insensitive; values are passed as-is.
A repeated parameter, including a full key next to its short form
(`?i=a&id=b`), makes the link ambiguous and is rejected — UniGetUI does the same.

### Managers and default sources

`manager` takes UniGetUI's internal manager id. The defaults below are the ones
UniGetUI itself uses.

| In UniGetUI | `manager` | Default `source` |
|-------------|-----------|------------------|
| WinGet | `winget` | `winget` |
| Scoop | `scoop` | `main` |
| Chocolatey | `chocolatey` | `community` |
| Npm | `npm` | `npm` |
| Bun | `bun` | `Bun` |
| Pip | `pip` | `pip` |
| Cargo | `cargo` | `crates.io` |
| vcpkg | `vcpkg` | `x64-windows` (most common triplet) |
| .NET Tool | `dotnet-tool` | `nuget.org` |
| PowerShell 7.x | `pwsh` | `PSGallery` |
| PowerShell 5.x | `winps` | `PSGallery` |
| Installer packages | `installer` | `Installer packages` |

A manager missing from this table needs an explicit `source`.

### Examples

| Link | Opens |
|------|-------|
| [`/open/unigetui?s=gesu&i=NBT-Studio`](https://ges4.github.io/open/unigetui?s=gesu&i=NBT-Studio) | `NBT-Studio` from the `gesu` bucket |
| [`/open/unigetui?i=7zip`](https://ges4.github.io/open/unigetui?i=7zip) | `7zip` from Scoop `main` |
| [`/open/unigetui?m=scoop&s=extras&i=vlc`](https://ges4.github.io/open/unigetui?m=scoop&s=extras&i=vlc) | `vlc` from Scoop `extras` |
| [`/open/unigetui?m=winget&i=Microsoft.PowerToys`](https://ges4.github.io/open/unigetui?m=winget&i=Microsoft.PowerToys) | PowerToys from WinGet |

### Markdown snippet

```markdown
[Open in UniGetUI](https://ges4.github.io/open/unigetui?s=gesu&i=NBT-Studio)
```

### Requirements

- [UniGetUI](https://github.com/Devolutions/UniGetUI) installed.
- The bucket (source) added in UniGetUI, unless it is a default one.
- On first use the browser asks for permission to open `unigetui` links.

If nothing happens, the page keeps an **Open again** button and shows the raw
link to copy.

## How it works

The whole site is a single [`404.html`](404.html). GitHub Pages serves it for
every path that doesn't exist, so no build step, CI or per-package pages are
needed. A short script reads the path and query, builds the app link and opens
it once — no timers, no auto-closing tabs.

Safety: the target scheme is hardcoded per handler and every value is encoded
with `encodeURIComponent`, so a link can only ever open `unigetui://`, never an
arbitrary website.

## Adding a handler

Add an entry to the `HANDLERS` table in `404.html`. The key is the first path
segment (e.g. `/open/<name>?…`), `build()` returns the app URL or `null` for
bad input.
