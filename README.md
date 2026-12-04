# BookBasket Android app starter

This is an Android Studio project for a single-owner online bookstore.

## Included
- Native Android app using Kotlin + Jetpack Compose
- Search and category filtering
- Sample book catalogue (replace with your actual inventory)
- Shopping cart with quantity controls
- Checkout form
- Cash-on-delivery order submission to Firebase Firestore

## Important: this is not yet a production-ready APK
The project source is prepared, but it cannot submit real orders until you connect your own Firebase project. It currently uses sample book data and does not include a payment gateway, admin web dashboard, delivery integration, authentication, or production security rules.

## Build the APK
1. Install Android Studio (latest stable) on a computer.
2. Open this `BookBasketAndroid` folder in Android Studio.
3. To compile a first test APK, no Firebase file is needed. The catalogue/search/cart screens can be tested.
4. To enable real order submission, create a Firebase project at https://console.firebase.google.com/ and add an Android app with package name `com.bookbasket.app`.
5. Download `google-services.json` into `app/`, add the Google Services Gradle plugin, and configure secure Firestore rules. This starter has not yet completed production authentication/security.
6. The GitHub Actions workflow at `.github/workflows/build-apk.yml` can build a debug APK in the cloud after the source project is committed to a GitHub repository.
7. The APK will be downloadable from the completed GitHub Actions run under Artifacts.

## Firestore order collection
The app writes orders to `orders` with:
- customerName, phone, address
- items (bookId, title, quantity, unitPrice)
- total, paymentMethod, paymentStatus, orderStatus, createdAt

You should build a seller-only admin dashboard to view, update, and fulfil orders. Do not expose customer addresses or phone numbers publicly.

## Before real launch
- Replace sample books with your own inventory, photos, stock counts and accurate prices.
- Add authentication and seller/admin authorization.
- Add server-side price and stock validation; never trust totals sent by the app.
- Integrate a payment provider (for India, commonly Razorpay) using server-created orders and server-side signature verification. Never embed secret API keys in the APK.
- Add privacy policy, support contact, shipping/returns/refund policies and data deletion process.
- Test order placement, duplicate taps, offline behavior, security rules and payment failures.
- Generate a signed release APK and keep the signing key secure.

## Suggested next step
Create the Firebase project and provide its configuration file (`google-services.json`) to wire up the live backend. Never share private service-account keys or payment secrets.
