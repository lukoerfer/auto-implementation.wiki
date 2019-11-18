The three parameters **name**, **nameFormat** and **nameParam** form the name of the generated implementation class.
You can use **name** to directly specify a name:

``` java
@Implementation(name="MyInterfaceImplementation")
public interface MyInterface { }
```

However, you may want to generate the class name dynamically based on the name of the annotated interface or class. Just use the **nameFormat** parameter to choose how the name should be generated (according to your naming conventions). For specific choices of the **nameFormat** parameter, the **nameParam** parameter may provide additional flexibility. The different choices for the **nameFormat** parameter (from the `NameFormat` enum) are explained below:

### DEFAULT (the default option)

Adds the prefix `Default` to the name of the annotated element:

``` java
@Implementation(nameFormat=NameFormat.DEFAULT) // or simply @Implementation
public interface Listener { }
```

The implementation class will be named `DefaultListener`.

### ADAPTER

Adds the suffix `Adapter` to the name of the annotated element:

``` java
@Implementation(nameFormat=NameFormat.ADAPTER)
public interface Listener { }
```

The implementation class will be named `ListenerAdapter`.

### IMPL

Adds the suffix `Impl` to the name of the annotated element:

``` java
@Implementation(nameFormat=NameFormat.IMPL)
public interface Listener { }
```

The implementation class will be named `ListenerImpl`.

### ABSTRACT

If the name of the annotated element starts with the prefix `Abstract`, the prefix will be removed from the name. Otherwise, the prefix `Abstract` will be added to the name of the annotated element:

``` java
@Implementation(nameFormat=NameFormat.ABSTRACT)
public interface Listener { }
```

The implementation class will be named `AbstractListener`.

``` java
@Implementation(nameFormat=NameFormat.ABSTRACT)
public interface AbstractListener { }
```

The implementation class will be named `Listener`.

### ADD_PREFIX

Adds the **nameParam** parameter as prefix to the name of the annotated element:

``` java
@Implementation(nameFormat=NameFormat.ADD_PREFIX, nameParam="My")
public interface Listener { }
```

The implementation class will be named `MyListener`. If no **nameParam** parameter is provided, the prefix will default to `Default` (equal to the **DEFAULT** name format).

### ADD_SUFFIX

Adds the **nameParam** parameter as prefix to the name of the annotated element:

``` java
@Implementation(nameFormat=NameFormat.ADD_SUFFIX, nameParam="Class")
public interface Listener { }
```

The implementation class will be named `ListenerClass`. If no **nameParam** parameter is provided, the suffix will default to `Adapter` (equal to the **ADAPTER** name format).

### REMOVE_PREFIX

Removes the **nameParam** parameter as prefix from the name of the annotated element:

``` java
@Implementation(nameFormat=NameFormat.REMOVE_PREFIX, nameParam="I")
public interface IListener { }
```

The implementation class will be named `Listener`. If no **nameParam** parameter is provided, the prefix will default to `Abstract` (equal to the **ABSTRACT** name format, but removal only).

### CUSTOM

Uses the **nameParam** parameter as format for the `String.format` method. The name of the annotated element will be passed as single argument:

``` java
@Implementation(nameFormat=NameFormat.CUSTOM, nameParam="Default%sAdapter")
public interface Listener { }
```
    
The implementation class will be named `DefaultListenerAdapter`. If no **nameParam** parameter is provided, the format will default to `Default%s` (equal to the **DEFAULT** name format).