<img src=".github/banner.jpg" alt="Kantongku: five pockets, each with its own balance" width="100%">

# Kantongku

Kantong means pocket. You wouldn't keep rent money and coffee money in the same one, so this app doesn't either: General, Emergency, Payment, Education and Gopay each hold their own balance.

<img src="screenshot/banner.jpg" alt="Kantongku screens" width="100%">

**Walking through it**

1. Three intro pages, then sign in or sign up, with form validation
2. Home: the total of everything, and what moved recently
3. Pockets: split into payments and savings. Open one for card details or to see how far a saving target has come
4. History, for when you wonder where it went
5. QR: scan someone's code or show your own

**The money isn't real.** Balances, cards and transactions are JSON files in `lib/assets/json`. There is no backend, and you can't add or edit anything yet. This is the UI, waiting for the rest.

To look around: `flutter pub get`, then `flutter run`. QR codes come from `qr_flutter` and `qr_code_scanner`, the target rings from `percent_indicator`.
