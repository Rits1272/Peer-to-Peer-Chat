# P2P
A Peer to Peer Messaging App

Here is the demo of the application: https://drive.google.com/file/d/1Hp2EL1ZoHcfEegwqka0MNKMZK3jcPLCb/view

## Prerequisites

Before running the project, ensure you have the following installed:

- **Node.js** (LTS version recommended)
- **npm** or **yarn**
- **Java Development Kit (JDK)**: Version 17 is recommended for recent React Native versions. Ensure `JAVA_HOME` is set.
- **Android Studio & Android SDK**:
  - Install the Android SDK Platform-Tools and ensure `adb` is in your system PATH.
  - Set up an Android Virtual Device (AVD) or connect a physical Android device.
- **Xcode** (macOS only): Required for iOS development.
- **CocoaPods** (macOS only): Required for iOS dependencies (`sudo gem install cocoapods`).

## Installation

1.  Navigate to the project directory:

    ```bash
    cd p2p
    ```

2.  Install the dependencies:

    ```bash
    npm install
    # or
    yarn install
    ```

    > **Note:** If you encounter dependency conflicts, try running with `--legacy-peer-deps`.

3.  (iOS only) Install Pods:

    ```bash
    cd ios && pod install && cd ..
    ```

## Running the Application

This application requires both a signaling server and the React Native client to be running.

### 1. Start the Signaling Server

In a separate terminal window, start the socket server:

```bash
cd p2p
node server.js
```

The server will start on port `9000`.

### 2. Start the Metro Bundler

In another terminal window, start the Metro bundler:

```bash
cd p2p
npm start
```

### 3. Run on Device/Emulator

#### Android

Make sure your Android emulator is running or a device is connected.

```bash
cd p2p
npm run android
```

#### iOS (macOS only)

```bash
cd p2p
npm run ios
```

## Troubleshooting

- **`adb` not recognized**: Ensure the path to `platform-tools` is added to your system's PATH environment variable.
- **`JAVA_HOME` is not set**: Set the `JAVA_HOME` environment variable to your JDK installation path.
- **Metro Bundler Issues**: If you see errors related to `@react-native/metro-config`, ensure you have run `npm install` as this dependency was recently added.
