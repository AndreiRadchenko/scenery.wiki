# Node commands

Install nvm:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

Use node version 20.11.0 to get rid of deprecation warnings:

```bash
nvm install 20.11.0
nvm use 20.11.0
```

# EAS (expo application service) build

[Expo doc](https://docs.expo.dev/build/setup/)

## Use development build:

**Add error handling.**
Certain types of errors can provide more helpful error messages than the ones that ship by default with React Native. To turn this feature on, you need to import expo-dev-client at the top of the `App.{js|tsx}` or app/\_layout.tsx.

```js
import 'expo-dev-client';
```

Then, create local development app:

```js
$npx expo run:android
```

To local build prodaction app comment `import 'expo-dev-client';` and run:

```js
npx expo run:android --variant production
```

## eas build usage

[Build APKs for Android Emulators and devices](https://docs.expo.dev/build-reference/apk/) | [App version management](https://docs.expo.dev/build-reference/app-versions/#local-version-source)

Run builds locally or on your own infrastructure:

```bash
eas build --platform android --local
eas build --platform ios --local
```

By default `eas build` produces [Android App Bundle](https://developer.android.com/guide/app-bundle) (AAB/.aab). If you want .apk change eas.json

_eas.json_

```js
{
  "cli": {
    "version": ">= 7.1.2",
    "appVersionSource": "local" // <-- app version increment for deploy to app store
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "env": {
        "FIREBASE_API_KEY": "AIzaSyAGFn8i7iCiS1i-csHsLtpI1wloSrSYO4M",
        "FIREBASE_AUTH_DOMAIN": "scenery-53dd5.firebaseapp.com",
        "FIREBASE_PROJECT_ID": "scenery-53dd5",
        "FIREBASE_STORAGE_BUCKET": "scenery-53dd5.appspot.com",
        "FIREBASE_MESSAGING_SENDER_ID": "79662982640",
        "FIREBASE_APP_ID": "1:79662982640:web:98dfe37ad87fc22ecc6935"
      }
    },
    "preview": {
      "autoIncrement": true, // <-- app version increment for deploy to app store
      "developmentClient": false,
      "distribution": "internal",
      "android": {
        "buildType": "apk",
        "gradleCommand": ":app:assembleRelease"
      },
      "env": {
        "FIREBASE_API_KEY": "AIzaSyAGFn8i7iCiS1i-csHsLtpI1wloSrSYO4M",
        "FIREBASE_AUTH_DOMAIN": "scenery-53dd5.firebaseapp.com",
        "FIREBASE_PROJECT_ID": "scenery-53dd5",
        "FIREBASE_STORAGE_BUCKET": "scenery-53dd5.appspot.com",
        "FIREBASE_MESSAGING_SENDER_ID": "79662982640",
        "FIREBASE_APP_ID": "1:79662982640:web:98dfe37ad87fc22ecc6935"
      }
    },
  },
  "submit": {
    "production": {}
  }
}

```

Then run local build:

```js
eas build -p android --local --profile preview
```

_To install apk to the android emulator, drag and drop an apk file onto emulator screen._

# Use Expo Go

To use Expo Go and publish project on expo server you need to extend form expo/metro-config in `metro.config.js` If you use some exotic transformers you need to adjust config. Example for using `"react-native-svg-transformer"`

```js
const { getDefaultConfig } = require('expo/metro-config');

module.exports = (() => {
  const config = getDefaultConfig(__dirname);

  const { transformer, resolver } = config;

  config.transformer = {
    ...transformer,
    babelTransformerPath: require.resolve('react-native-svg-transformer'),
  };
  config.resolver = {
    ...resolver,
    assetExts: resolver.assetExts.filter((ext) => ext !== 'svg'),
    sourceExts: [...resolver.sourceExts, 'svg'],
  };

  return config;
})();
```

After making changes to app you want test through Expo Go run:

```js
$eas update
```

After that, new QR code will be generated in your expo project under new update.
