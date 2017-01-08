# Type Level Scala

Type Level programming in Scala is gaining popularity with libraries as Cats, ScalaZ, Shapeless and Spire. 
This is a higher abstraction level and have a steep learning curve.

Shapelogic Scala's goal is to use type level programming but shield the user of the library from it.

# Normalizing Signed Byte and Short

Normalizing signed Byte and Short is one of the problem with image processing that causes a lot of indirection.
Bytes in image processing are unsigned while Bytes in Java / Scala are signed.
This is a good candidate for type level programming.

## Priority in Implicit Scope

First attempt for a generic is to have a [NumberPromotion trait](https://github.com/sami-badawi/shapelogic-scala/blob/master/src/main/scala/org/shapelogic/sc/operation/NumberPromotion.scala).

```scala
trait NumberPromotion[I] {
  /*
   * Do not know this type in advance
   */
  type Out

  /**
   * Promote to a place that is better for computation
   * One use is to fix signed Byte to unsigned Byte
   */
  def promote(input: I): Out
}

  class LowPriorityImplicits[@specialized I: ClassTag: Numeric: Ordering] {
    implicit val promotorL = new NumberIdPromotion[I]
  }

  val byteMask: Int = 0xff

  object BytePromotion extends NumberPromotion[Byte] {
    type Out = Int
    def promote(input: Byte): Int = {
      input & byteMask
    }
  }
```

Simple solution is to priority in implicit scope to chose the right NumberPromotion implementation.

Here is the best [implicit scope priority](http://eed3si9n.com/revisiting-implicits-without-import-tax) reference.

## Problems with NumberPromotion

The scope priority rules are not playing nice with specialization and generics

Approach for for priority of number promoter

```scala
class HighWithLowPriorityImplicits[@specialized I: ClassTag: Numeric: Ordering] extends LowPriorityImplicits[I]
```

1. LowPriorityImplicits must be a trait otherwise it will not be specialized
1. LowPriorityImplicits cannot be a trait since traits cannot take context bounds and I need that for it to be specialized

### Error messages
```
class LowPriorityImplicits must be a trait. Specialized version of class HighWithLowPriorityImplicits will inherit generic org.shapelogic.sc.operation.NumberPromotion.LowPriorityImplicits[Boolean]

traits cannot have type parameters with context bounds `: ...' nor view bounds `<% ...'
```
