The *implementations* annotation processor can implement a method in two different ways:

* Return a return-type specific default value (`false` for booleans, `0` for integers, `0.0` for floats, `null` for objects)
* Throw a `UnsupportedOperationException` 