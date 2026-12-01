# Popcorn Cinema — Web Applications Project (UC3M 2026/27)

Full-stack Flask & SQLAlchemy cinema ticket booking and management web application developed for **Web Applications** at Universidad Carlos III de Madrid (UC3M).

---

## 1. Team Members & NIAs

- **Sofía Mikhailo Izykevych** — `100550978`
- **Carlota San Miguel González** — `100550944`
- **Teresa Sánchez Sánchez** — `100550958`

---

## 2. Individual Contributions

All three members (**Sofía Mikhailo Izykevych**, **Carlota San Miguel González**, and **Teresa Sánchez Sánchez**) worked collaboratively and contributed equally to every part of the application:

- **Shared & Joint Development (Sofía, Carlota, and Teresa):**
  - **Database Schema & Seeding (`cinema/model.py`, `cinema/seed.py`):** Joint design and implementation of all SQLAlchemy models (`User`, `Movie`, `Screen`, `Showtime`, `TicketPrice`, `FoodItem`, `Package`, `PackageFoodItem`, `Booking`, `BookingFoodItem`, `BookingPackage`, `BookingSeat`) and initial seed data.
  - **Authentication & Authorization (`cinema/auth.py`):** Collaborative implementation of registration, login, logout, password hashing, CSRF protection across all `POST` forms, and strict role separation (`customer` vs `manager`).
  - **Customer Booking Flow & Concessions (`cinema/main.py`):** Joint work on the 5-day upcoming-only catalogue, `/movie/<id>/poster` DB serving, separate Food & Drinks menu (`/menu`), interactive seat map, and smart package-ticket billing.
  - **Manager Console (`cinema/manager.py`, `cinema/templates/manager/*`):** Joint development of movie creation/editing with database poster uploads, scalable AJAX movie search for showtimes, overlap detection with 20-minute screen buffer, soft-retirement for food and packages, weekday pricing configuration, and booking search/pagination.
  - **UI/UX, Styling & Verification (`cinema/static/cinema.css`, templates):** Collaborative HTML5/Jinja2 templates, responsive styling, VIP screen differentiation, jQuery client-side calculations, and full end-to-end testing.

---

## 3. Additional Functionality

1. **Interactive Seat Selection Map (`BookingSeat`):**
   - Visual 8×12 theater seat grid (rows `A`–`H`, seats `1`–`12`) showing available, selected, and occupied seats per showtime.
   - Real-time client-side total calculation with jQuery (seats + packages + food & drinks) and server-side validation against double booking.

2. **Overlapping Showtime Detection with Screen Turnover Buffer (`TURNOVER_BUFFER_MINUTES = 20`):**
   - When scheduling a showtime in `/manager/showtimes/new`, the backend inspects existing showtimes on the same screen and blocks any overlap accounting for each movie's duration plus a fixed **20-minute buffer** for advertisements, trailers, and screen cleaning.

3. **Normalized Data Model for Packages & Food Items (`PackageFoodItem` & `BookingPackage`):**
   - Instead of storing package contents as plain text, `Package` and `FoodItem` are connected through the normalized `package_food_items` association table storing exact `quantity` values per item, alongside `num_tickets` and `booking_packages` for historical booking integrity.

4. **Day-of-Week Dynamic Ticket Pricing (`TicketPrice`) & VIP Screen:**
   - Ticket prices adjust automatically based on the `ticket_prices` table: **Wednesdays** apply a **25% discount** (*Spectator Day*), regular weekdays (Mon/Tue/Thu/Fri) keep the base rate, and **weekends** (Sat/Sun) apply a **+25%** weekend rate.
   - Configurable by managers at `/manager/prices` and applied automatically when scheduling new showtimes.
   - `Screen 2 (VIP)` showtimes are visually highlighted in the interface to explain the premium seat pricing.

5. **Separate Food & Drinks Menu, 5-Day Schedule Selector & Scalable Search/Pagination:**
   - Dedicated `/menu` view showcasing active packages, food/snacks, and drinks, 5-day schedule filtering in `/` and `/movie/<id>`, and paginated search across manager movies, showtimes, and bookings.

---

## 4. Instructions to Run & Test

### Additional Packages
All required libraries (including `Flask-WTF` for CSRF protection, `PyMySQL`, and `python-dotenv`) are listed in `requirements.txt`.

### Demo Credentials (Auto-seeded on startup if the database is empty)
- **Manager account** *(can browse movies, showtimes & seat maps, and access `/manager`; cannot book tickets)*:
  - **Email:** `manager@popcorncinema.com`
  - **Password:** `manager123`
- **Customer account** *(includes sample upcoming and past bookings)*:
  - **Email:** `sofia@uc3m.es`
  - **Password:** `cliente123`

### Running from Terminal (Linux / UC3M Lab & macOS)
1. Create and activate the virtual environment and install dependencies:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
   *(On Windows PowerShell/CMD: `py -3 -m venv venv`, `venv\Scripts\activate`, `pip install -r requirements.txt`.)*

2. Ensure `.env` in the project root contains `SECRET_KEY` and `SQLALCHEMY_DATABASE_URI` pointing to your database (e.g., `mysql+pymysql://<user>:<password>@mysql/<database_name>` on UC3M lab machines).

3. Run the Flask server (tables and initial seed data are automatically created on startup if empty):
   ```bash
   flask --app cinema run
   ```
   *(On macOS, if port 5000 is occupied by AirPlay Receiver, run `flask --app cinema run --port 5001`.)*

4. Open `http://127.0.0.1:5000` (or `:5001` on macOS) in your browser.

---

## 5. AI Usage Declaration

We declare that we used AI coding assistance (Antigravity / Gemini) as a development support tool during this project for:
- Structuring Flask blueprints, SQLAlchemy 2.0 queries, and template layouts.
- Refining responsive CSS styles and jQuery live price calculation scripts.
- Writing automated end-to-end tests using Flask's `test_client()` to verify authorization rules, CSRF tokens, package ticket billing, and showtime overlap detection.

All code was reviewed, understood, adapted to the course requirements, and verified by the team members.
