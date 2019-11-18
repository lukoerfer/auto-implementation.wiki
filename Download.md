The *implementations* annotation processor is available via [JCenter](https://bintray.com/lukoerfer/maven-release-remote/de.lukaskoerfer.implementations). Just add the following lines to the `dependencies` block of your `build.gradle` file:

``` gradle
implementation 'de.lukaskoerfer.implementations:annotations:0.1'
annotationProcessor 'de.lukaskoerfer.implementations:processor:0.1'
```

For the usage with an IDE, we suggest using the [gradle-apt-plugin](https://github.com/tbroyer/gradle-apt-plugin).

You may also download the `.jar` files manually, both for the [annotations](https://bintray.com/lukoerfer/maven-release-remote/download_file?file_path=de%2Flukaskoerfer%2Fimplementations%2Fannotations%2F0.1%2Fannotations-0.1.jar) and the [processor](https://bintray.com/lukoerfer/maven-release-remote/download_file?file_path=de%2Flukaskoerfer%2Fimplementations%2Fprocessor%2F0.1%2Fprocessor-0.1.jar).