# Heroku Hosting #

In the last [example](https://github.com/pmhsfelix/KotlinFirst/wiki/hello-web) we saw how to create a minimalistic 'Hello Web' example using Kotlin and Jetty.
In this example we will show how to host it on [Heroku](https://www.heroku.com).

The pre-requisites for are:
* Having an Heroku account.
* Having the Heroku [toolbelt](https://toolbelt.heroku.com) installed.

The first step is to login with the Heroku account.

```
$ heroku login
```

Then, we create a new Heroku project, named `kotlin-first` (you'll have to choose a different name,).

```
$ heroku create kotlin-first
Creating kotlin-first... done, stack is cedar-14
https://kotlin-first.herokuapp.com/ | https://git.heroku.com/kotlin-first.git
Git remote heroku added
```

As the output suggests, this command creates a new Git remote, that will be used for deploying the app.

```
$ git remote -v
heroku  https://git.heroku.com/kotlin-first.git (fetch)
heroku  https://git.heroku.com/kotlin-first.git (push)
origin  https://github.com/pmhsfelix/KotlinFirst.git (fetch)
origin  https://github.com/pmhsfelix/KotlinFirst.git (push)
```

We can now try to push into this new remote and see what happens.

```
$ git push heroku master
Counting objects: 28, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (22/22), done.
Writing objects: 100% (28/28), 57.25 KiB | 0 bytes/s, done.
Total 28 (delta 3), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote:
remote: -----> Gradle app detected
remote: -----> Installing OpenJDK 1.8... done
remote: -----> Building Gradle app...
remote:        WARNING: The Gradle buildpack is currently in Beta.
remote: -----> executing ./gradlew stage
remote:        Downloading https://services.gradle.org/distributions/gradle-2.4-bin.zip
remote:        ............................................................................................
remote:        Unzipping /app/tmp/cache/.gradle/wrapper/dists/gradle-2.4-bin/1lebsnfoptv8qpa10w6kyy5mp/gradle-2.4-bin.zip to /app/tmp/cache/.gradle/wrapper/dists/gradle-2.4-bin/1lebsnfoptv8qpa10w6kyy5mp
remote:        Set executable permissions for: /app/tmp/cache/.gradle/wrapper/dists/gradle-2.4-bin/1lebsnfoptv8qpa10w6kyy5mp/gradle-2.4/bin/gradle
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-gradle-plugin/0.12.613/kotlin-gradle-plugin-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-project/0.12.613/kotlin-project-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-stdlib/0.12.613/kotlin-stdlib-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-gradle-plugin-api/0.12.613/kotlin-gradle-plugin-api-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-runtime/0.12.613/kotlin-runtime-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-gradle-plugin/0.12.613/kotlin-gradle-plugin-0.12.613.jar
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-stdlib/0.12.613/kotlin-stdlib-0.12.613.jar
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-gradle-plugin-api/0.12.613/kotlin-gradle-plugin-api-0.12.613.jar
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-runtime/0.12.613/kotlin-runtime-0.12.613.jar
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-gradle-plugin-core/0.12.613/kotlin-gradle-plugin-core-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/commons-io/commons-io/2.4/commons-io-2.4.pom
remote:        Download https://repo1.maven.org/maven2/org/apache/commons/commons-parent/25/commons-parent-25.pom
remote:        Download https://repo1.maven.org/maven2/org/apache/apache/9/apache-9.pom
remote:        Download https://repo1.maven.org/maven2/commons-lang/commons-lang/2.6/commons-lang-2.6.pom
remote:        Download https://repo1.maven.org/maven2/org/apache/commons/commons-parent/17/commons-parent-17.pom
remote:        Download https://repo1.maven.org/maven2/org/apache/apache/7/apache-7.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-compiler/0.12.613/kotlin-compiler-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-jdk-annotations/0.12.613/kotlin-jdk-annotations-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kdoc/0.12.613/kdoc-0.12.613.pom
remote:        Download https://repo1.maven.org/maven2/org/pegdown/pegdown/1.1.0/pegdown-1.1.0.pom
remote:        Download https://repo1.maven.org/maven2/org/parboiled/parboiled-core/1.0.2/parboiled-core-1.0.2.pom
remote:        Download https://repo1.maven.org/maven2/org/parboiled/parboiled-java/1.0.2/parboiled-java-1.0.2.pom
remote:        Download https://repo1.maven.org/maven2/asm/asm/3.3.1/asm-3.3.1.pom
remote:        Download https://repo1.maven.org/maven2/asm/asm-parent/3.3.1/asm-parent-3.3.1.pom
remote:        Download https://repo1.maven.org/maven2/asm/asm-util/3.3.1/asm-util-3.3.1.pom
remote:        Download https://repo1.maven.org/maven2/asm/asm-tree/3.3.1/asm-tree-3.3.1.pom
remote:        Download https://repo1.maven.org/maven2/asm/asm-analysis/3.3.1/asm-analysis-3.3.1.pom
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-gradle-plugin-core/0.12.613/kotlin-gradle-plugin-core-0.12.613.jar
remote:        Download https://repo1.maven.org/maven2/commons-io/commons-io/2.4/commons-io-2.4.jar
remote:        Download https://repo1.maven.org/maven2/commons-lang/commons-lang/2.6/commons-lang-2.6.jar
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-compiler/0.12.613/kotlin-compiler-0.12.613.jar
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kotlin-jdk-annotations/0.12.613/kotlin-jdk-annotations-0.12.613.jar
remote:        Download https://repo1.maven.org/maven2/org/parboiled/parboiled-core/1.0.2/parboiled-core-1.0.2.jar
remote:        Download https://repo1.maven.org/maven2/asm/asm/3.3.1/asm-3.3.1.jar
remote:        Download https://repo1.maven.org/maven2/asm/asm-tree/3.3.1/asm-tree-3.3.1.jar
remote:        Download https://repo1.maven.org/maven2/asm/asm-util/3.3.1/asm-util-3.3.1.jar
remote:        Download https://repo1.maven.org/maven2/asm/asm-analysis/3.3.1/asm-analysis-3.3.1.jar
remote:        Download https://repo1.maven.org/maven2/org/parboiled/parboiled-java/1.0.2/parboiled-java-1.0.2.jar
remote:        Download https://repo1.maven.org/maven2/org/pegdown/pegdown/1.1.0/pegdown-1.1.0.jar
remote:        Download https://repo1.maven.org/maven2/org/jetbrains/kotlin/kdoc/0.12.613/kdoc-0.12.613.jar
remote:
remote:        FAILURE: Build failed with an exception.
remote:
remote:        * What went wrong:
remote:        Task 'stage' not found in root project 'build_91269d78333e1e1d17dbb41486398470'.
remote:
remote:        * Try:
remote:        Run gradlew tasks to get a list of available tasks. Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output.
remote:
remote:        BUILD FAILED
remote:
remote:        Total time: 46.458 secs
remote:  !     Failed to build app
remote:
remote:  !     Push rejected, failed to compile Gradle app
remote:
remote: Verifying deploy....
remote:
remote: !   Push rejected to kotlin-first.
remote:
To https://git.heroku.com/kotlin-first.git
 ! [remote rejected] master -> master (pre-receive hook declined)
error: failed to push some refs to 'https://git.heroku.com/kotlin-first.git'
```

The first output lines tell us that Heroku detected the `build.gradle` file and that a gradle-based [buildpack](https://devcenter.heroku.com/articles/buildpacks) is going to be initiated.
We can see this on the `remote: -----> executing ./gradlew stage` echo message.

These are good news: by having a Gradle build process for our Kotlin application, we are able to easily build it on different contexts. 

Unfortunately the build failed, after figuratively downloading half the Internet, because our gradle build file does not define the `stage` task, which is the one standardized by the [Heroku Gradle buildpack](https://github.com/heroku/heroku-buildpack-gradle). 

```
...
remote:        * What went wrong:
remote:        Task 'stage' not found in root project 'build_91269d78333e1e1d17dbb41486398470'.
```

So, let's add a `stage` task to our build file.

```
...
task stage(dependsOn: ['installDist'])
```

Before we try another push, there are a few more thing that we need to define. 
First, noticed the odd project name in the previous message?

```
Task 'stage' not found in root project 'build_91269d78333e1e1d17dbb41486398470'
```

This happens because Gradle is using folder names to infer the project name. 
A better way is to explicitly define its name on the Gradle setting file.

```
echo "rootProject.name='KotlinFirst'" > settings.gradle
```

The next thing we need to do is to define a `Procfile` with our application type (`web`) and the instruction on how to start it (`build/install/KotlinFirst/bin/KotlinFirst`).

```
$ echo "web: ./build/install/KotlinFirst/bin/KotlinFirst" > Procfile
$ git add Procfile
$ git commit -am "Adds Procfile"
```

Finally, we also need to define how many instances will run our application.

```
$ heroku ps:scale web=1
```

Let's give it another try by pushing it again to Heroku.

```
...
remote: -----> Discovering process types
remote:        Procfile declares types -> web
remote:
remote: -----> Compressing... done, 51.4MB
remote: -----> Launching... done, v7
remote:        https://kotlin-first.herokuapp.com/ deployed to Heroku
remote:
remote: Verifying deploy.... done.
```

From the output everything seems to be properly configured and we can confirm that by opening a browser at `https://kotlin-first.herokuapp.com` or using curl.

```
$ curl -i http://kotlin-first.herokuapp.com
HTTP/1.1 200 OK
Connection: keep-alive
Date: Sun, 16 Aug 2015 12:06:51 GMT
Content-Type: text/plain;charset=utf-8
Content-Length: 75
Server: Jetty(9.3.2.v20150730)
Via: 1.1 vegur

Hello Web, from Kotlin (current date and time is 2015-08-16T12:06:51.206Z)
```

Having a reproducible [Gradle build process](https://github.com/pmhsfelix/KotlinFirst/wiki/build-environment) was the keystone to easily build and deploy our Kotlin project on Heroku.
And for that to happen, the availability of a Maven provided Gradle plugin was an essential aspect.

The source code for this example is available at [https://github.com/pmhsfelix/KotlinFirst/tree/0.3.0](https://github.com/pmhsfelix/KotlinFirst/tree/0.3.0).

