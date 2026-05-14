# NU-Smile Lab Tracker

UI preview for the **dental lab case tracking** desktop app being built for NU-Smile Family Dentistry.

## Live Preview

Open [`index.html`](./index.html) in any browser, or visit the Vercel deployment URL.

The preview includes three interactive screens (use the tabs in the top bar to switch):
1. **Dashboard** — main case list with KPI cards, alert banner, filters, color-coded rows
2. **New Case** — add/edit case dialog with auto carrier detection (FedEx / UPS)
3. **Settings** — database location, daily backup config, encrypted USB + OneDrive backups, restore + CSV export

## What Will Be Delivered

A native Windows desktop application (single `.exe` installer) that:
- Stores all data in a local SQLite database on the front-desk PC
- Lets other office PCs view and edit cases over the local network
- Automatically backs up daily to a chosen folder (USB / OneDrive / Google Drive)
- Manual backup, restore, and CSV/Excel export — one click each
- Auto-reminders for overdue cases (>14 days at lab) and returned cases without an appointment
- Clickable tracking numbers (FedEx + UPS auto-detected)
- Print preview with practice logo
- No subscriptions, no monthly fees, no internet required for daily use

## Status

UI preview stage — awaiting client feedback before development begins.
