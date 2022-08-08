## SDK Library

Android SDK v3.1+ comes with the support of 32 bit and 64-bit architecture for ARM and Intel processors.

| Architecture   |      Size      |
|----------|:-------------:|
| Universal |  202.6 MB |
| arm64-v8a |    55.7 MB   |
| armeabi-v7a | 44.2 MB |
| x86_64 | 52 MB |
| x86 | 50.7 MB |

## Sample application - Kitchen Sink

We can split the APK with respect to each architecture and can distribute it individually if required.

```
splits {
    abi {
        enable true
        reset()
        include "x86", "x86_64", "armeabi-v7a", "arm64-v8a"
        universalApk true
    }
}
```

| APK   |      Size      |
|----------|:-------------:|
| Universal |  210 MB |
| arm64-v8a |    62.2 MB   |
| armeabi-v7a | 50.6 MB |
| x86_64 | 58.7 MB |
| x86 | 57.3 MB |

## Google Play

Google Play uses your app bundle to generate and serve optimized APKs for each device configuration, so only the code and resources that are needed for a specific device are downloaded to run your app. You no longer have to build, sign, and manage multiple APKs to optimize support for different devices, and users get smaller, more optimized downloads.

For details: [Google Play Guide](https://developer.android.com/guide/app-bundle)