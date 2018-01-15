This error message is a bit confusing so I'm creating this issue in case it hits anyone else.
```
* What went wrong:
Execution failed for task ':setupOkbuck'.
> Could not resolve all dependencies for configuration ':buckLint_deps'.
   > Cannot resolve external dependency com.android.tools.lint:lint:25.3.2 because no repositories are defined.
     Required by:
         project :
```
This means that you likely need a repositories block in `project: ` which in this case is the root build.gradle where the okbuck plugin is applied.
An example would be:
```
repositories {
  google()
  jcenter()
}
```

or

```
allprojects { 
  repositories {
    google()
    jcenter()
  }
}
```

this would not work because it doesn't add a repositories block to the root project
```
subprojects {
  repositories {
    google()
    jcenter()
  }
}
```