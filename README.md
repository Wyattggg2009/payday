# Payday — Server Edition

A private shift and earnings tracker hosted on GitHub Pages, with shift history and settings synced through the existing The Pack Supabase project.

## Website

After GitHub Pages publishes the latest commit, open:

https://wyattggg2009.github.io/payday/

## Sign in

- Sign in to the computer dashboard with the same username and password used for The Pack.
- Pair Payday Flip once using a six-digit code generated on the signed-in computer. The code expires after five minutes and can only be used once.
- After pairing, the Flip keeps its device session and uses the computer approval gate for 30-day access windows.
- Payday does not offer public account registration and checks that the Pack account is active.
- Sign-out on Flip requires pairing again.

## Features

- Clock in, start/end unpaid breaks, and clock out.
- Live earnings shown to four decimal places.
- Persistent active shifts and cross-device sync.
- Daily and Monday-to-Sunday weekly totals.
- Earnings timeline with selectable 7-day and 30-day views.
- Detailed live dashboard with quick section navigation, pay-period calculator, and weekly overtime planner.
- Daily goal progress, paid-hours totals, and shift notes.
- Monthly budget planner: reserves Spotify Duo and ChatGPT Plus subscriptions, then allocates the remaining take-home amount across food, necessities, gaming, savings, and living/personal spending.
- Editable subscription prices, monthly take-home amount, and allocation sliders; budget settings sync with the signed-in account.
- Editable hourly rate, daily goal, usual weekly hours, and tax profile.
- Backdate an active clock-in or manually log completed shifts.
- Estimated take-home pay with federal, Ohio, Dayton, Social Security, and Medicare estimates.
- Searchable and date-filtered shift history with detailed shift notes and CSV export.
- Computer notifications and a 30-day Flip-device approval panel.
- Optional import of older browser-local Payday records; the local copy is retained.

## Data and privacy

Payday uses its own `payday_shifts` and `payday_settings` tables in The Pack's existing Supabase project. Monthly budget settings are stored with each user's private `payday_settings` row. Row Level Security is enabled and each signed-in user can access only rows whose `owner_id` matches their authenticated user ID. The app uses a publishable/anonymous key; no service-role key is included in this website.

Payday records are separate from The Pack messages, contacts, and other app tables. Only use the website with your own Pack account.

## Publish on GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to publish the latest commit, then open the website link above.

## Important

Take-home pay is an estimate, not a payroll calculation or tax filing result. It may not include every withholding, credit, local tax, benefit, or employer adjustment. Keep a separate official timesheet if required.
