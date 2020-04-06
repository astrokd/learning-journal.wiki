# React Native

### React Native Ecosystem
 - Why native app vs responsive react app
 - No HTML or CSS, you style with framework guidelines

#### Expo
 - a development environment
 - Snack is an online sandbox
 - User your own device or a simulator
   - Only apple users can test iPhone
   - Anyone can test android with an ADB from android Studio IDE

Bookmarks
* [getting started with react native](https://reactnative.dev/docs/getting-started)
* [react native basics](https://facebook.github.io/react-native/docs/tutorial) (Tutorial)
  - Standard Hello World in React native:
```JS
import React from 'react';
import { Text, View } from 'react-native';

function HelloWorldApp() {
  return (
    <View
      style={{
        flex: 1,
        justifyContent: "center",
        alignItems: "center"
      }}>
      <Text>Hello, world!</Text>
    </View>
  )
}
export default HelloWorldApp;
```
* [react native](https://reactnative.dev/)
* [expo](https://expo.io/)
* [expo snack](https://snack.expo.io/)
* [ejecting](https://docs.expo.io/versions/latest/expokit/eject/)(ExpoKit is deprecated)

- [Canvas Class 41 read](https://canvas.instructure.com/courses/1812007/discussion_topics/8373802)