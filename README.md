# Encrypted Chat — AES Messaging on Android

![Android](https://img.shields.io/badge/Android-Java-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Realtime%20DB%20%7C%20Storage-FFCA28?logo=firebase&logoColor=black)
![AES-256](https://img.shields.io/badge/Crypto-AES--256-blueviolet)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A real-time one-to-one chat app for Android that **encrypts text and image messages with AES-256** before they are stored in Firebase. It has a side-by-side view of the **ciphertext stored in the database** and the **decrypted conversation**, which makes it a hands-on demonstration of symmetric encryption in a real messaging flow.

---

## Features

- **Authentication**: register and log in with Firebase Authentication.
- **User directory and chat list**: tabbed home screen (*Chats*, *Users*, *Profile*) with avatars loaded through Glide/Picasso.
- **Real-time messaging** on Firebase Realtime Database listeners.
- **AES encryption** of every text message and image URL before upload.
- **Encrypted view**: a dedicated screen shows exactly what is persisted (Base64 ciphertext), next to the readable conversation.
- **Image sharing** through Firebase Storage.
- Sent/received chat bubbles, timestamps and profile pictures.

## How the encryption works

```
plaintext ──► SHA-256(user secret) ──► 256-bit AES key
    │                                        │
    └──────────────► AES encrypt ◄───────────┘
                         │
                    Base64 encode ──► Firebase Realtime Database
```

```java
private SecretKeySpec generateKey(String password) throws Exception {
    MessageDigest digest = MessageDigest.getInstance("SHA-256");
    byte[] key = digest.digest(password.getBytes(StandardCharsets.UTF_8));
    return new SecretKeySpec(key, "AES");          // 256-bit key
}
```

## Architecture

| Layer | Components |
|-------|------------|
| UI | `StartActivity`, `LoginActivity`, `RegisterActivity`, `MainActivity` (ViewPager with `ChatsFragment`, `UsersFragment`, `ProfileFragment`), `MessageActivity`, `EncryptedMessageActivity` |
| Adapters | `UserAdapter`, `MessageAdapter`, `EncryptedMessageAdaptor` (RecyclerView) |
| Model | `User`, `Chat`, `Chatlist` |
| Backend | Firebase Auth · Realtime Database (`Users`, `Chats`, `Chatlist`) · Storage (images) |

## Security notes and roadmap

This is an **educational project**. The current design intentionally stores both the ciphertext and the readable message, so the two can be compared on screen. A production messenger would need the following changes:

| Current behaviour | Production-grade approach |
|-------------------|---------------------------|
| Plaintext stored next to ciphertext for the comparison view | Store **only** ciphertext and decrypt on device |
| Per-user secret stored in the database | **End-to-end key exchange** (X25519/ECDH), with private keys kept in the **Android Keystore** |
| `Cipher.getInstance("AES")` defaults to ECB mode | **AES-256-GCM** with a random 96-bit IV per message (confidentiality + integrity) |
| Key = SHA-256(secret) | **PBKDF2 / Argon2** with a random salt for password-derived keys |
| No database security rules in the repo | Firebase **Security Rules** restricting each chat to its two participants |

## Run it

1. Clone the repo and open it in **Android Studio**.
2. Create a Firebase project, add an Android app with package `com.soham.encryptedchatapplication`, and enable **Email/Password Auth**, **Realtime Database** and **Storage**.
3. Download your `google-services.json` into `app/`. See [`app/google-services.json.example`](app/google-services.json.example) for the expected shape. The real file is git-ignored.
4. Build and run on a device or emulator (minSdk 21).

## Tech stack

Java · Android SDK 30 · AndroidX · Material Components · Firebase Auth / Realtime Database / Storage · Glide · Picasso · CircleImageView · `javax.crypto`

## License

[MIT](LICENSE) © Sohan Chandra
