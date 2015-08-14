# Creating a build environment

Pre-conditions:
* JDK installed
* Gradle installed (e.g. use `brew install gradle` to install it on OSX)

Make yourself comfortable, create an empty `KotlinFirst` directory and move into it.
We will start by creating a reproducible gradle-based build by using the [gradle wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)

So, begin by running

```
$ gradle wrapper
```

This command creates a shell script, named `gradlew`, that is responsible for downloading the correct version of gradle and by starting it.

The next step is to create the `build.gradle` file.
For that, we are using the structure described in the [kotlin help](http://kotlinlang.org/docs/reference/using-gradle.html)

```
buildscript {
  repositories {
    mavenCentral()
  }
  dependencies {
    classpath 'org.jetbrains.kotlin:kotlin-gradle-plugin:0.12.613'
  }
}

apply plugin: "kotlin"

repositories {
  mavenCentral()
}

dependencies {
  compile 'org.jetbrains.kotlin:kotlin-stdlib:0.12.613'
}
```

Notice that this build file uses the special `kotlin` gradle plugin, which defines the task required to compile Kotlin files.
Notice also that the plugin is being provided via Maven, meaning that no special install is required.
Everything needed will be downloaded on the first build run.

With this `build.gradle` file defined, we can do a first build.
And yes, we are aware that no Kotlin source file was defined yet.
Just keep with us while we prepare all the build environment.

After running `./gradlew build` we get the following directory tree.

```
.
├── LICENSE
├── README.md
├── build
│   ├── libs
│   │   └── KotlinFirst.jar
│   └── tmp
│       └── jar
│           └── MANIFEST.MF
├── build.gradle
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew
└── gradlew.bat
```
Notice the `build\libs\KotlinFirst.jar` file meaning that all the build process is in place (the name `KotlinFirst.jar` was inferred from the folder name).
As expected, the `KotlinFirst.jar` does have anything there, except for the manifest, since no source files  exist yet.

```
$ jar tf build/libs/KotlinFirst.jar
META-INF/
META-INF/MANIFEST.MF
```

So, lets start creating some kotlin source files.
First, create the source folder at `src/main/kotlin`.
Notice that this folder name is similar to the `src/main/java` typically used in Java projects, namely the ones based on Maven or Gradle, with the `java` replaced by `kotlin`.
Then, create the `KotlinFirst.kt` source file at that location, with the following contents

```
package pmhsfelix.kotlinfirst

fun main(args:Array<String>) {
    println("Hello world, from kotlin");
}
```

The first line defines the [package](http://kotlinlang.org/docs/reference/packages.html). 
Notice that there isn't a required mapping between package names and directories: the package name is `pmhsfelix.kotlinfirst` but the source file is placed in the root source directory.

The remaining lines define the entry point function (yes, Kotlin can have functions at the [package level](http://kotlinlang.org/docs/reference/functions.html)).

After building the project, the resulting JAR has some classes in it.

```
$ jar tf build/libs/KotlinFirst.jar
META-INF/
META-INF/MANIFEST.MF
pmhsfelix/
pmhsfelix/kotlinfirst/
pmhsfelix/kotlinfirst/KotlinfirstPackage$KotlinFirst$79ace982.class
pmhsfelix/kotlinfirst/KotlinfirstPackage.class
```

The `KotlinfirstPackage.class` appears to be the class created to host the package scope members, namely the `main` function.

We can try to star this application by doing

```
java -cp build/libs/KotlinFirst.jar pmhsfelix.kotlinfirst.KotlinfirstPackage
```

However, an error occurs

```
Exception in thread "main" java.lang.NoClassDefFoundError: kotlin/jvm/internal/Reflection
    at pmhsfelix.kotlinfirst.KotlinfirstPackage.<clinit>(KotlinFirst.kt)
Caused by: java.lang.ClassNotFoundException: kotlin.jvm.internal.Reflection
    at java.net.URLClassLoader.findClass(URLClassLoader.java:381)
    at java.lang.ClassLoader.loadClass(ClassLoader.java:424)
    at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:331)
    at java.lang.ClassLoader.loadClass(ClassLoader.java:357)
    ... 1 more

```
The reason is that even a minimal Kotlin program such as this one requires the Kotlin standard class library, which isn't being provided on the class path.

We can confirm this by looking into the compiled class

```
$javap -c build/classes/main/pmhsfelix/kotlinfirst/KotlinfirstPackage.class

Compiled from "KotlinFirst.kt"
public final class pmhsfelix.kotlinfirst.KotlinfirstPackage {
  public static final kotlin.reflect.KPackage $kotlinPackage;

  static {};
    Code:
       0: ldc           #2                  // class pmhsfelix/kotlinfirst/KotlinfirstPackage
       2: invokestatic  #14                 // Method kotlin/jvm/internal/Reflection.createKotlinPackage:(Ljava/lang/Class;)Lkotlin/reflect/KPackage;
       5: putstatic     #16                 // Field $kotlinPackage:Lkotlin/reflect/KPackage;
       8: return

  public static final void main(java.lang.String[]);
    Code:
       0: aload_0
       1: invokestatic  #26                 // Method pmhsfelix/kotlinfirst/KotlinfirstPackage$KotlinFirst$79ace982.main:([Ljava/lang/String;)V
       4: return
}
```

See how the static constructor is using the `createKotlinPackage`, define in the Kotlin support library.

In order to obtain a build with all the dependencies included, we'll use the [`application`](https://docs.gradle.org/current/userguide/application_plugin.html) gradle plugin.
For that, add the following to the `build.gradle` file.
```
apply plugin: "kotlin" 
apply plugin: "application"

mainClassName = "pmhsfelix.kotlinfirst.KotlinfirstPackage"
```

Afterwards, execute `$ ./gradlew installApp`, which runs the `installApp` task provided by the `application` plugin.

The resulting `build` folder will include the `install` folder with everything required to run the application, namely the Kotlin dependencies (`kotlin-runtime` and `kotlin-stdlib`).

```
├── install
│   └── KotlinFirst
│       ├── bin
│       │   ├── KotlinFirst
│       │   └── KotlinFirst.bat
│       └── lib
│           ├── KotlinFirst.jar
│           ├── kotlin-runtime-0.12.613.jar
│           └── kotlin-stdlib-0.12.613.jar
```

Finally, use `bin/KotlinFirst` shell script to run the application.

```
$ ./build/install/KotlinFirst/bin/kotlinfirst
Hello world, from kotlin
```

And this is all that's required to create a reproducible build environment for Kotlin projects targeting the JVM.

The code is availble at `[https://github.com/pmhsfelix/KotlinFirst/tree/0.1.0]`(https://github.com/pmhsfelix/KotlinFirst/tree/0.1.0).
