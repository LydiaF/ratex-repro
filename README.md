# RaTeX Rendering Bug Reproduction

Minimal reproduction for [erweixin/RaTeX#42](https://github.com/erweixin/RaTeX/issues/42).

## Bug

`RaTeXView` fails to render (blank) when mounted inside a `flex: 1` + `minHeight: 0` parent container. The `onContentSizeChange` callback fires with valid dimensions, but nothing is drawn.

This is a standard flexbox layout pattern. Other native views (`Text`, `Image`, etc.) handle it correctly — they re-render once the flex engine resolves the final size. `RaTeXView` appears to see 0 available space during the initial layout pass and never retries.

## Test cases

The app has three test cases, each with a status indicator (gray = pending, green = size reported, red = error):

| Case | Layout | Result |
|------|--------|--------|
| **A** | `flex: 1` + `minHeight: 0` nested parents | Blank — size callback fires but nothing renders |
| **B** | Horizontal paging `FlatList` with `flex: 1` items | Renders (FlatList provides explicit item dimensions) |
| **C** | Explicit `width: 300, height: 60` | Renders (control) |

## Setup

```bash
git clone <this-repo>
cd ratex-repro
npm install
npx expo prebuild --clean
```

## Run

This project uses a development client (native module required). Build and install:

```bash
# iOS simulator
eas build --profile development --platform ios
eas build:run --platform ios --latest

# Start Metro
npx expo start --dev-client
```

Press `i` to open on the iOS simulator.

## Reproduce

1. Launch the app
2. Observe Case A shows a green dot but blank content area
3. Press "Force Re-mount" — Case A remains blank
4. Cases B and C render correctly every time

## Environment

- Expo SDK 54
- React Native 0.81.5
- ratex-react-native 0.1.0
- iOS 18.4 (iPhone 16 Pro simulator)
- New Architecture enabled
