# Known caveats
+  (BUCK) [Butterknife Usage](#butterknife-usage).
+  (BUCK) Incompatible with AndroidAnnotations, the same reason as ButterKnife.
+  (BUCK) [AIDL work-around](#aidl-work-around)
+  (BUCK) [SqlDelight work-around](#sqldelight-work-around)
+  (BUCK) [Incompatible with Fabric crash report](#incompatible-with-fabric-crash-report).
+  (OkBuck) `javax.annotation` dependency should be `compile` scope, rather `provided`.
+  (BUCK) Sub modules must locate inside root project dir


# Details

## Butterknife Usage
To use buck with butterknife, you need to use `R2` instead of `R` in all (library & app) android gradle modules.
+ Apply the Butterknife Gradle Plugin 
+ Change `@BindView(R.id.foo)` to `@BindView(R2.id.foo)`.

## AIDL work-around
If you used self implement parcelable in your aidl, you need create a separate library module contains those custom implementations, otherwise BUCK build will fail. See the example of [common module](https://github.com/OkBuilds/OkBuck/tree/master/libraries/common) and [parcelable module](https://github.com/OkBuilds/OkBuck/tree/master/libraries/parcelable).

## SqlDelight work-around
If you are using [SqlDelight](https://github.com/square/sqldelight), to let BUCK work with it, you should add the [SqlDelightBin](https://github.com/OkBuilds/SqlDelightBin) dependency to the module which you apply `sqldelight` plugin: 

``` gradle
provided 'com.github.okbuilds:SqlDelightBin:0.4.3'
```

See the example of [app module](https://github.com/OkBuilds/OkBuck/tree/master/app).

## Incompatible with Fabric crash report
Fabric crash report gradle plugin will generate an unique uuid during the process of gradle build, and will upload this uuid to its server, and this uuid will be used at runtime of your application (by adding this uuid to the string res of your app), while these jobs couldn't be done by BUCK, more detail could be found at [#10](https://github.com/Piasy/OkBuck/issues/10).

Workaround:
  +  Define a BuildConfig in build.gradle, with default value to disable fabric (not call Fabric.with(...) method) but flavor value to enable it. 
  +  Then use OkBuck and BUCK in daily develop build, but use gradle build to release.