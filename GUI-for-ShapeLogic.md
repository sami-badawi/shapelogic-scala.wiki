The primary focus for ShapeLogic is to be an image processing library.

## JavaFX GUI
ShapeLogic has a simple JavaFX GUI. See image below:

## ImageJ GUI
There is also an experimental branch, feature/imagej, that has a ImageJ GUI. 

It just starts up the ImageJ GUI. But this might be a good way to integrate ShapeLogic into ImageJ.

## Build and Start Instructions

```scala
sbt stage

This will build everything.

To start JavaFX GUI:
target/universal/stage/bin/shapelogic

To start with ImageJ GUI:

target/universal/stage/bin/shapelogic -main "org.shapelogic.sc.imagej.ImageJGui" image/440px-Lenna.png 

target/universal/stage/bin/shapelogic -main "org.shapelogic.sc.imagej.ImageJGui"
```

![ShapeLogic GUI](https://github.com/sami-badawi/shapelogic-scala/blob/master/image/JavaFX_ShapeLogic_GUI.png)

