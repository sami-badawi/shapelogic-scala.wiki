# Type Level Scala

Type Level programming in Scala is gaining popularity with libraries as Cats, ScalaZ, Shapeless and Spire. 
This is a higher abstraction level and have a steep learning curve.

Shapelogic Scala's goal is to use type level programming but shield the user of the library from it.

# Normalizing Signed Byte and Short

Normalizing signed Byte and Short is one of the problem with image processing that causes a lot of indirection.
Bytes in image processing are unsigned while Bytes in Java / Scala are signed.
This is a good candidate for type level programming.

First approach for handling this is having implicit with different priorities that will take a buffer type and translate it to say a calculation type with normalized sign. This topic is quite extensive and have it own page:
[Priority-of-Implicit-Scope](Priority-of-Implicit-Scope)
