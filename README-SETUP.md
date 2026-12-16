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
email sign-up/login, password reset, profile settings (name, phone,
emoji or photo avatar, background colour), home/residential address book,
Liked Products, persistent cart, and a rule-based customer chatbot
(no external AI API key in the HTML).

Payments supported at checkout:

- **Mobile Money** (MTN / Telecel / AirtelTigo) via Paystack
- **ATM / debit / credit card** via Paystack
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
2. Storage → **Rules** tab → paste `storage.rules` → **Publish**.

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

- **Mobile Money / Card (GHS):** the order is saved to Firestore as
  `pending_payment`, Paystack opens (MoMo channel or card channel), and
  on completion the order records the payment reference as
  `payment_submitted_pending_verification`.
- **USD orders:** Paystack Ghana is primarily GHS, so USD checkout uses
  payment on delivery / WhatsApp confirmation unless you set
  `allowUsdPaystack: true` after confirming your Paystack account
  supports USD.
- **Mixed GHS + USD cart:** online payment is one currency at a time;
  customers can pay on delivery or split the cart.
- **No Paystack key yet:** online payment is never faked — the order is
  saved as pending confirmation and the customer is told you'll contact
  them / they can pay on delivery.

### Required next step: server-side payment verification

The browser callback is **not** proof of payment. Before relying on
online payments at scale, add server-side verification:

- A Firebase **Cloud Function** (requires Blaze plan) or a small server
  that receives Paystack **webhooks**, verifies the signature with your
  **secret key** (kept only on the server), calls Paystack's
  verify-transaction API, and only then marks the order paid.
- The same server should verify order totals against product prices in
  Firestore (client-sent totals can be tampered with) and handle seller
  payouts (Paystack subaccounts/transfers or manual MoMo settlement).

Until then, confirm every `payment_submitted_pending_verification`
order in your Paystack dashboard before dispatching.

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
- [ ] Test profile settings: avatar emoji/photo, background colour,
      home address, Liked Products and cart persistence
- [ ] Test the chatbot and WhatsApp handoff buttons
- [ ] First shops/restaurants/hotels added or approved
- [ ] Products added by you (admin) with real photos, prices, stock
- [ ] Test order: pay on delivery, then MoMo/card in Paystack test mode
- [ ] Test a seller application → approval → product submission → approval
- [ ] Paystack live key + server-side verification before real online payments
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
online Mobile Money/card payment requires an account so the payment
reference is securely attached to the customer. Signed-in customers can
see their own orders, sellers see orders containing their items, and the
admin sees everything.


## Customer profiles, likes, cart & chatbot

- **Sign in** with mobile number (OTP) or email/password. Header avatar
  opens **Profile Settings**.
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

Firebase configuration and the Paystack public key are still to be added
by Siyamdeen later in `LUXE_CONFIG`; until then the site shows its clear
setup state with an empty catalog and no example products.
