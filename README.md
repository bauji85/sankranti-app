# SANKRANTI — Happiness Algorithm Task Bot

Private task manager & calendar bridge mapped to the Five Pillars OS.

## 1. The Five Pillars (Color = Room)
| Prefix | Pillar | Room | Color |
| :---: | :--- | :--- | :--- |
| `S` | **SAKSHI** | The Living Room | 🟢 Green (`#2ED553`) |
| `A` | **ARTHA** | Nomadic Vault Desk | 🔴 Red (`#EF5350`) |
| `T` | **TREASURY** | The Boardroom | 🔵 Blue (`#4B9BFF`) |
| `C` | **CONSULTING** | Kitchen Lab & Studio | 🟣 Purple (`#A87FFB`) |
| `Y` | **YATRA** | Garage & Open Road | 🩵 Teal (`#2DD4BF`) |

## 2. Telegram Quick-Capture Syntax
Format: `Pillar - Task - Date` *(spaces & capitalization optional)*

- **Standard Task (Task Only):** `S-Go for haircut-02 Jan`
- **Priority / Starred (`!`):** `T!-File GST return-31 Dec`
- **Sync to Apple Calendar (`@`):** `C@-Zoom with client 10 AM-29 Dec` *(adding a time like `10 AM` creates a 1-hour timed slot; no time = all-day event)*
- **Star + Calendar (`!@`):** `A!@-Review margin 9:30 AM-fri`
- **Add Notes or Links:** Put notes/URLs on Line 2 of your Telegram message
- **Missing Pillar or Date:** Just send `Call dentist-tomorrow` or forward any chat message → 1-tap buttons appear

## 3. Date Shortcuts
`today`, `tomorrow`, `mon`–`sun`, `next fri`, `+3d`, `+1w`, `+1m`, `eom` (end of month), `02 Jan`, `02/01`, `02-01-2027`

## 4. Mini App & Bot Controls
- **Checkbox:** 1-tap instant strikethrough (syncs to Google Sheet & puts `✅` on Calendar events)
- **Tap any row:** Open drawer for Notes/Links, `📅 +Cal / Remove Cal`, `⭐ Star`, `+1d`, `+1w`, `✏️ Edit`, `🗑️ Delete`
- **Top Bar:** `?` In-app Guide · `🔒` Lock now · `↻` Refresh · `+ Add`
- **Bottom-Right:** `↑ Top` quick scroll back to top
- **Bot Commands:** `/today` · `/week` · `/pin` (live updating weekly summary) · `/help`
- **Gmail Sync:** Label any email `ToBot` (or forward from another email to `yourname+tobot@gmail.com`) → asks in Telegram to Add to Calendar or keep as Task Only, with 24h default due date and custom date buttons.
