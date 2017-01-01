Currently Shapelogic Scala is using javax.imageio for image load and save.
This created a dependency on Oracle JDK.
The load and save needs more work.

Good video on issues with [image processing in Java](https://vimeo.com/138956645)

Contenders for an io library:
* javax.imageio
* commons-imaging
* imglib2
* TwelveMonkeys

# javax.imageio
Comes by default if you are using Oracle JDK. Works well with the AWT BufferedImage.

# commons-imaging
Extensive library.

# imglib2
Used by new ImageJ 2.

#TwelveMonkeys
https://github.com/haraldk/TwelveMonkeys
Pretty lightweight. Fixes problem in Oracles implementation of image handlers.
Dependent on javax.imageio.
