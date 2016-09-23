Magnet client is developed using [React Native](https://facebook.github.io/react-native/), which is a technology that allows the development of applications for Android and iOS using Web Technologies (JavaScript and React).

### Requirements:

- In order to start using React Native you need to install node (>=v5.11.0) and npm (>=3.8.6).
- You need the proper SDK/Tools for the platform you want to build magnet for:
    - Android SDK in the case of Android
    - xCode, an Apple Developer Account and a provisioned iOS device in the case of iOS
- Install react-native by: `npm install react-native react-native-cli -g`


### Downloading & Configuring Magnet

- Clone magnet-client project: `git clone git@github.com:mozilla-magnet/magnet-client.git && cd magnet`
- Install the required dependencies: `npm install`
- Start the development server: `npm start`

### Running magnet client

#### Android:

- Follow the ['running on device' instructions](https://facebook.github.io/react-native/docs/running-on-device-android.html#running-on-device)
- Run `react-native run-android`

#### iOS:

- Follow the ['running on device' instructions](https://facebook.github.io/react-native/docs/running-on-device-ios.html#content).

      NOTE: If you don't have a team certificate for the Mozilla organization choose your own developer certificate (or create one) and change the bundle identifier.

