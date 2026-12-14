# FlashKart

An Android grocery shopping application built with Kotlin and Jetpack Compose featuring category/item browsing, cart management, promotional offers, and Firebase Phone OTP authentication.

## Tech Stack
- **Language & UI:** Kotlin, Jetpack Compose, Material 3, Navigation Compose
- **Architecture & Async:** MVVM (`ViewModel`, `StateFlow`), Kotlin Coroutines
- **Networking & Serialization:** Retrofit 2, Kotlinx Serialization
- **Backend Services:** Firebase Authentication (Phone OTP), Firebase Realtime Database

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/Chinmay0608/FlashKart.git
   ```
2. Open the project in **Android Studio** (JDK 11+, Compile/Target SDK 35, Min SDK 24).
3. Ensure `app/google-services.json` matches your Firebase project configuration.
4. Sync Gradle and run the `app` configuration on an emulator or Android device.

## License
MIT License — see [LICENSE](LICENSE).
