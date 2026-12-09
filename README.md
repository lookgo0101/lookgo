<div align="center">

# LookGo

**Know the moment a USDT receiving address is swapped.**

Clipboard-hijacking & address-poisoning protection for company Windows PCs — TRC20 / ERC20 address monitoring, lookalike & swap detection, screenshots, and real-time Telegram alerts.

[Website](https://lookgo.org/en/) · [Pricing](https://lookgo.org/en/pricing/) · [Contact on Telegram](https://t.me/bylookgo) · [中文](README.zh-CN.md)

![LookGo](images/banner.png)

</div>

> This repository is a product showcase (screenshots and introduction). LookGo is a commercial product, available as SaaS or private deployment. See [lookgo.org](https://lookgo.org/en/).

## Why

Most USDT payment losses at OTC desks, exchanges and payment teams don't come from hacks — they happen on an ordinary office PC:

- **Clipboard hijacking malware** — an employee copies the right receiving address, but a different one gets pasted. The malware swaps it between copy and paste.
- **Address poisoning / lookalike "vanity" addresses** — someone generates an address that starts and ends exactly like yours. People only check the first and last few characters.
- **Insiders swapping addresses** — the address sent to a customer is replaced, and afterwards there are no screenshots or records of what happened.

LookGo runs on your company's Windows PCs, picks up receiving addresses in the clipboard and in screenshots, and alerts your admins the moment something is wrong — with the screenshots and records from that moment.

## Features

| | |
|---|---|
| **Clipboard address detection** | TRC20 (TRON) and ERC20 (Ethereum-format) addresses are extracted whenever the clipboard changes and checked against your whitelist. Only the detected address is sent, never the full clipboard. |
| **Lookalike & swap detection** | An address that matches the start and end of one of yours, or one that replaces your address seconds after it was copied, is rated **Critical**. The process that wrote to the clipboard is recorded. |
| **Screenshots & QR codes** | The window is captured when an address is copied (and again 5 s later); chat windows and the full screen on a schedule. QR codes are decoded on the server, with OCR as a fallback. |
| **Real-time alerts** | Telegram (with the screenshot attached) and Lark / Feishu groups. |
| **Records & employee timeline** | Clipboard records, screenshots and device status in one timeline. Jump from an alert to the 10 minutes around it. |
| **Whitelist protection** | Every whitelist change needs a fresh 2FA code, is announced on all alert channels, and takes effect after a 2-hour cooling-off period by default. |
| **Endpoint-offline alerts** | If the agent is killed or a PC stays offline past your threshold, you get an alert. Normal shutdown and sleep don't trigger it. |
| **Silent, tamper-resistant agent** | Runs as a Windows service, starts at boot, relaunches if killed. Bulk install via silent installer. |

## Screenshots

**Alert center**
![Alert center](images/alerts.webp)

**Alert detail — "clipboard address swapped", with the screenshots from that moment**
![Alert detail](images/alert-detail.webp)

**Overview**
![Overview](images/overview.webp)

**Clipboard records**
![Clipboard records](images/clipboard.webp)

**Screenshot records**
![Screenshot records](images/screenshots.webp)

**Employee timeline**
![Employee timeline](images/timeline.webp)

**Whitelist**
![Whitelist](images/whitelist.webp)

**Devices**
![Devices](images/devices.webp)

## Security & privacy

- Only detected addresses leave the PC — never the full clipboard.
- Strict per-customer data isolation; the platform can't see your data unless your admin grants time-limited, read-only support access (audited).
- Two-factor authentication for every account; sign-ins, exports and configuration changes are audited.
- Disclosed employee monitoring for company-owned PCs — not covert software.

## Pricing

| | |
|---|---|
| SaaS, monthly | **25 USDT** / device / month, 10-device minimum |
| SaaS, annual | **20 USDT** / device / month (240 USDT / device / year), 10-device minimum |
| Private deployment | **10,000 USDT** one-time, full source code, unlimited devices |

Details: [lookgo.org/en/pricing](https://lookgo.org/en/pricing/)

## Requirements

- Windows 10 / 11 PCs (employees should use standard, non-admin accounts)
- TRC20 and ERC20 addresses
- Admin console in Chinese for now

## Get started

- Website: **https://lookgo.org**
- Telegram: **[@bylookgo](https://t.me/bylookgo)**

---

<sub>Keywords: clipboard hijacking, clipboard hijacker detection, address poisoning, USDT address protection, TRC20, ERC20, TRON, crypto payment security, OTC desk security, crypto clipper malware, employee endpoint monitoring.</sub>
