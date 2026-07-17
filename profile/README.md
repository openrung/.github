<div align="center">

<a href="https://openrung.org">
  <img src="https://raw.githubusercontent.com/openrung/openrung/main/docs/openrung-mark.svg" alt="OpenRung logo" width="110">
</a>

# OpenRung Foundation

**Internet access is a right, not a privilege.**

OpenRung is a free, open-source relay network that helps people living behind
internet censorship reach the open internet — powered by Foundation-operated
relays and volunteers who share a slice of their bandwidth.

[Website](https://openrung.org) · [Download](https://openrung.org/#download) · [How it works](https://github.com/openrung/openrung#how-it-works) · [Privacy policy](https://openrung.org/privacy/)

</div>

---

## How it works

Censored users connect through relays in unrestricted regions. Relay traffic
uses [Xray-core](https://github.com/XTLS/Xray-core)'s VLESS + REALITY + Vision
transport, designed to be hard to distinguish from ordinary TLS. A small
broker matches clients with healthy relays — it is a control plane only and
never carries user traffic. The design is similar in spirit to Tor's
[Snowflake](https://snowflake.torproject.org/).

## Get OpenRung

All downloads are free and always will be — no account required.

| Platform | Download |
| --- | --- |
| Android | [APK (latest release)](https://github.com/openrung/openrung-mobile-app/releases/latest/download/openrung-android.apk) |
| iOS | In beta — [request a TestFlight invite](https://openrung.org/#download) |
| macOS (Apple silicon) | [OpenRung-macos-arm64.zip](https://github.com/openrung/openrung/releases/latest/download/OpenRung-macos-arm64.zip) |
| Windows | [OpenRung-windows-amd64.zip](https://github.com/openrung/openrung/releases/latest/download/OpenRung-windows-amd64.zip) |
| Linux | [OpenRung-linux-x86_64.tar.gz](https://github.com/openrung/openrung/releases/latest/download/OpenRung-linux-x86_64.tar.gz) |

**On Telegram** — if GitHub or openrung.org are blocked where you are:
[**@openrung_bot**](https://t.me/openrung_bot) sends you the latest downloads
directly in chat (English · Русский · فارسی · 中文), and
[**@openrung_official**](https://t.me/openrung_official) posts updates and
mirror links.

## Projects

| Repository | What it is |
| --- | --- |
| [openrung](https://github.com/openrung/openrung) | The core network: broker, relay, relay hub, desktop clients, and deployment tooling (Go) |
| [openrung-mobile-app](https://github.com/openrung/openrung-mobile-app) | The OpenRung mobile app for iOS and Android — full-device VPN routing (React Native) |

## How you can help

- 🔁 **Run a relay.** A single CLI plus an Xray binary turns spare bandwidth
  into someone's route to the open internet — works even behind CGNAT. Start
  with the [core repository](https://github.com/openrung/openrung#quick-start),
  and read the
  [security and abuse notes](https://github.com/openrung/openrung/blob/main/docs/security-abuse.md)
  first: relays currently act as direct exits, much like a Tor exit node.
- 🧪 **Test from real networks.** Reports from censored networks are the most
  valuable contribution — [open an issue](https://github.com/openrung/openrung/issues)
  with what worked and what didn't.
- 🛠️ **Contribute code.** Both repositories accept contributions under
  GPL-3.0-or-later with a DCO sign-off. See each repository's
  `CONTRIBUTING.md`.
- ✉️ **Get in touch.** Questions, relay operators, testers:
  [admin@openrung.org](mailto:admin@openrung.org).

## Principles

- **Free for users, forever.** No accounts, no payments, no ads.
- **Privacy first.** The broker never proxies user traffic, relay lists are
  Ed25519-signed, and our [privacy policy](https://openrung.org/privacy/) is
  public.
- **Open source.** Everything we ship is GPL-3.0-or-later, built on excellent
  projects like [Xray-core](https://github.com/XTLS/Xray-core) and
  [sing-box](https://github.com/SagerNet/sing-box).
