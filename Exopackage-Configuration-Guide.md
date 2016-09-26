Exopackage: A technique for fast, iterative Android development.

There are 4 steps to enable it:

1 . Follow step 6 of [BUCK official Exopackage guide](https://buckbuild.com/article/exopackage.html), but when it tells you to modify your BUCK file, just skip the modification.

先按照[官方指南的第 6 步](https://buckbuild.com/article/exopackage.html)改造自己的工程代码，但是不需要修改 BUCK 文件，因为它们是 OkBuck 生成的。

2 . set OkBuck exopackage related configuration in your root build.gradle:

**NOTE TAHT** below are example, do not copy these into your configuration! See more at below.

在根目录的 build.gradle 里面进行 ExoPackage 相关配置，但是注意，不要直接 copy，根据你的实际项目进行配置。

```gradle
okbuck {
    ...
    exopackage = [
            app: true
    ]
    appLibDependencies = [
            'appProd': [
                    'buck-android-support',
                    'com.android.support:multidex',
                    'libraries/javalibrary:main',
                    'libraries/common:paidRelease',
            ],
            'appDev': [
                    'buck-android-support',
                    'com.android.support:multidex',
                    'libraries/javalibrary:main',
                    'libraries/common:freeDebug',
            ],
            'appDemo': [
                    'buck-android-support',
                    'com.android.support:multidex',
                    'libraries/javalibrary:main',
                    'libraries/common:paidRelease',
            ]
    ]
    ...
}
```

3 . Inside `exopackage` map, just add a key-value pair, key is your application module name, and value is `true` (of course true when you want enable exopackage)

`exopackage` 是一个 map，用来指定哪些 module 开启 ExoPackage，key 就是 app module 的名字。

4 . `appLibDependencies` is the official guide modification, which should be determined by experiment.

The start value of `appLibDependencies` could be `'buck-android-support'`, then run `./gradlew okbuck`, then run your `buck install` command, (e.g. `buck install -r app`). 

`appLibDependencies` 就是官方指南中涉及到的 app lib 的依赖，ExoPackage 会把 app 类单独打一个包，所以需要把它的依赖指出来。你当然可以通过某种分析工具分析出它的依赖，但是我觉得实验几次也能确定。首先把 `'buck-android-support'` 加进去，再执行 `./gradlew okbuck` 和 `buck install -r app`（具体命令需要替换），如果运行的时候报错某各类找不到，那就把它所在的库加入到依赖中。

If buck failed with error like:

```bash
/Users/piasy/src/OkBuck/app/src/main/java/com/github/piasy/okbuck/example/AppShell.java:27: error: package android.support.multidex does not exist
import android.support.multidex.MultiDex;
                               ^
/Users/piasy/src/OkBuck/app/src/main/java/com/github/piasy/okbuck/example/AppShell.java:48: error: can't find symbol
            MultiDex.install(this);
```

then you should add `'com.android.support:multidex'` into `appLibDependencies` value list, and `'com.android.support:multidex'` is the module/jar/aar which the unfound symbol locates, and you can either set it as group name pair(`'com.android.support:multidex'`), or only name(`'multidex'`), and for local library module, it should be in the format of `"${path}:${variant}"`, e.g. `'libraries/javalibrary:main'` and `'libraries/common:paidRelease'`.

库依赖的添加方式很灵活，以 `'com.android.support:multidex'` 为例，这是全名指定，也可以只指定为 `'multidex'`，如果是本地 module，就可以是 `"${path}:${variant}"` 的形式，例如 `'libraries/javalibrary:main'`，`'libraries/common:paidRelease'`。