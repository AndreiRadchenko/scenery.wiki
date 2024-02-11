## <span style="color: #aa0; ">Authentication screens</span>

Auth screens contain login and register form. On **Expo 50** I faced with problem [Keyboard Flickering on TextInput with secureTextEntry](https://github.com/facebook/react-native/issues/39411) on iOs devices. I tried next approaches to fix bug:

1. Solution with modifying react-native library and save modification with [patch-package](https://www.npmjs.com/package/patch-package). Leave TextInput with `secureTextEntry={isPasswordHidden}` prop.

   - **_Prof:_** Learn approach with node_modules modification. No needs in Password TextInput modification.

   * **_Cons:_** Keyboard still flickering though KeyboardAvoidingView doesn't

2. Refuse from `secureTextEntry={isPasswordHidden}` prop solve Keyboard Flickering problem. Cover TextInput with another Text that shows dots or chars according to `isPasswordHidden`

   - **_Prof:_** Simple implementation.

   * **_Cons:_** No cursor visible in upper Text

3. Implement function for handle input with \* and pass it to onTextChange. This is approach I've implemented.

   - **_Prof:_** No problem with cursor.

   * **_Cons:_** Relatively complicated implementation

### Code

 <details><summary>PasswordInput component</summary>

```js
const PASSWORD_MASK_CHAR = '*';

export const PasswordInput = ({
  maxLength = 31,
  error,
  placeholder = 'Password',
  value,
  onChangeText,
}) => {
  const [isPasswordHidden, setIsPasswordHidden] = useState(true);

  const handlePasswordChange = (newPass) => {
    pushToPassword(newPass, value, onChangeText, isPasswordHidden);
  };

  const getHiddenPassword = useCallback(() => {
    const inputTxt = value.substring(0);
    if (!inputTxt) {
      return '';
    }
    if (!isPasswordHidden) {
      return inputTxt;
    }
    return Array(inputTxt.length).fill(PASSWORD_MASK_CHAR).join('');
  }, [value, isPasswordHidden]);

  return (
    <Styled.PasswordWrapper>
      <Styled.Input
        maxLength={maxLength}
        isError={error}
        placeholder={placeholder}
        value={getHiddenPassword()}
        onChangeText={handlePasswordChange}
      />
      <Styled.Error>{error}</Styled.Error>
      <Styled.ShowPassword
        onPress={() => setIsPasswordHidden((prevState) => !prevState)}
      >
        {isPasswordHidden ? 'Show' : 'Hide'}
      </Styled.ShowPassword>
    </Styled.PasswordWrapper>
  );
};
```

</details>

 <details><summary>pushToPassword helper function</summary>

```js
// function for password hidden input store in formik value. When password input is
// hidden value contains *** and last character
export const pushToPassword = (
  newPass,
  formikPass,
  formikSetPass,
  isPasswordHidden
) => {
  if (newPass === '') {
    formikSetPass('');
    return;
  }
  if (!isPasswordHidden) {
    formikSetPass(newPass);
    return;
  } else {
    if (newPass.length > formikPass.length) {
      const newChar = newPass.substring(formikPass.length);
      formikSetPass(formikPass.concat(newChar));
      return;
    } else if (newPass.length < formikPass.length) {
      formikSetPass('');
      return;
    }
  }
};
```

</details>
