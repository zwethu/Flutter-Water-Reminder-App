# Weather Cup

A Flutter app that tells you how much water to drink each day, and reminds you to drink it.

The goal comes from your body data and today's weather. On hot days, the goal goes up.

<img src="assets/images/mockup.png" width="280" alt="Weather Cup home screen with the daily goal, add water button and weather">

## Features

- **Personal water goal** from your weight and height
- **Weather based goal** that goes up when it is hot in your city
- **One tap logging** for each drink
- **Hourly reminders** between your wake time and sleep time
- **History** with a weekly bar chart and daily details
- **Account** with sign up, login, password reset and delete account
- **Cloud sync** of your data between the phone and Firestore

## How the goal works

1. Start with 33 ml for each kg of body weight.
2. Add or remove a little, based on BMI.
3. Add more when the temperature is 25°C or higher.
4. Add more when the "feels like" heat level is high.

If there is no weather data, the app uses only your body data.

This is a simple estimate, not medical advice.

## Tech stack

| Part | Used |
|---|---|
| App | Flutter, Dart |
| State management | Provider |
| Routing | go_router |
| Local storage | Hive |
| Login and cloud data | Firebase Auth, Cloud Firestore |
| Weather | [WeatherAPI.com](https://www.weatherapi.com/), saved on the phone for 24 hours |
| Reminders | flutter_local_notifications |

## Folders

```
lib/
  core/          routing, theme, helpers, shared widgets
  features/      one folder for each feature, like home, history and settings
  models/        user, daily intake and weather
  persistence/   save and read data with Hive
  services/      login, Firestore, weather and notifications
```

## Run it

You need Flutter with Dart 3.5.3 or newer.

Clone this repo, open the folder, then run:

```bash
flutter pub get
```

Then set up your own services:

1. **Firebase**: make a project, turn on Email/Password login and Firestore, then run `flutterfire configure`.
2. **Weather**: get a free key from [WeatherAPI.com](https://www.weatherapi.com/). Copy `env.example.json` to `env.json` and put your key in it. Git ignores `env.json`.

Start the app:

```bash
flutter run --dart-define-from-file=env.json
```

Use the same flag for `flutter build`. Without it, the app has no weather data.

If you change a Hive model, make the adapters again:

```bash
dart run build_runner build --delete-conflicting-outputs
```

## Author

[Zwe Thura Aung](https://github.com/zwethu)
