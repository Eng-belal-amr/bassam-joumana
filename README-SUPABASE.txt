WEDDING INVITATION - VERCEL + SUPABASE

WHAT THIS VERSION DOES
- Keeps the existing design, photos, music, countdown, map and WhatsApp RSVP links.
- Saves messages in the Supabase table: wedding_messages.
- Saves guest-uploaded photos/videos in the Supabase Storage bucket: wedding-media.
- Saves upload details in the Supabase table: wedding_uploads.
- Removes the Netlify Forms dependency.
- Keeps the existing 8 MB per-file limit.

STEP 1 - CREATE SUPABASE PROJECT
1. Go to https://supabase.com and create a project.
2. Save the database password somewhere safe.
3. Wait until the project finishes provisioning.

STEP 2 - CREATE DATABASE TABLES AND STORAGE BUCKET
1. In Supabase, open SQL Editor.
2. Choose New query.
3. Open supabase-setup.sql from this folder, copy all its contents, paste into SQL Editor.
4. Click Run. It creates the two tables, policies and the public wedding-media bucket.

STEP 3 - COPY SUPABASE PUBLIC CLIENT SETTINGS
1. In Supabase open Project Settings > API (or Data API / API Keys depending on dashboard layout).
2. Copy the Project URL.
3. Copy the anon / publishable public key. It may be labelled anon public or publishable.
4. NEVER use the service_role or secret key in the website.

STEP 4 - ADD THE TWO VALUES TO index.html
Near the bottom of index.html, search for:
  var SUPABASE_URL = "https://YOUR-PROJECT.supabase.co";
  var SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
Replace the first value with your Project URL and the second with your anon/publishable public key.
Keep the quotation marks. Do not paste the service_role key.

STEP 5 - DEPLOY TO VERCEL
1. Replace the files in your GitHub repository with the contents of this folder.
2. Commit and push the changes.
3. Vercel should deploy automatically. If it does not, open Vercel > Deployments > Redeploy.
4. Test the live website with a test message and a small image.

WHERE TO SEE THE SUBMISSIONS
- Messages: Supabase > Table Editor > wedding_messages.
- Upload records: Supabase > Table Editor > wedding_uploads.
- Actual photos/videos: Supabase > Storage > wedding-media.

IMPORTANT SECURITY / PRIVACY NOTES
- This setup intentionally allows public submissions without guest accounts. It does not allow visitors to read the message/upload tables.
- The media bucket is public so the couple can open uploaded media URLs. Anyone who has a media URL can view that media. Do not upload sensitive/private files.
- The browser uses only the public anon/publishable key. Never expose the service_role/secret key.
- Public forms can receive spam. Check Supabase usage and submissions periodically. For stronger anti-spam protection, add CAPTCHA and a server-side upload function later.
- Supabase free-plan quotas and limits can change; check the current Supabase billing/usage page for the project's limits.

The RSVP buttons are intentionally kept as WhatsApp links, matching the original website. They do not create database RSVP rows in this version.
