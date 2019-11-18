The *autoplementations* annotation processor can implement a method in two different ways:

* Return a return-type specific default value (`false` for booleans, `0` for integers, `0.0` for floats, `null` for objects)
* Throw an `UnsupportedOperationException`

Depending on the use case, one can decide which statements should be used to implement the interface or abstract class by using the **all** parameter on the annotation:

``` java
@Autoplementation(all=StatementType.THROW)
```

The example above will cause any method on the implemented class to throw an `UnsupportedOperationException` when invoked.

To handle methods with different return-types differently, one can use the parameters **voids**, **values** and **objects**. The setting on each the those parameters will overwrite the setting on the **all** parameters if it differs from `StatementType.Default`:

``` java
@Autoplementation(objects=StatementType.THROW)
```

The example above will generate a class implementation, that will throw an `UnsupportedOperationException` for each method with a non-primitive (and non-void) return-type.