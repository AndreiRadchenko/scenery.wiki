# Take photo in react-native

<img src="./images/image-picker/action-sheet.PNG" width="180px"/> <img src="./images/image-picker/no-permission.jpg" width="180px"/> <img src="./images/image-picker/create-photo.PNG" width="180px"/> <img src="./images/image-picker/pick-image.PNG" width="180px"/>

I've used [expo-image-picker](https://www.npmjs.com/package/expo-image-picker) and [@expo/react-native-action-sheet](https://www.npmjs.com/package/@expo/react-native-action-sheet) to take photo or pick image for avatar on Registration screen, Profile screen and CreatePost screen.

To implement image-picker on CreatePost screen you need to do next steps:

1. Import dependencies:

```js
import { NoPermissionView } from '../../../../components/NoPermissionView';
import {
  useActionSheetMenu,
  usePermissions,
  useImagePickerActions,
} from '../../../../hooks';
```

2. To get permissions for Camera, Location and MediaLibrary I'v used `<NoPermissionView/>` component. Return it if no permission allowed.

```js
if (
  (requiredPermission === 'Camera' && !cameraPermission.granted) ||
  (requiredPermission === 'Location' && !locationPermission.granted) ||
  (requiredPermission === 'Media Library' && !mediaLibraryPermission.granted)
) {
  return (
    <NoPermissionView
      requiredPermission={requiredPermission}
      permission={permissionsList[requiredPermission].permission}
      requestPermission={permissionsList[requiredPermission].request}
    />
  );
}
```

3. Implement action sheet functionality and tailor it with photo and location state of screen component

```js
const [photo, setPhoto] = useState(null);
const [location, setLocation] = useState(null);

const {
  cameraPermission,
  mediaLibraryPermission,
  locationPermission,
  permissionsList,
} = usePermissions();

const { takePhoto, pickImage, requiredPermission, isLocationLoading } =
  useImagePickerActions({
    setPhoto,
    setLocation,
    cameraPermission,
    mediaLibraryPermission,
    locationPermission,
  });

const showActionSheetMenu = useActionSheetMenu(takePhoto, pickImage);
```

4. Hook up `showActionSheetMenu` to the button in form

```js
<Styled.UploadImageButton
  activeOpacity={0.6}
  isImageSelected={!!photo}
  onPress={showActionSheetMenu}
>
  <PhotoSvg isImageSelected={!!photo} />
</Styled.UploadImageButton>
```
