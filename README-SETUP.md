# LUXE & TECH — Single-File Marketplace Setup

One HTML file (`index.html` / `luxe-tech-full.html`) + Firebase backend +
Paystack payments. The catalog starts **empty** — no example products.
The admin adds all products and approves every shop and product listing.

Official contacts are already embedded in the site, footer, checkout
WhatsApp routing and chatbot:

- Email: **luxeandtechwa26@gmail.com**
- Ghana customers WhatsApp: **+233504223156**
- International customers WhatsApp: **+971589160551**

Ghana/GHS orders route to the Ghana WhatsApp number and
international/USD orders route to the international number, with visible
choices at checkout.

Customer account features included: mobile-number OTP sign-up/login,
email sign-up/login with an emailed verification link, mobile-OTP
verification for email accounts (Profile Settings → Account Security),
password reset, profile settings (name, phone,
emoji or photo avatar, background colour), home/residential address book,
Liked Products, persistent cart, and a rule-based customer chatbot
(no external AI API key in the HTML).

Payments supported at checkout:

- **Mobile Money** (MTN / Telecel-Vodafone / AirtelTigo) via Paystack —
  the network provider sends the customer an approval prompt / OTP on
  their phone; the customer approves with the OTP + MoMo PIN
- **ATM / debit / credit card** via Paystack — the customer's bank may
  require an OTP / 3-D Secure approval
- **Payment on delivery** (cash or MoMo when the order arrives)

> ⚠️ Never put a Paystack **secret** key, a Firebase service-account key,
> or any password in the HTML file. Only the Firebase *web config* and the
> Paystack *public* key belong in `LUXE_CONFIG`.

---

## 1. Connect your Firebase project

You already have a Firebase project. In the
[Firebase Console](https://console.firebase.google.com):

1. **Authentication** → Get started → **Sign-in method** → enable
   **Email/Password** AND **Phone** (mobile-number OTP sign-in).
   - Phone auth uses reCAPTCHA; the site creates an invisible
     reCAPTCHA verifier automatically.
   - Add your live domain (and `localhost` for testing) under
     Authentication → **Settings → Authorized domains**, or OTP and
     email sign-in will fail on that domain.
   - For development, add **test phone numbers** under
     Authentication → Sign-in method → Phone → "Phone numbers for
     testing" so you can test OTP without SMS costs/limits.
   - Real SMS OTP may require the Firebase Blaze plan / SMS quota
     depending on usage and region — check Firebase pricing.
   - Password reset emails work for email accounts; phone-only users
     sign in with an OTP code and have no password to reset.
   - Email sign-up automatically sends a Firebase **verification link**
     (Firebase email verification is a link, not a numeric OTP code —
     numeric email codes would need a server/email service). Email users
     can instead/additionally verify a mobile number by SMS OTP under
     Profile Settings → **Account Security / Verification**, which shows
     email and phone verified/unverified status, resend + refresh
     buttons, and the OTP linking flow.
   - A **verified account** (verified email OR verified mobile) is
     required to pay online by Mobile Money/card, apply to open a shop,
     and submit/edit seller products. Browsing, cart, liked products,
     profile editing and payment on delivery (including guest checkout)
     work without verification. The admin is never locked out by these
     gates, so you can set your role to `admin` before verifying — but
     verify your own email/phone anyway for security.
2. **Firestore Database** → Create database → **Production mode** →
   choose a location close to Ghana (e.g. `eur3` / europe-west).
3. **Storage** → Get started (for product image uploads).
4. **Project settings** (gear icon) → **Your apps** → add a **Web app**
   (`</>`) if you don't have one → copy the `firebaseConfig` values.

Open the HTML file, find `LUXE_CONFIG` near the top of the `<script>`,
and paste your values:

```js
const LUXE_CONFIG = {
  firebaseConfig: {
    apiKey: "AIza...",
    authDomain: "your-project.firebaseapp.com",
    projectId: "your-project",
    storageBucket: "your-project.appspot.com",
    messagingSenderId: "1234567890",
    appId: "1:1234567890:web:abcdef"
  },
  paystackPublicKey: "",        // step 4
  allowUsdPaystack: false,
  whatsappNumber: "233504223156", // Ghana customers
  whatsappGhana: "233504223156",
  whatsappInternational: "971589160551",
  supportEmail: "luxeandtechwa26@gmail.com",
  supportPhone: "+233504223156",
  supportPhoneInternational: "+971589160551"
};
```

The Firebase web config identifies your project; it is not a password.
Your security comes from the rules in step 2 — deploy them before
sharing the site publicly.

## 2. Deploy the security rules

These rules make sure: the public only sees **approved shops** and
**active products**; sellers can only manage their own pending products;
only the **admin** can approve shops/products; nobody can make
themselves admin.

**Option A — Firebase Console (easiest):**

1. Firestore Database → **Rules** tab → delete what's there → paste the
   contents of `firestore.rules` → **Publish**.
2. Storage → **Rules** tab → paste `storage.rules` → **Publish**
   (only once Storage is enabled; until then image URLs are used).

> ⚠️ **Re-publish `firestore.rules` after every update to this package.**
> The verification upgrade changed the rules (verified-account checks for
> shop applications, seller products and online-payment orders, plus an
> order `customerId` ownership check). Editing the HTML alone does not
> update Firestore rules — paste the new `firestore.rules` in the
> Firebase Console and tap **Publish** again.

**Option B — Firebase CLI:**

```bash
npm install -g firebase-tools
firebase login
firebase init firestore storage hosting   # point hosting public dir at this folder
firebase deploy --only firestore:rules,storage
```

## 3. Make yourself the admin

1. Open the site, click **Sign in → Create Account** with your email.
2. In Firebase Console → Firestore → `profiles` collection → open the
   document with your user ID → change `role` from `customer` to
   **`admin`** → save.
3. Refresh the site. You now see **Admin Dashboard** with:
   - **Shop Approvals** — approve/reject restaurant, hotel and shop applications
   - **Product Approvals** — approve/reject seller-submitted products
   - **All Products / Add Product** — you add products directly and can
     publish them immediately, assign them to a shop, set GHS/USD price,
     stock, condition, origin country, delivery fee/estimate, images, etc.
   - **Shops** — add/edit shops, restaurants and hotels yourself
   - **Orders** — view orders and update status

Approving a shop application creates the shop and upgrades that user to
`seller`. Sellers can then submit products, which stay **pending** until
you approve them.

## 4. Enable Mobile Money + card payments (Paystack)

1. Create a business account at [paystack.com](https://paystack.com)
   (Ghana) and complete verification for live payments.
2. Dashboard → **Settings → API Keys & Webhooks** → copy the
   **Public Key** (`pk_test_...` first, then `pk_live_...`).
3. Paste it into `paystackPublicKey` in `LUXE_CONFIG`.
4. Test with Paystack test cards / test MoMo numbers before going live.

How checkout behaves:

- **Mobile Money (GHS):** the customer picks MTN, Telecel (Vodafone) or
  AirtelTigo and enters their MoMo number. Before Paystack opens, the
  site shows an instruction step naming the network, number and amount:
  the provider will send an **approval prompt / OTP** to that phone and
  the customer approves within about 3 minutes with the OTP + MoMo PIN,
  only on the provider prompt / Paystack screen.
- **Card (GHS):** before Paystack opens, the site warns that the bank
  may send an **OTP** or open a **3-D Secure approval** page.
- 🔐 Checkout, chatbot and the Payments policy all warn: **never share
  your OTP or PIN with LUXE & TECH or anyone** — codes are entered only
  on the provider prompt or the Paystack / bank screen.
- **Payment status flow:** order saved as `pending_payment` → customer
  confirms the instruction step and Paystack opens:
  `awaiting_provider_approval` → browser callback:
  `payment_submitted_pending_verification` (**not** paid yet) → webhook
  verification (below): `paid_verified` + order `processing`.
  Closing Paystack early sets `payment_not_completed`; a failed charge
  sets `payment_failed` via webhook. The dashboard shows friendly labels
  for all of these. Paystack metadata includes `orderId`,
  `momoNetwork` and `momoPhone`.
- **USD orders:** Paystack Ghana is primarily GHS, so USD checkout uses
  payment on delivery / WhatsApp confirmation unless you set
  `allowUsdPaystack: true` after confirming your Paystack account
  supports USD.
- **Mixed GHS + USD cart:** online payment is one currency at a time;
  customers can pay on delivery or split the cart.
- **No Paystack key yet:** online payment is never faked — the order is
  saved as pending confirmation, the customer is told the provider
  prompt / bank approval will start once payments are activated, and
  that you'll contact them / they can pay on delivery.

### Server-side payment verification (webhook package included)

The browser callback is **not** proof of payment — a customer approving
the MTN/Telecel/AirtelTigo prompt or a bank OTP only *starts* the
charge. The order becomes `paid_verified` only after server-side
verification. A ready-to-deploy webhook is included in
**`functions/`** (`index.js` + `package.json`, Firebase Cloud
Functions v2, Node 20). It:

1. Verifies the `x-paystack-signature` header (HMAC-SHA512 of the raw
   body with your Paystack **secret key**).
2. On `charge.success`, re-verifies the transaction with Paystack's
   **Verify Transaction API** using the secret key.
3. Checks amount, currency, reference and `orderId` metadata against
   the Firestore order. Match → `paymentStatus: paid_verified`,
   `orderStatus: processing`. Mismatch → flagged
   `payment_amount_mismatch` for manual review, never dispatched.
4. Handles `charge.failed` → `payment_failed`, and is idempotent if
   Paystack sends the same webhook twice.

To deploy it later (not required for test checkout):

1. Upgrade the Firebase project to the **Blaze** (pay-as-you-go) plan —
   Cloud Functions require it. Set a budget alert.
2. Install the Firebase CLI, then from this folder:
   `firebase init functions` (choose the existing `functions/` folder,
   JavaScript, Node 20) if you have no `firebase.json` yet.
3. Store the secret key as a function secret (test key first):
   `firebase functions:secrets:set PAYSTACK_SECRET_KEY`
   and paste your `sk_test_...` key when prompted.
4. Deploy: `firebase deploy --only functions:paystackWebhook`
5. Copy the deployed function URL into Paystack Dashboard →
   **Settings → API Keys & Webhooks → Webhook URL**.
6. Test end-to-end in **test mode** (`pk_test_` in the HTML +
   `sk_test_` secret) with Paystack test MoMo/card details before
   switching both keys to live.

> ⚠️ The secret key (`sk_...`) goes **only** in the function secret.
> Never put it in `index.html`, GitHub, WhatsApp or chat. Only the
> public key (`pk_...`) belongs in `LUXE_CONFIG`.

**Until the webhook is deployed:** manually verify every
`payment_submitted_pending_verification` order's reference in your
Paystack dashboard (amount + status = success) before dispatching.
Seller payouts (Paystack subaccounts/transfers or manual MoMo
settlement) are a separate later step.

## 5. Deploy the single HTML file

Any static host works — the file is self-contained:

- **Firebase Hosting:** put the file as `index.html` in your hosting
  folder → `firebase deploy --only hosting`.
- **Netlify / Vercel:** drag-and-drop the folder containing `index.html`,
  or connect a Git repo.
- Then connect your **custom domain** in the host's domain settings and
  add the DNS records at your registrar. Enable HTTPS (automatic on all
  three hosts).
- In Firebase Console → Authentication → **Settings → Authorized
  domains**, add your domain so sign-in works there.

## 6. Launch checklist

- [ ] Firebase config pasted, rules deployed
- [ ] Your account role set to `admin`
- [x] Official email + Ghana/international WhatsApp numbers embedded
- [ ] Firebase Phone Authentication enabled + authorized domains added
- [ ] Test mobile OTP sign-in, email sign-in and password reset
- [ ] Replace `index.html` on your host (e.g. GitHub Pages) with the
      latest file, re-publish `firestore.rules`, then verify your own
      account: tap the emailed verification link and/or verify your
      mobile by OTP in Profile Settings → Account Security
- [ ] Test that an unverified account is prompted to verify before
      online payment / shop application, while payment on delivery works
- [ ] Test profile settings: avatar emoji/photo, background colour,
      home address, Liked Products and cart persistence
- [ ] Test the chatbot and WhatsApp handoff buttons
- [ ] First shops/restaurants/hotels added or approved
- [ ] Products added by you (admin) with real photos, prices, stock
- [ ] Test order: pay on delivery, then MoMo/card in Paystack test mode
- [ ] Test a seller application → approval → product submission → approval
- [ ] Paystack test public key (`pk_test_`) added; test MoMo approval
      prompt (MTN/Telecel/AirtelTigo) + card bank OTP/3-D Secure flow
- [ ] Deploy `functions/` Paystack webhook (Blaze + secret key) and set
      the webhook URL in Paystack before real online payments; until
      then manually verify each reference in the Paystack dashboard
- [ ] Switch to Paystack live keys (`pk_live_` in HTML, `sk_live_` only
      as the function secret)
- [ ] Domain connected + HTTPS + Firebase authorized domain added

## Data model (Firestore collections)

| Collection | Purpose |
|---|---|
| `profiles` | user profile + role (`customer` / `seller` / `admin`), name, phone, avatar emoji/photo URL, background colour, home addresses, liked product IDs, cart items |
| `shopApplications` | pending/approved/rejected shop, restaurant, hotel applications |
| `shops` | approved businesses shown publicly |
| `products` | listings; `pending` until admin approves, then `active` |
| `orders` | checkout orders with items, totals per currency, payment method/status |

Guest checkout is allowed for payment on delivery / WhatsApp orders;
online Mobile Money/card payment requires a **verified** account
(verified email link or mobile OTP) so the payment reference is securely
attached to a verified customer. Shop applications and seller product
submissions also require a verified account (admin excepted). Signed-in customers can
see their own orders, sellers see orders containing their items, and the
admin sees everything.


## Customer profiles, likes, cart & chatbot

- **Sign in** with mobile number (OTP) or email/password. Header avatar
  opens **Profile Settings**. Email sign-up sends a verification link;
  Profile Settings → **Account Security / Verification** shows email and
  phone status, resends the link, refreshes status after verifying, and
  links/verifies a mobile number by SMS OTP for email accounts.
- Users can change display name and contact phone; changing the actual
  sign-in mobile number sends an OTP to the new number and updates
  Firebase Auth where possible (recent sign-in may be required).
- **Avatar:** choose an emoji or upload a real picture (max 5MB, stored
  in Firebase Storage under `profileImages/{uid}/`) or paste an image URL.
- **Background colour:** preset themes or a custom colour, saved to the
  profile (and localStorage for guests).
- **Addresses:** home/residential address book with default address;
  checkout can select and prefill a saved address.
- **Liked Products & Cart:** heart products to like them; likes and cart
  persist in Firestore for signed-in users and localStorage for guests,
  and merge on sign-in. Both have dedicated sections in the profile.
- **Chatbot:** floating "Chat with us" assistant answering ordering,
  Mobile Money, ATM card, payment on delivery, delivery, shop opening,
  approvals, account help and contacts, and searching the real loaded
  catalog. It hands off to Ghana/international WhatsApp and email.
  It is rule-based and needs no API key.

The Firebase configuration is already inserted in `LUXE_CONFIG`. The
Paystack **public** key is still to be added by Siyamdeen (test key
first); until then online payment is honestly shown as being set up,
orders save as pending confirmation, and payment on delivery / WhatsApp
ordering work. The catalog starts empty with no example products.

## Futuristic marketplace design & product details

The storefront now uses a futuristic Amazon/AliExpress-inspired layout with LUXE & TECH's own navy, gold, cyan and violet identity: sticky commerce header with category search and deliver-to location, category navigation/tiles, Flash Deals, Featured Picks and New Arrivals sections driven only by real catalog products, dense product cards, a product buy box, and a mobile bottom navigation bar. No example products are included.

Every product can be added and later updated from the admin/seller dashboard with **Edit details**, including:

- Short description and full product description
- Structured specifications (add/remove specification name + value rows, shown as a table)
- Brand, model and **year of production**
- SKU, warranty, weight and dimensions
- Price, original/compare-at price, currency, stock, condition, origin country, delivery fee/estimate, options/variants, image URLs, featured status and shop assignment

Customers can search by brand, model, year, description and specifications, filter by production year, and sort by newest production year or biggest discount. Product pages show Description, Specifications and Product Information sections. Firebase Storage is still optional: paste image URLs until Storage is enabled and `storageEnabled` is set to `true`.

## Workers / staff roles (Team management)

You (the owner, `admin`) can add workers to help run the website with
limited permissions. **Never share your owner password** — every worker
uses their own account.

### Add a worker

1. The worker opens the website and creates their **own account** with
   their own email or mobile number.
2. The worker **verifies** it: Profile Settings → Account Security →
   email verification link and/or mobile SMS OTP.
3. The worker tells you the email/phone they used.
4. You sign in as admin → **Admin Dashboard → 👥 Team / Workers** →
   search their name/email/phone → choose their role → **Save Role**.
5. The worker refreshes / signs in again and sees their **Staff
   Dashboard** with only the tabs their role allows.

To remove a worker, set their role back to **Customer** in the same
Team tab. Your own owner role is locked in the Team tab so you cannot
demote yourself by accident. Making someone **Admin** gives full
control (including team roles) — only for a co-owner you fully trust.

### Role permissions

| Role | Can do | Cannot do |
| --- | --- | --- |
| 👑 Owner / Admin | Everything, including team/roles | — |
| 🧑‍💼 Manager | Approve/reject shop applications + products, add/edit/publish products, add/edit shops, view + update all orders | Change worker roles, delete shops |
| 📦 Product Editor | Add/edit products (saved as **pending** for admin/manager approval), view all products | Approve/publish, orders, shops |
| 🚚 Order Manager | View all orders, update order/delivery status | Products, shops, approvals, payment status |
| 💬 Support | Read-only view of orders, shops, shop applications | Make any changes |
| 🏬 Seller | Submit own products (pending approval), view own shop orders | Staff areas |
| Customer | Shop, cart, liked, addresses, own orders | Staff/seller areas |

Staff can never mark an order as paid: `paid_verified` is set only by
the Paystack webhook Cloud Function (or you, the admin). After updating
`index.html` with staff roles, **re-publish `firestore.rules`**
(Firebase Console → Firestore Database → Rules → paste → Publish) so
the role permissions are enforced by the server, not just hidden in
the page.
