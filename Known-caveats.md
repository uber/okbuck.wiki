## Butterknife
To use butterknife with buck, you need to use `R2` instead of `R` in all (library & app) android gradle modules.
+ Apply the Butterknife Gradle Plugin 
+ Change `@BindView(R.id.foo)` to `@BindView(R2.id.foo)`.

## AIDL
If you implement parcelable in your aidl, you need create a separate gradle library module containing those custom implementations, otherwise BUCK build will fail. See the example of [common module](https://github.com/OkBuilds/OkBuck/tree/master/libraries/common) and [parcelable module](https://github.com/OkBuilds/OkBuck/tree/master/libraries/parcelable).

## IntelliJ Auto Generated Classes
In order to configure IntelliJ to set up a correct project with OkBuck, you'll need to apply a patch to buck and point your buck wrapper to it.

Apply the diff here:
https://github.com/facebook/buck/issues/1156
Then add this inside the `okbuck{}` part of your `build.gradle` with the url of your buck fork.
```
wrapper {
  repo = 'https://github.com/facebook/buck.git'
}
```

## Fabric
Fabric crash report gradle plugin will generate an unique uuid during the gradle build and will upload this uuid to its server. This uuid will be used at runtime of your application. More details can be found at [#10](https://github.com/Piasy/OkBuck/issues/10). To work around it,
+ Do not use Fabric in debug builds i.e do not call Fabric.with(...) method
+ Use buck for debug builds and gradle for release builds

## Other
+ Incompatible with AndroidAnnotations
+ Sub modules must be located inside root project dir