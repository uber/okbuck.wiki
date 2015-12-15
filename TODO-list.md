Below are the full todo list.

Contributions are welcome! If you want to help improve OkBuck, please comment on the corresponding issue, with your expected fix due date, I'll pull you in and assign it to you, and push you. :smile: 

+  [Proguard support](#proguard-support)
+  [~~Make debug build of BUCK debuggable~~](#make-debug-build-of-buck-debuggable)
+  [~~Let `okbuckDebug`, `okbuckRelease` create really debug and release BUCK config~~](#let-okbuckdebug-okbuckrelease-create-really-debug-and-release-buck-config)
+  [~~test/androidTest support~~](#testandroidtest-support)
+  [~~Better solution for dependency conflict~~](#better-solution-for-dependency-conflict)
+  [~~Better solution for local jar dependency~~](#better-solution-for-local-jar-dependency)
+  [~~Merge dependencies' manifest~~](#merge-dependencies-manifest)
+  [~~Merge resources in different configuration?~~](#merge-resources-in-different-configuration)
+  [~~NDK support~~](#ndk-support)
+  [Let BUCK generate jar file of library module?](#let-buck-generate-jar-file-of-library-module)
+  [~~Support non-standard gradle project structure, even custom, with configurations~~](#support-non-standard-gradle-project-structure-even-custom-with-configurations)
+  [Support passing parameters to annotation processor?](#support-passing-parameters-to-annotation-processor)
+  [~~Multi-product flavor and build variant support?~~](#multi-product-flavor-and-build-variant-support)
+  [BUCK Exopackage support](#buck-exopackage-support)
+  [NDK integration](#ndk-integration)
+  [AIDL support](https://github.com/Piasy/OkBuck/issues/40)
+  [FULL BUCK FEATURE SUPPORT!!!](#full-buck-feature-support)

# Details

## Proguard support
Generate proguard rules, to enable release BUCK build, [issue #5](https://github.com/Piasy/OkBuck/issues/5). NOTE!!! this doesn't mean let BUCK to create your production release apk files, I really suggest you create your production release apk file through gradle, because gradle has far more features which are very important in production release, e.g. multi-product flavor.

## ~~Make debug build of BUCK debuggable~~
Use genrule to create an `AndroidManifest.xml` that contains `android:debuggable="true"`, and use this generated manifest to create the debug apk file. See [issue #3](https://github.com/Piasy/OkBuck/issues/3).

Added at v0.4.6.

## ~~Let okbuckDebug, okbuckRelease create really debug and release BUCK config~~
And after proguard and debuggable apk are supported, it's time to enable `package_type` of `android_binary()`. See [issue #24](https://github.com/Piasy/OkBuck/issues/24).

After two months use of BUCK, I don't think this is really necessary.

## test/androidTest support
Analyze the testCompile, androidTestCompile dependencies, and generate the test/instrumentation test BUCK rules to support test/instrumentation test build. See [issue #4](https://github.com/Piasy/OkBuck/issues/4).

I think there is no need to do test with BUCK.

## ~~Better solution for dependency conflict~~
See [issue #7](https://github.com/Piasy/OkBuck/issues/7) and [Known caveats](https://github.com/Piasy/OkBuck/wiki/Known-caveats#handle-dependency-conflict).

## ~~Better solution for local jar dependency~~
See [issue #8](https://github.com/Piasy/OkBuck/issues/8) and [Known caveats](https://github.com/Piasy/OkBuck/wiki/Known-caveats#dependencies-in-local-libs-directory-may-not-be-imported-correctly).

## ~~Merge dependencies' manifest~~
BUCK now support manifest merge, generate the corresponding rule to merge dependencies' manifest. See [issue #25](https://github.com/Piasy/OkBuck/issues/25).

Done by [#36](https://github.com/Piasy/OkBuck/pull/36).

## ~~Merge resources in different configuration?~~
Values like `values`, `values-v21` should be able to merged during BUCK build, see [issue #30](https://github.com/Piasy/OkBuck/issues/30).

## ~~NDK support~~
See [issue #22](https://github.com/Piasy/OkBuck/issues/22).

Done by [#37](https://github.com/Piasy/OkBuck/pull/37). This support means prebuilt native library support, NDK integration will be another issue.

## Let BUCK generate jar file of library module?
I haven't dig into it, but I think it could. See [issue #26](https://github.com/Piasy/OkBuck/issues/26).

## ~~Support non-standard gradle project structure, even custom, with configurations~~
See [issue #27](https://github.com/Piasy/OkBuck/issues/27).

Done by [#36](https://github.com/Piasy/OkBuck/pull/36). Example is [the dummylibrary module](https://github.com/Piasy/OkBuck/tree/master/dummylibrary).

## Support passing parameters to annotation processor?
See [issue #28](https://github.com/Piasy/OkBuck/issues/28).

## ~~Multi-product flavor and build variant support?~~
Even though BUCK doesn't support multi-product flavor, we can still merge multiple source set and create **one flavor/variant at one time**. See [issue #29](https://github.com/Piasy/OkBuck/issues/29).

## BUCK Exopackage support
This need custom configuration. See [example](https://github.com/yolotv/CleanAndroid/blob/7ebb393aeca04492e9686e815ca265c6b57e65de/BUCK) and [issue #9](https://github.com/Piasy/OkBuck/issues/9).

## NDK integration
See [issue #38](https://github.com/Piasy/OkBuck/issues/38).

## FULL BUCK FEATURE SUPPORT!!!
This is the **final goal** of OkBuck, whatever you could do with BUCK manually could be done with OkBuck **automatically**. No issue for this, keep working!