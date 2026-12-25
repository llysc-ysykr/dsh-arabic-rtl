# Arabic interface for DeepSeek Harness

[![npm version](https://img.shields.io/npm/v/dsh-arabic-rtl.svg)](https://www.npmjs.com/package/dsh-arabic-rtl)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

English | [简体中文](README.zh-CN.md) | [Français](README.fr.md) | [العربية](README.ar.md)

Adds Arabic (`العربية`) to the DeepSeek Harness Web UI language list, translates
the built-in client interface, and applies a right-to-left (RTL) layout while
Arabic is selected.

## Features
- Adds `العربية` to **Settings → General → Language**.
- Translates 88 built-in client locale namespaces (5,399 entries) extracted from
  DeepSeek Harness 0.3.0-rc.3.
- Applies the RTL layout only while Arabic is the active language:
  - moves the navigation sidebar to the right;
  - mirrors the secondary session panel (files, terminal, and similar tabs) to
    the left;
  - makes the composer, conversation messages, and navigation follow RTL;
  - opens the narrow-screen sidebar drawer from the right.
- Keeps code, terminal, diff, and file-read output left-to-right so technical
  content is not reversed.
- Mirrors the placement of anchored popup menus in RTL, including the
  model/reasoning selector, the language settings menu, and submenus.
- Restores the host's default layout immediately when another language is
  selected. The plugin stays enabled so Arabic remains available in the
  language list.

## Screenshots

### Arabic interface with the navigation sidebar on the right

![Arabic interface with the navigation sidebar on the right](assets/screenshot-1.png)

### Language selector with Arabic selected

![Settings language selector with Arabic selected](assets/screenshot-2.png)

### Model and reasoning selector above its trigger

![Model and reasoning menu placed above its trigger in RTL](assets/screenshot-3.png)

## Requirements

- A DeepSeek Harness Web profile with the client locale service.
- Tested with the recent non-alpha DeepSeek Harness releases: `0.2.2-rc.4`,
  `0.2.2-rc.5`, and `0.3.0-rc.1` through `0.3.0-rc.4`.
- Alpha releases (`0.2.3-alpha.*` and `0.3.0-alpha.1`) are not supported.
  `engines.dsh` is
  `>=0.2.2-rc.4 <0.2.3-0 || >=0.3.0-rc.1 <0.4.0-0`.
- No runtime dependencies. The browser bundle is prebuilt.

## Installation

### npm (recommended)

```bash
dsh plugin --profile web add dsh-arabic-rtl
```

To install a just-published version explicitly:

```bash
dsh plugin --profile web add dsh-arabic-rtl@0.3.2
```

### GitHub Release tarball

```bash
dsh plugin --profile web add https://github.com/jackeyhooy/dsh-arabic-rtl/releases/download/v0.3.2/dsh-arabic-rtl-0.3.2.tgz
```

### GitHub source

```bash
dsh plugin --profile web add github:jackeyhooy/dsh-arabic-rtl#v0.3.2
```

After installation, confirm the plugin is enabled on the **Plugins** page and
refresh the browser tab if the language option is not visible yet.

## Usage

1. Open **Settings → General → Language**.
2. Select `العربية`.
3. The interface switches to Arabic and the layout becomes RTL.

Selecting Chinese, English, or any other language immediately restores the
host's normal layout. The plugin remains enabled, so you can select Arabic again
at any time. To remove the Arabic option and dictionaries, disable **Arabic
interface / 阿拉伯语界面** on the **Plugins** page.

## RTL behavior and limitations

- The Arabic copy is a machine-translation baseline and has not been fully
  reviewed by human localizers. Some long settings descriptions may still need
  review.
- Dictionaries are based on DeepSeek Harness `0.3.0-rc.3`. Keys added in later
  releases, or present only in the older `0.2.2` release candidates, fall back
  to English.
- Model-generated messages, attachment contents, CLI output, and third-party
  plugin private text are not translated.
- `dsh-skill-harbor` ships its own dictionaries (without Arabic) and selects
  them from `<html lang>` instead of DSH's locale service. While Arabic is
  active, the plugin therefore exposes `fr` through the
  `document.documentElement.lang` property so Harbor falls back to French; the
  real `lang` attribute stays `ar`. Native Arabic in Harbor requires adding an
  Arabic dictionary to Harbor itself. A short notice inside the Harbor panel
  explains this fallback while Arabic is active.
- A few third-party components with hardcoded physical `left`/`right` styles may
  still need their own RTL adaptation.
- Sidebar and right-panel width drag handles are hidden in RTL mode because the
  host computes drag positions in physical coordinates. Sidebar toggling still
  works, and widths remain stored by the host.
- The language preference is a DSH setting shared by the profile.

## Development

```bash
node scripts/build-client.mjs
```

`client.template.js` contains the plugin logic and RTL styles. `i18n/ar.json`
contains the Arabic dictionaries. The build script inlines the dictionaries into
the generated `client.js` and verifies that the client module id matches the
package name in `package.json`.

`npm pack` also runs the build through the `prepack` script. Use
`npm pack --dry-run` to inspect the packaged file list.

## Maintainers

- [jackeyhooy](https://github.com/jackeyhooy)

## Contributors

- [SKY-FOX007](https://github.com/SKY-FOX007)
- [llysc-ysykr](https://github.com/llysc-ysykr)

## License and credits

Licensed under the MIT License; see [LICENSE](LICENSE). The Arabic dictionaries
are derived from DeepSeek Harness built-in client locale dictionaries; see
[NOTICE.md](NOTICE.md) for the upstream attribution.
