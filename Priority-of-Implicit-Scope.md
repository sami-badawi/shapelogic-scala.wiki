### Code example of priority of implicit scope in image processing

Bytes in image processing are unsigned while Bytes in Java / Scala are signed. When you do calculation on byte images you often need to do then using integers.

This problem can be solved having specialized image classes for every type of image. Here is the [BoofCV class hierarchy](http://boofcv.org/index.php?title=Tutorial_Images).

Shapelogic Scala aims to make generic image processing code possible.
The problem is that going from the Byte type you need a generic way of promoting a signed byte to an unsigned number in a different type.
While for Float image you can do everything in floats.
To handle this you need some sort of dependently typed programming.

Finding a workable solution took quite a bit of trail and error. This page has 2 solutions and ends with beginner mistakes.

# Generic Implicit Build From List of Individual Implicit

It seems like you should be able to have one generic identity promotion, NumberIdPromotion made implicit in LowPriorityImplicits, that works for every different types overridden by the number promoter for Byte that takes special handling. 

Turns out that it is much simpler to statically instantiate one promoter for each primitive numer type package them up in one object, NormalPrimitiveNumberPromotionImplicits, and import that.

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
  val byteMask: Int = 0xff
  val shortMask: Int = 0xffff

  object BytePromotion extends NumberPromotion[Byte] {
    type Out = Int
    def promote(input: Byte): Int = {
      input & byteMask
    }
  }

  class NumberIdPromotion[@specialized(Byte, Short, Int, Long, Float, Double) 
    I: ClassTag: Numeric: Ordering]() 
  extends NumberPromotion[I] {
    type Out = I

    def promote(input: I): I = {
      input
    }
  }

  object NormalPrimitiveNumberPromotionImplicits {
    implicit val bytePromotionImplicit = BytePromotion
    implicit val shortPromotionImplicit = ShortPromotion
    implicit lazy val intPromotionImplicit = new NumberPromotion.NumberIdPromotion[Int]
    implicit lazy val floatPromotionImplicit = new NumberPromotion.NumberIdPromotion[Float]
    implicit lazy val doublePromotionImplicit = new NumberPromotion.NumberIdPromotion[Double]
  }

```


# Priority of Implicit Scope

Shapelogic first working strategy for solving this problem is using **priority of implicit scope**, a techniques often used in [Shapeless](https://github.com/milessabin/shapeless).

Main trait in type based generic number promotion trait is [NumberPromotion](https://github.com/sami-badawi/shapelogic-scala/blob/master/src/main/scala/org/shapelogic/sc/operation/NumberPromotion.scala). The companion object contains a lot of helpers that will actually do the e.g.: HighWithLowPriorityImplicits.

See [NumberPromotion unit tests](https://github.com/sami-badawi/shapelogic-scala/blob/master/src/test/scala/org/shapelogic/sc/operation/NumberPromotionSpec.scala) for more details.

```scala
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

class HighWithLowPriorityImplicits[@specialized I: ClassTag: Numeric: Ordering] extends LowPriorityImplicits[I] {
    val typeOfInput = implicitly[ClassTag[I]]
    implicit lazy val piorityNumberIdPromotionByte = BytePromotion
  }
```

This works well enough for unit tests:
### For Byte
```scala
  val promoterImplicits = new NumberPromotion.HighWithLowPriorityImplicits[Byte]()
  import promoterImplicits._

  // Tried to put LowPriorityImplicitsByte in package object it was still ambigoues
  //  import operation._

  test("promotedMinus1 == 255") {
    val promoter: NumberPromotion[Byte] = implicitly[NumberPromotion[Byte]]
    val promotedMinus1 = promoter.promote(minus1.value)
    assertResult(255) { promotedMinus1 }
  }
```
### For Int
```scala
  val promoterImplicits = new NumberPromotion.HighWithLowPriorityImplicits[Int]()
  import promoterImplicits._

  test("promotedMinus1 == -1") {
    val promoter: NumberPromotion[Int] = implicitly[NumberPromotion[Int]]
    val promotedMinus1 = promoter.promote(minus1.value)
    assertResult(-1) { promotedMinus1 }
  }
```

Simple solution is to priority in implicit scope to chose the right NumberPromotion implementation.

Here is the best [implicit scope priority](http://eed3si9n.com/revisiting-implicits-without-import-tax) reference.

## AUX / Lemma Pattern to the Rescue

There are a lot of problems with combining generic and priority of implicit scope. The way to get around this is to use the AUX / lemma pattern. 

Here is a solution that is both generic and using priority implicit scope:

```scala
  case class ANumberWithImplicit[@specialized I: ClassTag: Numeric: Ordering, @specialized O](val value: I)(implicit promoter: NumberPromotion.Aux[I, O]) {
    lazy val promoted: O = promoter.promote(value)
  }

  test("ANumberWithImplicit(-1).promoted == 255") {
    lazy val promoterImplicits = new NumberPromotion.HighWithLowPriorityImplicits[Byte]()
    import promoterImplicits._
    val byte: Byte = -1
    val aNumberWithImplicit = new ANumberWithImplicit(byte)
    val expected = 255 //XXX should be 255
    val actual: Int = aNumberWithImplicit.promoted
    assertResult(expected) { actual }
  }
```

## Problems with Combining Generic and Priority of Implicit Scope

The scope priority rules are not playing nice with specialization and generics. Here are a few of the error messages that this caused:

Approach for for priority of number promoter

1. LowPriorityImplicits must be a trait otherwise it will not be specialized
1. LowPriorityImplicits cannot be a trait since traits cannot take context bounds and I need that for it to be specialized

### Error messages
```
class LowPriorityImplicits must be a trait. Specialized version of class HighWithLowPriorityImplicits will inherit generic org.shapelogic.sc.operation.NumberPromotion.LowPriorityImplicits[Boolean]

traits cannot have type parameters with context bounds `: ...' nor view bounds `<% ...'
```

This problem was resolved. And unit test are not working.

## Problem with Initialization of Class

Another problem is initialization of class. 
So while ```NumberPromotion.HighWithLowPriorityImplicits[T]``` worked in unit tests with but Int and Byte numbers, it does not work when it is build into another class. Here is a simplified example with a class ```ANumber[T]``` that is just a wrapper around a generic number:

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

### Failed test for ANumber

Here is an example class ANumber.  The number promotion is done inside the class that needs it. That did not work:

```scala
  test("minus1.promoted == 255") {
    minus1.promoted
    minus1.printInfo
    val expected = -1 //XXX should be 255
    assertResult(expected) { minus1.promoted }
  }

  test("minus1ANumber.promoted == 255") {
    minus1.promoted
    minus1.printInfo
    val expected = -1 //XXX should be 255
    assertResult(expected) { minus1ANumber.promoted }
  }
```
