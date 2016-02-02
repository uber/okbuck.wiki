Exopackage: A technique for fast, iterative Android development.

There are 4 steps to enable it:

1 . Follow step 6 of [BUCK official Exopackage guide](https://buckbuild.com/article/exopackage.html), but when it tells you to modify your BUCK file, just skip the modification.

2 . set OkBuck exopackage related configuration in your root build.gradle:

**NOTE TAHT** below are example, do not copy these into your configuration! See more at below.

```gradle
okbuck {
    ...
    exopackage = [
            app: true
    ]
    appClassSource = [
            app: 'src/main/java/com/github/piasy/okbuck/example/AppShell.java'
    ]
    appLibDependencies = [
            app: [
                    'buck-android-support',
                    'multidex',
                    'javalibrary',
            ]
    ]
    ...
}
```

3 . Inside `exopackage` map, just add a key-value pair, key is your application module name, and value is `true` (of course true when you want enable exopackage)

4 . `appClassSource` and `appLibDependencies` values are the official guide modification, which should be determined by experiment.

`appClassSource` value is your AppShell class full classpath.

The start value of `appLibDependencies` could be `'buck-android-support'`, then run `./gradlew okbuck`, then run your `buck install` command, (e.g. `buck install -r app`). 

If buck failed with error like:

```bash
/Users/piasy/src/OkBuck/app/src/main/java/com/github/piasy/okbuck/example/AppShell.java:27: error: package android.support.multidex does not exist
import android.support.multidex.MultiDex;
                               ^
/Users/piasy/src/OkBuck/app/src/main/java/com/github/piasy/okbuck/example/AppShell.java:48: error: can't find symbol
            MultiDex.install(this);
```

then you should add `'multidex'` into `appLibDependencies` value list, and `'multidex'` is the module/jar/aar which the unfound symbol locates, and only specify its name is ok.