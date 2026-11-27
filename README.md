# TalentFlow ATS — Deployment Package

This bundle contains all configuration files needed to host **TalentFlow ATS** on **Vercel**, **Netlify**, or **Firebase Hosting**.

## Folder Setup
Place your downloaded `index.html` into this same root folder alongside these configuration files:

```text
talentflow-ats/
├── index.html
├── vercel.json
├── netlify.toml
├── firebase.json
├── .firebaserc
├── firestore.rules
├── firestore.indexes.json
├── package.json
├── .gitignore
└── README.md
```

---

## Option 1: Deploy to Vercel (Fastest)
1. Push this folder (including `index.html`) to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import your repository.
3. Keep Framework Preset as **Other** and click **Deploy**.
   - Or deploy via CLI: `npm run deploy:vercel`

## Option 2: Deploy to Netlify
1. Drag and drop the folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or connect your GitHub repo.
2. Netlify will automatically read `netlify.toml` and publish your site with HTTPS.
   - Or deploy via CLI: `npm run deploy:netlify`

## Option 3: Deploy to Firebase Hosting + Firestore Security Rules
1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Enable **Authentication** (Email/Password & Google) and **Cloud Firestore**.
3. Paste your Firebase Web App config (`apiKey`, `authDomain`, `projectId`, etc.) into `index.html`.
4. Replace `YOUR_FIREBASE_PROJECT_ID` inside `.firebaserc` with your actual Firebase Project ID.
5. Run:
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase deploy
   ```
   This deploys both your live website and the production `firestore.rules` (allowing public applicants to view jobs and submit applications while protecting candidate data behind recruiter authentication).
