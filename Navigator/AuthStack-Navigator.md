## <span style="color: #aa0; ">Authentication screens</span>

Auth screens contain login and register form. On **Expo 50** I faced with problem [Keyboard Flickering on TextInput with secureTextEntry](https://github.com/facebook/react-native/issues/39411) on iOs devices. I tried next approaches to fix bug:

1. Solution with modifying react-native library and save modification with [patch-package](https://www.npmjs.com/package/patch-package). Leave TextInput with `secureTextEntry={isPasswordHidden}` prop.

   - **_Prof:_** Learn approach with node_modules modification. No needs in Password TextInput modification.

   * **_Cons:_** Keyboard still flickering though KeyboardAvoidingView doesn't

2. Refuse from `secureTextEntry={isPasswordHidden}` prop and solve Keyboard Flickering problem. Cover TextInput with another Text that shows dots or chars according to `isPasswordHidden`
