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
- Email OTP sign-in flow using Supabase Auth (no SMS provider required).
- Member profile upsert after successful email OTP verification.
- Admin dashboard access is checked server-side with `is_cricket_pro_admin()`; authorized admins can view recent interest requests and registration records and update their statuses.
- Daily Cricket Basics quiz submits answers to a server-side Supabase RPC; the database enforces one attempt per UTC day and awards non-cash demo points. A perfect score is marked certificate-eligible in the UI.
- Weekly, monthly, and all-time leaderboard views read quiz rankings from the Supabase RPC.
- Virtual demo wallet is stored in Supabase with row-level security and a daily 100-coin claim limit; coins have no cash value.
- Demo wallet and quiz submissions are authenticated-only; anonymous users cannot execute their RPCs.

## Private provider configuration (required before live tests)

### Email OTP sign-in
1. In Supabase Dashboard, open **Authentication → Email Templates → Magic Link**.
2. Set the subject to: `Your Cricket Pro verification code`.
3. Set the email body to include the OTP token (not only a confirmation URL), for example:
   `<h2>Your Cricket Pro sign-in code</h2><p>Your one-time code is <strong>{{ .Token }}</strong>.</p><p>Do not share this code with anyone.</p>`
4. In **Authentication → URL Configuration**, set the production Site URL and allowed redirect URLs for the deployed website.
5. Test sign-in with an email address you control. Check Inbox and Spam, then enter the six-digit code on the website.
6. Configure a production SMTP provider before public launch so delivery and rate limits are suitable for real users.

The website no longer calls phone/SMS OTP. The old `send-sms` Edge Function and any MSG91 secrets are not used by the current frontend; keep them inactive and remove the SMS Auth Hook / Phone provider only after confirming email OTP and the admin account work. Never put SMTP credentials in frontend code, GitHub, screenshots, or chat.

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
- Supabase's leaked-password protection applies to password-based sign-in and is available on Pro plan and above. Cricket Pro uses email OTP.
- End-to-end testing requires the Supabase email OTP template, production email delivery configuration, and a signed-in browser session.
- No real-money betting, deposits, or withdrawals are enabled. Wallet coins are demo-only and have no cash value.
- The final Vercel deployment is performed by the site owner.

## Static hosting
The site entry point is `index.html`. Vercel can serve it directly as a static site; no `package.json`, framework build, or custom `vercel.json` is required for this layout.
