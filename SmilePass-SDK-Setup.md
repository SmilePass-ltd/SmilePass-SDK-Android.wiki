# Get Started
[ ![Latest Version](https://api.bintray.com/packages/smilepass-ltd/maven/com.smilepass.mobilesdk/images/download.svg) ](https://bintray.com/smilepass-ltd/maven/com.smilepass.mobilesdk/_latestVersion)

This guide is a quick start to add SmilePass biometric verification to an Android app. Android Studio is the recommended development environment for building an app with the SmilePass SDK for Android.


## Prerequisites

### SmilePass API key
Your application needs an API key to access the features of SmilePass SDK. You can use it with any of your applications that use SmilePass Mobile SDKs and Cloud APIs. It supports an unlimited number of users.
To get API KEY, [Contact SmilePass](https://smile-pass.com/contact).


## Add SmilePass to your app

### Step 1. Add SmilePass dependency
Add SmilePass Android SDK to your project. To do this, add the following dependency in your app level build.gradle file-
```gradle
implementation 'com.smilepass.mobilesdk:smilepass:{latest-version}'
```

The latest version can be found at the stop of this file.
You can find all versions directly from [Bintray](https://bintray.com/smilepass-ltd/maven/com.smilepass.mobilesdk).

### Step 2. Add permission
Add `android.permission.INTERNET` permission in your application's `AndroidManifest.xml`.

### Step 3. Compile SDK Version
Make sure your application's `compileSdkVersion` is `28` or later.

***
You are all set to use cutting-edge face verification features of the SmilePass. 

For the detailed information on how to register and verify a user using
SmilePass, read [SmilePass Tutorial](https://github.com/SmilePass-ltd/SmilePass-SDK-Android/wiki/SmilePass-Tutorials).

If you face any problem in integrating SmilePass in your app, read [Troubleshooting](https://github.com/SmilePass-ltd/SmilePass-SDK-Android/wiki/Troubleshooting).