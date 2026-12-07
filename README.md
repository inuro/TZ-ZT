# TZ-ZT

**This repository contains a Space built exclusively for Muse Charm.**

TZ-ZT is a timezone converter Space. Two stacked halves show the same moment in two different time zones, adjusted by swipes on the device. It is not made for phone or PC browsers — it is designed for the small square screen of Meta's Muse Charm.

[日本語版 README はこちら](README-ja.md)

![TZ-ZT on a Muse Charm](photo.jpg)

## Web version

The same `index.html` is also published as a phone web app: https://timezone.inuro.dev — open it on your phone and add it to your home screen to use it like an app.

## How to recreate it

Ask your own Muse to "build it according to this repository" and it can recreate this Space.

- The specification's source of truth is [SPEC.md](SPEC.md) (in Japanese); the implementation is the included `index.html` (a single file). Muse should read SPEC.md first, then create the Space so that it matches both.
- The target is the Muse Charm screen. Do not adapt it into a regular web page or a phone UI.

## How to open it on the Charm

A Space opens full-screen on the Charm when you tap the Space card shown in your conversation (the **Open** button) on the device itself. Asking by voice alone will not open it — have Muse present the Space card in the conversation, then tap Open on the Charm.

## Verified on real hardware

Created with Muse and verified on a real Muse Charm on December 6, 2026 — display, swipes, momentum, timezone selection, and long-press copy all confirmed on the device (see the photo above).

## License

MIT — see [LICENSE](LICENSE).

---

Unofficial project. Not affiliated with Meta. Muse Charm is a product of Meta.
