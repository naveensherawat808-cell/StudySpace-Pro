STUDYSPACE PRO - SETUP GUIDE

IMPORTANT
- This is a starter PWA with Firebase Authentication + Firestore live sync.
- It is not live until you create/configure your own Firebase project and deploy it.
- Never share your Firebase private credentials, passwords, or student data in chat.
- Do not store Aadhaar numbers, scans, passwords, or unnecessary sensitive data.
- Use this only for records you are authorized to manage and follow applicable privacy rules.

1) CREATE FIREBASE PROJECT
- Open https://console.firebase.google.com/
- Create a project.
- Add a Web App and copy its Firebase config into firebase-config.js.
- In Authentication -> Sign-in method, enable Google.
- In Authentication -> Settings -> Authorized domains, add your hosting domain.
- In Firestore Database, create a database (production mode).

2) APPROVE THE OWNER ACCOUNT
- Deploy the app temporarily to a private test URL or use Firebase Hosting.
- Sign in once using the intended owner Google account.
- In Firebase Console -> Authentication -> Users, copy that user's UID.
- Replace REPLACE_WITH_ADMIN_UID in firestore.rules with that exact UID.
- Publish the Firestore rules.
- For another trusted manager, add their Firebase Auth UID to the list.
- Do not approve unknown users. Never use rules that allow read/write to everyone.

3) DEPLOY WITH HTTPS
Recommended: Firebase Hosting.
- Install Node.js on a computer.
- Install Firebase CLI: npm install -g firebase-tools
- In this folder run: firebase login
- Run: firebase init hosting (choose your existing project; public directory = this folder; configure as single-page app = No)
- Run: firebase deploy
The deployed https:// URL can be opened in Chrome.

4) INSTALL ON ANDROID
- Open the HTTPS site in Chrome.
- Tap the three-dot menu.
- Choose "Install app" or "Add to Home screen".
- Confirm.

DATA AND BACKUP
- Firestore is the shared cloud database; signed-in approved devices see the same records.
- Configure Firebase budget alerts and review usage.
- Schedule regular Firestore exports/backups from Google Cloud/Firebase tooling.
- Test restore procedures before relying on backups.
- Deleting a student is permanent in this starter version.

LIMITATIONS / NEXT DEVELOPMENT
This starter includes student add/search/delete and basic fee totals.
It does not yet include editing, attendance, receipts, role-based permissions, audit logs,
or automated scheduled backups. Those should be added before using it as a full production system.
