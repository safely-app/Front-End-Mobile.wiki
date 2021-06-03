# Dependencies required

* Node
* JDK
* Android development environment (Android Studio, Android SDK, Virtual/Physical device)

# Setting up device

If you're running a physical device and looking to set it up on your computer : [https://reactnative.dev/docs/running-on-device](Run on physical device)

If you're running a virtual device, create it from android studio and choose an OS with google play store provided. You might be running into an issue on macOS where your device doesn't have access to internet due to DNS issues, follow the following steps to have access to internet : 
* cd Library/android/emulator
* ./emulator @yourvirtualdevicename -dns-server 8.8.8.8

# Running React Native App
To start the application, you have to run this command :\

`npx react-native run-android`\

It will start the metro server to debug your application from a terminal