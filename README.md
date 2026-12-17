# Bucks – your household bank, shop and card

One website: cards (`nl0550…`), PIN keypad, a list of shops with search and filters, notifications, buying with held money, savings, loans, investing.
Everything is in `index.html`. It works right away in **demo mode** (data stays on that device).
To share bucks between phones live, connect a free Firebase project (step 2).

## 1. Put it on GitHub

1. On github.com make a new repository (public is fine), for example `bucks`.
2. **Add file → Upload files** and upload `index.html` and `firebase-config.js`. Commit.
3. **Settings → Pages →** *Deploy from a branch* → `main` / `(root)` → Save.
4. After a minute your site is at `https://YOURNAME.github.io/bucks/`. Open it on every phone.

## 2. Live sync with Firebase (free)

1. Go to console.firebase.google.com → **Add project** (no Analytics needed).
2. **Build → Firestore Database → Create database**. Pick a region close to you and *Start in production mode*.
3. Open the **Rules** tab, paste everything from `firestore.rules`, press **Publish**.
4. **Project settings (gear) → Your apps → Web (`</>`)** → register the app. Firebase shows a `firebaseConfig = { … }` block.
5. On each phone: open the site → **Settings → Set up live sync** → paste that block → **Save & restart**.
   (Alternatively paste it into `firebase-config.js` on GitHub. Then you don't have to do it per phone, but the config becomes public – see below.)

The first person who makes a card on a phone with live sync starts the real household data. Cards made in demo mode are not moved over.

## How it works

- **Card:** `nl0550` + 16 random digits, unique, shown as `nl0550 1234 5678 9012 3456`. You log in with card number + login code. The 4-digit PIN approves money actions: you first say what you want to do, then tap the PIN on a keypad with 1-9 and 0.
- **Buying:** money is held → seller confirms → buyer confirms "received" → seller is paid. "Not received" refunds the buyer and the seller sees it.
- **Savings:** +2% per day, compound, max 500 bucks. Put in / take out needs the other person's PIN (Home → *PIN input*).
- **Shop:** 10 items for sale at once (extra slot 50 bucks), unlimited items in the warehouse, 5 donations, sections, sales 0–100%, combo deals.
- **Investing:** 10 made-up companies, a new price every hour (max ±8%) from a seeded random generator, so all phones see the same prices.
- Numbers like start bucks, loan size, interest and prices are at the top of `src/core.js` (`CFG`). After changing them run `node build.js` to make a new `index.html`.

## How safe is it?

It's made for a household, not for a real bank. PINs are stored scrambled, but all the rules run inside the app on each phone. Anyone who has your Firebase config can read the data and could change balances by hand. So:

- Use the in-app paste (step 2.5) instead of committing your config to a public repo.
- Don't use real passwords or real PINs from your bank.
