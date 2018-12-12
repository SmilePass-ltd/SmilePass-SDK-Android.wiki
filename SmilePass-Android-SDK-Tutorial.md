# Get Started

This guide is a quick start to add SmilePass biometric verification to an Android app. Android Studio is the recommended development environment for building an app with the SmilePass SDK for Android.

### Step 1. Download Android Studio
Follow the guides to download and install Android Studio.

### Step 2. Install the Google Play services SDK
Add SmilePass Android SDK to your project.

### Step 3. Get a SmilePass API key
Your application needs an API key to access the features of SmilePass SDK. You can use it with any of your applications that uses SmilePass Mobile SDKs and Cloud APIs, and it supports an unlimited number of users.

### Step 4. Initialize SDK in your code and call any method with `SmilePassClient` instance as follows:
`private void init() {`
        `try {`
            `SmilePassClient smilePassClient = new SmilePassRestClient("{{API_KEY}}");`
            `smilePassClient.register(prepareRegistrationJson(), this);`
        `} catch (ClientException e) {`
            `e.printStackTrace();`
            `ClientError clientError = e.error;`
        `}`
    `}`

### Step 5. Implement listeners for getting callback of any event. 
For registration, implement `OnRegistrationResponseListener` and handle callback as follows:
`@Override`
    `public void onRegistrationResponse(JSONObject jsonObject, Throwable throwable) {`
        `if (throwable != null) {`
            `if (throwable instanceof ServerException) {`
                `ServerError serverError = ((ServerException) throwable).error;`
                `Log.e(TAG, "onRegistrationResponse(): error=" + serverError.toString());`
            `} else {`
                `Log.e(TAG, "onRegistrationResponse(): error=" + throwable.getMessage());`
            `}`
        `} else {`
            `try {`
                `Log.i(TAG, "onRegistrationResponse(): json=" + jsonObject);`
            `} catch (JSONException e) {`
                `e.printStackTrace();`
            `}`
        `}`
    `}`