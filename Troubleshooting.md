There are some common problems you can face while adding SmilePass SDK to your app. Following are those problems and their resolutions-

### 1. The problem of okhttp conflict

If you get the problem related to okhttp as follows:

> Error:Program type already present: okhttp3.internal.ws.RealWebSocket

Add following lines in your app level build.gradle-
```gradle
configurations.all {
// OkHttp 3.5.0+ includes the websockets API, so we need this to prevent a conflict
exclude module: 'okhttp-ws'
}
```

### 2. Build failure

If you get build failure error as follows:

> Error:FAILURE: Build failed with an exception.

> What went wrong:
> Execution failed for task ':app:processDebugResources'.
> Android resource linking failed

Make `compileSdkVersion 28` to your app level build.gradle.