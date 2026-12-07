<p align="center"><img src="assets/banner.png" alt="Wellers: resell and earn on every renewal." width="100%"></p>

<p align="center"><a href="https://github.com/Winvestour/wellers/releases/latest"><b>Download for Windows or Linux</b></a> &nbsp;·&nbsp; <a href="https://play.google.com/store/apps/details?id=com.winvestour.reseller"><b>Google Play</b></a> &nbsp;·&nbsp; <a href="https://www.winvestour.com/wellers"><b>Open in the browser</b></a></p>

# Wellers

Wellers is Winvestour's reseller program. You sell Wommerce plans, Wocial, hosting and domains to your own customers and earn a commission on every sale and every renewal. Winvestour runs the infrastructure and support; you look after the customer relationship.

<img src="assets/how-it-works.png" alt="How Wellers works: 1. Apply; 2. AI review; 3. Set up payouts; 4. Add customers" width="100%">

## Inside Wellers

The application screen: join as a company or as an individual reseller, then follow four short steps.

<a href="https://www.winvestour.com/wellers"><img src="assets/join.webp" alt="Wellers application screen: join as a company or as an individual" width="100%"></a>

## What you get

- **Commission on every sale** and on each renewal after it.
- **Products to resell:** Wommerce plans, Wocial, hosting and domains, combined as each customer needs.
- **A restricted panel** where your customers manage their own services.
- **A reseller dashboard** with each customer's plan, renewal date and what they have earned you.
- **Payouts through Stripe**, straight to your bank account.
- **No stock, no upfront payment, no technical team.** Winvestour handles infrastructure, updates and support.

## Joining

Joining is free: no entry fee, no monthly dues and no minimum sales commitment. Commission is calculated automatically on every qualifying sale and renewal and paid to your Stripe payout account.

## Download

| Platform | How to get it |
|---|---|
| Windows 10/11 | `.exe` or `.msi` from the [latest release](https://github.com/Winvestour/wellers/releases/latest) |
| Linux | `.deb`, `.rpm` or `.AppImage` from the [latest release](https://github.com/Winvestour/wellers/releases/latest) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.winvestour.reseller), or the [direct APK](https://www.winvestour.com/downloads/Wellers.apk) for devices without Play Store |
| Any browser | [winvestour.com/wellers](https://www.winvestour.com/wellers), same account and data |

The Windows installer is not code-signed yet, so Windows may show an "unknown publisher" prompt. It is built in the open from this repository by GitHub Actions, so you can check exactly what you install.

## Questions

<details><summary><b>Do I need capital to start?</b></summary><br>
No. There is no entry fee and nothing to buy upfront. You earn as you sell.
</details>

<details><summary><b>Am I responsible for technical support?</b></summary><br>
No. Infrastructure, updates and technical support are handled by Winvestour.
</details>

<details><summary><b>How do I manage my customers?</b></summary><br>
From the reseller dashboard: add customers, change their plans and follow their renewals on one screen.
</details>

More answers on the [Wellers page](https://www.winvestour.com/wellers).

## About this repository

This is the native desktop app for Wellers: a small [Tauri v2](https://tauri.app) window, about 2 MB, that opens the live Wellers web app. Everything Wellers does (customer management, commissions and payouts) runs on the web and is the same on every platform. This repository only holds the native wrapper:

- a branded, frameless green title bar
- a single instance: opening it again focuses the open window
- window size and position remembered between launches
- no application logic, no telemetry, no bundled secrets

To build it yourself you need [Rust](https://rustup.rs), [Node.js](https://nodejs.org) 20+ and the [Tauri prerequisites](https://tauri.app/start/prerequisites/):

```bash
npm install
npm run tauri build
```

Installers land in `src-tauri/target/release/bundle/`. macOS builds are not planned.

## More from Winvestour

One Winvestour account works across all four apps.

<table><tr>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wommerce"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wommerce.png" width="48" alt=""><br><b>Wommerce</b></a><br><sub>Online store</sub></td>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/wocial"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-wocial.png" width="48" alt=""><br><b>Wocial</b></a><br><sub>Social media</sub></td>
<td align="center" valign="top" width="33%"><a href="https://github.com/Winvestour/winfluencers"><img src="https://github.com/Winvestour/.github/raw/main/profile/assets/icon-winfluencers.png" width="48" alt=""><br><b>Winfluencers</b></a><br><sub>Influencer program</sub></td>
</tr></table>

<p align="center"><sub>Made by <a href="https://www.winvestour.com">Winvestour LLC</a>. Keep buzzing.</sub><br><sub><a href="https://www.winvestour.com">Website</a> · <a href="https://www.winvestour.com/contact">Contact</a> · <a href="https://www.winvestour.com/privacy">Privacy</a> · <a href="https://www.winvestour.com/terms">Terms</a> · <a href="https://x.com/winvestour">X</a> · <a href="https://instagram.com/winvestour">Instagram</a> · <a href="https://www.tiktok.com/@winvestour">TikTok</a> · <a href="https://www.youtube.com/@Winvestour">YouTube</a></sub></p>

## Licence

MIT, see [LICENSE](LICENSE).
