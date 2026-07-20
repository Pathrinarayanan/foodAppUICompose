# Food delivery app (Compose)

Personal Android project: a food-delivery style app built while learning Jetpack Compose and common Android libraries.

## What I built

- Login / signup with Firebase Authentication
- Menu / restaurant-style screens fed by Retrofit
- Cart and wishlist-style flows
- Navigation between onboarding, auth, and home screens
- Dependency injection with Hilt
- Image loading with Coil

This is a portfolio / learning app (`com.example.fooddelivery`), not a production store listing.

## Stack

Kotlin · Jetpack Compose · Material 3 · Hilt · Retrofit · Firebase Auth · Coil · Navigation Compose · Coroutines

## Run locally

```bash
git clone https://github.com/Pathrinarayanan/foodAppUICompose.git
cd foodAppUICompose
```

1. Open in Android Studio
2. Add your own `google-services.json` under `app/` (do not commit secrets)
3. Sync Gradle and run on an emulator/device (API 24+)

```bash
./gradlew :app:assembleDebug
```

## Author

[Pathrinarayanan](https://github.com/Pathrinarayanan) · [Portfolio](https://bathri-f531b.web.app/)
