# Get Started

This guide is a quick start to add SmilePass biometric verification to an Android app. Android Studio is the recommended development environment for building an app with the SmilePass SDK for Android.


# Prerequisites

### Android Studio 
The latest version of [Android Studio](https://developer.android.com/studio)

### SmilePass API key
Your application needs an API key to access the features of SmilePass SDK. You can use it with any of your applications that use SmilePass Mobile SDKs and Cloud APIs. It supports an unlimited number of users.
To get API KEY, [Contact](https://smile-pass.com/contact) SmilePass


# Add SmilePass to your app

### Step 1. Add SmilePass dependency
Add SmilePass Android SDK to your project. To do this, add the following dependency in your app level build.gradle file-
```gradle
implementation 'com.smilepass.mobilesdk:smilepass:{latest-version}'
```

### Step 2. Instantiate SmilePass client
Create an instance of SmilePass rest client and pass API Key as follows:
```java
SmilePassClient smilePassClient = new SmilePassRestClient("{{API_KEY}}");
```

### Step 3. Handle ClientException
You need to handle `ClientException` for creating an instance and calling any method of SmilePass-
```java
try {
    SmilePassClient smilePassClient = new SmilePassRestClient("{{API_KEY}}");
} catch (ClientException e) {
    e.printStackTrace();
    ClientError clientError = e.error;
}
```

### Step 4. Access feature methods
The methods of SmilePass can be accessed using the instance of `SmilePassClient`. For example-
```java
smilePassClient.register(registrationJsonObject, this);
```
where,
`registrationJsonObject` is the instance of `JSONObject` and the second argument is the callback listener


### Step 5. Implement callback listener
Every feature method has last parameter as callback listener. For example, to use registration method, implement 
listener as follows:
```java
public class MainActivity extends AppCompatActivity implements OnRegistrationResponseListener {
...
}
```

and override callback method as follows:
```java
@Override
public void onRegistrationResponse(JSONObject jsonObject, Throwable throwable) {
    if (throwable != null) {
       if (throwable instanceof ServerException) {
          ServerError serverError = ((ServerException) throwable).error;
          Log.e(TAG, "onRegistrationResponse(): error=" + serverError.toString());
       } else {
          Log.e(TAG, "onRegistrationResponse(): error=" + throwable.getMessage());
       }
    } else {
          Log.i(TAG, "onRegistrationResponse(): json=" + jsonObject);
    }
}
```

You are all set to use SmilePass. For the detailed information on how to register and verify a user using
SmilePass, read [SmilePass Tutorial](https://github.com/SmilePass-ltd/SmilePass-SDK-Android/wiki/SmilePass-Tutorials).