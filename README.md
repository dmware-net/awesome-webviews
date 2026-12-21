# Awesome WebViews [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Ways to embed a web engine in a desktop or mobile app, and which engine you actually get on each platform.

"Built with web tech" can mean three different things:

- **Using the system's engine:** WebView2, WKWebView, WebKitGTK or the Android WebView.
- **Shipping your own Chromium:** Electron, CEF, Qt WebEngine.
- **Shipping a smaller engine:** Servo, Ultralight, Sciter, Blitz.

The choice determines app size, who ships security fixes, and whether your UI renders the same on every OS. This list keeps the three kinds apart.

Related lists:
- [Awesome Browsers](https://github.com/dmware-net/awesome-browsers): where each browser's parts come from.
- [Awesome Browser Engines](https://github.com/dmware-net/awesome-browser-engines): the engines and their components.
- [Awesome JavaScript Engines](https://github.com/dmware-net/awesome-javascript-engines): the script VMs inside them.

## Contents

- [System or bundled?](#system-or-bundled)
- [System WebViews](#system-webviews)
- [Bundled Chromium](#bundled-chromium)
- [Other bundled engines](#other-bundled-engines)
- [Frameworks and which engine they use](#frameworks-and-which-engine-they-use)
- [Language bindings](#language-bindings)
- [Historical](#historical)
- [Reading](#reading)
- [Contributing](#contributing)

## System or bundled?

| | System WebView | Bundled engine |
|---|---|---|
| App size | Small (a few MB) | 80 to 200 MB for Chromium |
| Security updates | The OS or browser vendor ships them | You ship them with every Chromium release |
| Rendering consistency | Differs by OS: Chromium on Windows, WebKit on macOS and Linux | The same on every OS |
| Engine version | Whatever the user has installed | Pinned by you |
| Node.js or native APIs | Through the framework's bridge to the native side | Electron and NW.js include Node.js |

## System WebViews

| WebView | Platform | Engine | Updated by | API |
|---|---|---|---|---|
| [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) | Windows 10 and 11 | Chromium (Microsoft Edge) | The Evergreen runtime updates itself; a Fixed Version runtime can be bundled | C++ (Win32 COM), .NET, WinUI ([samples](https://github.com/MicrosoftEdge/WebView2Samples)) |
| [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview) | macOS, iOS, iPadOS, visionOS | WebKit (Apple port) | OS updates | Swift, Objective-C |
| [WebView for SwiftUI](https://developer.apple.com/documentation/webkit/webview-swift.struct) | macOS, iOS, visionOS (2025 OS releases and later) | WebKit (Apple port) | OS updates | SwiftUI |
| [WebKitGTK](https://webkitgtk.org) | Linux, BSD | WebKit (GTK port) | Distribution packages | C (GObject), with GObject Introspection bindings |
| [WPE WebKit](https://wpewebkit.org) | Embedded Linux | WebKit (WPE port) | Your firmware | C, with no toolkit required |
| [Android System WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview) | Android | Chromium | Google Play | Java, Kotlin |
| [Qt WebView](https://doc.qt.io/qt-6/qtwebview-index.html) | Several | The platform's native WebView where one exists | The OS | QML, C++ |

## Bundled Chromium

- [Chromium Embedded Framework (CEF)](https://github.com/chromiumembedded/cef) - Chromium packaged with a stable C and C++ embedding API. Used by Steam, Spotify, OBS Studio's browser source, and many game launchers.
- [Electron](https://github.com/electron/electron) - Chromium plus Node.js, with a main process and renderer processes. Used by VS Code, Slack, Discord, Figma's desktop app and others.
- [NW.js](https://github.com/nwjs/nw.js) - Chromium plus Node.js sharing one JavaScript context.
- [Qt WebEngine](https://doc.qt.io/qt-6/qtwebengine-index.html) - Chromium's content layer packaged as a Qt module, for C++, QML and Python (PySide or PyQt).
- [JxBrowser](https://teamdev.com/jxbrowser/) - Commercial Chromium embedding for Java Swing, JavaFX and SWT.
- [DotNetBrowser](https://teamdev.com/dotnetbrowser/) - Commercial Chromium embedding for .NET (WPF and WinForms).

## Other bundled engines

- [Servo](https://github.com/servo/servo) - Embed Servo as a Rust library through its `servo` crate (libservo). It is memory-safe, modular and much smaller than Chromium. Web compatibility is improving but not yet at Chromium's level.
- [GeckoView](https://mozilla.github.io/geckoview/) - Mozilla's embeddable Gecko for Android. Gecko has no supported embedding API on desktop.
- [Ultralight](https://ultralig.ht) - A lightweight WebKit fork with a GPU renderer, for game and app UIs. Commercial licence above a revenue threshold.
- [Sciter](https://sciter.com) - A compact HTML, CSS and JavaScript (QuickJS) engine built for desktop UI, with a few-MB runtime. Commercial, with a free tier.
- [Blitz](https://github.com/DioxusLabs/blitz) - A Rust HTML and CSS renderer built on Stylo, Taffy, Parley and Vello, with no JavaScript. It powers Dioxus Native.
- [litehtml](https://github.com/litehtml/litehtml) - A small C++ HTML and CSS renderer with no JavaScript; you supply the drawing backend.
- [RmlUi](https://github.com/mikke89/RmlUi) - An HTML- and CSS-like UI library for games, written in C++.

## Frameworks and which engine they use

| Framework | Language | Windows | macOS | Linux | Mobile | Bundles an engine |
|---|---|---|---|---|---|---|
| [Tauri](https://github.com/tauri-apps/tauri) | Rust, with any web front end | WebView2 | WKWebView | WebKitGTK | WKWebView on iOS, Android WebView | No. Its WebView layer is [wry](https://github.com/tauri-apps/wry) |
| [Wails](https://github.com/wailsapp/wails) | Go | WebView2 | WKWebView | WebKitGTK | (none) | No |
| [Neutralinojs](https://github.com/neutralinojs/neutralinojs) | JavaScript, with a C++ core | WebView2 | WKWebView | WebKitGTK | (none) | No |
| [webview](https://github.com/webview/webview) | C and C++, with bindings for many languages | WebView2 | WKWebView | WebKitGTK | (none) | No |
| [Photino](https://github.com/tryphotino/photino.NET) | .NET | WebView2 | WKWebView | WebKitGTK | (none) | No |
| [saucer](https://github.com/saucer/saucer) | C++ | WebView2 | WKWebView | WebKitGTK or Qt WebEngine | (none) | Only with the Qt backend |
| [Electrobun](https://github.com/blackboardsh/electrobun) | TypeScript on Bun | System WebView or CEF | System WebView or CEF | System WebView or CEF | (none) | Optional CEF |
| [Dioxus](https://github.com/DioxusLabs/dioxus) | Rust | wry (WebView2) or Blitz | wry (WKWebView) or Blitz | wry (WebKitGTK) or Blitz | wry | Only with Blitz (Dioxus Native) |
| [.NET MAUI Blazor Hybrid](https://learn.microsoft.com/aspnet/core/blazor/hybrid/) | C#, Razor | WebView2 | WKWebView (Mac Catalyst) | (none) | WKWebView, Android WebView | No |
| [Electron](https://github.com/electron/electron) | JavaScript, TypeScript | Chromium | Chromium | Chromium | (none) | Yes, Chromium and Node.js |
| [NW.js](https://github.com/nwjs/nw.js) | JavaScript | Chromium | Chromium | Chromium | (none) | Yes, Chromium and Node.js |
| [Capacitor](https://github.com/ionic-team/capacitor) | JavaScript, TypeScript | (community Electron plugin) | (community Electron plugin) | (none) | WKWebView, Android WebView | No |
| [Apache Cordova](https://github.com/apache/cordova) | JavaScript | (none) | (none) | (none) | WKWebView, Android WebView | No |
| [React Native WebView](https://github.com/react-native-webview/react-native-webview) | JavaScript | WebView2 (React Native Windows) | WKWebView | (none) | WKWebView, Android WebView | No |
| [flutter_inappwebview](https://github.com/pichillilorenzo/flutter_inappwebview) | Dart | WebView2 | WKWebView | (none) | WKWebView, Android WebView | No |

## Language bindings

- [CefSharp](https://github.com/cefsharp/CefSharp) - CEF for .NET on Windows (WinForms, WPF, offscreen rendering).
- [JCEF](https://github.com/chromiumembedded/java-cef) - CEF for Java. JetBrains IDEs use a fork of it.
- [cef-rs](https://github.com/tauri-apps/cef-rs) - Rust bindings to CEF, from the Tauri project.
- [pywebview](https://github.com/r0x0r/pywebview) - A Python wrapper for the system WebView: WebView2, WKWebView, WebKitGTK or Qt.
- [webview_go](https://github.com/webview/webview_go) - Go bindings to the webview library.

## Historical

| Technology | Years | Engine | What replaced it |
|---|---|---|---|
| WebBrowser control (MSHTML) | 1997– | Trident | WebView2. It still ships in Windows for legacy apps. |
| UIWebView | 2008–2020 | WebKit (in-process) | WKWebView. Apple stopped accepting new apps that use it in 2020. |
| XULRunner | 2006–2017 | Gecko | Nothing on desktop; GeckoView on Android. |
| Adobe AIR HTMLLoader | 2008–2019 | WebKit | Adobe AIR was handed to HARMAN; most of its users moved to Electron. |
| QtWebKit | 2008–2016 | WebKit | Qt WebEngine. |
| Awesomium | 2009–2015 | Chromium | Ultralight, from the same developer. |
| Crosswalk | 2013–2017 | Chromium | The system Android WebView, once Android updated it through Google Play. |
| EdgeHTML WebView | 2015–2021 | EdgeHTML | WebView2. |
| [Verso](https://github.com/versotile-org/verso) | 2024–2025 | Servo | Archived. It was an experimental Servo-based browser and webview for Tauri. |

## Reading

- [Electron process model](https://www.electronjs.org/docs/latest/tutorial/process-model) - Main and renderer processes, and why context isolation matters.
- [Tauri architecture](https://v2.tauri.app/concept/architecture/) - How a framework built on system WebViews is put together.
- [WebView2 distribution](https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution) - The Evergreen and Fixed Version runtimes.
- [CEF general usage](https://chromiumembedded.github.io/cef/general_usage) - Processes, threads and the client and handler model.
- [Embedding Servo](https://book.servo.org) - The Servo Book's notes for embedders.

## Contributing

Contributions are welcome; read the [contribution guidelines](contributing.md) first. For each entry, say which engine it uses on each platform, and whether that engine comes from the system or is bundled.

---

Curated by [DMWare](https://dmware.net). Released under [CC0](LICENSE).
