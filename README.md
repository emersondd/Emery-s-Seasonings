# Emery's Seasonings

Responsive storefront concept for Emery's Seasonings, with a shopping cart and a Firebase account page for saved customer delivery details.

## Run locally

Open `index.html` for the storefront or `account.html` for account creation/sign-in and saved delivery details. The account page uses Firebase Authentication (email/password) and Cloud Firestore. Web fonts and product photography load from external CDNs.

## Firebase setup

The account page is configured for the `emery-s-seasonings` Firebase web app. Firebase web configuration values are public identifiers, not service-account credentials. Do not put service-account keys or other private credentials in this repository.

1. In Firebase Console, confirm **Authentication → Sign-in method → Email/Password** is enabled.
2. Add `emersondd.github.io` under **Authentication → Settings → Authorized domains**.
3. In **Firestore Database → Rules**, publish the contents of [`firestore.rules`](firestore.rules). Do not use open/test-mode rules for customer profiles. Each profile is stored at `customers/{Firebase Auth UID}` and the rules limit reads/writes to that signed-in user.
4. Open `https://emersondd.github.io/Emery-s-Seasonings/account.html` to sign up, sign in, and manage saved delivery details.

The account form saves name, email, phone, and one delivery address to Firestore. The current storefront checkout does not yet load these details, place an order, or collect payment. Never collect payment card data directly in this static site; connect a payment provider later.
