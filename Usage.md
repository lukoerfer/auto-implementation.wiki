Simply add the `Implementation` annotation on an interface or abstract class. It is possible to use the annotation multiple times on the same element. The annotation processor will create a new class for each provided annotation. Each new class will implement the annotated interface (or extend the annotated abstract class) by implementing each unimplemented method:

    @Implementation
    public interface Listener {
        boolean isActive();
        void onShow();
        void onHide();
    }
    
Generated code:

    public class DefaultListener implements Listener {
        public boolean isActive() {
            return false;
        }
        public void onShow() {
            return;
        }
        public void onHide() {
            return;
        }
    }

The implementation class name and package may be modified as well as the code blocks used in the method implementations by using the following parameters below:

* **name** - a `String`, defaults to an empty string
* **nameFormat** - on from the `NameFormat` enum, defaults to `NameFormat.DEFAULT`
* **nameParam** - a `String`, defaults to an empty string
* **packageName** - a `String`, defaults to `"%s"`
* **allMethods** - one from the `Statement` enum, defaults to `Statement.RETURN`
* **voidMethods** - one from the `Statement` enum, defaults to `Statement.DEFAULT`
* **valueMethods** - one from the `Statement` enum, defaults to `Statement.DEFAULT`
* **objectMethods** - one from the `Statement` enum, defaults to `Statement.DEFAULT`

### Class name



### Package name

By default, the implementation class will be put into the same package as the annotated element. Using the **packageName** parameter, you can modify the target package. Either specify an absolute package name or pass a format string with `%s` as placeholder for the package name of the annotated element (for relative package names):

    @Implementation(packageName="%s.implementation")
    // "com.test.interfaces" => "com.test.interfaces.implementation"
    
You can use hyphens (`-`) as package components to walk back in the package tree:

    @Implementation(packageName="%s.-.implementation")
    // "com.test.interfaces" => "com.test.implementation"
    
### Method code blocks

