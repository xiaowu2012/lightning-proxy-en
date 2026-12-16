# Lightning Proxy

<img src="assets/lightning-icon.png" alt="Lightning Proxy icon" width="96">

> **Your own private internet line in China.**
> A self-hosted VPN / proxy on a small cloud server that belongs to you. About **¥99/year** for the server (paid directly to the cloud provider) plus a **one-time 5 USDT** setup fee. Dedicated Korea / Japan node. Works on macOS, Windows and iPhone.

[![Server](https://img.shields.io/badge/Server-~%C2%A599%2Fyear-2ea44f)](#pricing)
[![Setup](https://img.shields.io/badge/Setup-one--time%205%20USDT-orange)](#pricing)
[![Dedicated](https://img.shields.io/badge/Server-1%20person%20only-blueviolet)](#why-not-a-shared-vpn)
[![Devices](https://img.shields.io/badge/Devices-macOS%20%7C%20Windows%20%7C%20iPhone-blue)](#supported-devices)
[![Telegram](https://img.shields.io/badge/Telegram-join%20group-26A5E4)](https://t.me/+UlNkqEvaX0gzYTQ1)

---

## What is this?

You buy a small cloud server in Seoul or Tokyo (about ¥99/year on a new-customer promo), and I set up the proxy for you once — server side plus ready-to-use clients for Mac, Windows and iPhone. The server sits in your own cloud account and only you use it: your own IP, your own bandwidth, your own keys.

| You get | Details |
|---|---|
| **Dedicated server** | Seoul (Korea) or Tokyo (Japan), 1 person only — never shared |
| **One-time setup** | Proxy installed and running (SSH SOCKS5 tunnel + WireGuard) |
| **Your own keys** | Keys and configs generated just for you, per device |
| **Ready-made clients** | macOS menu-bar app, Windows tray app, iPhone WireGuard (scan QR) |

---

## Why not a shared VPN?

Shared VPNs and "airport" subscriptions look cheap — until you actually need them:

- ❌ **Crowded at peak hours**: hundreds of people on one line → buffering videos, dropped calls
- ❌ **Monthly fees add up**: a year of subscription often costs more than a small server
- ❌ **Shared IPs get abused**: endless CAPTCHAs, blocked logins, risk-control flags
- ❌ **The provider can disappear overnight** with your balance and your nodes

With your own Lightning Proxy server:

- ✅ **Truly one person per server**: dedicated IP, dedicated bandwidth, dedicated keys
- ✅ **Around ¥99/year for the whole server** (30 Mbps plan — enough for 1080p video, browsing and remote work)
- ✅ **The server is in your name**: renew, change region or plan whenever you like
- ✅ **No middleman**: nobody else shares your line
- ✅ **Clean clients**: macOS / Windows / iPhone apps with no ads or bundles

---

## How it works

```
 Mac / Windows ── SSH SOCKS5 tunnel (TCP 22) ──┐
                                                ├──► Your server (Seoul / Tokyo) ──► Internet
 iPhone / iPad ── WireGuard (UDP 51820) ────────┘
```

- **Desktop (macOS / Windows)** — SSH dynamic forwarding: no extra software to install, and port 22 gets through networks that block almost everything else.
- **Mobile (iPhone / iPad)** — WireGuard, the modern, battery-friendly tunnel; scan a QR code to import the config.
- Both channels are end-to-end encrypted with modern cryptography. Your ISP only sees an encrypted SSH or WireGuard connection — not the sites you visit.
- The server is yours: you can switch regions, add nodes or revoke access at any time.

---

## Pricing

| Item | Price | Paid to |
|---|---|---|
| Cloud server | **~¥99 / year** (~US$14; new-customer promo, see provider page) | Cloud provider — you buy it in your own account |
| One-time proxy setup | **5 USDT** | Me, one time |
| Ongoing fees | **none** | — |

**Total: about ¥99/year + a one-time 5 USDT.** After setup, there are no further service fees.

> The ¥99 goes to the cloud provider for the server — not to me. The 5 USDT is a one-time setup fee for the whole installation.

---

## Get started in 3 steps

### 1. Buy your own server (~¥99/year)

Message us on Telegram and we'll send you the exact checklist: provider, region and plan. You order on the provider's website, so the server is registered in your own account.

### 2. One-time setup (5 USDT)

Once your server is ready, we handle the configuration:

- open the required firewall ports
- install and start the proxy (SSH SOCKS5 tunnel + WireGuard)
- generate keys and client configs that belong only to you
- prepare the macOS / Windows / iPhone clients for your devices

**One-time 5 USDT. No recurring setup or service fees.**

### 3. Turn it on and use it for a year

- **macOS** — install the client and use the lightning-bolt menu-bar icon: one click to connect, starts at login, supports multiple nodes.
- **Windows** — no-install tray app; double-click to run.
- **iPhone / iPad** — scan the QR code with the official WireGuard app.

---

## Supported devices

| Device | Support | How it works |
|---|---|---|
| macOS | ✅ Native menu-bar app | One-click toggle, auto-start at login, switchable nodes |
| Windows | ✅ Tray app | Double-click to run, no install needed |
| iPhone / iPad | ✅ Official WireGuard app | Scan QR to import config |
| Android | ⚠️ No packaged client yet | Import the config manually in WireGuard |

---

## FAQ

**How much will this cost me in total?**
About **¥99/year** for the cloud server (paid directly to the provider; promo price may vary) + a **one-time 5 USDT** setup fee. Nothing else.

**Is the ¥99 paid to you?**
No. You buy the server on the cloud provider's website, in your own account. I only charge the one-time 5 USDT setup fee.

**Is 5 USDT a one-time payment or monthly?**
One-time. There are no setup or service fees after installation.

**Why not just buy a shared VPN subscription?**
Shared VPNs get crowded at peak hours and are less stable, and the account belongs to someone else. With your own server + a one-time setup, the server is entirely yours and only you use it.

**Is 30 Mbps enough?**
30 Mbps is the plan's bandwidth cap, and the whole line is yours alone. It's enough for 1080p video, browsing, video calls and remote work. For 4K or heavy downloads, choose a higher-tier plan.

**I'm not technical. Can I do this?**
Yes. I send you a checklist for buying the server and walk you through the setup; most of it is copy-paste. After that, daily use is just one switch.

**What if I want to change server or region later?**
The client supports multiple node configs, so you can switch between Korea and Japan. A new server is set up the same way and added as a node.

**Is it safe? Does it expose my phone number?**
The desktop client uses an SSH tunnel and the phone uses WireGuard — both end-to-end encrypted. Your keys stay only on your devices and server. Contact is via Telegram only; no phone number needed.

**Who is this for?**
Travelers, exchange students, expats and business visitors in mainland China who need the websites and apps they rely on at home — Google, Gmail, Maps, YouTube, WhatsApp, Instagram, work tools — without depending on a shared VPN. It also works from other places; the server is in Korea / Japan.

**Is it legal?**
Use it responsibly and comply with the laws of where you are and where your server is. It is intended for personal, lawful internet access.

---

## Contact

Telegram group: **[Lightning Proxy](https://t.me/+UlNkqEvaX0gzYTQ1)**

<img src="assets/telegram-qr.png" alt="Telegram group Lightning Proxy QR code" width="320">

Scan the QR code or tap the link to join the Telegram group. Mention **GitHub** and tell us which country you're in and which devices you use — we'll send you the server checklist and setup steps.

中文版: [self-hosted-vpn-cn](https://github.com/xiaowu2012/self-hosted-vpn-cn)

**Keywords:** VPN for China · China VPN · VPN for foreigners in China · travel VPN · China travel internet · self-hosted VPN · personal VPN · dedicated server · proxy · Seoul · Tokyo · Korea · Japan · SOCKS5 · WireGuard · SSH tunnel · GFW · censorship · expat in China
