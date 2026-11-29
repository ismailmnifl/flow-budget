<div align="center">



!\[FlowBudget Icon](icon-512.png){width=96 height=96}



\# FlowBudget — Simple Expense Tracker



A minimalist, privacy-first \*\*Progressive Web App (PWA)\*\* for tracking your monthly salary, bills, fixed obligations, split expenses, and IOUs—stored \*\*100% locally\*\* on your device with zero backend or dependencies.



!\[Zero Dependencies](https://img.shields.io/badge/Dependencies-0-201E2D?style=flat-square)

!\[Offline PWA](https://img.shields.io/badge/Offline-Service%20Worker%20%2B%20LocalStorage-189B63?style=flat-square)

!\[Security](https://img.shields.io/badge/Lock-4--Digit%20PIN%20%2B%20Privacy%20Blur-E87151?style=flat-square)

!\[Themes](https://img.shields.io/badge/Theme-Light%20%26%20Dark-FECB02?style=flat-square)

!\[GitLab](https://img.shields.io/badge/Hosted%20on-GitLab-FC6D26?style=flat-square\&logo=gitlab\&logoColor=white)



\[Features](#features) · \[Screenshots](#screenshots) · \[Install as PWA](#install-as-an-app-pwa) · \[Project Structure](#project-structure) · \[Run Locally](#run-locally)



</div>



\---



\## Screenshots



| | | |

| :---: | :---: | :---: |

| !\[Screenshot 1](images/1.png) | !\[Screenshot 2](images/2.png) | !\[Screenshot 3](images/3.png) |



\---



\## Features



\- \*\*Private PIN Lock \& Privacy Mode\*\*:

&#x20; - First-time onboarding sets your name, starting money/salary, preferred currency (`DH`, `MAD`, `$`, `€`, `£`), and a personal \*\*4-digit PIN\*\* (hashed locally—no default PIN).

&#x20; - Auto-locks after 60 seconds in the background, plus a one-tap \*\*Lock\*\* button and an \*\*Eye toggle\*\* to blur sensitive balances in public.

\- \*\*Smart Monthly Budget Dashboard\*\*:

&#x20; - Real-time \*\*Left to Spend\*\* balance, unpaid bills remaining, allocation progress bar, and Next Month preview.

&#x20; - Track base salary plus \*\*Extra Income\*\* entries.

\- \*\*4 Organized Views\*\*:

&#x20; - \*\*This Month:\*\* Mark bills Paid / To Pay, filter \*\*Unpaid Only\*\*, edit items, defer to Next Month, or \*\*Split Across Months\*\* (quick 50/50 or custom split).

&#x20; - \*\*Next Month:\*\* Plan deferred or upcoming expenses; automatically rolls into \*\*This Month\*\* when starting a \*\*New Month\*\*.

&#x20; - \*\*Fixed Obligations:\*\* Save recurring monthly payments (rent, loans, subscriptions) with individual ON/OFF auto-deduct switches, optional auto-paid status, and one-tap \*\*Sync to This Month\*\*.

&#x20; - \*\*Owed to Me (IOUs):\*\* Track money others owe you and settle directly into Extra Income when paid back.

\- \*\*Built-in Brand, Bank \& Photo Icons\*\*:

&#x20; - Automatic smart icon detection plus a built-in picker for \*\*Moroccan banks \& credit\*\* (BCP/Chaabi, CIH, Attijariwafa, BOA, Al Barid Bank, Eqdom, Wafasalaf, Al Amana, etc.), \*\*payment/telecom/utility services\*\* (Cash Plus, Wafacash, Maroc Telecom, Orange, Inwi, Jawaz, Lydec, ONEE, PayPal, Wise, Revolut), \*\*subscriptions\*\*, \*\*live logo search\*\*, \*\*category SVGs\*\*, and \*\*compressed photo uploads\*\*.

\- \*\*Instant Search \& Sorting\*\*: Filter live across titles, tags, notes, dates, and amounts, and sort by Newest, Highest/Lowest Amount, A–Z, or Unpaid First.

\- \*\*Light \& Dark Mode\*\*: Warm cream light theme and deep charcoal dark theme synced with `meta\[name="theme-color"]`.

\- \*\*Portable Backup \& Restore\*\*: Export or restore all your data anytime using a single Base64 backup code.



\---



\## Install as an App (PWA)



\### iPhone / iPad (Safari)

1\. Open the hosted URL in \*\*Safari\*\*.

2\. Tap \*\*Share\*\* (`□↑`) → \*\*Add to Home Screen\*\*.



\### Android / Desktop (Chrome, Edge)

1\. Open the hosted URL in \*\*Chrome\*\* or \*\*Edge\*\*.

2\. Tap \*\*Install App\*\* (or \*\*Add to Home Screen\*\*).



\---



\## Project Structure



```text

flow-budget/

├── images/                # App screenshots

│   ├── 1.png

│   ├── 2.png

│   └── 3.png

├── index.html             # Complete single-file PWA UI, styles \& app logic

├── sw.js                  # Service Worker (network-first with offline cache fallback)

├── manifest.json          # Web App Manifest (standalone mode \& icons)

├── apple-touch-icon.png   # iOS Home Screen icon (180x180)

├── icon-512.png           # PWA \& Android maskable icon (512x512)

└── README.md

```



\---



\## Run Locally



No build tools or `npm install` needed—serve the folder with any static HTTP server (required for Service Worker registration):



```bash

\# Python

python3 -m http.server 8080



\# or Node.js

npx serve .

```



Then open \*\*`http://localhost:8080`\*\* in your browser.



\---



\## License



This project is open source and available under the MIT License.



