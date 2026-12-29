# Habit Tracker (Vercel + Google sign-in)

A static site (no build step). Data is saved in the browser first, and to Firebase when you sign in with Google.

## 1. Set up Firebase (free tier is enough)
1. Go to https://console.firebase.google.com and create a project.
2. Project settings > Your apps > add a **Web app**. Copy the config values into `firebase-config.js`.
3. Build > Authentication > Get started > Sign-in method > enable **Google**.
4. Build > Firestore Database > Create database (production mode). Open the **Rules** tab and paste the contents of `firestore.rules`, then Publish.

## 2. Deploy on Vercel
1. Put these files in a GitHub repo (or use `vercel` CLI in this folder).
2. In Vercel: Add New > Project > import the repo. Framework preset: **Other**. No build command, no output directory.
3. Deploy. You get a URL like `your-project.vercel.app`.

## 3. Allow your Vercel domain for sign-in
Firebase console > Authentication > Settings > **Authorized domains** > add `your-project.vercel.app` (and any custom domain). Without this, the Google popup fails.

## Notes
- Open the site, go to **Settings**, and tap **Sign in with Google**.
- If two devices both have changes, the most recent save wins.
- To add new tracking styles later, extend the `STYLES` list in `index.html`.
