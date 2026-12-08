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
- Team/player registration form saves event, team, captain, contact, city, player count and optional date to the registration table; access is restricted by RLS.
- Phone OTP sign-in flow using Supabase Auth.
- Member profile upsert after successful OTP verification.
- Admin dashboard entry is checked with the server-side `is_cricket_pro_admin()` function; authorized admins can view recent interest requests and registration records.
- Weekly, monthly, and all-time leaderboard views read quiz rankings from the Supabase RPC.
- Virtual demo wallet is stored in Supabase with row-level security and a daily 100-coin claim limit; coins have no cash value.

## Private provider configuration (required before live tests)

### MSG91 SMS OTP
1. In Supabase Dashboard, open **Edge Functions → Secrets** and add:
   - `SEND_SMS_HOOK_SECRET` (the signing secret from the Supabase Send SMS Auth Hook)
   - `MSG91_AUTH_KEY` (from your MSG91 account)
   - `MSG91_TEMPLATE_ID` (the approved MSG91 OTP template ID)
2. Open **Authentication → Hooks** and add/enable the **Send SMS** HTTP hook:
   - Endpoint URL: `https://awtlytovpgoczexpajrp.supabase.co/functions/v1/send-sms`
   - Signing secret: use the same value stored as `SEND_SMS_HOOK_SECRET`.
3. In **Authentication → Sign In / Providers → Phone**, enable phone sign-in and ensure OTP verification is required (do not enable automatic phone confirmation).
4. Confirm the MSG91 template is approved and supports the OTP variable expected by your account.
5. Request an OTP from the website and verify it on a real mobile number.

Never put any provider secret in frontend code, GitHub, screenshots, or chat.

### Sportmonks live scores
Add these under **Edge Functions → Secrets**:
- `SPORTMONKS_CRICKET_TOKEN`
- `SPORTMONKS_FOOTBALL_TOKEN`

The same Sportmonks token may be used for both if the account subscription permits both APIs. Tokens remain server-side in the `sports-live` Edge Function.

After setting secrets, open the Cricket and Football pages and press **Refresh** to verify the live-score responses.
- Real tournament operations, payment processing for lawful non-wagering services, and additional production admin workflows.
- The wallet is virtual/demo only. No real-money betting, deposits, or withdrawals are enabled.
- Enable Supabase Auth leaked-password protection in the Auth security settings as a production hardening step.
- End-to-end testing still requires the private provider credentials, a real SMS OTP, and a signed-in browser session. The final Vercel deployment is performed by the site owner.

## Static hosting
The site entry point is `index.html`. Vercel can serve it directly as a static site; no `package.json`, framework build, or custom `vercel.json` is required for this layout.
