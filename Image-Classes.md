# Image Classes and Traits

Central to Shapelogic Scala is minimal generic image traits and classes.

# Image Trait

There are 3 image trait. They are all minimal generic.

* ReadImage
* WriteImage
* BufferImageTrait

They are Simulacrum type classes. This means that it is easy to wrap these around many image classes.

## ReadImage
[ReadImage](https://github.com/sami-badawi/shapelogic/blob/master/src/main/scala/org/shapelogic/sc/image/ReadImage.scala) has minimal read functionality.

## WriteImage
WriteImage has minimal read and write functionality.
Subclass of ReadImage

## BufferImageTrait


# Image Classes

* BufferImage

## BufferImage
BufferImage is a buffered memory based image. 
Subclass of ReadImage and WriteImage.
It has minimal read and write functionality.

