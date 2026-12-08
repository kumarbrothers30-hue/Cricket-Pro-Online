# Cricket Pro

Green-themed sports community website. This repository is a static HTML site; no build step or package installation is required.

## Deploy on Vercel
1. Select the existing GitHub repository: `kumarbrothers30-hue/Cricket-Pro-Online`.
2. Framework preset: **Other**.
3. Root directory: repository root.
4. Build command: leave blank.
5. Output directory: leave blank (repository root).
6. Deploy.

## Connected features
- Cricket and football pages include live-score panels wired to a Supabase Edge Function proxy for Sportmonks; actual scores remain disabled until the private Sportmonks API token is configured.
- Match and tournament interest requests saved to Supabase.
- Only the last four digits of a submitted mobile number are stored for an interest request.
- Phone OTP sign-in flow using Supabase Auth.
- Member profile upsert after successful OTP verification.
- Admin dashboard entry is checked with the server-side `is_cricket_pro_admin()` function; authorized admins can view recent interest requests and registration records.
- Weekly, monthly, and all-time leaderboard views read quiz rankings from the Supabase RPC.
- Virtual demo wallet is stored in Supabase with row-level security and a daily 100-coin claim limit; coins have no cash value.

## Still requires configuration or implementation
- SMS OTP delivery: configure the Supabase Auth SMS Hook and the `SEND_SMS_HOOK_SECRET`, `MSG91_AUTH_KEY`, and `MSG91_TEMPLATE_ID` Edge Function secrets privately in Supabase. Never put these secrets in frontend code or GitHub.
- Live cricket/football scores: add the Sportmonks API token as the `SPORTMONKS_CRICKET_TOKEN` and `SPORTMONKS_FOOTBALL_TOKEN` Edge Function secrets (the same token can be used for both if the subscription covers both APIs).
- Real tournament operations, payment processing for lawful non-wagering services, and additional production admin workflows.
- The wallet is virtual/demo only. No real-money betting, deposits, or withdrawals are enabled.
- End-to-end testing still requires the private provider credentials, a real SMS OTP, and a signed-in browser session. The final Vercel deployment is performed by the site owner.

## Static hosting
The site entry point is `index.html`. Vercel can serve it directly as a static site; no `package.json`, framework build, or custom `vercel.json` is required for this layout.
