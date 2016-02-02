Below are the full todo list.

Contributions are welcome! If you want to help improve OkBuck, please comment on the corresponding issue, with your expected fix due date, I'll pull you in and assign it to you, and push you. :smile: 

+  [Proguard support](#proguard-support)
+  [test/androidTest support](#testandroidtest-support)
+  [Let BUCK generate jar file of library module?](#let-buck-generate-jar-file-of-library-module)
+  [Support passing parameters to annotation processor?](#support-passing-parameters-to-annotation-processor)
+  [NDK integration](#ndk-integration)
+  [AIDL support](https://github.com/Piasy/OkBuck/issues/40)
+  [FULL BUCK FEATURE SUPPORT!!!](#full-buck-feature-support)

# Details

## Proguard support
Generate proguard rules, to enable release BUCK build, [issue #5](https://github.com/Piasy/OkBuck/issues/5). NOTE!!! this doesn't mean let BUCK to create your production release apk files, I really suggest you create your production release apk file through gradle, because gradle has far more features which are very important in production release, e.g. multi-product flavor.

## test/androidTest support
Analyze the testCompile, androidTestCompile dependencies, and generate the test/instrumentation test BUCK rules to support test/instrumentation test build. See [issue #4](https://github.com/Piasy/OkBuck/issues/4).

## Let BUCK generate jar file of library module?
I haven't dig into it, but I think it could. See [issue #26](https://github.com/Piasy/OkBuck/issues/26).

## Support passing parameters to annotation processor?
See [issue #28](https://github.com/Piasy/OkBuck/issues/28).

## NDK integration
See [issue #38](https://github.com/Piasy/OkBuck/issues/38).

## FULL BUCK FEATURE SUPPORT!!!
This is the **final goal** of OkBuck, whatever you could do with BUCK manually could be done with OkBuck **automatically**. No issue for this, keep working!