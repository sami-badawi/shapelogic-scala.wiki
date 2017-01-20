# Image Operations

The work horse for generic image processing operations are:

* [SimpleTransform](https://github.com/sami-badawi/shapelogic/blob/master/src/main/scala/org/shapelogic/sc/operation/SimpleTransform.scala)
* [BaseOperation](https://github.com/sami-badawi/shapelogic/blob/master/src/main/scala/org/shapelogic/sc/operation/BaseOperation.scala)

Image Operations are a little tricky. The type system does not give very good support for the special traits of a buffered image.

There is a package with [Image Operations](https://github.com/sami-badawi/shapelogic-scala/tree/master/src/main/scala/org/shapelogic/sc/operation)

Simplest Image Operations is [SimpleTransform](https://github.com/sami-badawi/shapelogic/blob/master/src/main/scala/org/shapelogic/sc/operation/SimpleTransform.scala)
This creates an image of same type but with same structure where the same function is handling each color channel in parallel.

## Generic Image Inverse

Image Inverse is the hello world of image processing operations. This is how it looks in ShapeLogic

```scala

  def makeInverseTransform[@specialized(Byte, Short, Int, Long, Float, Double) 
      T: ClassTag: Numeric: Ordering: TransFunction](
    inputImage: BufferImage[T]): SimpleTransform[T] = {
    import GenericInverse.DirectInverse._
    val genericFunction: TransFunction[T] = implicitly[TransFunction[T]]
    val function: T => T = genericFunction.transform
    new SimpleTransform[T](inputImage)(function)
  }
```

This is using:

```scala

object GenericInverse {
  object DirectInverse {

    val onesByte: Byte = -1
    implicit lazy val byteInverse: TransFunction[Byte] = new TransFunction[Byte] {
      type Res = Byte
      def transform(input: Byte): Byte = {
        (~input).toByte
      }
    }

```

See [ThresholdOperation](https://github.com/sami-badawi/shapelogic-scala/blob/master/src/main/scala/org/shapelogic/sc/operation/ThresholdOperation.scala) for an operation that is a little more general.

Image Operations is work in progress.

The [Haskell library Repa](https://wiki.haskell.org/Numeric_Haskell:_A_Repa_Tutorial) moved the structure of an image into the type system, but Repa is hard to work with and not very intuitive coming from a non Haskell background.

