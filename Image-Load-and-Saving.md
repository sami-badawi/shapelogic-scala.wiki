Currently Shapelogic Scala is using javax.imageio for image load and save.
This created a dependency on Oracle JDK.
The load and save needs more work.

Contenders for an io library:
* javax.imageio
* commons-imaging
* imglib2

# javax.imageio
Comes by default if you are using Oracle JDK. Works well with the AWT BufferedImage.

# commons-imaging
Extensive library.

# imglib2
Used by new ImageJ 2.

