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
Many different image formats.
Here is an [image load example](https://commons.apache.org/proper/commons-imaging/xref-test/org/apache/commons/imaging/examples/ImageReadExample.html). The library is dependent on using AWT graphical contexts for creating images.
Project is not very active.
The documentation spotty.

# imglib2
The imglib2 lib is used by new ImageJ 2.
It is an elegant framework for handling multi dimensional images.
Also this would make it easier to integrate Shapelogic Scala with ImageJ.
This is not the primary purpose but would make Shapelogic Scala.

#TwelveMonkeys
https://github.com/haraldk/TwelveMonkeys
Pretty lightweight. Fixes problem in Oracles implementation of image handlers.
Dependent on javax.imageio.
