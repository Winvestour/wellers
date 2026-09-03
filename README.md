<div align="center">
  <img src="assets/icon.png" width="96" alt="">
</div>

# Wellers Desktop

The native desktop shell for [Wellers](https://www.winvestour.com/wellers) — Winvestour's reseller program app. Built with [Tauri v2](https://tauri.app): a small, native window (~2 MB) that opens the live Wellers web app.

**Download the latest release:** see the [Releases](https://github.com/Winvestour/wellers/releases) page for Windows and Linux builds.

<div align="center">

<a href="https://github.com/Winvestour/wellers/releases/latest"><img src="https://img.shields.io/github/v/release/Winvestour/wellers?style=for-the-badge&color=059669&label=latest" alt="Latest release"></a>
<a href="https://github.com/Winvestour/wellers/releases"><img src="https://img.shields.io/github/downloads/Winvestour/wellers/total?style=for-the-badge&color=059669" alt="Downloads"></a>
<img src="https://img.shields.io/badge/platforms-Windows_%C2%B7_Linux-059669?style=for-the-badge" alt="Windows · Linux">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-059669?style=for-the-badge" alt="MIT license"></a>

<a href="https://github.com/Winvestour/wellers/releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-.exe_%C2%B7_.msi-059669?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" height="36"></a>&nbsp;
<a href="https://github.com/Winvestour/wellers/releases/latest"><img src="https://img.shields.io/badge/Download_for_Linux-.deb_%C2%B7_.rpm_%C2%B7_.AppImage-059669?style=for-the-badge&logo=linux&logoColor=white" alt="Download for Linux" height="36"></a>&nbsp;
<a href="https://play.google.com/store/apps/details?id=com.winvestour.reseller"><img src="https://img.shields.io/badge/Google_Play-Android-414141?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play" height="36"></a>

<a href="https://www.winvestour.com/wellers"><b>Website</b></a> · <a href="https://www.winvestour.com/register"><b>Create a free account</b></a> · <a href="https://github.com/Winvestour"><b>All Winvestour apps</b></a>

<img src="assets/hero.webp" alt="" width="760">

<sub>Manage your client portfolio and earn on every sale and renewal as a reseller.</sub>

</div>


## What this is

This shell contains **no application logic** — it's a thin native window around `https://www.winvestour.com`. All of Wellers' actual functionality (customer management, commissions, payouts) lives on the web and is identical across platforms; this repo only ships the native wrapper (window chrome, tray behavior, auto-sizing) so Wellers installs and feels like a real desktop app.

- Branded title bar (frameless window, green, drag-to-move)
- Single-instance (opening a second time focuses the existing window)
- Window size/position remembered between launches
- No telemetry, no bundled secrets, no local data storage beyond what the browser session already does

## Highlights

| | | |
|---|---|---|
| 💰 **Commission on every sale and renewal** | 🛒 **E-commerce · domains** | 🔒 **A restricted panel for customers** |
| 🌍 **Fixed, global pricing** | 🔁 **Recurring income on renewals** | 🏦 **Direct bank payout (Stripe)** |

## How it works

1. **Apply** — Share your business details and sign the reseller agreement — it takes minutes.
2. **AI approval** — Your application is reviewed automatically by our AI — most are approved within seconds.
3. **Payout account** — Set up your Stripe payout account; commissions are transferred straight to your bank.
4. **Add customers** — Create accounts for your customers; they manage their services from a restricted panel.
5. **Earn commission** — Your commission is calculated automatically on every qualifying sale and renewal, and paid to you.

## Screenshots

<div align="center">
<img src="assets/phone-1.webp" alt="Wellers screenshot 1" width="190">&nbsp;
<img src="assets/phone-2.webp" alt="Wellers screenshot 2" width="190">&nbsp;
<img src="assets/phone-3.webp" alt="Wellers screenshot 3" width="190">&nbsp;
<img src="assets/phone-4.webp" alt="Wellers screenshot 4" width="190">
<br><br>
<a href="https://www.winvestour.com/wellers/screenshots">See all screenshots →</a>
</div>

## Building locally

Prerequisites: [Rust](https://rustup.rs) (stable, MSVC toolchain on Windows), [Node.js](https://nodejs.org) 20+, and platform build tools ([Tauri prerequisites](https://tauri.app/start/prerequisites/)).

```bash
npm install
npm run tauri build
```

Output installers land in `src-tauri/target/release/bundle/`.

## Supported platforms

| Platform | Format | Status |
|---|---|---|
| Windows 10/11 | `.exe` (NSIS), `.msi` | ✅ |
| Linux | `.deb`, `.rpm`, `.AppImage` | ✅ (built via CI) |
| macOS | — | Not planned |

## Frequently asked questions

<details><summary><b>How do I become a software reseller?</b></summary><br>
Apply to Wellers for free and you get your reseller dashboard. No stock to hold, no upfront payment and no technical team required — you can start selling to your own customers right away.
</details>

<details><summary><b>How much capital do I need to start?</b></summary><br>
None. Wellers reselling is free: no entry fee, no monthly dues and no minimum sales commitment. You start without investment and earn as you sell.
</details>

<details><summary><b>How much commission do I earn?</b></summary><br>
You take a share of every product you sell, and it is not a one-off: as long as your customer renews their subscription, you keep earning commission on each renewal.
</details>

<details><summary><b>Which products can I resell?</b></summary><br>
The whole Winvestour line: Wommerce e-commerce plans, Wocial social media automation, hosting and domain services. You can combine packages to match each customer's needs.
</details>

<details><summary><b>How do I manage my customers?</b></summary><br>
The reseller dashboard shows every customer's plan, renewal date and how much they have earned you. Adding customers, upgrading plans and tracking renewals all happen on the same screen.
</details>

<details><summary><b>Am I responsible for technical support?</b></summary><br>
No. Infrastructure, updates and technical support are handled by Winvestour. You focus on selling and on the customer relationship — never on servers or software maintenance.
</details>

More answers on the [Wellers website](https://www.winvestour.com/wellers) and the [Winvestour organization page](https://github.com/Winvestour).

## More from Winvestour

One free account gives you all Winvestour apps.

<table><tr>
<td align="center" width="25%"><a href="https://github.com/Winvestour/winvestour"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winvestour.png" width="48" alt=""><br><b>Winvestour</b></a><br><sub><a href="https://www.winvestour.com/winvestour">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/wommerce"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wommerce.png" width="48" alt=""><br><b>Wommerce</b></a><br><sub><a href="https://www.winvestour.com/wommerce">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/wocial"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wocial.png" width="48" alt=""><br><b>Wocial</b></a><br><sub><a href="https://www.winvestour.com/wocial">Website</a></sub></td>
<td align="center" width="25%"><a href="https://github.com/Winvestour/winfluencers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winfluencers.png" width="48" alt=""><br><b>Winfluencers</b></a><br><sub><a href="https://www.winvestour.com/winfluencers">Website</a></sub></td>
</tr></table>

<div align="center">

### Wellers is free. Start today.

Creating an account and using the app is free. You only pay for the paid services you actually use.

<a href="https://www.winvestour.com/register"><img src="https://img.shields.io/badge/Create_a_free_account-059669?style=for-the-badge" alt="Create a free account" height="36"></a>&nbsp;
<a href="https://github.com/Winvestour/wellers/releases/latest"><img src="https://img.shields.io/badge/Download-059669?style=for-the-badge&logo=github&logoColor=white" alt="Download" height="36"></a>

[Website](https://www.winvestour.com) · [About](https://www.winvestour.com/about) · [Blog](https://www.winvestour.com/blog) · [Contact](https://www.winvestour.com/contact) · [Privacy](https://www.winvestour.com/privacy) · [Terms](https://www.winvestour.com/terms)

[X](https://x.com/winvestour) · [Instagram](https://instagram.com/winvestour) · [LinkedIn](https://www.linkedin.com/in/winvestour-llc-940a6641b/) · [YouTube](https://www.youtube.com/@Winvestour) · [info@winvestour.com](mailto:info@winvestour.com)

</div>

## License

MIT — see [LICENSE](LICENSE).
