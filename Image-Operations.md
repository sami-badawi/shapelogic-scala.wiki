# Image Operations

Image Operations are a little tricky. The type system does not give very good support for the special traits of a buffered image.

The [Haskell library Repa](https://wiki.haskell.org/Numeric_Haskell:_A_Repa_Tutorial) moved the structure of an image into the type system, but Repa is hard to work with and not very intuitive coming from a non Haskell background.

Simplest Image Operations is [ImageOperation](https://github.com/sami-badawi/shapelogic/blob/master/src/main/scala/org/shapelogic/sc/operation/ImageOperation.scala)
This creates an image of a possibly different type but with same structure where the same function is handling each color channel in parallel.

Image Operations is work in progress.
