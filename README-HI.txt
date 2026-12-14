CRICKET BATTING PRO — VERCEL PACKAGE
====================================

यह एक static website है। Vercel पर build/install की जरूरत नहीं है।
मुख्य website file: index.html
Vercel config: vercel.json

इस package में:
- Green Sports Hub responsive dashboard
- Existing Supabase Admin / Master / Client account login (Gmail OTP)
- Role-based account creation and Demo Coin transfer
- Existing Demo Coin balance and transaction history
- Sportmonks cricket / football live-score panels (server tokens required)
- Registration request form with Admin Approve / Reject
- Demo Refund Center: request history और Admin Approve / Reject / Mark Complete (केवल demo coin review; cash refund नहीं)
- Daily Cricket Quiz, points and certificate eligibility
- Weekly / Monthly / All-time quiz leaderboard

महत्वपूर्ण:
- Demo coins का कोई cash value नहीं है।
- कोई real-money betting, deposit, withdrawal या cash-out नहीं है।
- Existing accounts/balances को reset करने वाला कोई setup script शामिल नहीं है।
- Gmail OTP delivery की पुष्टि वास्तविक Inbox test से ही होगी।
- Sportmonks live scores तभी आएँगे जब Supabase Edge Function में दोनों Sportmonks tokens configured हों।
- Vercel production deployment अभी इस repository से प्रमाणित नहीं है।

Vercel import:
1. Vercel में Add New → Project चुनें।
2. GitHub repository: kumarbrothers30-hue/Cricket-Pro-Online import करें।
3. Framework Preset: Other
4. Root Directory: ./
5. Build Command और Install Command खाली रखें।
6. Output Directory: ./
7. Deploy दबाएँ।

GitHub Actions में हर push पर Vercel upload ZIP artifact भी बनाया जाएगा।
