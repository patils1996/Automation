# BPCL Belgaum Territory Automation Daily Monitoring Dashboard

An elegant, fully responsive, and dynamic dashboard built for daily monitoring, tracking, and comparing the online uptime status of retail outlet technologies (Automation, ATG, EVCS, PINELAB/IOT). 

This application operates entirely in the browser (static frontend) and utilizes local **IndexedDB** for secure and persistent data logs. No backend server is required, making it 100% compatible with static hosting environments such as **GitHub Pages**.

## 🚀 Key Features

* **Neumorphic Interface**: Beautiful, responsive, soft-shadow neumorphic UI tailored for both **Laptops & Mobile screens**.
* **Yesterday vs Today Status Comparison**: A dedicated *Monitoring* tab comparing daily 10 PM status runs against today's active data to instantly spot drops (`Drop 🔴 ⬇️`) and upgrades (`Improvement 🟢 ⬆️`).
* **Dynamic Header Filters**: Instant filter dropdowns in both the *Day Monitoring* and *Monitoring* tables.
* **Role-Based Access Control (RBAC)**: Secure scoping for Admins, Territory Managers, Engineering Officers, Sales Officers, and Vendors (passwords and logs stored locally).
* **Tactile KPI Modals**: Clickable raised KPI buttons displaying detailed lists with custom CSV exporting.

### Daily workflow

Changes to Responsibility/Remarks are automatically synchronized to the shared sheet. The **Save Daily Data to Drive** button creates/replaces the day's CSV snapshot in the shared Google Drive folder. The frontend also auto-syncs current Day Monitoring rows every 10 minutes, and the Apps Script runs an automatic nightly Drive backup around 11:55 PM.

> Important: the existing local login is a frontend-only login. It is not suitable as a security boundary for sensitive data. The Apps Script API key is also a shared application credential, not a user identity system.


### Fully automatic daily backup

For India time, set the Apps Script project timezone to **Asia/Kolkata (GMT+05:30)** before/after running setup.

The GitHub Pages dashboard automatically pushes the current offline/partially-online Day Monitoring rows to the shared backend every 10 minutes and immediately after a fresh live-data sync. Dependency/Responsibility and Complaint Remarks continue to sync whenever changed.

## 📊 Comparison menu (3-Day EOD Root-Cause Engine, v4)

* **Real data only.** Each day's EOD comes from (in priority order): a 10:00 PM capture → the Google Sheet sync / upload closest to 10:00 PM that day → the currently loaded data (today only, marked *Live / provisional*). No synthetic history is generated.
* **Data coverage strip** shows the last 14 days and the source of each. Click a day to compare it with the two days before it.
* **Status basis**: *Column V* (RO's Online) or *MPD/ATG* telemetry. A warning appears when Column V contradicts telemetry (e.g. all ROs "Offline" while MPDs/tanks are online).
* **Classification**: Equipment Issue (down days coincide with MPD/ATG faults) · Possible Dealer Issue (down 2+ days with healthy telemetry) · Requires Verification (single-day drop, or Online with a fault) · Normal.
* **Hotspots** by Sales Area / EO / SO / Vendor, trend column, sortable headers, Excel export (Summary, Outlet Comparison, Hotspots).
* **Import past day** adds an old MIS file to history for a chosen date without touching live data.
* Auto-capture runs at 10:00 PM while the dashboard is open (it syncs the sheet first). Snapshots are stored in IndexedDB.

## 💬 WhatsApp dealer alerts (Monitoring menu)

Status drops vs yesterday ~10 PM trigger WhatsApp alerts to the dealer: Offline → check internet connection; MPD down → Turn ON all MPDs; ATG down → restart ATG; every alert → raise a complaint if a technical fault persists. Sending is automatic through the Apps Script backend (WhatsApp Cloud API)

## 🎨 UI refresh (Nov 2026)

The interface was refreshed without changing any data logic:

## 📑 Day End MIS Exporter (REPORTS → Day End MIS Exporter)

Builds the day-end automation MIS from stored snapshots. Every upload / Sheet sync is saved in the browser database; the **last snapshot of each date is that day's Day End**.

* **Pick:** report date (or live data), snapshot, comparison day (defaults to the previous Day End), status basis (equipment count or Column V) and Sales Area / TE / Vendor filters.
* **Preview:** KPI cards with day-on-day deltas, plus Sales Area / TE / SO / Vendor tables and Offline, Partial and Changes lists. On phones the RO lists turn into cards.
* **Export Excel MIS:** up to 9 sheets: MIS Summary, Sales Area, TE Wise, SO Wise, Vendor Wise, Offline ROs (with consecutive offline days), Partial ROs, Day-on-Day Changes and RO Wise Detail. Includes responsibility/remarks, % formats and filters.
* **Share Excel** (phones/tablets), **WhatsApp Summary** (copy or open WhatsApp) and **Print / PDF** (A4 landscape).

## 📤 Share (every page)

* **Share button** (bottom-right, on every page) opens the BPCL share sheet with a preview of the page. You can:
  * send a **WhatsApp** text summary (the text can be edited first),
  * share the page as an **Image** or an A4 **PDF** through the phone's share menu (WhatsApp, Gmail, Teams…),
  * or **download** the image or PDF, or copy the text.
* Images include a BPCL-branded header and footer, and capture full tables, not just the visible part.
* The Dashboard KPI pop-ups (Partially Online, Offline, MPD, Tank…) now have **CSV · Image · Share** buttons.

## ☑️ Multi-select filters (all pages)

Every filter dropdown that starts with "All …" now accepts several choices at once, for example Fully Online + Offline, or two sales areas:
- RO Explorer, Day Monitoring, Monitoring, 3-Day Comparison, MIS Dashboard, Outlets Status, RO-Wise Tank Stock and Day End MIS.
- The Dashboard filter pills (Sales Areas, TE, Vendors, Uptime Status) work the same way: tap a pill to add it, tap it again to remove it.
# BPCL Belgaum Territory Automation Monitoring Dashboard

Official monitoring portal for retail outlet automation uptime, RO-wise tank stock tracking, and day-end MIS reporting (`https://patils1996.github.io/Automation/`).

## Proprietary Software Notice

**Copyright (c) 2026 the copyright owner(s) of this project. All rights reserved.**

This repository contains proprietary software visible for reference only under [LICENSE](LICENSE). No permission is granted to copy, fork for redistribution, modify, publish, host, mirror, sublicense, sell, or create derivative works from any part of this work without prior written permission. Operational data, API endpoints, and BPCL marks remain the property of their respective owners.

Bundled third-party open-source libraries remain under their respective licences; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
