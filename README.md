# Map App (Android)

An Android app where you sign in, see a map of Stockholm, and save places on it. Every saved place is stored in Cloud Firestore and shows up on the map as a marker, in real time.

Built with Kotlin, Google Maps SDK for Android, Firebase Authentication and Cloud Firestore.

## Screenshots

| Login | Map |
|:---:|:---:|
| <img src="screenshots/login.png" alt="Login screen" width="260"> | <img src="screenshots/map.png" alt="Map screen centered on Stockholm" width="260"> |

## Features

- **Sign in and register** with email and password through Firebase Authentication
- **New users** are added to a `users` collection in Firestore
- **Map of Stockholm** opens after login, using the Google Maps SDK
- **Save a place**: tap the floating button to save the point in the center of the map
- **Live markers**: the app listens to the `locations` collection, so new places appear on the map right away, also when they are added from another device

## How it works

1. `LoginActivity` is the start screen. **save/open map** signs in an existing user, **register** creates a new account. Both open the map when they succeed.
2. `MapsActivity` loads a `SupportMapFragment` and moves the camera to Stockholm (59.3293, 18.0686) at zoom 12.
3. A Firestore snapshot listener on `locations` clears the map and draws one marker for every document.
4. The floating action button reads the camera's center point and writes it to Firestore as a new location with `name`, `lat`, `lng` and `createdAt`.

## Tech stack

- Kotlin
- Android SDK (min SDK 27, target SDK 36)
- XML layouts with View Binding
- Google Maps SDK for Android (`play-services-maps`)
- Firebase Authentication (email and password)
- Cloud Firestore
- Android Studio, Gradle (Kotlin DSL)

## Project structure

```
app/src/main/java/
├── LoginActivity.kt                    # Sign in and register
└── com/example/mapapp/
    └── MapsActivity.kt                 # Map, markers and saving places
app/src/main/res/layout/
├── activity_login.xml
└── activity_maps.xml
```

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/Nedakhalaj/MapAppAndroid.git
   ```

2. Open the project in Android Studio.

3. Get a Google Maps API key and add it to `local.properties` in the project root (this file is not committed):

   ```properties
   MAPS_API_KEY=your_api_key_here
   ```

4. Set up Firebase:
   - Create a Firebase project and add an Android app with the package name `com.example.mapapp`
   - Download your own `google-services.json` and put it in the `app/` folder
   - Turn on **Email/Password** sign-in in Firebase Authentication
   - Create a Cloud Firestore database

5. Build and run on an emulator or device with Google Play services.

## Future improvements

- Let the user give each saved place a name
- Show the user's own location on the map
- Use a location icon on the floating button
- Stop saving the password on the device and use the Firebase session to keep the user signed in
- Add a sign out button
