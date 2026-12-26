MANA INDIA PWA STARTER

What this is
- A responsive web app prototype packaged as a Progressive Web App (PWA).
- The same hosted site can be opened in desktop browsers and mobile browsers.
- Android users can generally install it from the browser menu / install prompt.
- iPhone users can use Safari > Share > Add to Home Screen.

Important limits
- This is not a native Android APK or iOS App Store app.
- The current HTML still runs in demo/local mode until Supabase is configured.
- Public shared listings and real accounts require a Supabase project, SQL setup, and correct Row Level Security policies.
- Hosting must use HTTPS for service workers and installability.

Free publishing path
1. Create a GitHub account and a new repository.
2. Upload all files in this folder to the repository root.
3. In Cloudflare Pages, create a project connected to that GitHub repository.
4. Use the default static-site settings (no build command; output directory /).
5. After deployment, open the HTTPS URL on Android or iPhone to test installation.
6. Create a Supabase project, run the supplied mana_india_supabase_setup.sql in SQL Editor, then add the project URL and public anon key to index.html.
7. Never put a Supabase service_role key in browser code. Review and test RLS policies before public launch.

Testing
- Test on Android Chrome and iPhone Safari.
- Verify sign-up, email confirmation, login, listing creation, public listing visibility, and logout.
- Do not publish personal phone numbers or sensitive information without consent.
