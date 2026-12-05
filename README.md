# Pearlie · Boba Tea Ordering Website

*Hand-shaken boba, made your way.*

A complete boba tea ordering web app for a fictional shop, built with Python and Streamlit for a university project.
Customers browse the menu, customise drinks, check out and track their order. Staff manage orders and see a sales dashboard.

![Home](docs/screenshots/desktop-1-home.png)
![Menu on a phone](docs/screenshots/phone-2-menu.png)

## Features

**Customers**
- **English / Vietnamese** switch in the header (whole interface and menu)
- Landing page with brand, tagline and an **Order now** button
- Menu in 4 categories (Milk Tea, Fruit Tea, Smoothies, Toppings) with search and a category filter. Every item has a real photo (openly licensed, see below) or an original SVG illustration
- Customise each drink: size M/L (+8,000 ₫), sugar 0/30/50/70/100 %, ice 0/30/50/70/100 % or hot (smoothies cannot be hot), any number of toppings, quantity, note
- Cart: change quantity, remove, clear, live subtotal, promo codes **BOBA10** (10 % off) and **WELCOME20** (20,000 ₫ off orders from 100,000 ₫)
- Checkout: name, phone (checked as a Vietnamese mobile number), pickup time slot or delivery address, cash or bank transfer (a placeholder QR code appears as soon as bank transfer is chosen), note, with clear messages for each invalid field
- Confirmation with order number, summary, estimated ready time and a **Received → Making → Ready** tracker
- Order lookup with order number + phone
- Works on phone screens

**Staff** (page *Staff*, password protected)
- Order board with status buttons (Received, Making, Ready, Completed) and filters (status, date, search)
- Dashboard: net sales, orders, average order value, orders per day, net sales per day, best-selling drinks, peak hours
- **Load sample data** button (30 days of realistic demo orders) and **Remove sample data**

## Staff password

The password is read from `st.secrets["STAFF_PASSWORD"]`, then from the `STAFF_PASSWORD` environment variable.
If neither is set, the demo password is:

```
pearlie-staff
```

To set your own on Streamlit Cloud: app menu → **Settings → Secrets**, then add `STAFF_PASSWORD = "your-password"`.

## Run it on your computer

You need Python 3.10 or newer.

```
pip install -r requirements.txt
streamlit run app.py
```

Open http://localhost:8501. Run the tests with `pip install pytest` and then `python -m pytest`.

## Deploy on Streamlit Community Cloud (free), step by step

1. Create a free account at [github.com](https://github.com) and sign in.
2. Click **+** (top right) → **New repository**. Name it `boba-tea-website`, choose **Public**, click **Create repository**.
3. On the new repository page click **uploading an existing file**. Drag in **all files and folders inside this folder**
   (`app.py`, `requirements.txt`, `core/`, `pages/`, `data/`, `static/`, `.streamlit/`, `docs/`, `tests/`, `tools/`, `README.md`, `.gitignore`).
   `.streamlit` is a hidden folder: on Windows turn on *View → Show → Hidden items* so you can see it. Click **Commit changes**.
4. Go to [share.streamlit.io](https://share.streamlit.io) and click **Continue with GitHub**. Allow access.
5. Click **Create app** → **Deploy a public app from GitHub**.
6. Repository: `your-name/boba-tea-website`, Branch: `main`, Main file path: `app.py`. Click **Deploy**.
7. Wait 1–2 minutes. Your app gets a link like `https://your-app.streamlit.app`. Share that link.
8. (Optional) Set your own staff password in **Settings → Secrets** (see above).

No secrets are needed to start the app.

## Project structure

```
app.py               entry point: page config, navigation, header
pages/               home, menu, cart, checkout, track (confirmation + lookup), staff
core/menu.py         loads data/menu.json, prices, VND formatting
core/cart.py         cart lines, promo codes, delivery fee, totals
core/validation.py   phone and checkout checks
core/db.py           storage interface + SQLite, sample data, time slots, ready-time estimate
core/analytics.py    dashboard numbers
core/art.py          SVG drink illustrations
core/ui.py           CSS, header, shared components, placeholder QR
core/i18n.py         English and Vietnamese text
data/menu.json       the whole menu (English + Vietnamese), prices, promo codes, hours: edit this to change the menu
data/orders.db       the SQLite database (pre-filled with 30 days of demo orders)
static/             drink photos, served by Streamlit at app/static/
tools/fetch_images.py  downloads the openly licensed photos from Wikimedia Commons
tests/               unit tests (pytest) and the Playwright click-through script
```

## Known limitations

- **Orders are not permanent on Streamlit Cloud.** SQLite writes to the app's disk, and Streamlit Cloud resets that disk whenever the app restarts or goes to sleep. Demo data is seeded again on the next start. For real use, replace `SQLiteRepository` in `core/db.py` with a class that has the same methods but talks to Google Sheets or Supabase, and return it from `get_repo()`. No page needs to change.
- No real payment: the bank-transfer QR code is a placeholder pattern.
- The tracker changes only when staff press the status buttons. Customers press **Refresh status** to see updates.
- One shared staff password, no individual staff accounts.
- Times use Vietnam time (UTC+7) whatever the server's time zone is.

## Database

Orders are stored in SQLite in `data/orders.db` (tables `orders` and `order_lines`). The file in this repo is pre-filled
with 30 days of sample orders. If the newest order is more than 3 days old when the app starts, the sample data is
regenerated, so the dashboard always shows the last 30 days. Open the file with any SQLite viewer (for example
[DB Browser for SQLite](https://sqlitebrowser.org)) to show the tables in class.

## Images

23 items use real photos from Wikimedia Commons under open licenses (CC0, CC BY, CC BY-SA). Authors and licenses are
listed in [docs/image-credits.md](docs/image-credits.md), which these licenses require. Three items (Brown Sugar Tiger Milk,
Roasted Oolong Cheese Foam, White Crystal Pearls) had no suitable free photo and use original SVG art from `core/art.py`.
To replace a picture, save a square JPG or PNG as `static/<item-id>.jpg` (for example `static/thai-milk-tea.jpg`).
