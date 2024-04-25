# Splash Screen

[Expo Splash Screen](https://github.com/expo/expo/tree/main/packages/expo-splash-screen/#-installation-in-managed-expo-projects) | [app.json parameters](https://docs.expo.dev/versions/latest/config/app/#resizemode-3) | [White screen issue](https://stackoverflow.com/questions/64780275/at-using-expo-after-splash-screen-blinkflash-with-white-screen) | [Create splash and icon](https://buildicon.netlify.app/)

Splash screen is the initial screen users see when the app is launched, before it has loaded. Imported and started (prevented from closing) in app.js

`app.js`

```js
import * as SplashScreen from 'expo-splash-screen';

SplashScreen.preventAutoHideAsync();

export default function App() {
  const [fontsLoaded] = useFonts({
    'Roboto-Regular': require('./assets/fonts/roboto/Roboto-Regular.ttf'),
    'Roboto-Bold': require('./assets/fonts/roboto/Roboto-Bold.ttf'),
  });

  const onLayoutRootView = useCallback(async () => {
    if (fontsLoaded) {
      await SplashScreen.hideAsync();
    }
  }, [fontsLoaded]);

  if (!fontsLoaded) {
    return null;
  }

  return (
    <Provider store={store}>
      <GestureHandlerRootView style={{ flex: 1 }}>
        <BottomSheetModalProvider>
          <ActionSheetProvider>
            <NavigationContainer headerMode="none">
              <Main hideSplashScreen={onLayoutRootView} />
            </NavigationContainer>
          </ActionSheetProvider>
        </BottomSheetModalProvider>
      </GestureHandlerRootView>
    </Provider>
  );
}
```

`hideSplashScreen` passed to `<Main hideSplashScreen={onLayoutRootView} />` component and down to the router. There it bing called after auth isLoggedIn state become defined (isLoggedIn !== null). I did it to prevent show LoginScreen before posts screen in a case user has been authorized already.

`router.js`

```js
export const UseRoute = ({ hideSplashScreen, isLoggedIn }) => {
  if (isLoggedIn !== null) {
    hideSplashScreen();
    if (!isLoggedIn) {
      return (
          <AuthStack.Navigator
            initialRouteName={SCREEN.AUTH.LOGIN}
            screenOptions={{
              headerShown: false,
            }}
          >
            <AuthStack.Screen name={SCREEN.AUTH.LOGIN}>
              {(props) => <LoginScreen {...props} />}
            </AuthStack.Screen>
            <AuthStack.Screen name={STACK.REGISTRATION}>
              {(props) => <RegistrationScreen {...props} />}
            </AuthStack.Screen>
          </AuthStack.Navigator>
      );
    }
    ...
```

To avoid white screen between Splash and Login or Posts screen I'd made use trick with expo app.json parameters. Set backgroundColor of whole app to transparent:

`app.json`

```js
{
   "expo": {
      name: "MyAwesomeApp",
      backgroundColor: "#00000000"
   }
}
```

For android I used `android.splash.resizeMode: native` to prevent leap while splash showing.

`app.json`

```js
 "android": {
      "config": {
        "googleMaps": {
          "apiKey": "AIzaSyAGFn8i7iCiS1i-csHsLtpI1wloSrSYO4M"
        }
      },
      "jsEngine": "hermes",
      "splash": {
        "resizeMode": "native"
      },
```
