# AdvProg2-4: ChatApp for Android

Final part of the ChatApp series for Advanced Programming 2 (Bar-Ilan University, 2023). A native Android client in Java that talks to the same Node.js server as the web client, so web and mobile users can chat with each other.

![ChatApp on Android](https://github.com/GLPRL/AdvProg2-4/assets/116657293/a596ddb8-7148-494b-9e3d-e47b3dd4ea0d)

## Features

- Login, registration, contact list and chat screens
- Settings screen: light or dark theme, and the server address
- Local cache with Room, to cut requests to the server
- Push notifications for new messages through Firebase Cloud Messaging
- REST calls with Retrofit

## Layout

- `app/`: the Android app (Activities, Room DAO, API clients)
- `web/`: the web client and the Express/MongoDB server from [AdvProg2-3](https://github.com/GLPRL/AdvProg2-3), extended with Firebase notifications

## Run

1. Start the server (Node.js and a local MongoDB required):

   ```bash
   cd web/server
   npm install
   node app.js
   ```

2. Open the project in Android Studio and run it on an emulator or a phone.
3. In the app's settings, set the server address. From the Android emulator, the host machine is `http://10.0.2.2:5000`. The address must start with `http://`.

To build an APK, use **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

Profile pictures must be JPEG or PNG and at most 4000×4000.

## The series

1. [AdvProg2-1](https://github.com/GLPRL/AdvProg2-1): static UI
2. [AdvProg2-2](https://github.com/GLPRL/AdvProg2-2): React client
3. [AdvProg2-3](https://github.com/GLPRL/AdvProg2-3): server and client
4. **AdvProg2-4**: Android client (this repo)

Authors: Dekel Schreiber, Naor Gavrielov, Gal Pearl
