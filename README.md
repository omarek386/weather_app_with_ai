<div align="center">

<!-- Brand Hero Banner: Navy #21384A -> Blue #396685 -> Teal #79ADAD -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=220&section=header&text=Weather%20App%20with%20AI&fontSize=46&fontColor=FFFFFF&fontAlignY=38&desc=Flutter%20Clean%20Architecture%20%E2%80%A2%20WeatherAPI%20%E2%80%A2%20Firebase%20Auth%20%E2%80%A2%20Flask%20ML&descSize=16&descAlignY=58&descColor=E6F1F1" alt="Weather App with AI Banner" />

<br />

<!-- Unified Brand Tech Badges -->
<p>
  <img src="https://img.shields.io/badge/Flutter-Cross--Platform-21384A?style=for-the-badge&logo=flutter&logoColor=79ADAD" alt="Flutter Cross-Platform" />
  <img src="https://img.shields.io/badge/Dart-%3E%3D3.0.0%20%3C4.0.0-396685?style=for-the-badge&logo=dart&logoColor=FFFFFF" alt="Dart SDK >=3.0.0 <4.0.0" />
  <img src="https://img.shields.io/badge/Firebase-Auth-21384A?style=for-the-badge&logo=firebase&logoColor=79ADAD" alt="Firebase Auth" />
  <img src="https://img.shields.io/badge/Weather%20Data-WeatherAPI.com-396685?style=for-the-badge&logo=icloud&logoColor=FFFFFF" alt="WeatherAPI.com" />
</p>
<p>
  <img src="https://img.shields.io/badge/Python-Flask%20ML%20API-21384A?style=for-the-badge&logo=flask&logoColor=79ADAD" alt="Python Flask ML API" />
  <img src="https://img.shields.io/badge/ML-scikit--learn%20RandomForest-396685?style=for-the-badge&logo=scikitlearn&logoColor=FFFFFF" alt="scikit-learn RandomForest" />
  <img src="https://img.shields.io/badge/State-BLoC%20%2F%20Cubit-21384A?style=for-the-badge&labelColor=396685" alt="BLoC / Cubit" />
  <img src="https://img.shields.io/badge/Architecture-Clean%20Architecture-79ADAD?style=for-the-badge&labelColor=21384A" alt="Clean Architecture" />
</p>

<br />

<!-- Quick Navigation -->
<p>
  <a href="#overview">Overview</a> &nbsp;&bull;&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;&bull;&nbsp;
  <a href="#features">Features</a> &nbsp;&bull;&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;&bull;&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;&bull;&nbsp;
  <a href="#getting-started">Getting Started</a> &nbsp;&bull;&nbsp;
  <a href="#project-structure">Project Structure</a>
</p>

</div>

---

## Overview

**Weather App with AI** (`weather_app`) is a cross-platform Flutter weather application built on **Clean Architecture** and **BLoC/Cubit**, paired with a **Python Flask** machine learning API.

It combines **Firebase Email/Password Authentication**, **GPS-driven and searchable 3-day forecasts** from [WeatherAPI.com](https://www.weatherapi.com/), and an automated **scikit-learn `RandomForestClassifier`** backend that derives five binary meteorological indicators from live forecast data to predict whether conditions are suitable for going outside.

| Component | Implementation in Repository |
| :--- | :--- |
| **Client App** | Flutter (`pubspec.yaml` package `weather_app`, Dart SDK `>=3.0.0 <4.0.0`) |
| **Weather Provider** | WeatherAPI.com v1 (`forecast.json` 3-day forecast & `search.json` autocomplete) |
| **Authentication** | Firebase Auth (Email/Password sign-up, verification check, sign-in, sign-out, password reset) |
| **AI Prediction API** | Local Python Flask server (`app.py`, port `5001`) serving `random_forest_model.pkl` |
| **Platform Targets** | Android, iOS, Web, Windows, macOS, Linux |

---

## Screenshots

<div align="center">

<table>
  <tr>
    <th align="center">Weather Home</th>
    <th align="center">Weather Search</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/adc9751e-e0bd-4ad5-a5fa-0af007e05c98" width="240" alt="Weather Home Screen" />
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5bcccfec-a509-4e9d-8b3e-436e4e65b533" width="240" alt="Weather Search Screen" />
    </td>
  </tr>
</table>

<table>
  <tr>
    <th align="center">Auth Welcome</th>
    <th align="center">Login Screen</th>
    <th align="center">Sign Up Screen</th>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/43e11c26-da9a-4572-b96f-2f6e151f5e01" width="200" alt="Auth Welcome Screen" />
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/c51b2be4-5859-491e-a9c0-413e3074d860" width="200" alt="Login Screen" />
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/e09e3272-86a4-4975-8dad-0db04f8ccdc3" width="200" alt="Sign Up Screen" />
    </td>
  </tr>
</table>

</div>

---

## Features

### Weather Forecasting & Adaptive UI
- **3-Day Forecast**: Queries WeatherAPI `forecast.json` (`days: 3`) via `Dio` and displays the current city, average temperature (`°C`), local weekday and date, plus a horizontal 3-day forecast strip (`ForecastDays`) with condition icons.
- **Daily Metrics & Astronomy**: Displays daily rain indicator and min/max temperatures (`TodayStatus`), alongside dedicated sunrise (`SunRiseBox`) and sunset (`SunSetBox`) cards.
- **Time-of-Day Visuals**: Adapts the background artwork (`day_background.jpeg`, `sunset_background.jpeg`, `night_background.png`) and condition icon (`clear_state.png`, `sunset.png`, `night_state.png`) based on the location's local time relative to sunrise and sunset (`ShowData.checkTime`).

### Location Search & GPS Geolocation
- **Live Autocomplete Search**: `SearchScreen` (`CountrySearchBar` + `SuggestionsBox`) queries WeatherAPI `search.json` as you type, showing matching city and country suggestions or navigating directly on submit.
- **Automatic GPS Detection**: When opened without an explicit city argument, `WeatherRepositoryImpl` fetches the device's coordinates via `Geolocation.getCurrentPosition()` (`geolocator`) and passes `latitude,longitude` to WeatherAPI.
- **Permission & Service Recovery**: Handles disabled location services (`506`), denied or permanently denied permissions (`505`), and settings launch failures (`507`) with in-app recovery buttons to request permission, open app/location settings, or retry.

### AI Weather Prediction (Flask + Random Forest)
- **Automatic Post-Forecast Inference**: Right after weather data loads in `WeatherCubit.fetchWeatherForecast`, the app extracts 5 binary weather features (`AiPramsModel`) and calls the Flask ML API (`POST /predict`).
- **Outdoor-Suitability Banner**: `AiWidget` displays the model's binary output on `HomeScreen` — either *"It is Good Day To Go Outside"* (`1`) or *"It is not a Good Day To Go Outside"* (`0`).
- **Resilient Model Loading**: `app.py` loads `random_forest_model.pkl` and runs a startup compatibility check; if pickle loading fails due to `scikit-learn` version mismatch, `load_or_create_model()` automatically trains and saves a compatible `RandomForestClassifier`.

### Authentication & Session Management
- **Firebase Email/Password Auth**: Supports user registration with display name (`RegisterUsecase`), email verification dispatch (`VerifyEmailUsecase`), sign-in enforcing verified email status (`SignInUsecase`), sign-out (`SignOutUsecase`), and password reset (`ResetPasswordUsecase`).
- **Client-Side Validation & Feedback**: Validates email format (`emailValidator`), username presence, and password rules (lowercase, uppercase, digit, and `>= 8` characters via `passwordValidator`), paired with loading overlays (`modal_progress_hud_nsn`) and alert dialogs (`stylish_dialog`).
- **Persisted Session Routing**: Stores the signed-in user key in `SharedPreferences` (`AppPreferences` / `CacheKeys.userKey`) so `MyApp` routes returning users directly to `HomeScreen` and signed-out users to `AuthHomeScreen`.

### Theming, Localization & Responsive Foundation
- **Theme & Locale Cubits**: `ThemeCubit` (`light`, `dark`, `system`) and `LocaleCubit` (`en`, `ar`) persist user preferences in `SharedPreferences`; `EasyLocalization` loads `assets/lang/en.json` and `assets/lang/ar.json` with `en` as fallback.
- **Responsive Scaling**: Uses `ScreenUtilInit` (`designSize: Size(375, 812)`, `minTextAdapt: true`, `splitScreenMode: true`) and `AppTheme` (`lightTheme` and `darkTheme` using the `Nunito` font family).

---

## Tech Stack

### Flutter Client (`pubspec.yaml`)

| Category | Packages & Tools |
| :--- | :--- |
| **Framework & SDK** | Flutter (`3.32.2` noted in `pubspec.yaml`), Dart SDK `>=3.0.0 <4.0.0` |
| **State Management & DI** | `flutter_bloc`, `equatable`, `get_it`, `dartz` |
| **Networking & Persistence** | `dio`, `shared_preferences` |
| **Firebase** | `firebase_core`, `firebase_auth` |
| **Location Services** | `geolocator`, `geocoding` |
| **UI & Formatting** | `flutter_screenutil`, `google_fonts`, `intl`, `easy_localization`, `modal_progress_hud_nsn`, `stylish_dialog`, `cached_network_image`, `flutter_svg`, `lottie`, `animate_do`, `flutter_animate`, `animator`, `cupertino_icons` |
| **Serialization & Dev Tooling** | `json_annotation`, `freezed_annotation`, `build_runner`, `json_serializable`, `freezed`, `bloc_test`, `mockito`, `flutter_lints` |

### AI / ML Backend (`app.py`, `start_server.py`, `recreate_model.py`, `test_api_client.py`)

| Category | Packages & Tools |
| :--- | :--- |
| **Web API** | Python 3, `Flask` (`host='0.0.0.0'`, `port=5001`) |
| **Machine Learning** | `scikit-learn` (`RandomForestClassifier`), `NumPy`, `pickle` |
| **API Verification** | `requests` (used by `test_api_client.py`) |

---

## Architecture

The Flutter app follows **Clean Architecture** organized by feature (`auth`, `weather`, `splash`, `onboarding`) with shared infrastructure under `lib/core/`. Dependencies are registered centrally in [`lib/core/services/service_locator.dart`](lib/core/services/service_locator.dart) using `GetIt` (`sl`), and route transitions are handled by [`lib/core/routing/app_router.dart`](lib/core/routing/app_router.dart).

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#21384A', 'primaryTextColor': '#FFFFFF', 'primaryBorderColor': '#79ADAD', 'lineColor': '#79ADAD', 'secondaryColor': '#396685', 'tertiaryColor': '#162633', 'background': '#0D1117', 'mainBkg': '#21384A', 'clusterBkg': '#162633', 'clusterBorder': '#396685', 'titleColor': '#79ADAD', 'edgeLabelBackground': '#21384A'}}}%%
flowchart TB
    subgraph Presentation["Presentation Layer (UI & BLoC / Cubit)"]
        UI["Screens & Widgets<br/>HomeScreen • SearchScreen • AuthHomeScreen • LoginScreen • SignUpScreen"]
        Cubits["State Management<br/>WeatherCubit • AuthCubit • ThemeCubit • LocaleCubit"]
        UI <--> Cubits
    end

    subgraph Domain["Domain Layer (Business Logic)"]
        UseCases["Use Cases<br/>GetWeatherForecast • GetAutoCompleteSuggestions • GetAiPredict<br/>LocationPermission UseCases • Auth UseCases"]
        Repos["Repository Contracts & Entities<br/>WeatherRepository • AIRepository • LocationPermissionRepository • AuthRepository"]
        UseCases --> Repos
    end

    subgraph Data["Data Layer (Implementations & Sources)"]
        RepoImpl["Repository Implementations<br/>WeatherRepositoryImpl • AIRepositoryImpl<br/>LocationPermissionRepositoryImpl • AuthRepositoryImpl"]
        DS["Data Sources & Local Storage<br/>WeatherRemoteDatasource • AiRemoteDatasource<br/>FirebaseAuthDatasource • DioConsumer • AppPreferences"]
        RepoImpl --> DS
    end

    subgraph External["External Services & ML Backend"]
        WAPI["WeatherAPI.com v1<br/>forecast.json • search.json"]
        FB["Firebase Auth"]
        GPS["Device GPS<br/>Geolocator / Geocoding"]
        ML["Flask ML API (:5001)<br/>POST /predict → RandomForestClassifier"]
    end

    Cubits --> UseCases
    Repos -. implemented by .-> RepoImpl
    DS --> WAPI
    DS --> FB
    DS --> GPS
    DS --> ML

    classDef navy fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    classDef blue fill:#396685,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    classDef teal fill:#1C3F4D,stroke:#79ADAD,stroke-width:2px,color:#E6F4F4

    class UI,Cubits navy
    class UseCases,Repos,RepoImpl,DS blue
    class WAPI,FB,GPS,ML teal
```

### AI Prediction Pipeline & Endpoints

When `WeatherCubit.fetchWeatherForecast()` succeeds, it immediately invokes `fetchAiPrediction(forecast)`. `AIRepositoryImpl._extractAiParamsFromWeather()` transforms the live `WeatherForecastModel` into a 5-element binary vector and sends it to the Flask API:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#21384A', 'primaryTextColor': '#FFFFFF', 'primaryBorderColor': '#79ADAD', 'lineColor': '#79ADAD', 'secondaryColor': '#396685', 'edgeLabelBackground': '#21384A'}}}%%
flowchart LR
    A["WeatherAPI<br/>forecast.json"] --> B["AIRepositoryImpl<br/>Feature Extraction"]
    B --> C["5 Binary Features<br/>[isRainy, isSunny, isHot, isMild, isNormal]"]
    C --> D["POST /predict<br/>Flask (:5001)"]
    D --> E["RandomForestClassifier<br/>random_forest_model.pkl"]
    E --> F["AiWidget<br/>1: Good Day • 0: Not Good"]

    classDef stepNavy fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    classDef stepBlue fill:#396685,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    class A,C,E stepNavy
    class B,D,F stepBlue
```

#### Extracted Feature Vector (`AiPramsModel`)

| Index | Feature | Condition Evaluating to `1` (`lib/features/weather/data/repositories/ai_repository_impl.dart`) |
| :---: | :--- | :--- |
| `0` | `isRainy` | `precipMm > 0.1`, `dailyWillItRain == 1`, `dailyChanceOfRain > 50`, or condition contains `rain`, `shower`, `drizzle`, or `storm` |
| `1` | `isSunny` | Daytime (`isDay == 1`) and condition is `sunny`/`clear`, or `partly cloudy` with `cloud < 30`, or `cloud < 20` |
| `2` | `isHot` | `tempC > 30.0` or `maxtempC > 32.0` |
| `3` | `isMild` | `18.0 <= tempC <= 28.0`, `maxtempC <= 30.0`, and `mintempC >= 15.0` |
| `4` | `isNormal` | `isRainy == 0`, `isHot == 0`, and `isMild == 1` |

#### Flask ML API Endpoints (`app.py`)

| Method | Endpoint | Description |
| :---: | :--- | :--- |
| `GET` | `/` | Service welcome string (`"Welcome to the ML Prediction API!"`) |
| `GET` | `/test` | Health check returning `status` and `model_loaded` boolean |
| `GET` | `/predict/help` | Returns expected JSON schema and an example `curl` command |
| `POST` | `/predict` | Accepts `{"features": [0, 1, 1, 0, 0]}` and returns `{"prediction": [...], "probabilities": [...]}` |

---

## Getting Started

### Prerequisites

- **Flutter SDK** with Dart `>=3.0.0 <4.0.0`
- **Python 3** & `pip` (for the Flask ML prediction server)
- **WeatherAPI.com account** for an API key ([weatherapi.com](https://www.weatherapi.com/))
- **Firebase project** with **Email/Password Authentication** enabled ([console.firebase.google.com](https://console.firebase.google.com/))

---

### 1. Clone the Repository & Install Flutter Dependencies

```bash
git clone https://github.com/omarek386/weather_app_with_ai.git
cd weather_app_with_ai
flutter pub get
```

If you modify JSON-serialized models under `lib/features/weather/data/models/`, regenerate `*.g.dart` files with:

```bash
dart run build_runner build --delete-conflicting-outputs
```

---

### 2. Configure API Keys, Firebase & Endpoints

Both `lib/core/constants/api_keys.dart` and `lib/firebase_options.dart` are listed in `.gitignore` and must be created locally before building.

#### A. WeatherAPI Key (`lib/core/constants/api_keys.dart`)

`WeatherRemoteDatasource` (`lib/features/weather/data/datasources/remote/weather_remote_datasource.dart`) reads `ApiKeys.weatherApiKey` and passes it as the `key` query parameter to `forecast.json` and `search.json`.

Create `lib/core/constants/api_keys.dart`:

```dart
class ApiKeys {
  static const String weatherApiKey = 'YOUR_WEATHERAPI_KEY_HERE';
}
```

#### B. Firebase Configuration (`lib/firebase_options.dart`)

`lib/main.dart` initializes Firebase via `DefaultFirebaseOptions.currentPlatform`. Configure Firebase with the FlutterFire CLI:

```bash
flutterfire configure
```

Ensure Email/Password authentication is enabled in your Firebase Console, and place your platform configuration files where required:
- Android: `android/app/google-services.json`
- iOS: `ios/Runner/GoogleService-Info.plist`

#### C. Location Permissions

- **Android**: `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, and `ACCESS_BACKGROUND_LOCATION` are already declared in `android/app/src/main/AndroidManifest.xml`.
- **iOS**: If targeting iOS, add `NSLocationWhenInUseUsageDescription` (and `NSLocationAlwaysAndWhenInUseUsageDescription` if needed) to `ios/Runner/Info.plist`.

#### D. AI Backend Endpoint (`lib/core/constants/endpoint_constants.dart`)

`EndpointConstants.aiBaseUrl` defaults to the Android emulator loopback address:

```dart
static const String aiBaseUrl = 'http://10.0.2.2:5001/';
```

- **Android Emulator**: Keep `http://10.0.2.2:5001/`.
- **Physical Device**: Replace `10.0.2.2` with your host machine's local network IP (e.g., `http://<YOUR_LAN_IP>:5001/`).
- **iOS Simulator / Desktop**: Use `http://localhost:5001/`.

---

### 3. Start the Python Flask ML Backend

```bash
# Create and activate a virtual environment
python3 -m venv .venv

# macOS / Linux
source .venv/bin/activate
# Windows
# .venv\Scripts\activate

# Install required Python packages
pip install flask scikit-learn numpy requests

# Start the server (checks dependencies and runs app.py on 0.0.0.0:5001)
python start_server.py
```

You can also run the server directly or verify the model and endpoints with the included scripts:

```bash
python app.py              # Run Flask server directly on port 5001
python test_setup.py       # Verify Python packages and random_forest_model.pkl loading
python recreate_model.py   # Recreate random_forest_model.pkl if sklearn versions differ
python test_api_client.py  # Exercise /, /test, /predict/help, and POST /predict
```

---

### 4. Run the Flutter Application

With the Flask server running and your keys configured:

```bash
flutter run
```

---

## Project Structure

```text
weather_app_with_ai/
├── lib/
│   ├── main.dart                           # Entry point (Firebase, EasyLocalization, GetIt, BLoC)
│   ├── app.dart                            # MaterialApp, ScreenUtilInit, ThemeCubit, initial route
│   ├── app_bloc_observer.dart              # Global BLoC lifecycle observer
│   ├── firebase_options.dart               # (gitignored — generated via `flutterfire configure`)
│   ├── core/
│   │   ├── constants/                      # app_constants, endpoint_constants, cache_keys, images,
│   │   │                                   # strings_constants, app_data_types (+ gitignored api_keys.dart)
│   │   ├── cubit/
│   │   │   ├── locale/                     # LocaleCubit & LocaleState (en / ar)
│   │   │   └── theme/                      # ThemeCubit & ThemeState (light / dark / system)
│   │   ├── errors/                         # ServerException & Failure models
│   │   ├── extensions/                     # Navigation, SizedBox, and Theme extensions
│   │   ├── network/                        # ApiConsumer, DioConsumer, AppInterceptors, StatusCode
│   │   ├── routing/                        # AppRouter & Routes definitions
│   │   ├── services/
│   │   │   ├── service_locator.dart        # GetIt dependency injection setup
│   │   │   ├── Locatoin/geolocation.dart   # Geolocator & Geocoding wrapper
│   │   │   ├── locale_service.dart
│   │   │   └── theme_service.dart
│   │   ├── theme/                          # AppColor & AppTheme (light/dark, Nunito)
│   │   └── utils/                          # AppPreferences (SharedPreferences), AppUtils, typedefs
│   └── features/
│       ├── auth/                           # Firebase Auth feature (Clean Architecture)
│       │   ├── data/                       # FirebaseAuthDatasource, AuthModel, AuthRepositoryImpl
│       │   ├── domain/                     # AuthEntity, AuthRepository, 5 auth use cases
│       │   └── presentation/               # AuthCubit, pages (auth_home, login, sign_up), validators, widgets
│       ├── weather/                        # Weather & AI prediction feature (Clean Architecture)
│       │   ├── data/                       # WeatherRemoteDatasource, AiRemoteDatasource, models (*.g.dart),
│       │   │                               # WeatherRepositoryImpl, AIRepositoryImpl, LocationPermissionRepositoryImpl
│       │   ├── domain/                     # Weather/Astro/Location/Permission entities, repositories, 6 use cases
│       │   └── presentation/               # WeatherCubit, HomeScreen, SearchScreen, AiWidget, forecast/astro widgets
│       ├── splash/                         # SplashScreen template
│       └── onboarding/                     # OnboardingScreen template
├── assets/
│   ├── images/                             # Day/sunset/night backgrounds & weather/sun icons
│   └── lang/                               # en.json & ar.json translation files
├── tool/
│   ├── generate_feature.dart               # CLI helper to scaffold a Clean Architecture feature
│   └── generate_project.dart               # CLI helper to scaffold the full project layout
├── app.py                                  # Flask ML prediction API (port 5001)
├── start_server.py                         # Dependency checker & Flask server launcher
├── recreate_model.py                       # Script to test/recreate random_forest_model.pkl
├── test_setup.py                           # Python environment & pickle model verification script
├── test_api_client.py                      # HTTP test client for Flask API endpoints
├── random_forest_model.pkl                 # Serialized scikit-learn RandomForestClassifier
├── test/                                   # Flutter widget test directory
├── android/  ios/  web/  windows/  macos/  linux/
├── firebase.json                           # FlutterFire platform mapping
├── analysis_options.yaml                   # Dart/Flutter lint rules
└── pubspec.yaml                            # Flutter dependencies & asset declarations
```

---

<div align="center">

<sub>Built by <strong>Omar Khalifa</strong> (<a href="https://github.com/omarek386">@omarek386</a>)</sub>

<br />

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,50:396685,100:21384A&height=110&section=footer" alt="Footer Wave" />

</div>
