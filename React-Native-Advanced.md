# React Native Advanced
* What React Native does is take your JavaScript and use that logic to interact with the native code. In short: React Native exposes many native APIs to us.
* If you’re only modifying your JavaScript or image assets, it means that information can be bundled up and shipped out over the air because all of the underlying APIs are the same as they were before, your interaction with them is the only thing that has changed
* CodePush is a tool developed by Microsoft to quickly and easily manage and update your production React Native JavaScript bundles
* Fastlane helps automate many of the repetitive tasks that come along with building the native app
* When building a cross-platform app, you'll want to re-use as much code as possible
* React Native provides two ways to easily organize your code and separate it by platform:
   * Using the Platform module.
   * Using platform-specific file extensions.
* Certain components may have properties that work on one platform only
* React Native provides a module that detects the platform in which the app is running
* You can use the detection logic to implement platform-specific code
* When your platform-specific code is more complex, you should consider splitting the code out into separate files
* React Native will detect when a file has a .ios. or .android. extension and load the relevant platform file when required from other components