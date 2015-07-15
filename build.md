# Build

## Build libraries

### Required

- JDK 1.8 and 1.7
- Android SDK
- Apache Ant

### Edit user settings

Edit user settings in build/build.xml.

```xml
<!-- User settings -->
<property name="android.sdk.jar" value="C:/.../android.jar"/>
<property name="jre7.rt.jar" value="C:/Program Files/Java/jre7/lib/rt.jar"/>
<!-- End of user settings -->
```

### Build

```
cd npe-image-library/build/
ant
```

```
build/dest/npe-image-library-1.0.jar
build/dest/npe-image-library-android-1.0.jar
```
