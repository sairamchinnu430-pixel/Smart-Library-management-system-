# College Library Hub

Multi-college library management: React + Vite + Tailwind + Supabase (Postgres, Auth, Storage) on Vercel.

## 1. Supabase setup
1. Create a project at supabase.com.
2. SQL Editor → paste and run `supabase/schema.sql` (tables, RLS, workflow functions, storage buckets `covers` and `pdfs`).
3. Authentication → Providers → Email. For quick testing turn off "Confirm email".
4. Create the first super admin:
   - Authentication → Users → Add user (email + password)
   - SQL Editor: `insert into profiles(id, role, full_name, email) select id, 'super_admin', 'Platform Admin', email from auth.users where email = 'YOU@example.com';`
5. Storage → Settings: raise the max upload size if you need PDFs larger than 50 MB.

## 2. Run locally
```
cp .env.example .env     # add Project URL + anon key (Settings → API)
npm install
npm run dev
```

## 3. First-use flow
1. Log in as super admin → Manage Colleges → Add college.
2. A librarian registers on /register (picks the college), then the super admin → Manage Librarians → enters their email → Make librarian.
3. Librarian adds books (copies get serial numbers like ABC-000001), uploads PDFs.
4. Students register, search, reserve; librarian approves/issues/returns; fines are automatic.

## 4. Deploy to Vercel
Import the repo, set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, deploy (`vercel.json` handles SPA routing).

## Business rules (enforced in the database)
- Reservations lock one specific copy (`FOR UPDATE SKIP LOCKED`), so two students can never get the same copy.
- Fine = fine_per_day × overdue days (default ₹1/day). Calculated on return and refreshed automatically for overdue books.
- Students with overdue books or unpaid fines cannot reserve; the librarian cannot issue to them either.
- Reservations expire after the college's configured hours and release the copy.
- RLS isolates each college; PDFs live in a private bucket under `<college_id>/…` and are served by short-lived signed URLs.
- Due-date, overdue, fine and expiry notifications are generated when users open the app (no cron needed). 
