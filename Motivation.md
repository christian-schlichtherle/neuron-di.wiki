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

All good now? No, this sucks again because you can generally only _define one binding for one qualifier and type_! DI frameworks generally lack the context to let you configure something like 'when called from here, I want the format to be `Hi %s!` or else just `Hello %s!`'.

So far the examples solely depend on JSR-330 annotations (@Inject and @Named). Now let's see how we can define our bindings and have the dependencies resolved using Guice. First, we need to implement the `Module` interface in order to define the dependency bindings. Following best practice again, it looks like this:

```java
class SimpleModule extends AbstractModule {

    @Override
    protected void configure() {
        bind(Greeting.class).in(Singleton.class);
        bind(Formatter.class).to(RealFormatter.class);
        bindConstant().annotatedWith(Names.named("format")).to("Hello %s!");
    }
}
```

The first `bind` statement in this example marks the `Greeting` class as a singleton, so Guice will only ever create one instance of it (per module instance, to be exact). As an alternative, you could simply add the @Singleton annotation defined in JSR-330 to the `Greeting` class. Either way, this is just for later comparison with Neuron DI, but not necessary to make the example work.

Finally, we can write some [JUnit] code to see the `Greeting` class in action:

```java
public class TestSimpleModule {

    @Test
    public void testSimpleModule() {
        Injector injector = Guice.createInjector(new SimpleModule());
        Greeting greeting = injector.getInstance(Greeting.class);
        assertThat(injector.getInstance(Greeting.class), is(sameInstance(greeting)));
        assertThat(greeting.message(), is("Hello world!"));
    }
}
```

Here, the test is effectively testing that the `Greeting` class is a singleton and that its instance produces `"Hello world!"`.

[Guice]: https://github.com/google/guice
[JSR-330]: https://jcp.org/en/jsr/detail?id=330
[JUnit]: https://junit.org/junit4/
[Spring]: https://spring.io
