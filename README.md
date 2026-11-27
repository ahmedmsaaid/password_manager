# Password Manager

A Flutter app for storing account passwords, generating strong ones, and checking how strong your existing ones are.

*Built in 2024 as a learning project.*

## Features

- Phone-number sign-in with OTP verification
- Add, view, search and delete saved accounts
- **Password generator** with length and character-set options (numbers, letters, uppercase, special characters)
- **Strength analysis** screen across saved passwords
- Profile with photo upload
- Dark mode
- Arabic / English interface

## Stack

| Area | Choice |
|---|---|
| State | Bloc / Cubit (MVVM-style `view` / `view_model`) |
| Auth | Firebase phone authentication |
| Data | Cloud Firestore, Firebase Storage |
| Localization | `easy_localization` |
| UI | `flutter_screenutil`, shimmer loading states |

## Known limitation

Passwords are stored in Firestore without client-side encryption. That is fine for a demo and not acceptable for real use; the next step would be encrypting each record on the device with a key derived from a master password before it leaves the phone.

## Running it

```bash
flutter pub get
flutter run
```

You need your own Firebase project (`flutterfire configure`).
