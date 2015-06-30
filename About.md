# About

## PixelImage

```java
import net.npe.image.PixelImage;
```

- 32bit 1-Dimensional pixel array
- Upper-Left origin

## PixelFormat

```java
import net.npe.image.PixelFormat;
```

|PixelFormat|Comment|
|:-:|:-:|
|ARGB|for java.awt.image.BufferedImage, android.graphics.Bitmap|
|ABGR|for OpenGL Texture(GL_RGBA)|

## Sample code

Sample to create a 1x1 red pixel PixelImage instance.

```java
import net.npe.image.PixelFormat;
import net.npe.image.PixelImage;

int [] pixels = {0xFFFF0000};
int width = 1;
int height = 1;
PixelFormat format = PixelFormat.ARGB;

PixelImage image = new PixelImage(pixels, width, height, format);
```
