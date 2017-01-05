# Image Operations

Image Operations are a little tricky. The type system does not give very good support for the special traits of a buffered image.

The [Haskell library Repa](https://wiki.haskell.org/Numeric_Haskell:_A_Repa_Tutorial) moved the structure of an image into the type system, but Repa is hard to work with and not very intuitive coming from a non Haskell background.

There is a package with [Image Operations](https://github.com/sami-badawi/shapelogic-scala/tree/master/src/main/scala/org/shapelogic/sc/operation)

Simplest Image Operations is [ImageOperation](https://github.com/sami-badawi/shapelogic/blob/master/src/main/scala/org/shapelogic/sc/operation/ImageOperation.scala)
This creates an image of a possibly different type but with same structure where the same function is handling each color channel in parallel.

See [ThresholdOperation](https://github.com/sami-badawi/shapelogic-scala/blob/master/src/main/scala/org/shapelogic/sc/operation/ThresholdOperation.scala) for an operation that is a little more general.

Image Operations is work in progress.
