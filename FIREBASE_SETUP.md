# Firebase setup

GitHub Pages hosts the static app. Firebase Authentication handles Google and
email/password sign-in, and Firestore stores each user's profile at `users/{uid}`.
Passwords are managed by Firebase Authentication and are never written to Firestore or GitHub.

1. Create a Firebase project.
2. In **Authentication → Sign-in method**, enable **Email/Password** and **Google**.
3. Create a Firestore database.
4. In the Firestore **Rules** tab, publish the contents of [`firestore.rules`](./firestore.rules).
5. In **Authentication → Settings → Authorized domains**, add your GitHub Pages
   host (for example, `yourname.github.io`). Google sign-in will not work from a
   `file://` URL; test it from GitHub Pages or localhost.
6. The Firebase web app config is already in [`home.html`](./home.html). If you
   switch Firebase projects, replace the `firebaseConfig` values there. This web
   config is public; the Firestore rules, not hidden frontend credentials, protect
   profile data.
7. Publish the repository using GitHub Pages. Test Google sign-in and email
   account creation/sign-in over HTTPS.

Profiles contain the Firebase UID, email, display name, account type, and
timestamps. The rules let each signed-in user read only their own profile and
prevent users from changing their account type. Admin roles must be assigned
through a trusted Firebase Admin SDK environment; never put service-account
credentials in this static site or repository.

Each successful sign-in and sign-up also creates an append-only record in
`users/{uid}/authEvents/{eventId}` with the method (`password` or `google.com`)
and a server timestamp. Users can read only their own event records. Passwords
and OAuth tokens are never written to Firestore. Republish the updated rules
after adding this event collection.
