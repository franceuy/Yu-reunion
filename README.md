# Calixto Yu Family Reunion 2027

Registration, payments and family tree for the Calixto Yu family reunion, May 6–9, 2027, Dipolog & Dapitan City.

- **Hosting:** Vercel (static site, `index.html`)
- **Data and photos:** Supabase project `procurement-fleet-hub`, tables prefixed `reunion_`, storage buckets `reunion-photos` and `reunion-proofs`
- **Database setup:** see `supabase/reunion.sql` (the committee passcode is set separately and is never stored in this repo)

## Pages
- `/` Payment status (public)
- `/#tree` Family tree (public)
- `/#register` Registration form (public, every field required)
- `/#proof` Upload online payment proof (public)
- `/#login` Committee login (passcode) for attendees, payments review, summary and settings
