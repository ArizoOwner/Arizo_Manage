<div align="center">

<a href="https://github.com/ArizoOwner/Arizo_Manage/releases/latest"><img src="docs/assets/readme/hero-en.webp" width="100%" alt="Arizo Manage"></a>

<a href="https://arizoteam.ir"><img src="docs/assets/arizo-team.svg" height="76" alt="A project by Arizo Team"></a>

[![Latest release](https://img.shields.io/github/v/release/ArizoOwner/Arizo_Manage?style=for-the-badge&labelColor=0b1222&color=34d399&label=release)](https://github.com/ArizoOwner/Arizo_Manage/releases/latest)
![platform: Android | iPhone](https://img.shields.io/badge/platform-Android%20%7C%20iPhone-34d399?style=for-the-badge&labelColor=0b1222)
![built with: React 19](https://img.shields.io/badge/built%20with-React%2019-34d399?style=for-the-badge&labelColor=0b1222&logo=react&logoColor=white)
[![license: source-available](https://img.shields.io/badge/license-source--available-34d399?style=for-the-badge&labelColor=0b1222)](LICENSE)

**English** · [فارسی](README.fa.md)

**A personal finance vault that never talks to a server.**

<a href="https://github.com/ArizoOwner/Arizo_Manage/releases/latest"><img src="docs/assets/readme/button-en.webp" height="56" alt="Get Arizo Manage"></a>

</div>

## About

Arizo Manage is a personal finance vault that never talks to a server. Every account, transaction, cheque, loan and invoice is encrypted on your phone. There is no sign-up, no cloud and no analytics. The app is built Persian-first (Jalali calendar, Rial and Toman, right-to-left) and also runs fully in English.

One codebase ships two ways: a signed **Android APK** and an **offline iPhone PWA** you add from Safari.

## See it in action

<div align="center">

| Lock | Dashboard | Ledger | New entry |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/screens/8-lock.png" width="190" alt="Lock screen"/> | <img src="docs/assets/screens/3-dashboard.png" width="190" alt="Dashboard"/> | <img src="docs/assets/screens/5-ledger.png" width="190" alt="Ledger"/> | <img src="docs/assets/screens/6-entry.png" width="190" alt="New entry with calculator keypad"/> |

| Analytics | Charts | Money flow | PIN setup |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/screens/analytics-top.png" width="190" alt="Analytics summary and health score"/> | <img src="docs/assets/screens/analytics-charts.png" width="190" alt="Cashflow and category charts"/> | <img src="docs/assets/screens/analytics-flow.png" width="190" alt="Sankey money flow"/> | <img src="docs/assets/screens/1-pin.png" width="190" alt="PIN setup"/> |

</div>

## Features

<img src="docs/assets/features.svg" alt="Features: encrypted vault, bank SMS engine, cheques and loans, analytics, invoices and print, .arizo backup, Jalali-first, zero network" width="100%"/>

<details>
<summary><b>Feature list</b></summary>

- **Accounts and ledger**: bank cards with Luhn and Sheba checks, transfers with fees, split transactions, tags, recurring rules, trash with undo, balance reconcile. All money is integer minor units, never floating point.
- **Bank SMS engine** (Android): reads bank SMS and notifications from apps you choose, parses 39 bank templates, learns new formats by tapping numbers, flags balance drift. Nothing posts without your review. iPhone users paste or use a Shortcut.
- **Cheques, loans, debts**: Sayad cheque status machine, exact installment schedules, people you owe or who owe you, local reminders at 09:00.
- **Analytics**: cashflow, category drill-down, Sankey money flow, spending heatmap, net worth over time, budgets with burn rate, savings goals, a financial health score, subscription detection and plain-language insights. All computed offline in a worker.
- **Invoices and printing**: official Persian invoices with VAT, total in words and QR, A4/A5 and 58/80 mm thermal printers (Bluetooth or LAN), statements, Excel and CSV export, CSV import.
- **Backup**: encrypted `.arizo` files that move between Android and iPhone, dry-run inspection, replace or smart merge, rolling local snapshots.

</details>

## Get started

| Platform | How |
|:---|:---|
| Android | Download the signed APK from the [latest release](https://github.com/ArizoOwner/Arizo_Manage/releases/latest) and install it (Android 13+ needs "Allow restricted settings" for SMS). |
| iPhone | Open [arizoowner.github.io/Arizo_Manage](https://arizoowner.github.io/Arizo_Manage/) in Safari, Share → Add to Home Screen. No App Store, no 7-day expiry. |

Step-by-step guide (Persian): [docs/distribution_fa.md](docs/distribution_fa.md).

## Security

<details>
<summary><b>Security in one screen</b></summary>

| Layer | What protects it |
| --- | --- |
| Keys | PIN → Argon2id (64 MiB, t=3) → key-encryption key that unwraps a random data key. Android keeps the data key in native memory only. |
| Records | AES-256-GCM per row, bound to its store and id (rows can't be swapped). Android stores everything in SQLCipher. |
| Device | `FLAG_SECURE`, Keystore/StrongBox biometrics, privacy curtain, auto-lock, lockout timers, optional wipe, duress PIN (web/iOS). |
| Network | Strict CSP with no remote origin, a WebView firewall that answers every outside request with 403, no Firebase or telemetry. |
| SMS | OTP and promo messages are dropped before anything is stored. SMS text never reaches a log, a notification or a URL. |
| Backups | `.arizo` file: random file key, wrapped by your passphrase (Argon2id) and an optional 24-word recovery key. Any bit flip fails before restore writes anything. |

Full threat model: [docs/security.md](docs/security.md).
</details>

## How it is built

<img src="docs/assets/architecture.svg" alt="Architecture: one React codebase, Android via Capacitor and Kotlin plugins, iPhone via offline PWA, shared .arizo backup" width="100%"/>

## Development

```bash
npm install
npm run dev        # Vite dev server
npm test           # 477 unit tests
npm run e2e        # 32 Playwright tests
npm run build      # production build into dist/
npx cap sync android && cd android && ./gradlew assembleRelease
```

Toolchain: Node 24, JDK 21, Android SDK. More in [docs/architecture.md](docs/architecture.md) and [docs/sms_engine.md](docs/sms_engine.md).

Built with React 19, strict TypeScript and Capacitor 7.

## Status

All planned phases are built and pass their tests. The native parts (SMS capture, SQLCipher, biometrics, printing) compile in debug and R8 release builds but **have not yet been run on a real phone, printer or iPhone**. Treat it as a preview until that is done.

## License

**Copyright © 2026 AmirHossein Tighi (Arizo). All rights reserved.**

This is **proprietary, source-available** software, not open source. You may read the code and run a build on your own devices for personal, non-commercial use. Copying, modifying, redistributing, publishing builds, commercial use, re-branding and using the code to train AI models are not allowed without written permission. "Arizo" and "Arizo Manage" are trademarks.

[LICENSE](LICENSE) (governing) · [LICENSE.fa.md](LICENSE.fa.md) (Persian) · [NOTICE](NOTICE) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · [SECURITY.md](SECURITY.md)

<div align="center">

<a href="https://arizoteam.ir"><img src="docs/assets/readme/footer.webp" width="100%" alt="Arizo Team"></a>

<sub>© 2026 AmirHossein Tighi (Arizo). All rights reserved.</sub>

</div>
