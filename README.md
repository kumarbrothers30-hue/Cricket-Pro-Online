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
- Cricket and football pages include live-score panels wired to a Supabase Edge Function proxy for Sportmonks. Provider tokens must be configured before real scores are available.
- Match and tournament interest requests are saved to Supabase.
- Team/player registration form saves event, team, captain, contact, city, player count and optional date to the registration table; public users can submit but cannot read private records.
- Phone OTP sign-in flow using Supabase Auth.
- Member profile upsert after successful OTP verification.
- Admin dashboard access is checked server-side with `is_cricket_pro_admin()`; authorized admins can view recent interest requests and registration records and update their statuses.
- Daily Cricket Basics quiz submits answers to a server-side Supabase RPC; the database enforces one attempt per UTC day and awards non-cash demo points. A perfect score is marked certificate-eligible in the UI.
- Weekly, monthly, and all-time leaderboard views read quiz rankings from the Supabase RPC.
- Virtual demo wallet is stored in Supabase with row-level security and a daily 100-coin claim limit; coins have no cash value.
- Demo wallet and quiz submissions are authenticated-only; anonymous users cannot execute their RPCs.

## Private provider configuration (required before live tests)

### MSG91 SMS OTP
1. In Supabase Dashboard, open **Edge Functions → Secrets** and add:
   - `SEND_SMS_HOOK_SECRET` (the signing secret generated/configured for the Supabase Send SMS Auth Hook)
   - `MSG91_AUTH_KEY` (from your MSG91 account)
   - `MSG91_TEMPLATE_ID` (the approved MSG91 OTP template ID)
2. Open **Authentication → Hooks** and add/enable the **Send SMS** HTTP hook:
   - Endpoint URL: `https://awtlytovpgoczexpajrp.supabase.co/functions/v1/send-sms`
   - Signing secret: exactly the same value stored as `SEND_SMS_HOOK_SECRET`.
3. In **Authentication → Sign In / Providers → Phone**, enable phone sign-in and keep OTP verification enabled.
4. Confirm the MSG91 OTP template is approved and contains the `##OTP##` variable.
5. Request an OTP from the website and verify it on a real mobile number.

The deployed `send-sms` function validates the signed Supabase Auth Hook request before calling MSG91. Never put provider secrets in frontend code, GitHub, screenshots, or chat.

### MSG91 AuthKey IP security note
Supabase Edge Functions do not provide a single stable outbound IP address for IP allowlisting. MSG91 documents that AuthKey API Security/IP Whitelisting can be disabled by editing the AuthKey. For this Supabase Edge Function integration, use that option only if MSG91 allows it for your account; then protect the AuthKey with a least-privilege MSG91 rule limited to the required OTP/SMS service and keep it only in Supabase Edge Function Secrets. Do not whitelist a guessed laptop IP or a made-up address. If MSG91 requires IP allowlisting to remain enabled, use a dedicated outbound proxy with a static IP (additional hosting and setup required) and whitelist that proxy IP instead. Reference: https://msg91.com/help/api/what-do-you-mean-by-api-security and https://supabase.com/kb/troubleshooting/why-supabase-edge-functions-cannot-provide-static-egress-ips-for-whitelisting-3d78b0.

### Sportmonks live scores
Add these under **Edge Functions → Secrets**:
- `SPORTMONKS_CRICKET_TOKEN`
- `SPORTMONKS_FOOTBALL_TOKEN`

Sportmonks Cricket API v2 authenticates using the `api_token` query parameter; the deployed proxy now uses that documented method. Sportmonks Football API v3 accepts the raw token in the `Authorization` header; the proxy uses that method. The same Sportmonks token may be used for both sports only if your subscription grants access to both APIs.

After setting secrets, open the Cricket and Football pages and press **Refresh** to verify live-score responses. Tokens remain server-side and are never sent to the browser.

## Security and final testing
- Supabase RLS is enabled on the core application tables. Anonymous users can submit pending registrations/interest requests but cannot read private records or change their status.
- Admin-only status updates are protected by RLS and the server-side admin check.
- Demo wallet and quiz RPCs reject anonymous execution; daily wallet claims and quiz attempts use UTC-day boundaries.
- Supabase's leaked-password protection applies to password-based sign-in and is available on Pro plan and above. Cricket Pro currently uses phone OTP; this setting does not configure or enable SMS OTP.
- End-to-end testing still requires private provider credentials, the Auth Hook configuration, a real SMS OTP, and a signed-in browser session.
- No real-money betting, deposits, or withdrawals are enabled. Wallet coins are demo-only and have no cash value.
- The final Vercel deployment is performed by the site owner.

## Static hosting
The site entry point is `index.html`. Vercel can serve it directly as a static site; no `package.json`, framework build, or custom `vercel.json` is required for this layout.
