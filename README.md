# ha-wallpanel (working title)

A lightweight wall-panel dashboard for Home Assistant, built as an add-on
with a web panel that runs well even on old tablets such as the
iPad Pro 9.7 (iPadOS 16).

Most Home Assistant dashboards are either heavy JavaScript templates that
struggle on old hardware, or closed panels that cannot be customized.
This project aims to be light **and** fully customizable.

**Core differentiator: made to be personally customized.** Every user can
reshape the panel to their own taste — layout, tile size, icons, colors,
backgrounds and pages — without editing code or YAML files.

> Status: planning. Target release: early 2027, with a paid license for
> full use and a free sample home, following the model of existing panel
> apps — but open where they are closed.

## Planned features

- **Lightweight by design** — a small add-on on the Home Assistant host and
  a plain web panel; no heavy per-tile JavaScript templates.
- **Korean UI** — full Korean language support from day one, alongside English.
- **Personal customization** — move, resize and restyle tiles; choose icons
  freely instead of picking from a fixed set; make the panel look the way
  *you* want, not the way the developer decided.
- **Camera pages** — dedicate a whole page to CCTV cameras only.
- **Themes** — change background and accent colors freely.
- **Faces/pages** — multiple pages (home, cameras, rooms) with swipe
  navigation, clock and calendar widgets.

## Roadmap

| Phase | What | When |
| --- | --- | --- |
| 1 | Planning: feature set and differentiators | Dec 2026 |
| 2 | Prototype running in a real home (the author's) | Dec 2026 – Jan 2027 |
| 3 | Public beta on GitHub | Jan 2027 |
| 4 | Paid license release | Early 2027 |

## Why another panel?

The author uses Home Assistant with an old iPad as a wall panel and found
existing options lacking: one popular paid panel has no Korean UI, limited
icon/layout customization, a fixed background color, and no way to make a
cameras-only page. This project starts from those concrete complaints.

## Related project

- [esp32-door-presence](https://github.com/acappellalee/esp32-door-presence) —
  ESP32 BLE entrance presence receiver for Home Assistant.

## License

To be decided before the beta release.
