# Popcorn Cinema — Evaluation Walkthrough & Architecture Guide

## Demo Credentials
- **Manager:** `manager@popcorncinema.com` / `manager123`
- **Customer:** `sofia@uc3m.es` / `cliente123`

---

## Quick Verification Checklist for Final Submission

1. **Database Posters (`Movie.poster_data` & `poster_mime_type`):**
   - On `/`, `/movie/<id>`, and `/manager/movies`, all posters load from `/movie/<id>/poster` (stored in DB as `LONGBLOB`/`BLOB`).
   - Log in as Manager -> `/manager/movies/new` -> upload any image file and verify it displays on the site.
2. **Scalability (`/` & `/manager`):**
   - `seed.py` seeds a past movie (*Cinema Paradiso (Classic Archive)*) with only past showtimes. Verify it does **not** appear on `/` (which queries distinct movies with `Showtime.show_time > now`), while remaining searchable in `/manager/movies`.
   - `/manager/showtimes/new` uses live search (`/manager/api/movies?q=...`) instead of a dropdown of all movies.
3. **Authorization & CSRF:**
   - All POST forms across `/signup`, `/login`, `/bookings`, and `/manager/*` include `csrf_token`.
   - Logged in as Manager: browsing `/` and `/movie/<id>` works, `/showtime/<id>/seats` is read-only, and `/bookings` returns `403`.
   - Logged in as Customer: any `/manager/*` URL returns `403`.
4. **Packages with Tickets + Normalized `PackageFoodItem` + Billing:**
   - *Date Night Pack* includes `2 tickets` + popcorn + 2 colas + churros (`24.00 €`).
   - Select 2 seats + 1 *Date Night Pack*: total is `24.00 €` (tickets covered by package).
   - Select 3 seats + 1 *Date Night Pack*: total is `24.00 € + 1 × seat_price`.
   - Select 1 seat + 1 *Date Night Pack*: blocked with validation message requiring at least 2 seats.
5. **Soft-Retire (`FoodItem.is_active`, `Package.is_active`):**
   - Retire an item or package in `/manager/food` or `/manager/packages`.
   - It shows `RETIRED` in manager views, disappears from `/menu` and `/showtime/<id>/seats`, and stays intact in existing customer bookings (*Summer Opening Pack*, *Pumpkin Spice Popcorn* in `sofia@uc3m.es` past booking).
6. **Additional Functionality — Overlapping Showtimes (20-min Buffer):**
   - In `/manager/showtimes/new`, try scheduling on the same screen within `[start, start + movie.duration + 20 min]` of an existing showtime. The app blocks it and reports the exact conflicting window.
