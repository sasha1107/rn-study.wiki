# [Getting started](https://reactnavigation.org/docs/getting-started)

```bash
npm install @react-navigation/native
```

```bash
npx expo install react-native-screens react-native-safe-area-context
```

- App.js 코드 수정 ([`dff3584`](https://github.com/sasha1107/rn-counter/commit/dff3584caa1948d22535e6bc44138236afdc19ed))
```jsx
import * as React from 'react';
import { NavigationContainer } from '@react-navigation/native';

export default function App() {
  return (
    <NavigationContainer>
    {/* App.js 코드 */}
    </NavigationContainer>
  );
}
```

# [Hello React Navigation](https://reactnavigation.org/docs/hello-react-navigation)
```bash
npm install @react-navigation/native-stack
```
## Creating a native stack navigator (`createNativeStackNavigator`)
- App,js를 다음과 같이 수정
```jsx
// In App.js in a new project

import * as React from 'react';
import { View, Text } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

function HomeScreen() {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Home Screen</Text>
    </View>
  );
}

const Stack = createNativeStackNavigator();

function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

export default App;
```

## DetailScreen 페이지 추가하고 Stack에도 추가 ([`892ced3`](https://github.com/sasha1107/rn-counter/commit/892ced352316ac94c920b54bd34345ae751fd5ec#diff-bb3c2be196d822666b015f68a09e3e4c4898de823fa3b1c99d2e6c8d0cdaa570))
```jsx
// In App.js in a new project

import * as React from 'react';
import { View, Text } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

function HomeScreen() {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Home Screen</Text>
    </View>
  );
}
// >>>>> 추가
function DetailsScreen() {
  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Details Screen</Text>
    </View>
  );
}
// <<<<<

const Stack = createNativeStackNavigator();

function App() {
  return (
    <NavigationContainer>
      // initialRouteName 초기 렌더링 화면 설정(Home)
      <Stack.Navigator initialRouteName="Home">
        <Stack.Screen name="Home" component={HomeScreen} />
        // >>>>> 추가
        <Stack.Screen name="Details" component={DetailsScreen} />
        // <<<<<
      </Stack.Navigator>
    </NavigationContainer>
  );
}

export default App;
```

## 페이지 타이틀 설정 ([`dca5b34`](https://github.com/sasha1107/rn-counter/commit/dca5b3431815dbeb9f991d4d29f8c2d7e4dd596a))
```jsx
...
<Stack.Screen
  name="Home"
  component={HomeScreen}
  options={{ title: 'Overview' }}
/>
...
```

# [Moving between screens(화면 간 이동)](https://reactnavigation.org/docs/navigating)([`ff349ab`](https://github.com/sasha1107/rn-counter/commit/ff349ab94fb5124047176eaa16bbf5431f5f14d3))
- 웹 브라우저에서는 다음과 같다
```html
<a href="details.html">Go to Details</a>
```
```jsx
<Button
    title="Go to Details"
    onPress={() => navigation.navigate('Details')}
/>
```

```jsx
<Button
    title="Go to Details... again"
    onPress={() => navigation.push('Details')}
/>
<Button title="Go to Home" onPress={() => navigation.navigate('Home')} />
<Button title="Go back" onPress={() => navigation.goBack()} />
```

# [Passing parameters to routes](https://reactnavigation.org/docs/params)([`b8001e5`](https://github.com/sasha1107/rn-counter/commit/b8001e54ef2021a5282d1937afd5df2d6623aabd))
```jsx
onPress={() => {
    /* 1. Navigate to the Details route with params */
    navigation.navigate('Details', {
        itemId: 86,
        otherParam: 'anything you want here',
    });
}}
```

```jsx
function DetailsScreen({ route, navigation }) {
  const { itemId, otherParam } = route.params;

  return (
    <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center' }}>
      <Text>Details Screen</Text>
      <Text>itemId: {JSON.stringify(itemId)}</Text>
      <Text>otherParam: {JSON.stringify(otherParam)}</Text>
      <Button
        title="Go to Details... again"
        onPress={() =>
          navigation.push('Details', {
            itemId: Math.floor(Math.random() * 100),
          })
        }
      />
      <Button title="Go to Home" onPress={() => navigation.navigate('Home')} />
      <Button title="Go back" onPress={() => navigation.goBack()} />
```

## [Passing params to a previous screen(매개변수를 이전 화면으로 전달)](https://reactnavigation.org/docs/params#passing-params-to-a-previous-screen)([`6c6de6a`](https://github.com/sasha1107/rn-counter/commit/6c6de6a00df166e3814d6dc1d80cde00996c8020))


# Header 스타일 변경하기
## 방법 1
```tsx
// App.tsx
import * as React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { HomeScreen } from './src/pages/Home';

const Stack = createNativeStackNavigator();

function App() {
    return (
        <NavigationContainer>
            <Stack.Navigator initialRouteName='Home'>
                <Stack.Screen
                    name='Home'
                    component={HomeScreen}
                    options={{ title: 'HOME' }}
                />
            </Stack.Navigator>
        </NavigationContainer>
    );
}

```
```tsx
// Home.tsx

import * as React from 'react';

export function HomeScreen({ navigation, route }: { navigation: any; route: any }) {
    const headerStyle = () => {
        navigation.setOptions({
            headerStyle: {
                backgroundColor: 'blue'
            },
            headerTintColor: 'yellow',
            headerTitleStyles: {
                fontWeight: 'bold',
                color: 'green'
            }
        })
    }
    
    headerStyle();

    return (
        // ... 
    );
}
```

## 방법 2
```tsx
// In App.js in a new project

import * as React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { HomeScreen } from './src/pages/Home';
import { DetailsScreen } from './src/pages/Detail';
import { CreatePostScreen } from './src/pages/CreatePost';

const Stack = createNativeStackNavigator();

function App() {
    return (
        <NavigationContainer>
            <Stack.Navigator initialRouteName='Home'>
                <Stack.Screen
                    name='Home'
                    component={HomeScreen}
                    screenOptions={{
                      headerStyle: {
                        backgroundColor: 'blue'
                      },
                      headerTintColor: 'yellow',
                      headerTitleStyles: {
                        fontWeight: 'bold',
                        color: 'green'
                      }
                    }}
                />
                <Stack.Screen name='Details' component={DetailsScreen} />
                <Stack.Screen name='CreatePost' component={CreatePostScreen} />
            </Stack.Navigator>
        </NavigationContainer>
    );
}

export default App;

```

# Header에 이미지 넣기
// In App.js in a new project

import * as React from 'react';
import { Image } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { HomeScreen } from './src/pages/Home';
import HomeImg from "./src/assets/image/home.png";

const Stack = createNativeStackNavigator();

const LogoTitle = () => (
    <Image
        style={{width: 40, height: 40}}
        source={HomeImg}
    />
)
function App() {
    
    return (
        <NavigationContainer>
            <Stack.Navigator initialRouteName='Home'>
                <Stack.Screen
                    name='Home'
                    component={HomeScreen}
                    options={{
                        headerTitle: () => <LogoTitle />
                    }}
                />
            </Stack.Navigator>
        </NavigationContainer>
    );
}

export default App;
