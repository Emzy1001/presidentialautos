# PDM & Rockford Intranet

A static site (GitHub Pages) with car records in Firebase (Firestore + Google sign-in).

**Never commit `cars-import.json` here.** This repository is public.

## 1. Firebase (console.firebase.google.com)
1. Create a project (Analytics not needed).
2. Build > Authentication > Get started > enable **Google**.
3. Build > Firestore Database > Create database > **production mode** > a location near you.
4. Firestore > Rules: paste the contents of `firestore.rules`, then **Publish**.
5. Firestore > Data: start a collection called `staff`. Add one document per person,
   with their Google email (all lower case) as the **Document ID**. Add any field, e.g. `name`.
6. Project settings > Your apps > Web (`</>`): register an app and copy the values into `config.js`.

## 2. GitHub Pages
1. Upload these files to the root of a new repository.
2. Settings > Pages > Deploy from a branch > `main` / `(root)`.
3. In Firebase: Authentication > Settings > Authorized domains > add `YOURNAME.github.io`.

## 3. First run
Open the site, sign in, go to **Settings** and import `cars-import.json` (once).
