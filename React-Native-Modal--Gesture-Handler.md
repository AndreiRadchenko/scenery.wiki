# React Native Modal

[React Native Modal](https://reactnative.dev/docs/modal) (Example)

You can add modal window to you screen:

```js
// ModalPreview.js
import {  Modal } from 'react-native';

export const ModalPreview = ({ modalVisible, setModalVisible, item }) => {
  const { image } = item ? item : { image: { url: '/' } };

  return (
    <Modal
      animationType="fade"
      transparent={true}
      visible={modalVisible}
      onRequestClose={() => {
        setModalVisible(!modalVisible);
      }}
    >
      <Styled.ViewContainer>
        <Styled.ControlsWrapper>
```

```js
// in Posts screen:
import { ModalPreview } from '../../../../components/ModalPreview';

  return (
    <>
      <ModalPreview
        modalVisible={modalVisible}
        setModalVisible={setModalVisible}
        item={previewItem}
      />
      <Styled.PostsContainer>
        <FlatList
```

# Image Zooming with Gesture Handler

[Image Zooming with Gesture Handler](https://javascript.plainenglish.io/react-native-image-zooming-with-gesture-handler-376193e3d3b4) (Article)

To implement **gesture handler in Modal on Android** you need two additional step:

1. Wrap component with gesture handler inside Modal in `<GestureHandlerRootView style={{ flex: 1 }}>`

2. Add `activeOffsetX={[0, 0]}` to `PanGestureHandler`.

```js
import {
  PanGestureHandler,
  PinchGestureHandler,
  State,
  GestureHandlerRootView,
} from 'react-native-gesture-handler';

<Modal>
  <GestureHandlerRootView style={{ flex: 1 }}>
    <PanGestureHandler
      onGestureEvent={onPanEvent}
      ref={panRef}
      simultaneousHandlers={[pinchRef]}
      enabled={panEnabled}
      failOffsetX={[-1000, 1000]}
      shouldCancelWhenOutside
      activeOffsetX={[0, 0]}
    >
      <Animated.View>
        <PinchGestureHandler
          ref={pinchRef}
          onGestureEvent={onPinchEvent}
          simultaneousHandlers={[panRef]}
          onHandlerStateChange={handlePinchStateChange}
        >
          <Animated.Image
            source={{
              uri: image.url,
            }}
            style={{
              width: '100%',
              height: '100%',
              transform: [{ scale }, { translateX }, { translateY }],
            }}
            resizeMode="contain"
          />
        </PinchGestureHandler>
      </Animated.View>
    </PanGestureHandler>
  </GestureHandlerRootView>
  );
</Modal>;
```
