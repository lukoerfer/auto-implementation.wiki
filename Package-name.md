By default, the implementation class will be put into the same package as the annotated element. Using the **packageName** parameter, you can modify the target package. Either specify an absolute package name or pass a format string with `%s` as placeholder for the package name of the annotated element (for relative package names):

``` java
@Implementation(packageName="%s.implementation")
// "com.test.interfaces" => "com.test.interfaces.implementation"
```
    
You can use hyphens (`-`) as package components to walk back in the package tree:

``` java
@Implementation(packageName="%s.-.implementation")
// "com.test.interfaces" => "com.test.implementation"
```