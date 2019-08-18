# Course Overview
- Setting up your environment
- Running and debugging and app
- Using and styling components (inc. finding and selecting components from the React docs)

# Introduction
- Target iOS and Android with the same code
- Dynamic apps - update apps in a matter of seconds
- Hybrid app - combine native components and apps with React Native
- React Native alternatives
  - native apps: iOS: Swift or Obj-C; Android: Java or Kotlin
  - Ionic - uncanny valley effect
  - Xamarin - compile from C# to device-specific runtime compatible executable
  - PureScript - use Angular or Vue.js (uses same model as React Native)
  - Flutter - backed by Google, mobile app specific, uses Dart language (similar to ES6/TypeScript)
- How React Native works:
  - build app using JSX components
  - build process 
    - The React Native packager (a terminal process) monitors the project for file changes 
    - changes compiled into a plain JavaScript package using Webpack
    - app is installed in simulator or actual device
    - app talks to React Native packager which notifies it that there a new bundle to download and run.  React Native code downloads the new bundle and loads it into the JS engine (JavaScriptCore) where it is executed
    - JavaScriptCore loads up your component, calls render and builds up a tree of components.
    - Using a bridge this talks to the native app which programmatically lays out a view using native components (iOS or Android)

# Configuring Your Environment

- Expo app on physical device
- Genymotion
