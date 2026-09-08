# RADHIVAM Store

Premium responsive ecommerce storefront built from the supplied RADHIVAM website prompt.

## Included
- Responsive editorial luxury homepage
- Product catalog with Supabase-backed products
- Search, category filters, wishlist and cart
- Login/signup via Supabase Auth
- Checkout UI and authenticated order creation in Supabase
- Newsletter success state
- Mobile-first layout
- Starter catalog seeded in the Supabase project

## Run
Open `index.html` through a local static server, for example:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Production notes
- The Supabase publishable key is safe for browser use; database permissions are enforced by RLS.
- Real card/UPI processing and order-email delivery require a payment/email provider and server-side secret configuration. This build intentionally does not fake successful payment or email delivery.
- The supplied prompt requested 50 products per category. The database schema is ready for that expansion; the current build seeds a polished starter catalog.
