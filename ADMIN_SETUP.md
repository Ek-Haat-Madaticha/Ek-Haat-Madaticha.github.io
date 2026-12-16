# Admin Dashboard – Phase 1

## Files
- admin.html: responsive dashboard UI, role-aware Firebase Auth integration scaffold, aid appeal and finance entry forms, letter generator link.
- firestore.rules: server-enforced access controls.
- This frontend is hosted by GitHub Pages.

## Important: not live until Firebase setup is completed
Firebase config is deliberately blank in admin.html. Login will not authenticate until the owner configures Firebase. Do not treat the visual login page as a security boundary.

## Backend plan
Firebase Authentication (Email/Password) + Cloud Firestore. The Firebase web config is public client configuration; Firestore Security Rules are the security boundary. Never put service-account keys or private credentials in this repository.

## Owner setup checklist
1. Create a separate Firebase project for Ek Haat Madaticha at https://console.firebase.google.com/
2. Register a Web App and paste its config into admin.html in the cfg object.
3. Enable Authentication > Email/Password.
4. Create a Cloud Firestore database.
5. Publish firestore.rules in Firestore Rules.\n6. Firebase Console > Storage मध्ये Get started करून default bucket तयार करा. त्यानंतर या repository मधील storage.rules मधील नियम Firebase Storage > Rules मध्ये Publish करा. Dashboard फोटो `gs://ek-haat-madaticha.firebasestorage.app` bucket मध्ये साठवतो.\n7. Storage फोटो नियमांमध्ये वाचन सार्वजनिक आहे, पण upload/delete फक्त active Admin करू शकतो. फक्त मदतीशी संबंधित आणि व्यक्तीची संमती असलेले फोटो अपलोड करा.
8. Create the main Admin account in Authentication. Copy its UID. In Firestore create userRoles/{UID} with {role:"admin", active:true, email:"ekhaatmadaticha0@gmail.com"}.
9. Create no more than five member accounts. For each UID create userRoles/{UID} with {role:"member", active:true, email:"member email"}.
10. Never share passwords in chat. Test an unapproved account is rejected and members cannot manage roles or delete finance records.

## Collections
userRoles, aidCases, financeEntries, letters, publicUpdates.

## Current phase limits
The UI supports login scaffolding, aid appeal creation and financial entry creation after Firebase is configured. Member invitations, strict one-admin/five-member cap enforcement, letter history and public publishing are follow-up tasks. The team cap must be enforced when adding members, not by trusting the UI.

## Free tier
Firebase Spark has free quotas and limits. Free access is not guaranteed forever; review current Firebase pricing and usage. Keep independent backups of financial records.
