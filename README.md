# Laxmi General Store — free website starter

This is a responsive e-commerce storefront starter. It includes:
- Mobile-friendly product catalogue, category filters and search
- Shopping cart with quantity controls
- Demo order checkout (does **not** charge a customer)
- Demo admin screen with order/message viewing and CSV export
- Contact form
- Browser-based persistence using localStorage

## Important limitations before taking real orders
This starter is a front-end demo. Data is stored only in the visitor's browser, not in a shared online database. The admin password is visible in the website source and is **not secure**. Checkout is a demo and does not process payments. Do not use it to collect real customer personal data or payments as-is.

For a real store, connect:
1. **Database + secure admin login:** Supabase (free tier may be sufficient for a small starter project). Create tables for products, orders, order_items and messages. Enable Row Level Security and write policies so customers can only create orders/messages and only authenticated admins can read/manage them.
2. **Payments:** a payment gateway such as Razorpay. Account approval, business/KYC details and gateway fees/terms may apply. A parent/guardian or the actual store owner should handle account setup and credentials. Never put secret API keys in `index.html`.
3. **Order notifications:** a trusted server-side function (for example Supabase Edge Functions) to verify payment status and save orders. Never trust a browser-only “payment successful” message.

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new **public** repository named `laxmi-general-store`.
3. Upload `index.html` from this folder to the repository root.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**.
6. Choose branch `main`, folder `/ (root)`, then Save.
7. Wait for the deployment. Your free website address will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/laxmi-general-store/`

GitHub Pages is static hosting. It will host this demo, but it does not provide a database or secure server-side payment processing.

## Customise products
Open `index.html` in a code editor. Find `const PRODUCTS = [` and edit the sample product names, prices, categories, units, emoji and descriptions. Replace the sample products and prices with the store's actual inventory.

## Before publishing
- Add the real store phone number, address, opening hours and delivery area.
- Replace sample products and prices.
- Change the demo admin password (but note: changing it in frontend code still does not make it secure).
- Do not accept real payments or customer data until database, authentication and server-side payment verification are implemented.
- Test on a phone and computer.
