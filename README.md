# amaan-signing

Private backup of the Android signing keystore for the **Amaan (أمان)** app.

## What is in here

- `amaan-release.jks` — PKCS12 keystore. Alias: `amaan`. RSA 4096-bit, validity 10000 days.
  This is the key that signs Amaan release builds (parent and child apps).
- `amaan-release.jks` size: 4,278 bytes
- SHA-256: `fb4f90a56ad42600707edf1f4dd20adde0373e693f3cc2716b0729b596237093`

## The password is NOT in this repository

The keystore password is kept in the Instinct vault entry named
"Amaan release keystore (amaan-release.jks, alias amaan)".
No password file, `keystore.properties`, or `.env` is ever committed here — see `.gitignore`.

## Rules

- **This repository must stay PRIVATE. Never make it public, never fork it into a public repo, never add a public mirror.**
- A leaked keystore plus its password lets anyone publish an "update" that Android will install over the real Amaan app.
- If the keystore is ever lost, every future Amaan update needs the app to be uninstalled and reinstalled first.
- Keep this as the single offline-independent copy. Do not upload it to public file hosts.

## Restoring

1. Download `amaan-release.jks`.
2. Verify the SHA-256 above.
3. Read the password from the vault entry named above, then sign with:
   `apksigner sign --ks amaan-release.jks --ks-key-alias amaan --ks-pass file:<pw-file> --key-pass file:<pw-file> --out signed.apk app-release-unsigned.apk`

## ملاحظة بالعربي

ده مفتاح توقيع تطبيق أمان. المستودع ده **خاص** ومينفعش يتحوّل عام بأي شكل.
كلمة السر محفوظة في الخزنة باسم «Amaan release keystore (amaan-release.jks, alias amaan)»، ومش موجودة هنا.
