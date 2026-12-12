# ST SHOP — Arabic storefront + admin

A complete, Arabic-first (RTL) storefront for **ST SHOP**: anime/gaming notebooks, acrylic keychains, cards and gift boxes. It includes a full-screen admin dashboard, a WhatsApp checkout, 58-wilaya delivery, an English toggle, and optional Firebase + Cloudinary sync.

The whole storefront is **one file** (`index.html`) plus the `assets/` folder. No framework, no build step required to deploy.

---

## What is included

- **Storefront (Arabic RTL)**
  - Sticky header, logo, navigation, Instagram link, language toggle, cart, mobile menu.
  - Hero with two notebook images, stacked image category banners, latest products, about section, FAQ and footer.
  - Category pages with a back button and the empty state `لا توجد منتجات بعد`.
  - Product quick view, cart side drawer, quantity controls and a checkout form.
  - Checkout fields: name, phone, **all 58 wilayas**, commune, address, optional notes.
  - Order is saved and a pre-filled WhatsApp message opens to the store number.
  - Fixed WhatsApp button and responsive layout for phones, tablets and desktop.
  - English toggle for the storefront; Arabic is the default.

- **Admin (`/#admin` link only)**
  - Password gate (demo password: `123456`).
  - Dashboard stats, product CRUD, category CRUD, order cards, settings.
  - Product fields: name, up to 7 images, price, stock, category. Badges are derived automatically (new / low stock / out of stock).
  - Category fields: Arabic + English name, Arabic + English subtitle, image with preview.
  - Orders: status changes, WhatsApp/call links, cancel (restores stock once), delete (restores stock if still active).
  - Settings: WhatsApp number, Instagram, email, announcement, tagline, delivery note.
  - Demo reset and orders CSV export.
  - Connections panel showing demo/Firebase/Cloudinary status.

- **Demo content**
  - 5 categories and 10 demo products with prices from 1,500 to 2,200 DZD.
  - Placeholder SVG artwork in `assets/categories/` and `assets/products/`.
  - Demo mode stores everything in `localStorage` so it works immediately with no accounts.

---

## Quick start (local)

Open `index.html` directly in a browser, or run the included dev server:

```bash
cd st-shop-v2
node tools/serve.mjs
```

Then open <http://127.0.0.1:4173>.

> Opening the file directly also works, but a local server is better for testing image uploads and Firebase.

---

## Project structure

```text
st-shop-v2/
├─ index.html                 # built, deployable single-file app
├─ favicon.svg
├─ assets/
│  ├─ brand/                  # logo / favicon source
│  ├─ categories/             # category banners + fallback.svg
│  └─ products/               # demo product images + placeholder.svg
├─ src/
│  ├─ head.html               # document head / fonts
│  ├─ store.css               # storefront styles
│  ├─ admin.css               # admin styles
│  ├─ body.html               # storefront markup
│  ├─ admin.html              # admin markup
│  ├─ app-core.js             # config, helpers, translations
│  ├─ app-data.js             # seeds, state, Firebase, Cloudinary
│  ├─ app-store.js            # storefront rendering / routing
│  ├─ app-cart.js             # cart / checkout / WhatsApp
│  ├─ app-admin.js            # admin shell / products / categories
│  ├─ app-admin2.js           # orders / settings / reset / export
│  └─ app-boot.js             # events and boot
├─ tools/
│  ├─ build.mjs               # builds index.html from src/
│  ├─ serve.mjs               # local static server
│  └─ generate-assets.mjs     # regenerates demo SVG artwork
├─ firebase-rules.json
└─ README.md
```

### Rebuild after editing `src/`

```bash
node tools/build.mjs
```

This concatenates the HTML, CSS and JS into `index.html`. Deploy the rebuilt file.

---

## 1. Change the store details

Open the admin panel directly with the private link **`/#admin`** (or `index.html#admin`). There is no admin icon in the storefront; visitors only see the shop. The admin address is not written anywhere in the page.

The login uses the Firebase Authentication account for the store. The email is **never written into the page and never prefilled**: after signing out, the next login must type it again. Visitors never see the admin address in the gate or the panel. The password is the password of that Firebase account. In demo mode only (Firebase unreachable) the fallback password is `123456`.

In **Settings**, set:

- WhatsApp number in international format, digits only: `213XXXXXXXXX`
- Instagram handle (with or without `@`)
- Email, announcement, footer tagline and delivery note (Arabic + English)

Click **Save settings**. The footer, WhatsApp buttons and order links update immediately.

> The WhatsApp number is also used by the checkout. Test one order on your own phone before publishing.

---

## 2. Firebase Realtime Database (make admin changes visible to all visitors)

Without Firebase the site runs in **demo mode** and only saves changes in the current browser. With Firebase configured, products, categories, orders and settings are shared with every visitor.

### Create the database

1. Go to <https://console.firebase.google.com/> and create a project.
2. Open **Build → Realtime Database → Create database**.
3. Choose a location and start in **test mode** (you will paste proper rules below).
4. Open **Project settings → Your apps → Web app** and register a web app.
5. Copy the `firebaseConfig` values.

### Paste the config

Open `src/app-core.js` and replace the placeholders near the top:

```js
const FIREBASE_CONFIG = {
  apiKey: "PASTE_API_KEY",
  authDomain: "PASTE_PROJECT.firebaseapp.com",
  databaseURL: "https://PASTE_PROJECT-default-rtdb.firebaseio.com",
  projectId: "PASTE_PROJECT",
  storageBucket: "PASTE_PROJECT.appspot.com",
  messagingSenderId: "PASTE_SENDER_ID",
  appId: "PASTE_APP_ID"
};
```

Then rebuild:

```bash
node tools/build.mjs
```

The catalog is public: visitors read `categories`, `products`, `bundles`, `reviews` and `settings` directly. Orders stay private and are loaded only after the admin signs in with Firebase Authentication.

### Admin account (required)

1. Open **Build → Authentication → Get started**.
2. Enable **Email/Password**.
3. Create the admin user with a strong password, or add it under **Users → Add user**.
4. Sign in through the site gate: type the admin email and password. The email is not shown anywhere in the page.

### Database rules

Paste the contents of `firebase-rules.json` into **Realtime Database → Rules** and publish. The rules:

- allow public reads of the catalog;
- allow only `stshop@gmail.com` to write the catalog, orders and `admin/meta`;
- allow anonymous visitors to create a validated order and to decrease product stock (never increase it);
- keep order customer data readable only by the admin;
- cap `orderLimits/{phoneHash}/{day}` at 3 so the daily limit cannot be bypassed by refreshing the page.

### Data paths

Everything lives under:

```text
stshop/
├─ categories/{categoryId}
├─ products/{productId}
├─ bundles/{bundleId}
├─ reviews/{reviewId}
├─ orders/{orderId}                 # admin-only read
├─ orderLimits/{phoneHash}/{day}    # public, max 3
├─ settings
└─ admin/meta                       # admin-only audit timestamp
```

Product images uploaded in admin are stored in Cloudinary and only the secure URL is saved in Firebase. Cloudinary URLs are served with `f_auto,q_auto,c_limit,w_…` so phones download smaller WebP/AVIF images.

---

## 3. Cloudinary (image uploads)

If Cloudinary is not configured, admin uploads are compressed and saved as data URLs in demo/localStorage. That is fine for trying the admin, but data URLs are large and do not sync to other visitors.

### Create an unsigned upload preset

1. Create a free account at <https://cloudinary.com/>.
2. Open **Settings → Upload** and add an **unsigned** upload preset.
3. Note your **cloud name** and the preset name.
4. Open `src/app-core.js` and fill:

```js
const CLOUDINARY_CONFIG = {
  cloudName: "your-cloud-name",
  uploadPreset: "your_unsigned_preset"
};
```

5. Rebuild with `node tools/build.mjs`.

The admin compresses images in the browser before upload:

- Category banners: max 1600 px wide, JPEG quality ~0.84
- Product images: max 1100 px wide, JPEG quality ~0.78

Uploaded images are limited to 7 per product.

---

## 4. Admin password

The admin signs in with the Firebase Authentication account for the store. There is no password stored in the site or in the Realtime Database. The admin email is never displayed in the gate, the panel, or the page source.

To change the password:

1. Sign in to the admin panel.
2. Open **Settings → حساب الإدارة**.
3. Enter the current password, the new password twice, and submit.

The site calls Firebase `updatePassword`, so the credential changes in Firebase Authentication immediately. Only an audit timestamp (`stshop/admin/meta`) is written to the database. The fallback password `123456` (in `src/app-core.js`) is used **only** when Firebase is unreachable.

> **Publish the rules first.** The site trusts Firebase rules to decide who is the admin: it probes `stshop/admin/meta`, which only the admin account may read. Until `firebase-rules.json` is published, the old permissive rules would let any signed-in account pass that check.

---

## 5. Deploy

The site is static. Upload these files together, keeping the folder structure:

```text
index.html
sw.js
manifest.webmanifest
favicon.svg
assets/
_redirects      # Netlify / Cloudflare Pages
_headers        # Netlify / Cloudflare Pages
firebase.json   # Firebase Hosting
firebase-rules.json
vercel.json     # Vercel
```

`_headers` and the hosting configs set long-lived immutable caching for `assets/`, no-cache for `sw.js`, and a short cache for `manifest.webmanifest`, so repeat visits download almost nothing.

### Firebase Hosting

```bash
firebase deploy --only hosting
```

Publish the rules separately (or add `"database": { "rules": "firebase-rules.json" }` to `firebase.json`):

```bash
firebase deploy --only database
```

### Vercel dashboard

1. Push the `st-shop-v2` folder to a GitHub repository, or prepare it locally.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Set **Framework Preset** to **Other**.
4. Leave the build command empty and set the output directory to the folder containing `index.html` (for example `st-shop-v2` if the repo root is one level above).
5. Deploy.

### Option B — Vercel CLI

From `st-shop-v2`:

```bash
npx vercel
```

Use the default settings; there is no build step.

### What to upload

Upload `index.html`, `sw.js`, `manifest.webmanifest`, `favicon.svg` and the whole `assets/` folder. Add `_redirects` + `_headers` on Netlify/Cloudflare Pages, or `vercel.json` on Vercel. `src/` and `tools/` are only for future edits and are not needed by visitors.

Because routing uses URL hashes (`#category/...`, `#product/...`), the rewrites in the hosting configs are only a safety net for unknown paths.

---

## 6. Demo mode vs Firebase mode

| Behavior | Demo mode | Firebase mode |
| --- | --- | --- |
| Products/categories/settings | Browser `localStorage` | Shared Realtime Database |
| Orders | Browser `localStorage` | Shared Realtime Database |
| Admin changes visible to visitors | No (same browser only) | Yes |
| Image uploads | Compressed data URLs | Cloudinary URLs |
| Visitors need an account | No | No (catalog + checkout are public) |
| Admin login | Local demo password | Firebase Authentication (`stshop@gmail.com`) |

If Firebase is configured but unreachable, the site logs a warning and falls back to demo mode instead of breaking.

### Reset demo data

Admin → **Dashboard → Reset demo data**. This restores the 5 categories and 10 demo products and clears orders/cart. In Firebase mode it also overwrites the `stshop` root with the seed data — use with care.

---

## 7. Storefront routes

The storefront is a small hash-routed SPA:

- `#home` — home
- `#category/anime-notebooks` — filtered category page
- `#product/tanjiro` — product quick view
- `#admin` — opens the password gate

Category IDs are generated by the admin when a category is created. Product IDs are stable slugs.

---

## 8. Notes and limitations

- **Demo product artwork is placeholder SVG**, not real product photography. Replace images from Admin → Products, or edit the SVG files in `assets/products/`.
- The checkout does **not** charge online. It records the order and opens WhatsApp; payment is cash on delivery.
- Delivery cost is not calculated automatically; the order message includes the wilaya and the store confirms delivery pricing.
- Order cancel/delete restores stock only once (`restored` flag) to avoid double-restoring.
- Each phone number can submit at most **3 orders per local day**. The limit is silent: no counter or extra field is shown, and only a polite message appears if the cap is reached. A short phone hash keeps the shared Firebase counter, so the cap also survives a cleared browser.
- Checkout has invisible anti-spam layers: a hidden honeypot field, a minimum fill time, a 90-second duplicate guard, and the Firebase transaction cap.
- Product badges are automatic: new (< 12 days), low stock (≤ 5), out of stock (0). There is no manual badge field.
- The English toggle translates storefront UI and the Arabic/English names and subtitles you enter. Demo seed content includes English names.
- The admin itself stays in English/LTR, matching the WAR SHOP-style dashboard.
- Firebase SDK is loaded from the official CDN only when a valid config is present.
- Fonts are loaded from Google Fonts. If you need a fully offline build, self-host Cairo, Baloo Bhaijaan 2 and Rubik.

---

## 9. Troubleshooting

**Admin changes disappear after refresh**
You are in demo mode. Check the admin **Connections** panel. Paste a valid Firebase config, rebuild, and reload.

**Firebase says permission denied**
Paste `firebase-rules.json` into Realtime Database → Rules and publish. Make sure the Firebase Authentication user `stshop@gmail.com` exists and Email/Password is enabled. Anonymous visitors can still read the catalog and create orders; only admin writes require the account.

**Images fail to upload**
Check the Cloudinary cloud name and that the upload preset is **unsigned**. Until configured, uploads fall back to compressed data URLs.

**WhatsApp does not open**
Browsers may block pop-ups. The checkout success panel always shows a **فتح واتساب** button and a **نسخ نص الطلب** fallback. Also confirm the WhatsApp number is digits only and includes the country code.

**Category page says “لا توجد منتجات بعد”**
That category has no products yet. Add a product from Admin → Products and select the category.

**I need to change the seed products**
Edit `seedProducts()` / `seedCategories()` in `src/app-data.js`, then rebuild. To apply seeds to an existing demo browser, use **Reset demo data**.
