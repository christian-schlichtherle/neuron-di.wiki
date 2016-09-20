# Getting Started with Neuron DI @ Guice for Java in 15 Minutes

This tutorial explains how to use Neuron DI @ Guice for Java.
It is assumed that you are already familiar with [Guice][1].
If not, please consult the [Guice Wiki][2] first or consider using [Neuron DI for Java][3] standalone.

Neuron DI @ Guice provides an API which extends Guice with lazy dependency resolution and caching.
It also extends the domain specific language (DSL) for Guice binding definitions to ease some pain.

Note that Neuron DI does not at all compete with Guice:
As you will see, Neuron DI is complementary to [JSR-330][4].
Guice is an implementation of JSR-330, so combining forces makes perfect sense if you are using Guice anyway.
If you are not using Guice however, Neuron DI @ Guice adds nothing which could not be done with standalone Neuron DI.

## Pure Guice

Let's start with pure Guice and then see how Neuron DI @ Guice can improve things.
Consider the following contrived example for a `Greeting` interface:

```java
interface Greeting {

    /** Returns a greeting message for the given entity. */
    String message(String entity);
}
```

The `Greeting` interface is implemented by `GuiceGreeting`, which depends on the `Formatter` interface:

```java
class GuiceGreeting implements Greeting {

    @Inject
    private Formatter formatter;

    @Override
    public String message(String entity) { return formatter.format(entity); }
}

interface Formatter {

    /** Returns a text which has been formatted using the given arguments. */
    String format(Object... args);
}
```

For brevity, private field injection is used in the `GuiceGreeting` class although it's considered bad practice because 
now you _must use a DI framework_ to create instances of this class, which is bad for testing!
We are going to refactor this class later anyway, so let's accept this code smell for now.

Last but not least, the `Formatter` interface is implemented by the `GuiceFormatter` class:
 
```java
class GuiceFormatter implements Formatter {

    @Inject
    @Named("format")
    private String format;

    @Override
    public String format(Object... args) { return String.format(format, (Object[]) args); }
}
```

Again, private field injection is used.
In order to disambiguate the format string from other strings when configuring the bindings later, we need to add a 
qualifier annotation.
In this case, its `@Named("format")`.

Now we can define a module to bind the components:

```java
class GuiceGreetingModule extends AbstractModule {

    @Override
    protected void configure() {
        bind(Greeting.class).to(GuiceGreeting.class).in(Singleton.class);
        bind(Formatter.class).to(GuiceFormatter.class);
        bindConstant().annotatedWith(Names.named("format")).to("Hello %s!");
    }
}
```

Note that the qualifying annotation is referenced by `Names.named("format")` to specifically bind the format string to
`"Hello %s!"`.
Note also that `Greeting` is configured to be a singleton, which is required to pass the following test:

```java
public class GuiceGreetingModuleTest extends GreetingModuleTest {

    GuiceGreetingModuleTest() { super(new GuiceGreetingModule()); }
}

public abstract class GreetingModuleTest {

    private final Injector injector;

    protected GreetingModuleTest(Module module) { injector = Guice.createInjector(module); }

    private <T> T getInstance(Class<T> type) { return injector.getInstance(type); }

    @Test
    public void testGreeting() {
        final Greeting greeting = getInstance(Greeting.class);
        assertThat(getInstance(Greeting.class), is(sameInstance(greeting)));
        assertThat(greeting.message("Christian"), is("Hello Christian!"));
    }

    @Test
    public void testFormatter() {
        final Formatter formatter = getInstance(Formatter.class);
        assertThat(getInstance(Formatter.class), is(not(sameInstance(formatter))));
        assertThat(formatter.format("Christian"), is("Hello Christian!"));
    }
}
```

Note that this is actually an integration test which tests `GuiceGreetingModule` with its configured implementations of 
the `Greeting` and `Formatter` interfaces.
In practice, you might want to write a unit test for `GuiceGreeting` and `GuiceFormatter` instead and skip testing the 
`GuiceGreetingModule`.

Note also that `testGreeting()` and `testFormatter()` are almost identical, except for the scopes.
This is because `GuiceGreeting.greeting(String)` just forwards its parameter to `Formatter.format(String[])`. 
In practice, this should be different or otherwise you wouldn't need the whole class.

[1]: https://github.com/google/guice
[2]: https://github.com/google/guice/wiki
[3]: CoreJava15Minutes
[4]: https://jcp.org/en/jsr/detail?id=330

[?]: https://junit.org/junit4/
[??]: https://github.com/junit-team/junit4/wiki
