# Type Level Scala

Type Level programming in Scala is gaining popularity with libraries as Cats, ScalaZ, Shapeless and Spire. 
This is a higher abstraction level and have a steep learning curve.

# Normalizing Signed Byte and Short

Normalizing signed Byte and Short is one of the problem with image processing that causes a lot of indirection.
Bytes in image processing are unsigned while Bytes in Java / Scala are signed.
This is a good candidate for type level programming.

## Priority in Implicit Scope

First attempt for a generic is to have a [NumberPromotion trait](https://github.com/sami-badawi/shapelogic-scala/blob/master/src/main/scala/org/shapelogic/sc/operation/NumberPromotion.scala).

Simple solution is to priority in implicit scope to chose the right NumberPromotion implementation.

Here is the best [implicit scope priority](http://eed3si9n.com/revisiting-implicits-without-import-tax) reference.

However using the techniques there did not work.
