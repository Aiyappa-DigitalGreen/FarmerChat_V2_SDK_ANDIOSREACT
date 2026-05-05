# FarmerChat SDK

Embeddable AI-powered agricultural advisory chat SDK. Drop a chat widget into any mobile or web app with a few lines of code.

FarmerChat SDK connects farmers to AI-driven crop advisory through a conversational interface — with streaming responses, voice input, multilingual support, and markdown-rich answers. It ships as native libraries for **6 platform targets**, all built from this monorepo.

---

## Platform Support

| Platform | Package | Min Version | Distribution |
|----------|---------|-------------|--------------|
| Android (Compose) | `farmerchat-android-compose` | API 26 (Android 8.0) | Maven Central AAR |
| Android (XML Views) | `farmerchat-android-views` | API 26 (Android 8.0) | Maven Central AAR |
| iOS (SwiftUI) | `FarmerChatSwiftUI` | iOS 16.0 | SPM XCFramework |
| iOS (UIKit) | `FarmerChatUIKit` | iOS 15.0 | CocoaPods + SPM |
| React Native | `@digitalgreenorg/farmerchat-react-native` | Expo SDK 55+ / RN 0.76+ | npm |
| Web | `@digitalgreenorg/farmerchat-web` | Modern browsers | npm |

---

## SDK Integration Guide

> This section is for developers integrating FarmerChat into **their own apps**.  
> No demo app needed — copy the snippet for your platform and go.

---

### Android — Jetpack Compose

#### 1. Add the dependency

`app/build.gradle.kts`:
```kotlin
dependencies {
    implementation("org.digitalgreen:farmerchat-android-compose:1.0.0")
}
```

#### 2. Initialize in `Application.onCreate()`

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()

        FarmerChat.initialize(
            context = this,
            config  = FarmerChatConfig(
                baseUrl      = "https://farmerchat.farmstack.co/mobile-app-dev",
                sdkApiKey    = "fc_test_<your_key>",
                headerTitle  = "Kisan Chat",
                primaryColor = 0xFF1B6B3AL,
                countryCode  = "IN",
                stateCode    = "KA",
                defaultLanguage      = "hi",   // skip onboarding if pre-known
                voiceInputEnabled    = true,
                imageInputEnabled    = true,
                historyEnabled       = true,
                profileEnabled       = true,
                requestTimeoutMs     = 15_000,
                aiReadTimeoutMs      = 60_000,
                weatherTemp          = "28°C ☀️",
                weatherLocation      = "Coorg, Karnataka",
                cropName             = "Rice",
            )
        )
    }
}
```

#### 3. Launch the chat

```kotlin
// From any Activity or Composable
FarmerChat.presentChat(context)
```

#### 4. Floating action button (Composable)

```kotlin
Box(modifier = Modifier.fillMaxSize()) {
    // your app content
    FarmerChatFAB(
        modifier = Modifier.align(Alignment.BottomEnd).padding(24.dp),
        onClick  = { FarmerChat.presentChat(context) }
    )
}
```

#### 5. Listen to SDK events (optional)

```kotlin
FarmerChat.setEventCallback { event ->
    when (event) {
        is FarmerChatEvent.QuerySent        -> analytics.log("query_sent", event.inputMethod)
        is FarmerChatEvent.ResponseReceived -> analytics.log("response", event.latencyMs)
        is FarmerChatEvent.LanguageChanged  -> prefs.save("lang", event.to)
        is FarmerChatEvent.Error            -> crashReporter.log(event.message)
        else -> {}
    }
}
```

---

### Android — XML Views

#### 1. Add the dependency

```kotlin
dependencies {
    implementation("org.digitalgreen:farmerchat-android-views:1.0.0")
}
```

#### 2. Initialize in `Application.onCreate()`

```kotlin
FarmerChat.initialize(
    context = this,
    config  = FarmerChatConfig(
        baseUrl   = "https://farmerchat.farmstack.co/mobile-app-dev",
        sdkApiKey = "fc_test_<your_key>",
        countryCode = "IN",
    )
)
```

#### 3. Launch the chat

```kotlin
FarmerChat.presentChat(this)   // from any Activity
```

---

### iOS — SwiftUI

#### 1. Add via Swift Package Manager

In Xcode → **File → Add Package Dependencies…**
```
https://github.com/Aiyappa-DigitalGreen/FarmerChat_V2_SDK_ANDIOSREACT
```
Select the **FarmerChatSwiftUI** library target.

#### 2. Configure in your `@main` App

```swift
import SwiftUI
import FarmerChatSwiftUI

@main
struct MyApp: App {
    init() {
        FarmerChat.shared.configure(
            FarmerChatConfig(
                baseUrl          : "https://farmerchat.farmstack.co/mobile-app-dev",
                sdkApiKey        : "fc_test_<your_key>",
                headerTitle      : "Kisan Chat",
                countryCode      : "IN",
                stateCode        : "KA",          // state-specific language list
                defaultLanguage  : "kn",           // pre-select Kannada, skip onboarding
                voiceInputEnabled: true,
                imageInputEnabled: true,
                historyEnabled   : true,
                profileEnabled   : true,
                requestTimeoutMs : 15_000,
                aiReadTimeoutMs  : 60_000,
                weatherTemp      : "28°C ☀️",
                weatherLocation  : "Coorg, Karnataka",
                cropName         : "Rice",
                onEvent: { event in
                    switch event {
                    case .querySent(_, let qid, let method, _):
                        print("Query \(qid) via \(method)")
                    case .error(let code, let msg, _, _):
                        print("SDK error \(code): \(msg)")
                    default: break
                    }
                }
            )
        )
    }

    var body: some Scene {
        WindowGroup { ContentView() }
    }
}
```

#### 3. Present the full-screen chat

```swift
import FarmerChatSwiftUI

struct ContentView: View {
    @State private var showChat = false

    var body: some View {
        VStack {
            Button("Open FarmerChat") { showChat = true }
        }
        .fullScreenCover(isPresented: $showChat) {
            FarmerChat.shared.chatView()
        }
    }
}
```

#### 4. Floating action button

```swift
ZStack(alignment: .bottomTrailing) {
    YourMainView()

    FarmerChatFABView {
        showChat = true
    }
    .padding(24)
}
```

#### 5. Update weather data at runtime

```swift
// Call after a location / weather fetch — updates the card without re-initialising the SDK
FarmerChat.shared.updateWeather(
    temp: "31°C 🌤",
    location: "Mysore, Karnataka",
    cropName: "Maize"
)
```

---

### iOS — UIKit

#### 1. Add via Swift Package Manager or CocoaPods

**SPM:** same URL as above, select **FarmerChatUIKit** target.

**CocoaPods:**
```ruby
pod 'FarmerChatUIKit', '~> 1.0'
```

#### 2. Configure in `AppDelegate`

```swift
import FarmerChatUIKit

func application(_ application: UIApplication,
                 didFinishLaunchingWithOptions launchOptions: ...) -> Bool {
    FarmerChat.shared.configure(
        FarmerChatConfig(
            apiKey          : "fc_test_<your_key>",
            baseUrl         : "https://farmerchat.farmstack.co/mobile-app-dev",
            headerTitle     : "Kisan Chat",
            countryCode     : "IN",
            stateCode       : "KA",
            defaultLanguage : "kn",
            voiceInputEnabled: true,
            imageInputEnabled: true,
            historyEnabled   : true,
            profileEnabled   : true
        )
    )
    return true
}
```

#### 3. Present the chat

```swift
import FarmerChatUIKit

// Modal from any UIViewController
FarmerChat.shared.presentChat(from: self)

// Push onto a UINavigationController
FarmerChat.shared.pushChat(onto: navigationController)
```

#### 4. Objective-C interop

```objc
#import <FarmerChatUIKit/FarmerChatUIKit-Swift.h>

[FarmerChatObjC presentChatFrom:self];
```

---

### React Native (Expo)

#### 1. Install

```bash
npx expo install @digitalgreenorg/farmerchat-react-native expo-image-picker
```

#### 2. Configure once (entry file or `_layout.tsx`)

```tsx
import { FarmerChatSDK } from '@digitalgreenorg/farmerchat-react-native';

FarmerChatSDK.configure({
  baseUrl      : 'https://farmerchat.farmstack.co/mobile-app-dev',
  sdkApiKey    : 'fc_test_<your_key>',
  headerTitle  : 'Kisan Chat',
  countryCode  : 'IN',
  stateCode    : 'KA',
  defaultLanguage     : 'hi',
  voiceInputEnabled   : true,
  imageInputEnabled   : true,
  historyEnabled      : true,
  profileEnabled      : true,
  theme: {
    primaryColor  : '#1B6B3A',
    secondaryColor: '#F0F7F2',
    cornerRadius  : 12,
  },
  weatherTemp      : '28°C ☀️',
  weatherLocation  : 'Coorg, Karnataka',
  cropName         : 'Rice',
});
```

#### 3a. Drop-in view (recommended)

`FarmerChatView` renders onboarding → chat → history → profile inside your layout:

```tsx
import { FarmerChatView } from '@digitalgreenorg/farmerchat-react-native';

export default function ChatPage() {
  return <FarmerChatView style={{ flex: 1 }} />;
}
```

#### 3b. Floating action button

```tsx
import { FarmerChatFAB } from '@digitalgreenorg/farmerchat-react-native';

// Place in your root layout so it floats above all screens
export default function RootLayout() {
  return (
    <>
      <Stack>
        <Stack.Screen name="(tabs)" />
      </Stack>
      <FarmerChatFAB />
    </>
  );
}
```

#### 3c. Compose screens yourself (advanced)

```tsx
import {
  ChatProvider,
  ChatScreen,
  HistoryScreen,
  OnboardingScreen,
  ProfileScreen,
} from '@digitalgreenorg/farmerchat-react-native';

// ChatProvider shares state across all screens
export default function App() {
  return (
    <ChatProvider>
      <Stack>
        <Stack.Screen name="chat"       component={ChatScreen} />
        <Stack.Screen name="history"    component={HistoryScreen} />
        <Stack.Screen name="onboarding" component={OnboardingScreen} />
        <Stack.Screen name="profile"    component={ProfileScreen} />
      </Stack>
    </ChatProvider>
  );
}
```

---

### Web

#### 1. Install

```bash
npm install @digitalgreenorg/farmerchat-web
```

#### 2. Use

```typescript
import { FarmerChat } from '@digitalgreenorg/farmerchat-web';

const chat = new FarmerChat({
  baseUrl  : 'https://farmerchat.farmstack.co/mobile-app-dev',
  sdkApiKey: 'fc_test_<your_key>',
});
chat.mount('#chat-container');
```

---

## Configuration Reference

All platforms share the same configuration surface.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `baseUrl` | string | `https://farmerchat.farmstack.co/mobile-app-dev` | API base URL |
| `sdkApiKey` / `apiKey` | string | `""` | SDK key (`fc_live_...` or `fc_test_...`) |
| `contentProviderId` | string? | `nil` | Multi-tenant content provider ID |
| `headerTitle` | string | `"FarmerChat"` | Title in the chat toolbar |
| `defaultLanguage` | string? | `nil` | BCP-47 code. Set to skip onboarding |
| `countryCode` | string | `""` | ISO 3166-1 alpha-2 (e.g. `"IN"`). Falls back to IP geo |
| `stateCode` | string? | `nil` | State code for localised language lists (e.g. `"KA"`) |
| `primaryColor` | color | `#1B6B3A` | Brand color |
| `secondaryColor` | color? | `#F0F7F2` | Accent color |
| `cornerRadius` | int | `12` | Corner radius for cards / buttons (dp/pt) |
| `voiceInputEnabled` | bool | `true` | Show voice microphone button |
| `imageInputEnabled` | bool | `true` | Show camera/gallery button |
| `historyEnabled` | bool | `true` | Enable conversation history screen |
| `profileEnabled` | bool | `true` | Enable language/profile settings screen |
| `showPoweredBy` | bool | `true` | Show "Powered by FarmerChat" footer |
| `requestTimeoutMs` | int | `15000` | Timeout for fast endpoints (ms) |
| `aiReadTimeoutMs` | int | `60000` | Timeout for AI inference endpoints (ms) |
| `maxMessagesInMemory` | int | `50` | Max messages kept in memory |
| `maxImageDimension` | int | `300` | Max thumbnail dimension (dp/pt) |
| `imageCompressionQuality` | int | `80` | JPEG quality 0–100 before upload |
| `imageSizeLimitBytes` | long | `5242880` | Max upload size (default 5 MB) |
| `weatherTemp` | string? | `nil` | Weather card temperature text |
| `weatherLocation` | string? | `nil` | Weather card location label |
| `cropName` | string? | `nil` | Weather card crop chip |

---

## SDK Events

```kotlin
// Android — FarmerChatEvent sealed interface
FarmerChat.setEventCallback { event ->
    when (event) {
        is FarmerChatEvent.ChatOpened         -> { /* session started */ }
        is FarmerChatEvent.ChatClosed         -> { /* messageCount: event.messageCount */ }
        is FarmerChatEvent.QuerySent          -> { /* inputMethod: text|audio|image|follow_up */ }
        is FarmerChatEvent.ResponseReceived   -> { /* latencyMs: event.latencyMs */ }
        is FarmerChatEvent.LanguageChanged    -> { /* from: event.from, to: event.to */ }
        is FarmerChatEvent.ConnectivityChanged -> { /* isConnected: event.isConnected */ }
        is FarmerChatEvent.Error              -> { /* code + message */ }
    }
}
```

```swift
// iOS — pass onEvent: in FarmerChatConfig
onEvent: { event in
    switch event {
    case .chatOpened(let sessionId, _):               break
    case .chatClosed(let sessionId, let count, _):    break
    case .querySent(_, _, let method, _):             break
    case .responseReceived(_, _, let latency, _):     break
    case .languageChanged(let from, let to, _):       break
    case .connectivityChanged(let isConnected, _):    break
    case .error(let code, let msg, _, _):             break
    default: break
    }
}
```

---

## Repository Structure

```
farmerchat-sdk/
├── packages/
│   ├── core/               # Shared TypeScript: API client, types, SSE parser, codegen
│   ├── android-compose/    # Kotlin + Jetpack Compose AAR
│   ├── android-views/      # Kotlin + XML Views AAR
│   ├── ios-swiftui/        # Swift + SwiftUI XCFramework
│   ├── ios-uikit/          # Swift + UIKit XCFramework
│   ├── react-native/       # TypeScript + Expo Modules SDK
│   ├── web/                # TypeScript Web SDK
│   └── docs/               # Docusaurus documentation site
├── apps/
│   ├── demo-android/       # Android demo app
│   ├── demo-ios/           # iOS demo app
│   └── demo-rn/            # React Native Expo demo app
└── docs/                   # Internal project documentation
```

---

## Development Setup

### Prerequisites

- **Node.js** 22+ and **pnpm** 10+
- **Android Studio** Electric Eel or newer, SDK 36, AGP 9.1+
- **Xcode** 16+ with Swift 5.9+
- **Expo CLI** (`npm i -g expo-cli`)

### Install & Build

```bash
pnpm install          # install all workspace dependencies
pnpm turbo build      # build every package
pnpm turbo test       # run all tests
pnpm turbo lint       # lint all packages
pnpm turbo codegen    # regenerate Kotlin/Swift types from core TypeScript
```

### Run Demo Apps

```bash
# Android
cd apps/demo-android && ./gradlew installDebug
# — or open apps/demo-android in Android Studio → Run

# iOS
# open apps/demo-ios/FarmerChatDemo.xcodeproj in Xcode → Run

# React Native
cd apps/demo-rn && npx expo start
# press 'a' for Android emulator, 'i' for iOS simulator
```

---

## Architecture

The SDK follows a **shared-core** architecture:

- `packages/core` defines the canonical API types and SSE parser in TypeScript
- A codegen step (`pnpm turbo codegen`) generates Kotlin data classes and Swift structs
- Each platform uses only its native HTTP stack (no OkHttp, Retrofit, Alamofire, Axios)
- All chat history lives on the server — the SDK keeps zero local state between sessions
- The SDK is online-only; a `ConnectivityBanner` is shown when offline

### Design Constraints

| Constraint | Limit |
|-----------|-------|
| Binary size | < 3 MB per platform |
| Memory (active chat) | < 40 MB |
| Memory (FAB only, idle) | < 5 MB |
| Android min SDK | API 26 |
| iOS min deployment | iOS 15 (UIKit) / iOS 16 (SwiftUI) |

---

## CI/CD

| Workflow | Triggers | What It Does |
|----------|----------|--------------|
| `ci-core.yml` | `packages/core/**` | Lint, typecheck, Vitest |
| `ci-android.yml` | `packages/android-*/**` | Gradle build + JUnit5 |
| `ci-ios.yml` | `packages/ios-*/**` | swift build + XCTest |
| `ci-react-native.yml` | `packages/react-native/**` | Lint, typecheck, Jest |
| `ci-web.yml` | `packages/web/**` | Lint, typecheck, tsup build |
| `release.yml` | `v*` tags | Publish all packages |

---

## License

Copyright © Digital Green Foundation. All rights reserved.
