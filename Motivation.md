_For a start, please refer to the [README](../blob/master/README)._

# Why another dependency injection framework?

There are quite some frameworks for dependency injection (DI) available to Java Enterprise developers, with [Spring] and [Guice] being the top dogs. Both have been around for many years, so they are very mature and associated with a complete technology stack which allows you to build complex and scalable enterprise applications more easily. However...

> Dependency Injection (DI) is a simple idiom. In fact, it's so simple that **nobody needs a framework to do DI**! Experienced developers will only want to use a DI framework because of the features of its associated technology stack.

However, when it gets to basic DI, both Spring and Guice as well as any other implementation of [JSR-330] show a considerably high cost-benefit ratio. Consider the following contrived example for a `Greeting` class which, when being asked for a message, depends on a `Formatter` interface:

```java
class Greeting {

    @Inject
    private Formatter formatter;

    String message() { return formatter.format("world"); }
}

interface Formatter {

    String format(String... args);
}
```

Here, the `Greeting` class depends on the DI framework to have its dependency on the `Formatter` instance resolved and injected into the `private Formatter formatter` field. Although using private field injection is very concise, _this design sucks big time_ because now _you must use a DI framework_ to do that, even if you just want to inject a mock formatter when testing!

We can resolve this issue by refactoring the Greeting class as follows:

```java
class Greeting {

    private final Formatter formatter;

    @Inject
    Greeting(Formatter formatter) { this.formatter = formatter; }

    String message() { return formatter.format("world"); }
}
```

Here, a constructor was added to initialize the field and the field was declared `final` in order to emphasize immutability (this is considered good practice, although this example does not benefit from it). Now we can simply create `new Greeting(...)` instances and, for example, inject mock formatters for testing purposes without the help of any DI framework.

All good now? No, this still sucks because now we have to write silly copy constructors instead! This does not only add to the typical Java boilerplate, but is also particularly annoying if you want to subclass the `Greeting` class because now _any subclass must have a constructor_ which calls the `Greeting` class constructor.

Before we can run this code, we need some implementation of the `Formatter` interface:

```java
class RealFormatter implements Formatter {

    private final String format;

    @Inject
    RealFormatter(@Named("format") String format) { this.format = format; }

    @Override
    public String format(String... args) {
        return String.format(format, (Object[]) args);
    }
}
```

Note the `@Named` annotation on the copy constructor's `format` parameter. In JSR-330, this is called a _qualifier annotation_. But essentially, it's a crutch required by the DI framework in order to discriminate this string from others, so that it can figure the correct string to inject or throw an exception if it can't.

All good now? No, this sucks again because you can generally only _define one binding for one qualifier and type_! DI frameworks generally lack the context to let you configure something like 'when called from here, I want the format to be `Hello %s!` or else `Hi %s!`'.


[Guice]: https://github.com/google/guice
[Spring]: https://spring.io
[JSR-330]: https://jcp.org/en/jsr/detail?id=330