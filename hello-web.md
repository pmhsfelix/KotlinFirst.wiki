# A simple "Hello Web" using Servlets and Jetty

In the last [example](build-environment), we saw how to create a reproducible build environment for Kotlin and used it to create a simple console "Hello World".
However console based "Hello World" examples are too 90's, so we will improve that by creating a "Hello Web" HTTP server using servlets and the [Jetty server](http://www.eclipse.org/jetty/).
During that, we will see how Kotlin easily interops with Java.

We'll start by adding the required dependencies to our `build.gradle` file

```
dependencies {
  ...  
  compile "joda-time:joda-time:2.8.2"
  compile "org.eclipse.jetty:jetty-servlet:9.3.2.v20150730"
  compile "org.slf4j:slf4j-api:1.7.12"
  runtime "org.slf4j:slf4j-simple:1.7.12"
}
```

* `joda-time` will be used to handle dates and get timestamps.
* `jetty-servlet` will provide the servlet hosting environment.
* Finally, we'll use `org.slf4j` for logging.

The `main` function will now be responsible for creating the HTTP server and configure it with the servlet instance.

```
package pmhsfelix.kotlinfirst

import org.eclipse.jetty.server.Server;
import org.eclipse.jetty.servlet.ServletHandler;
import org.eclipse.jetty.servlet.ServletHolder;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

fun main(args:Array<String>) {
    val logger = LoggerFactory.getLogger("main");
    logger.info("main started");
    val portDef = System.getenv("PORT");
    val port = if (portDef != null) Integer.valueOf(portDef) else 8080;
    val server = Server(port);
    val handler = ServletHandler();
    server.setHandler(handler);
    handler.addServletWithMapping(ServletHolder(HelloServlet()), "/*");
    server.start();
    logger.info("server started");
}
```

This small example is enough to illustrate some interesting Kotlin language characteristics.

```
val logger = LoggerFactory.getLogger("main");
```

[Local variables](http://kotlinlang.org/docs/reference/basic-syntax.html) are defined using `val`, for immutable variables, and `var`, for mutable variables.
Also, _type inference_ is used so that the variable's type doesn't have to be explicitly defined.
Method call is done in a way similar to Java: instance or class name followed by `.` and by the method's name.

```
val port = if (portDef != null) Integer.valueOf(portDef) else 8080;
```

`if` is an [expression](http://kotlinlang.org/docs/reference/control-flow.html) and not a statement (as in the Java language) and can therefore be used on the right side of an assignment.

```
val server = Server(port);
val handler = ServletHandler();
```

Java classes can be easily instantiated, however the syntax is not based on the `new` operator.
Instead, [classes are "called" as if they were functions](http://kotlinlang.org/docs/reference/classes.html).

Let's define the `HelloServlet` class to see some more Kotlin language features.

```
package pmhsfelix.kotlinfirst

import java.io.OutputStream;
import java.nio.charset.Charset;
import org.joda.time.DateTime;

import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

val logger = LoggerFactory.getLogger("HelloServlet");

class HelloServlet : HttpServlet() {

    override fun doGet(req:HttpServletRequest, res:HttpServletResponse) {

        logger.info("'{}' on '{}' with accept:'{}'",
            req.getMethod(),
            req.getRequestURI(),
            req.getHeader("Accept")
            );

        val utf8 = Charset.forName("utf-8");
        res.setContentType("text/plain; charset=${utf8.name()}");
        
        val respBody = "Hello Web, from Kotlin (current date and time is ${DateTime()})";        
        val respBodyBytes = respBody.toByteArray(utf8); 
        res.setStatus(200);
        res.setContentLength(respBodyBytes.size());        
        res.getOutputStream().use {
            it.write(respBodyBytes);    
        }         
    }
}
```

Lets look at some of the language features used in this second excerpt

```
val logger = LoggerFactory.getLogger("HelloServlet");
```

Similarly to functions, variables can be global to a package.

```
class HelloServlet : HttpServlet() {
```

Kotlin classes can derive from Java classes, using single inheritance.
The syntax, using `:` and not `extends` or `implements`, is more similar to the one adopted by C++ and C#.
The `()` at `: HttpServlet()` is required to explicitly define the `HttpServlet` constructor used when creating a new `HelloServlet` instance (the parameterless constructor in this case).
This characteristic is related to the [primary constructors](http://kotlinlang.org/docs/reference/classes.html) language feature.

```
res.setContentType("text/plain; charset=${utf8.name()}");
```

Kotlin supports string interpolation using the `${expression}` syntax. 

```
res.getOutputStream().use {
    it.write(respBodyBytes);    
}    
```

This final excerpt illustrates three interesting language features

* First, `use` is an [extension](http://kotlinlang.org/docs/reference/extensions.html) method defined over the `Closeable` interface.
* The `{it.write(respBodyBytes)}` defines a function literal, where `it` is the implicit parameter.
* Finally, the `use` call doesn't need the parenthesis on the invocation because the last parameter is a function.

To run the complete example, we just need to rebuild (`./gradlew installDist`) and call the launcher script.

```
$ build/install/KotlinFirst/bin/KotlinFirst
[main] INFO main - main started
[main] INFO org.eclipse.jetty.util.log - Logging initialized @113ms
[main] INFO org.eclipse.jetty.server.Server - jetty-9.3.2.v20150730
[main] INFO org.eclipse.jetty.server.ServerConnector - Started ServerConnector@77468bd9{HTTP/1.1,[http/1.1]}{0.0.0.0:8080}
[main] INFO org.eclipse.jetty.server.Server - Started @224ms
[main] INFO main - server started
``` 

Pointing a browser to `http://localhost:8080` or using a `curl` command will show our simple "Hello Web" example working.

```
$ curl -i http://localhost:8080
HTTP/1.1 200 OK
Date: Fri, 14 Aug 2015 22:11:52 GMT
Content-Type: text/plain;charset=utf-8
Content-Length: 80
Server: Jetty(9.3.2.v20150730)

Hello Web, from Kotlin (current date and time is 2015-08-14T23:11:52.568+01:00)
```

The source code for this example is available at [https://github.com/pmhsfelix/KotlinFirst/tree/0.2.0](https://github.com/pmhsfelix/KotlinFirst/tree/0.2.0).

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
