cd "C:\Users\ismai\OneDrive\Bureau\dev\flow-budget"

@'
<div align="center">

<img src="icon-512.png" alt="FlowBudget Logo" width="72" height="72" />

<h1>FlowBudget — Simple Expense Tracker</h1>

<p>
  A minimalist, privacy-first <strong>Progressive Web App (PWA)</strong> for tracking your monthly salary, bills, fixed obligations, split expenses, and IOUs—stored <strong>100% locally</strong> on your device with zero backend or build dependencies.
</p>

<p>
  <a href="index.html"><img src="https://img.shields.io/badge/Dependencies-0-201E2D?style=flat-square" alt="Zero Dependencies" /></a>
  <a href="sw.js"><img src="https://img.shields.io/badge/PWA-Offline%20Ready-189B63?style=flat-square" alt="Offline PWA" /></a>
  <a href="#features"><img src="https://img.shields.io/badge/Security-4--Digit%20PIN%20%2B%20Blur-E87151?style=flat-square" alt="PIN & Privacy" /></a>
  <a href="#features"><img src="https://img.shields.io/badge/Theme-Light%20%26%20Dark-FECB02?style=flat-square" alt="Light & Dark" /></a>
  <a href="#"><img src="https://img.shields.io/badge/Hosted%20on-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Hosted on Cloudflare" /></a>
</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#install-as-an-app-pwa">Install as PWA</a> ·
  <a href="#project-structure">Project Structure</a> ·
  <a href="#run-locally">Run Locally</a> ·
  <a href="#contributing">Contributing</a>
</p>

</div>

---

## Screenshots

| Dashboard & Privacy | Expenses & Fixed Bills | Themes & Customization |
| :---: | :---: | :---: |
| <img src="images/1.png" alt="Dashboard & Privacy" width="220" /> | <img src="images/2.png" alt="Expenses & Fixed Bills" width="220" /> | <img src="images/3.png" alt="Themes & Customization" width="220" /> |

---

## Features

- **Private PIN Lock & Privacy Blur**
  - First-time onboarding sets your name, starting salary/balance, preferred currency (`DH`, `MAD`, `$`, `€`, `£`), and a personal **4-digit PIN** (hashed locally—no default PIN).
  - Auto-locks after 60 seconds in the background, plus a one-tap **Lock** button and an **Eye toggle** to blur sensitive balances in public.
- **Smart Monthly Budget Dashboard**
  - Live **Left to Spend** balance, unpaid bills remaining, allocation progress bar, and **Next Month** preview.
  - Track base salary plus **Extra Income** entries.
- **4 Organized Views**
  - **This Month:** Mark bills Paid / To Pay, filter **Unpaid Only**, edit items, defer to Next Month, or **Split Across Months** (quick 50/50 or custom split).
  - **Next Month:** Plan deferred or upcoming expenses; automatically rolls into **This Month** when starting a **New Month**.
  - **Fixed Obligations:** Save recurring monthly payments (rent, loans, subscriptions) with individual ON/OFF auto-deduct switches, optional auto-paid status, and one-tap **Sync to This Month**.
  - **Owed to Me (IOUs):** Track money others owe you and settle directly into Extra Income when paid back.
- **Built-in Bank, Brand & Photo Icons**
  - Smart auto-detection plus a built-in picker for **Moroccan banks & credit** (Chaabi/BCP, CIH, Attijariwafa, BOA, Al Barid Bank, Eqdom, Wafasalaf, Al Amana, etc.), **payment/telecom/utility services** (Cash Plus, Wafacash, Maroc Telecom, Orange, Inwi, Jawaz, Lydec, ONEE, PayPal, Wise, Revolut), **subscriptions**, **live logo search**, **category SVGs**, and **compressed photo uploads**.
- **Instant Search & Sorting**
  - Filter live across titles, tags, notes, dates, and amounts, and sort by Newest, Highest/Lowest Amount, A–Z, or Unpaid First.
- **Light & Dark Mode**
  - Warm cream light theme and deep charcoal dark theme synced with `meta[name="theme-color"]`.
- **Portable Backup & Restore**
  - Export or restore all your data anytime using a single Base64 backup code.

---

## Install as an App (PWA)

### iPhone / iPad (Safari)
1. Open the hosted URL in **Safari**.
2. Tap **Share** (`□↑`) → **Add to Home Screen**.

### Android / Desktop (Chrome, Edge)
1. Open the app URL in **Chrome** or **Edge**.
2. Tap **Install App** (or **Add to Home Screen**).

---

## Project Structure

```text
flow-budget/
├── images/                # App screenshots
│   ├── 1.png
│   ├── 2.png
│   └── 3.png
├── index.html             # Complete single-file PWA UI, styles & app logic
├── sw.js                  # Service Worker (network-first with offline cache fallback)
├── manifest.json          # Web App Manifest (standalone mode & icons)
├── apple-touch-icon.png   # iOS Home Screen icon (180x180)
├── icon-512.png           # PWA & Android maskable icon (512x512)
└── README.md              # Project documentation