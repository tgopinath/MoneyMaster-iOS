# Money Master for iPhone

A native SwiftUI shell (WKWebView, iOS 17+) around the live web app at https://money-master-wine.vercel.app, generated from the
[Kolam iOS shell template](https://github.com/tgopinath/kolam-design-system/tree/main/ios/shell-template).
Inside this app the page switches to Apple's Human Interface Guidelines look (Kolam iOS kit: large titles,
Liquid Glass tab bar with Play, Challenges and Bigger money, a star badge for finished challenges, sound in the
navigation bar, haptics); in Safari or any other browser it keeps its own look. Money Master is light-only, so the
app is set to the light appearance. The web app's source is private; this shell is public.

<img src="screenshots/play.jpg" width="200" alt="Play"> <img src="screenshots/challenges.jpg" width="200" alt="Challenges"> <img src="screenshots/change.jpg" width="200" alt="Bigger money">

## Run it

```sh
xcodebuild -project *.xcodeproj -scheme $(basename *.xcodeproj .xcodeproj) \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
```

Then install `build/Build/Products/Debug-iphonesimulator/*.app` with `xcrun simctl install booted …`.
Debug builds accept `-KolamStartURL "<url>"` (another route) and `-KolamJS "<line>"` (runs once after loading) on `simctl launch`.
Installing on other people's iPhones needs TestFlight or the App Store (Apple Developer Program).
