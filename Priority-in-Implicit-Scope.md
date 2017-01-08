# Priority in Implicit Scope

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

This problem was resolved. And unit test are not working.

## Problem with Initialization

Another problem is initialization.

```scala
object NumberPromotionSpec {

  /**
   * Number with promoter inside
   */
  class ANumber[@specialized T: ClassTag: Numeric: Ordering](val value: T) {
    def printInfo() = {
      val typeOfInput = implicitly[ClassTag[T]]
      println(s"============= NumberIdPromotion typeOfInput: $typeOfInput")
    }
    lazy val promoterImplicits = new NumberPromotion.HighWithLowPriorityImplicits[T]()
    import promoterImplicits._

    //This is probably done at compile time and at that time it does not have the type info
    //That is the main problem
    lazy val promoter: NumberPromotion[T] = implicitly[NumberPromotion[T]]
    lazy val promoted = promoter.promote(value)
  }

  class AByte(byte: Byte) extends ANumber[Byte](byte) {
  }

  val minus1: AByte = new AByte(-1)

  val minus1ANumber = new ANumber[Byte](-1)
}
```
