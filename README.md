# Cricket Batting Pro

Green-themed, static web app for cricket/football live-score viewing, role-based accounts and demo-only coin management.

## Current app

- Static entry point: `index.html` (no build command; Vercel framework preset: Other).
- Existing Supabase project: `awtlytovpgoczexpajrp`.
- Email OTP login requires an existing Login ID + its registered Gmail. New user creation is disabled in the login flow.
- Roles: Main Admin → Master → Client.
- Main Admin can create Masters and issue demo coins to Masters without reducing the Admin balance.
- Masters can create their own Clients and transfer only their own available demo coins to those Clients.
- Clients cannot create accounts or transfer coins.
- Existing balances are preserved. New accounts start at 0 demo coins.
- All coin movements use the database RPC `cbp_transfer_demo_coins` and are recorded in `cbp_wallet_ledger`.
- Live cricket/football panels call the `sports-live` Supabase Edge Function. Real scores require server-side Sportmonks tokens.
- Registration requests are stored for Admin approve/reject review.
- Demo refund center stores demo-coin requests only; Main Admin can approve, reject, or mark a review complete. It never moves cash or promises cash refunds.

## Supabase configuration required for live operation

### Email OTP
In Supabase Authentication → Email Templates, the email template must include `{{ .Token }}` (not only `{{ .ConfirmationURL }}`) to send a numeric OTP. Confirm the production SMTP provider and Auth URL configuration. The application code cannot prove inbox delivery; test by sending a code to the registered Admin Gmail and verifying it in the app.

The `cbp-admin-auth` Edge Function includes an Admin ID + registered Gmail preflight action. The frontend then requests and verifies Supabase Email OTP. Master/Client preflight uses `cbp-account-manager`. Neither flow should create a new account during login.

### Live scores
Set these secrets in Supabase → Edge Functions → Secrets:
- `SPORTMONKS_CRICKET_TOKEN`
- `SPORTMONKS_FOOTBALL_TOKEN`

Tokens stay server-side. If either secret is absent or the provider plan does not include the sport, the live panel reports that live data is unavailable.

## Deploy to Vercel

Import `kumarbrothers30-hue/Cricket-Pro-Online` from GitHub.
- Framework preset: **Other**
- Root directory: repository root
- Build command: leave blank
- Output directory: repository root
- Install command: leave blank

A push to the connected GitHub branch triggers a deployment only if the Vercel project is connected to this repository. Check Vercel Deployments for a Ready production deployment and open its assigned domain.

## Safety
Demo coins are virtual, have no cash value, and cannot be deposited, withdrawn, exchanged, or used for real-money wagering. Do not place SMTP passwords, service-role keys, or Sportmonks tokens in this repository or browser code.
