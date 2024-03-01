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
