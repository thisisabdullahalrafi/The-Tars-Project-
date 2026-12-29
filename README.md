# T.A.R.S. deployment
Vercel: unzip, then either run `npx vercel --prod` inside the folder, or push the files to a GitHub repo and import it (framework preset: Other, no build command). Files must sit at the root.
Supabase: in Authentication > URL Configuration add your Vercel URL to Site URL / Redirect URLs (needed for password reset).
Android: open the HTTPS URL in Chrome > menu > Install app (or Add to Home screen).
Check on the live site with two test accounts: login, send, reply, files, read/typing/online, both delete options, admin actions.
