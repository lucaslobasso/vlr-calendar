# VLR Calendar

[![CI](https://github.com/lucaslobasso/vlr-calendar/actions/workflows/ci.yml/badge.svg)](https://github.com/lucaslobasso/vlr-calendar/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/lucaslobasso/vlr-calendar)](https://github.com/lucaslobasso/vlr-calendar/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

![A calendar icon next to an upcoming match on vlr.gg](store/screenshots/3-match.png)

A small browser extension that adds an "Add to Google Calendar" icon to upcoming matches on [vlr.gg](https://www.vlr.gg): match pages, match lists and brackets. Click it and Google Calendar opens with a prefilled event for that single match.

**[Requirements](#requirements) · [Install](#install) · [Configuration](#configuration) · [How it looks](#how-it-looks) · [Update](#update) · [Troubleshooting](#troubleshooting) · [Uninstall](#uninstall) · [Development](#development)**

## Requirements

- Chrome, Edge, Brave (any Chromium browser) or Firefox/Zen.
- A Google account for the calendar side. The extension itself needs no permissions and collects no data.

## Install

Download the zip for your browser from the [latest release](https://github.com/lucaslobasso/vlr-calendar/releases/latest): `vlr-calendar-chrome-<version>.zip` or `vlr-calendar-firefox-<version>.zip`. Unzip it into a folder you will keep.

**Chrome / Edge / Brave**

1. Open `chrome://extensions` (Edge: `edge://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the unzipped `chrome` folder.

Chrome may show a "Disable developer mode extensions" banner at startup; dismiss it. Unpacked extensions do not update themselves: to update, download the new zip, replace the folder contents and click the reload icon on the extension card.

**Firefox / Zen**

- *Quick try (until you restart the browser):* open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on** and pick `manifest.json` from the unzipped firefox folder.
- *Permanent:* Firefox only keeps add-ons that Mozilla has signed. When a release includes a signed `.xpi` file, open it in Firefox (or drag it onto the window) and accept the install. Release Firefox cannot install the unsigned zip permanently; Firefox Developer Edition, Nightly and Zen with `xpinstall.signatures.required` set to `false` can.

## Configuration

There is nothing to configure: no options page, no settings, no permissions. It works on `vlr.gg` pages only.

The event it creates:

| Field | Value |
| --- | --- |
| Title | `TSB vs HZ - Pacific`: team tags, then the VCT region |
| Start | The match time, converted to your calendar's time zone |
| Length | Bo1 = 1 h 15 min, Bo3 = 3 h, Bo5 = 5 h |
| Description | Full team names, the event name and the VLR match link |
| Location | Empty |

## How it looks

Icons on the match list:

![Calendar icons on the VLR.gg match list](store/screenshots/1-matches.png)

Icons in an event bracket:

![Calendar icons in a bracket](store/screenshots/2-bracket.png)

The event it pre-fills (a rendered preview of the fields, not a screenshot of Google Calendar):

![Preview of the pre-filled event](store/screenshots/4-calendar.png)

## Update

Download the newest release zip and repeat the install step (Chrome: replace the folder and reload the extension).

## Troubleshooting

- **No icon on a match.** Only upcoming single matches get one, and the page must be on `vlr.gg`. Reload the page after installing.
- **Wrong start time.** vlr.gg match pages publish times in US Eastern time under a `data-utc-ts` attribute; the extension converts them. Check your Google Calendar time zone.
- **Firefox add-on disappeared after a restart.** It was loaded as a temporary add-on; see the permanent option above.

## Uninstall

Remove the extension from `chrome://extensions` or `about:addons`, then delete the unzipped folder.

## Development

```
npm i
npm run build      # dist/chrome and dist/firefox
npm test           # vitest
npm run typecheck
npm run lint:firefox
npm run icons      # regenerate PNGs from icons/icon.svg
```

## Publishing

`npm run zip` writes `web-ext-artifacts/vlr-calendar-chrome-<version>.zip` and `vlr-calendar-firefox-<version>.zip`. Upload them to the Chrome Web Store dashboard and AMO, using `store/listing.md` for the listing text and `PRIVACY.md` as the privacy policy. The code is not minified, so no separate source upload is needed.

CI (`.github/workflows/ci.yml`) typechecks, tests, builds and lints every push and PR. Pushing a `v*` tag also attaches both zips to the matching GitHub release.

### Signed Firefox add-on

Mozilla signs self-distributed ("unlisted") add-ons for free. To have CI attach a signed `.xpi` to each release: create an account on [addons.mozilla.org](https://addons.mozilla.org), generate API credentials at <https://addons.mozilla.org/developers/addon/api/key/>, and add them as repository secrets `AMO_JWT_ISSUER` (the "JWT issuer") and `AMO_JWT_SECRET`. Without the secrets the step is skipped. You can also sign locally: `npx web-ext sign --channel unlisted --source-dir dist/firefox --api-key <issuer> --api-secret <secret>`.

## Contributing

Issues and pull requests are welcome. Run `npm test` and `npm run typecheck` before sending one.

## License

MIT
