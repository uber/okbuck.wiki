Buck does support multidex, OkBuck support it since 0.4.7.

There are 3 steps to enable it:

1 . enable multidex in your build.gradle:

```gradle
android {
    ...

    defaultConfig {
        ...
        multiDexEnabled true
        ...
    }
}

dependencies {
    compile 'com.android.support:multidex:1.0.1'
    ...
}
```

2 . set OkBuck multidex related configuration:

```gradle
okbuck {
    ...
    linearAllocHardLimit 7194304
    primaryDexPatterns = [
            '^com/github/piasy/okbuck/example/MyApp^',
            '^android/support/multidex/',
            '^com/github/piasy/okbuck/example/BuildConfig^',
            '^com/github/promeg/xlog_android/lib/XLogConfig^',
            '^com/squareup/leakcanary/LeakCanary^',
    ]
}
```

3 . `linearAllocHardLimit` and `primaryDexPatterns` values should be determined by experiment. 