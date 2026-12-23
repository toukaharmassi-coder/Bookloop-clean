# BookLoop

Borrow and lend books with other students on your campus

<img src="assets/brand/logo.png" alt="BookLoop logo" width="150">

**Download the Android app:** [BookLoop v1.1.0 (APK)](https://github.com/salemjabnoun/Bookloop-clean/releases/tag/v1.1.0)

## Screenshots

<p align="center">
  <img width="250" alt="BookLoop screenshot 1" src="https://github.com/user-attachments/assets/c0821529-5a4a-422f-aae2-03407859cfea" />
  <img width="250" alt="BookLoop screenshot 2" src="https://github.com/user-attachments/assets/ed08f929-990a-4553-bfaa-0d6985bfe42f" />
  <img width="250" alt="BookLoop screenshot 3" src="https://github.com/user-attachments/assets/0551d07b-df11-4f6b-901c-c1808f8b14e6" />
</p>

## Main features

- **Account**: sign-up, login, password reset and email confirmation.
- **Books**: search the books on campus, see their details, and add your own
  with a cover photo.
- **Borrowing**: ask for a book for 1, 2 or 3 weeks, with a meeting place and a
  message. The owner accepts or declines.
- **Loans**: follow due dates and late books, and mark a book as returned.
- **Shelf**: favourites, reading list and saved quotes.
- **Quote of the day**: the same for everyone, new every day.

## Architecture

```mermaid
flowchart LR
  subgraph app["Frontend: Flutter app"]
    UI["Screens<br/>lib/screens/"] <--> State["AppState: business logic<br/>lib/data.dart"]
  end
  subgraph fb["Backend: Firebase"]
    Auth["Authentication"]
    Rules["Security rules<br/>firestore.rules"] --> DB[("Cloud Firestore")]
  end
  State -- "sign-up, login" --> Auth
  State -- "reads and writes" --> Rules
  DB -. "live updates" .-> State
```

| Part | Technology | Where |
| --- | --- | --- |
| Frontend | Flutter, Dart | `lib/screens/`, `lib/widgets.dart`, `lib/theme.dart` |
| Business logic | Dart (`AppState`) | `lib/data.dart` |
| Backend | Firebase Authentication, Cloud Firestore | `firestore.rules`, `firebase.json` |
| Tests | `flutter_test` | `test/` |

## Backend: Firebase only

BookLoop has no server of its own. The app talks directly to Firebase:

| Firebase service | Used for |
| --- | --- |
| **Authentication** (email + password) | Sign-up, login, logout, session kept on the device, password reset by email link, email confirmation link, brute-force protection |
| **Cloud Firestore** (the database) | Profiles, books, borrow requests, loans, favourites, reading list, quotes, photos |
| **Security rules** (`firestore.rules`) | Who may read and write what: they replace the server's checks |

There is no separate DBMS (no SQLite, no MongoDB): Firestore *is* the database.
Everything runs on the free **Spark** plan. Photos are shrunk on the phone and
stored in Firestore (`images/`), because Cloud Storage now requires the paid
Blaze plan.

### Data model

| Path | Contents | Who can read / write |
| --- | --- | --- |
| `users/{uid}` | name, year, genres, library-card number, avatar | read: signed-in students · write: the student |
| `users/{uid}/private/data` | email, phone, favourites, reading list, liked daily quotes | the student only |
| `users/{uid}/quotes/{id}` | saved quotes | the student only |
| `books/{id}` | a book on campus; `loan` is set while it is out | read: everyone (the login screen counts them) · write: the owner |
| `requests/{id}` | borrow requests | the two students; the owner accepts or declines, the sender cancels |
| `loans/{id}` | accepted requests, with both phone numbers | the two students; the lender marks it returned |
| `images/{id}` | small JPEGs (max 750 KB) | read: signed-in students · write: the uploader |
| `meta/counters`, `meta/seed` | next library-card number; seed marker | read: everyone · write: rules-checked |

Requests, loans and books are live: when a friend asks for your book, it shows
up on your screen without refreshing.

### Main operations (API)

There are no custom HTTP endpoints. The app calls Firebase through its official
SDKs, and each action is a method of `AppState`:

| Action | Method | Firebase service |
| --- | --- | --- |
| Create an account | `signUp` | Authentication, then `users` |
| Log in / log out | `logIn`, `logOut` | Authentication |
| Reset a password | `requestPasswordReset` | Authentication |
| Confirm an email | `sendVerification` | Authentication |
| Add / remove a book | `lendBook`, `removeBook` | `books`, `images` |
| Pause or resume lending | `setLending` | `books` |
| Ask for a book / cancel | `sendRequest`, `cancelRequest` | `requests` |
| Accept or decline | `answer` | `requests`, plus `loans` and `books` if accepted |
| Return a book | `markReturned` | `loans`, `books` |
| Save / remove a quote | `addQuote`, `removeQuote` | `users/{uid}/quotes` |

Accepting a request updates the request, the loan and the book in one batch:
either everything is saved or nothing is.

### Behaviour

- A new account starts empty: no quotes (except the quote of the day, which
  you can save), no requests, no loans, no books.
- The first account ever created writes 8 demo students and 29 campus books
  (`lib/seed.dart`). Demo students cannot log in, so their books are lent at
  once when requested, and the borrower marks them returned.
- **Email check** at sign-up, on the phone: syntax, then a DNS lookup (MX,
  falling back to A/AAAA) so `name@thing-that-doesnt-exist.com` is refused,
  plus typo hints (`gmial.com → gmail.com`). Nothing is emailed until the
  student taps **Verify my email**; the app then waits for the link to be
  opened and confirms by itself.
- **Lending and borrowing need a confirmed email**, in the app and in
  `firestore.rules`. Browsing, favourites, reading list and quotes don't.
- **Android backup is off**, so a fresh install always starts on the welcome
  page. Updating the app keeps you logged in.
- **Quote of the day** is picked from public-domain quotes by calendar date, so
  it is the same for everyone and changes at 00:00 (midnight timer, re-checked
  when the app comes back to the foreground).

## Installation

You need [Git](https://git-scm.com) and [Flutter](https://docs.flutter.dev/get-started/install)
3.44 or later (Dart 3.12.2+), plus Android Studio with the Android SDK for
Android, or Chrome for the web. The app is configured for **Android and web**.

```powershell
git clone https://github.com/salemjabnoun/Bookloop-clean.git
cd Bookloop-clean
```

## Run the frontend

The repository already contains the settings of our online Firebase project, so
the app runs without any backend setup. An internet connection is required.

```powershell
flutter pub get
flutter devices          # lists the connected phones, emulators and browsers
flutter run              # add "-d chrome" to run in the browser
```

To build the Android app:

```powershell
flutter build apk --release
```

The file is created at `build/app/outputs/flutter-apk/app-release.apk`.

## Run the backend

The backend is hosted by Firebase: there is no server to start. Choose one of
these options only if you want your own backend.

### Option A: on your PC, with the Firebase emulators

No Firebase account or project is needed. Install
[Node.js](https://nodejs.org) and Java 21+ (the one inside Android Studio
works), then:

```powershell
npm install -g firebase-tools
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
firebase emulators:start --project demo-bookloop
```

Leave it running and start the app in a second terminal:

```powershell
flutter run -d chrome --dart-define=USE_EMULATOR=true
```

http://localhost:4000 shows the accounts and documents. The data is erased when
the emulators stop.

### Option B: online, with your own Firebase project

Follow [FIREBASE.md](FIREBASE.md) to create the project, enable Authentication
and Firestore, and connect the app. This command then deploys the security
rules:

```powershell
firebase deploy --only firestore --project YOUR-PROJECT-ID
```

## Tests

```powershell
flutter test       # models, daily quote, Firebase error messages, email syntax
```

## Brand 

`assets/brand/` holds the logo (SVG + PNG, dark and light tiles): an open book
inside a circular arrow, the loop a book travels when it is lent, read,
returned and lent again. The same mark is drawn in code by `lib/logo.dart` and
is used for the web favicon/PWA icons and the Android/iOS launcher icons.
