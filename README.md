# DD'S FAMILY

Personal family finance app for two phones, synced in real time.

## What "real-time sync" needs

This app uses **Firebase Firestore** (Google's free cloud database) so that
when either phone adds/edits/deletes something, the other phone updates
within a second or two — even works offline and syncs automatically when
the connection returns.

## Setup (one-time, ~10 minutes)

### 1. Create a free Firebase project
1. Go to https://console.firebase.google.com
2. Click **"Add project"** → name it (e.g. `dds-family`) → skip Google
   Analytics if asked → Create.

### 2. Turn on Firestore
1. In the left sidebar, click **Build → Firestore Database**.
2. Click **Create database** → choose a region close to Singapore/India →
   **Start in test mode** (fine for a private 2-person app) → Enable.

### 3. Get your config keys
1. Click the ⚙️ gear icon (top left) → **Project settings**.
2. Scroll to **"Your apps"** → click the **</>** (Web) icon.
3. Give it a nickname → **Register app**.
4. Copy the `firebaseConfig` object it shows you.
5. Open `src/firebase.js` in this project and paste your values in,
   replacing the `YOUR_...` placeholders.

### 4. Push this project to GitHub
```bash
cd dds-family-app
git init
git add .
git commit -m "DD'S FAMILY app"
```
Create a new empty repo on https://github.com/new, then:
```bash
git remote add origin https://github.com/YOUR_USERNAME/dds-family.git
git branch -M main
git push -u origin main
```

### 5. Deploy for free on Vercel
1. Go to https://vercel.com → sign up with GitHub.
2. **Add New → Project** → pick your `dds-family` repo → Deploy.
3. In ~1 minute you'll get a live link like `dds-family.vercel.app`.
4. Open that link on **both phones** → "Add to Home Screen" on each.

Both phones now read and write the same Firestore document — any change
on one appears on the other automatically.

## Local development (optional)
```bash
npm install
npm run dev
```

## Notes
- This is set up for **two people only**, no login screen, by design.
  Anyone with the link can open it — fine for personal/family use, but
  don't post the link publicly.
- Firestore's free tier covers this kind of light personal use fully.
- Excel and PDF export work exactly as they did in the preview.
