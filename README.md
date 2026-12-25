# Jhoomzy Rider & Captain — web source package

This package contains the web assets extracted from the two supplied Android APKs, with a non-invasive quality layer added to both screens (offline/online status, install prompt support, safer file-size checks, keyboard accessibility, safe-area spacing and reduced-motion support).

## Folder structure
- `rider/index.html` — Rider application
- `captain/index.html` — Captain application
- Each app folder also includes its Firebase config and Capacitor config.
- `.github/workflows/firebase-hosting.yml` — optional GitHub Actions deployment workflow.

## Important before production
1. The uploaded archive contained **compiled debug APKs only**, not the original source project. These HTML files were recovered from the APK web assets; this is not a full rebuild of the Android projects.
2. Firebase client config is included as found in the APK. Configure Firebase Authentication providers, Firestore rules, App Check, authorized domains and production indexes in Firebase Console.
3. Replace the placeholder Google Web Client ID in each app's module script with the correct OAuth Web Client ID.
4. Replace the placeholder Razorpay key in the payment configuration before enabling online payments. Never put a Razorpay secret key in frontend code.
5. The GitHub workflow requires a repository secret named `FIREBASE_SERVICE_ACCOUNT` containing a Firebase service-account JSON. It deploys the selected app directory to Firebase Hosting.
6. Review pricing, commission, tax, refund, cancellation, safety and KYC policies with your legal/accounting team before launch.

## Local preview
Serve either folder over HTTPS or localhost. Firebase Auth phone sign-in and Google OAuth require correctly configured Firebase settings and authorized domains. Do not open the HTML directly as a `file://` URL.
