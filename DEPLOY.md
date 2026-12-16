# Deploy to GitHub Pages (5 minutes)

1. Create a GitHub repo (e.g. `lab-inventory`), public or private (Pages on private needs a paid plan).
2. Upload `index.html` (and optionally `firestore.rules`, `SCHEMA.md`) to the repo root → Commit.
3. Repo → Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save. URL: `https://ptu-portal.github.io/lab-inventory/`.
4. Firebase Console (project `labinventory-ca2b3`) → Authentication → Settings → **Authorized domains** → Add `ptu-portal.github.io`. (Without this, login fails on Pages.)
5. Firebase Console → Firestore Database → Rules → paste `firestore.rules` → Publish.
6. Open the site, sign in with your existing lab account, click the role button (top right) → choose **Lab Manager / Admin**, enter your name and a new PIN. The first PIN entered for a role becomes that role's PIN; then switch to Teacher once to set the teacher PIN (or set both from the admin PIN dialog).
7. Teachers: role button → Teacher → name + PIN → *Lab Sessions & Manuals* tab.

Notes: roles/PINs are enforced in the UI only (everyone signed in to the lab Firebase account can reach the database); for hard enforcement use separate Firebase accounts with custom claims. PDF/DOCX manuals are linked, not uploaded (use a shareable Drive/OneDrive/GitHub link, or paste the protocol text).
