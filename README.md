# Slyce

Slyce is the customer mobile app for a health-focused food ordering platform, built with Flutter. Instead of just ordering food, users set up a nutrition profile (weight, height, activity, allergies, diet preferences) and get meals and recommendations that actually fit them. There's also an in-app assistant that helps with questions and suggests meals.

## What it does

- Sign up and sign in, with the session kept so you don't log in every time
- Onboarding to set gender, weight, height, activity level, allergies and food preferences
- Browse nearby and top-rated restaurants and their menus
- View meal details with sizes and nutrition info
- Search for meals near you
- Cart, quantity changes and checkout
- Order history and order details
- Meal subscriptions and managing your active ones
- Profile: account info, saved addresses with a map picker, and weight tracking over time
- An assistant that answers questions and gives meal recommendations based on your profile

## Built with

- Flutter / Dart (SDK ^3.10.1)
- GetX for state management, routing and dependency injection
- Dio for networking
- flutter_secure_storage for tokens
- google_fonts (Inter), fl_chart for charts, flutter_map + latlong2 for maps

## Project layout

The code is organized by feature. Each feature usually has its own screens, controllers, repositories and models.

```
lib/
  main.dart            app entry point and routes
  core/                shared code (network, storage, theme, constants, utils)
  features/
    auth/              sign in / sign up
    onboarding/        profile setup steps
    home/              restaurants, menus, meal details
    search/            meal search
    cart/              cart and checkout
    order/             order history and details
    subscribe/         meal subscriptions
    profile/           account, addresses, weight history
    ai_chat/           assistant chat and recommendations
  widgets/             shared reusable widgets
```

## Backend

The app connects to two services. You'll find the URLs in the constants files:

- Main REST API: `lib/core/constants/api_endpoints.dart` (auth, customers, addresses, cart, orders, menus, restaurants, subscriptions). This is a customer-only client.
- Assistant service: `lib/core/constants/ai_endpoints.dart` (`/chat`, `/recommend`, chat history).

If you're running your own backend, change the base URLs in those two files.

## Running the project

You need the Flutter SDK installed. Then:

```bash
git clone https://github.com/hasabo8/Slyce.git
cd Slyce
flutter pub get
flutter run
```

To build a release:

```bash
flutter build apk --release      # Android
flutter build ios --release      # iOS
```

To regenerate the launcher icons after changing them:

```bash
dart run flutter_launcher_icons
```

## Notes

Colors and typography follow the Slyce Figma design (cream background #FCF7ED, green #4CB050, Inter font).

## Author

youssef hasabo

## License

Private project, not published to pub.dev.
