# NilePantry Orders — Sprint 1: Network & API Landscape

> **Live Order-Status Page (GitHub Pages):** https://AhmedKhaledYaseen.github.io/nilepantry-orders/web/order-status/

This repository documents the planned network and API architecture for **NilePantry** (an online grocery delivery service operating 4 dark stores across Cairo and Giza) and delivers the accessible, mobile-first static order-status page for order `NP-MAA-29874`.

## Repository Structure

```text
nilepantry-orders/
├── README.md                                          # Project overview, folder guide, live link & how to run
├── .gitignore                                         # Ignored OS, editor, and temporary files
├── web/
│   └── order-status/
│       ├── index.html                                 # Semantic, WCAG-accessible static order-status page
│       └── styles.css                                 # Mobile-first responsive CSS3 (no frameworks, no JS)
├── postman/
│   └── nilepantry-api-exploration.postman_collection.json  # Postman v2.1 collection with 9 requests & tests
├── network/
│   ├── landscape-diagram.png                          # End-to-end NilePantry architecture diagram
│   ├── curl/                                          # nslookup & curl captures (01 through 07)
│   └── wireshark/                                     # Filtered Wireshark exports (HTTPS & plain HTTP)
└── docs/
    └── landscape_report.pdf                           # Sprint 1 network, API & accessibility report (<= 8 pages)
```

## How to View & Run Locally

1. **Order-Status Page**: Open `web/order-status/index.html` directly in any modern browser, or visit the GitHub Pages link above. No build step, backend, or JavaScript is required.
2. **Postman Collection**: Import `postman/nilepantry-api-exploration.postman_collection.json` into Postman and run it via **Collection Runner** (no edits needed — `baseUrl` is preconfigured to `https://jsonplaceholder.typicode.com`).
3. **Network Captures**: Inspect `network/curl/01`–`07` in any text editor, and open `network/wireshark/https-to-api.pcapng` and `network/wireshark/plain-http.pcapng` in Wireshark.
4. **Report & Diagram**: View `network/landscape-diagram.png` and `docs/landscape_report.pdf`.

## AI Assistance Disclosure

AI assistance was used during this sprint to review requirements, check WCAG colour-contrast calculations and semantic HTML/CSS accessibility best practices, verify REST method safety/idempotency definitions, and assist with diagram and report formatting. All live network captures (`nslookup`, `curl`, Wireshark), Postman Collection Runner runs (`27/27` passed), HTML5 validation checks (`html-validate` — 0 errors while `validator.w3.org` was globally offline), and Google Lighthouse audits (`100` Accessibility on GitHub Pages) were executed and verified directly against real outputs.
