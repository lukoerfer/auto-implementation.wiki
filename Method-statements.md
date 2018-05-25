The *implementations* annotation processor can implement a method in two different ways:

* Return a return-type specific default value (`false` for booleans, `0` for integers, `0.0` for floats, `null` for objects)
* Throw an `UnsupportedOperationException`

Depending on the use case, one can decide which statements should be used to implement the interface or abstract class by using the **allMethods** parameter on the annotation:

    @Implementation(allMethods=StatementType.THROW)

