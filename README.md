# Payday — Server Edition

A private shift and earnings tracker hosted on GitHub Pages, with shift history and settings synced through the existing The Pack Supabase project.

## Website

After GitHub Pages publishes the latest commit, open:

https://wyattggg2009.github.io/payday/

## Sign in

- Sign in with the same username and password used for The Pack.
- Payday does not offer public account registration.
- The app checks that the Pack account is active.
- Sign-out ends the local Payday session.

## Features

- Clock in, start/end unpaid breaks, and clock out.
- Live earnings shown to four decimal places.
- Persistent active shifts and cross-device sync.
- Daily and Monday-to-Sunday weekly totals.
- Editable hourly rate, daily goal, usual weekly hours, and tax profile.
- Backdate an active clock-in or manually log completed shifts.
- Estimated take-home pay with federal, Ohio, Dayton, Social Security, and Medicare estimates.
- Recent shift history and CSV export.
- Optional import of older browser-local Payday records; the local copy is retained.

## Data and privacy

Payday uses its own `payday_shifts` and `payday_settings` tables in The Pack's existing Supabase project. Row Level Security is enabled and each signed-in user can access only rows whose `owner_id` matches their authenticated user ID. The app uses a publishable/anonymous key; no service-role key is included in this website.

Payday records are separate from The Pack messages, contacts, and other app tables. Only use the website with your own Pack account.

## Publish on GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to publish the latest commit, then open the website link above.

## Important

Take-home pay is an estimate, not a payroll calculation or tax filing result. It may not include every withholding, credit, local tax, benefit, or employer adjustment. Keep a separate official timesheet if required.
