TAMIL PASANGA VTC - FREE STARTER WEBSITE

FILES
- index.html, style.css, script.js: website
- assets/vtc-background.jpg: your supplied VTC background image
- assets/theme.mp3: your supplied music
- supabase-setup.sql: database + storage security rules

IMPORTANT FREE LIMITS
- Supabase Free currently includes 1 GB file storage.
- Free plan max file upload size is 50 MB.
- Free egress/bandwidth is limited (pricing page lists 5 GB egress and 5 GB cached egress).
- Free projects may pause after 1 week of inactivity.
- This is not unlimited storage or unlimited video streaming.
Check current plan limits before uploading.

SETUP
1. Create a Supabase account and a new Free project.
2. In Supabase SQL Editor, run all of supabase-setup.sql.
3. In Supabase Authentication settings, disable public sign-ups.
4. In Authentication > Users, add one admin user:
   Email: tpvtc2026@example.com
   Password: choose a strong password.
   Confirm the user if the dashboard asks.
   (The website username tpvtc2026 maps to this email.)
5. Copy the admin user's UUID from Authentication > Users.
6. In SQL Editor run:
   insert into public.vtc_admins(user_id) values ('PASTE-ADMIN-USER-UUID-HERE');
7. Open Project Settings > API. Copy Project URL and anon/public key.
8. Paste them into script.js:
   SUPABASE_URL
   SUPABASE_ANON_KEY
   Never use the service_role key in frontend code.
9. Upload this folder's contents to a GitHub repository.
10. Enable GitHub Pages for the repository (Settings > Pages > Deploy from branch > main / root).
11. Open the website. Click ENTER WEBSITE. Admin login:
    Username: tpvtc2026
    Password: the password you set in Supabase.
12. Upload videos up to 50 MB each.

SECURITY
- Do not enable public sign-ups.
- Only add your own admin UUID to vtc_admins.
- The anon/public key is designed for browser use; Row Level Security policies protect admin actions.
- Anyone can watch and download because the video bucket is public, as requested.
- Public video URLs can be copied by viewers. The site cannot prevent screen recording.
- Change any weak/reused password before publishing.

NOTE
The browser's built-in speech voice is used for the welcome line. Its voice/gender depends on the visitor's device/browser; a guaranteed deep male voice requires a separate audio file.
