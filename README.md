# StitchBook – setup (about 30 minutes)

GitHub Pages only serves static files, so StitchBook uses **Supabase** (free tier) for accounts, the database, photo storage and notifications.

## 1. Supabase
1. Create a project at supabase.com.
2. SQL Editor → paste all of `supabase/schema.sql` → Run.
3. Authentication → URL Configuration: set **Site URL** to your GitHub Pages address (e.g. `https://USERNAME.github.io/stitchbook/`).
4. Project Settings → API: copy the **Project URL** and **anon public key** into the top of `index.html`.

## 2. Notifications (email + WhatsApp)
- **Email:** create a free account at resend.com, verify your domain (or use it for testing), get an API key.
- **WhatsApp:** Meta for Developers → WhatsApp Cloud API. Create a message **template** named `stitchbook_update`, language English, body: `StitchBook: {{1}}`. Wait for approval. Copy the phone-number ID and access token. (WhatsApp only allows business-started messages through approved templates.)
- Install the Supabase CLI, then from this folder:
```
supabase login
supabase link --project-ref YOUR-PROJECT-REF
supabase functions deploy notify
supabase secrets set RESEND_API_KEY=... FROM_EMAIL="StitchBook <orders@yourdomain.com>" WA_TOKEN=... WA_PHONE_ID=... SITE_URL=https://USERNAME.github.io/stitchbook/ DEFAULT_CC=233
```

## 3. GitHub Pages
Upload `index.html` to a new GitHub repository → Settings → Pages → Deploy from branch (main, root).

## 4. Become admin
Open the site, create your account, confirm the email. Then in Supabase SQL Editor run:
`update profiles set role='admin' where email='YOUR-EMAIL';`
Sign in again → Shop & branding: add name, logo, addresses, GPS, currency, payment instructions, and **your own email and WhatsApp** for notifications.

## Privacy notes
- Clients can read only their own rows and files; the database enforces this, not the page.
- You (admin) can read all clients' data. Admin-only notes are never visible to clients.
- Do not make clients admins. Never put the Supabase `service_role` key in `index.html`.
