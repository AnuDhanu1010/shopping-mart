# Shop Billing and Stock

A Phase 1 frontend project built with HTML, CSS and vanilla JavaScript. Data is stored in the browser using `localStorage`, as described in the project brief.

## Run
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Install the **Live Server** extension (recommended).
4. Right-click `index.html` → **Open with Live Server**.

You can also open `index.html` directly in a browser.

## Demo login
- Owner: `owner@shop.com` / `owner123`
- Cashier 1: `cashier1@shop.com` / `cash123`
- Cashier 2: `cashier2@shop.com` / `cash123`
- Cashier 3: `cashier3@shop.com` / `cash123`

These are practice credentials only. This frontend-only login is not secure.

## Included
- Login, logout and role-based page access
- Cashier product search, cart, quantity controls, discount (0–20%), payment selection and bill saving
- Bill details and print view
- Cashier's own bills; owner's full bill list
- Owner product add/edit/hide, stock addition and low-stock filter
- Stock history, bill cancellation (same day) and reports
- 20 sample products and 15 sample bills
- Responsive layout for mobile and desktop

## Notes
- All data stays in this browser's `localStorage`.
- Use the browser's local storage clear option to reset data, or run `resetDemoData()` in the browser console after the app has loaded.
- This is Phase 1 only. Node.js, Express and MongoDB backend APIs are not included.
