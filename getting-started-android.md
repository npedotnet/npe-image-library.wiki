# Getting Started on Android

## Sammary

Supports

- JPEG/GIF/PNG/BMP/WebP(Android 4.0+)
- DDS/PSD/TGA

<img src="http://3dtech.jp/wiki/npe-image-library/AndroidImageReader.png" style="width:50%;height:50%;"/>

## Eclipse Android Project Settings

Add build/dest/npe-image-library-android-1.0.jar to your project.

<img src="http://3dtech.jp/wiki/npe-image-library/npe-image-library-android-eclipse-settings1.png" style="width:50%;height:50%;"/>

Check npe-image-library-android-1.0.jar on **Order and Export** Tab.

<img src="http://3dtech.jp/wiki/npe-image-library/npe-image-library-android-eclipse-settings2.png" style="width:50%;height:50%;"/>

## Coding

```java
import net.npe.image.util.android.AndroidImageReader;
```

### Create a Bitmap with Activity(Context)

```java
String path = "test.png";
Bitmap bitmap = AndroidImageReader.createBitmap(path, this);
```

### Create a Bitmap with Assets(AssetManager)

```java
String path = "images/test.png";
Bitmap bitmap = AndroidImageReader.createBitmap(path, this.getAssets());
```

### Create a Bitmap from a PixelImage

```java
PixelImage image = ...;
Bitmap bitmap = AndroidImageReader.createBitmap(image);
```

### Create a PixelImage with Activity(Context)

```java
String path = "test.png";
PixelImage image = AndroidImageReader.read(path, this);
```

### Create a PixelImage with Assets(AssetManager)

```java
String path = "images/test.png";
PixelImage image = AndroidImageReader.read(path, this.getAssets());
```

### Create a PixelImage from a Bitmap

```java
Bitmap bitmap = ...;
PixelImage image = AndroidImageReader.createPixelImage(bitmap);
```
