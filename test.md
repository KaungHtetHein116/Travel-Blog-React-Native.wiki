 <h2 align="center"><img align="center" src="https://yt3.ggpht.com/t5imAhVrYpWCeAbEfQYrcdAoVPxGHpzGxFgf5SHPJHqS0erV4OPbXDiL9NAXpoTiMTe896qQ8g=s900-c-k-c0x00ffffff-no-rj" height='50'/> Yoma Car Share 2.0</h2>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=React Native&message=framework&color=blue&style=plastic&logo=React" />
  <img src="https://img.shields.io/static/v1?label=JavaScript&message=language&color=blue&style=plastic&logo=JavaScript" />
  <img src="https://sonar.yomafleet.tech/api/project_badges/measure?project=carshare-mobile&metric=alert_status&token=squ_30b6162bb9694bdf4865a635601433558f37afe6" height="17"/>
  
</p>

---

## Download iOS/Android application

<p >
  <a href="https://apps.apple.com/app/id1457525782">
    <img alt="Download on the App Store" title="App Store" src="http://i.imgur.com/0n2zqHD.png" width="140">
  </a>

  <a href="https://play.google.com/store/apps/details?id=com.yomafleet.carshare">
    <img alt="Get it on Google Play" title="Google Play" src="http://i.imgur.com/mtGRPuM.png" width="140">
  </a>
</p>

---

## Built With

-   [React](https://reactjs.org) - A JavaScript library for building user interfaces
-   [React Native](https://facebook.github.io/react-native/) - A framework for building native applications using React and Javascript.
-   [React Context](https://reactjs.org/docs/context.html) - To allow us to manage state globally.
-   [React Navigation](https://reactnavigation.org) - To implement navigation functionality in a React Native application.
-   [AsyncStorage](https://github.com/react-native-async-storage/async-storage) - A key-value storage system to allow us persist data offline.
-   [Beacon Simulator](https://github.com/jaidis/react-native-ibeacon-simulator) - To advertise beacon.
-   [React Native Firebase](https://rnfirebase.io) - To support firebase cloud messenging services on both Android and iOS.
-   [Fast Image](https://github.com/DylanVann/react-native-fast-image) - To load faster and cache images.
-   [Action Sheet](https://github.com/ammarahm-ed/react-native-actions-sheet) - To provide modal presentational view.
-   [Date Picker](https://github.com/mmazzarolo/react-native-modal-datetime-picker) - Exposes a cross-platform interface for showing the native date-picker and time-picker inside a modal.
-   [React Native Boilerplate](https://github.com/thecodingmachine/react-native-boilerplate) - The boilerplate provides an optimized architecture for building solid cross-platform mobile applications through separation of concerns between the UI and business logic.
-   [Fastlane](https://fastlane.tools) - To automate development and release process.

---

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

---

## Prerequisites

-   [Node](https://nodejs.org/) >= 14
-   [npm](https://npmjs.com) >= 6

Please follow the instructions [here](https://reactnative.dev/docs/environment-setup) to setup your React Native development environment for your Develeopment OS and Target OS.

---

### Installation

Clone this project by using the following command

Via HTTPS:

```sh
$ git clone https://github.com/yomafleet/carshare-mobile-v2.0.git
```

Via SSH:

```sh
$ git clone git@github.com:yomafleet/carshare-mobile-v2.0.git
```

After completion of cloning the project, please use the following command to install the required dependencies.

```sh
$ npm install
```

---

### How to start

To start running the app in iOS simulator in development server, we need to run the following command to install the cocoapod dependency.

```sh
$ cd ios
$ pod install
$ cd ..
$ npm run ios:development
```

To start running the app in Android emulator in development server, please use the following command.

```sh
$ npm run android:development
```

---
