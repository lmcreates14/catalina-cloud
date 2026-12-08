# Catalina Cloud

Private file cloud. Static front end on GitHub Pages, accounts and file storage on Supabase.

- Login: Supabase Auth (public sign-up disabled, accounts created by the owner).
- Files: private bucket `cloud-files`, Row Level Security lets each user touch only their own folder.
- Only the public (publishable) key is in `index.html`. Never put a secret or service_role key in this repo.
