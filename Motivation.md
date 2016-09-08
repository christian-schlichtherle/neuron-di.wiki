# Why another dependency injection framework?

There are quite some frameworks for dependency injection (DI) available to Java Enterprise developers, with [Spring] and [Guice] being the top dogs. Both have been around for many years, so they are very mature and associated with a complete technology stack which allows you to build complex and scalable enterprise applications more easily. However...

> Dependency Injection (DI) is a simple idiom. In fact, it's so simple that **nobody needs a framework to do DI**! Experienced developers will only want to use a DI framework because of the features of its associated technology stack.

However, when it gets to the basic DI idiom, both Spring and Guice as well as any other implementation of [JSR-330] show a considerably high cost-benefit ratio. 

## The pain: DI with JSR-330

Consider the following contrived example for a `Greeting` class which, when being asked for a message, depends on a `Formatter` interface:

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

Finally, we can write some [JUnit] test to see the `Greeting` class in action:

```java
public class SimpleModuleTest {

    @Test
    public void testSimpleModule() {
        Injector injector = Guice.createInjector(new SimpleModule());
        Greeting greeting = injector.getInstance(Greeting.class);
        assertThat(injector.getInstance(Greeting.class), is(sameInstance(greeting)));
        assertThat(greeting.message(), is("Hello world!"));
    }
}
```

Here, the code is effectively testing that the `Greeting` class is a singleton and that its instance produces `"Hello world!"`.

Note that thanks to the copy constructors, it's not necessary to implement a 
`Module` at all in order to test the `Greeting` class.
We could have just directly instantiated the `Greeting` class and inject an
instance of the `RealFormatter` class (or a mock).
However, in production, you will want to implement a module, so it was shown
here.

To summarize, we have seen what it takes to take advantage of JSR-330 and Guice.
Note that this mini-tutorial only scratched the surface; there is a lot more to
learn in the [Guice User Guide].
However, you should have noticed that quite some boilerplate code was required 
to do proper DI with JSR-330 and Guice (the same would be true for Spring, BTW).
Next, let's see how to simplify this using Neuron DI standalone.

## The cure: DI with Neuron DI

First, for using the Java API, you need to import two packages:

```java
import global.namespace.neuron.di.api.*;
import global.namespace.neuron.di.api.java.*;
```

Let's see how `Greeting` and `Formatter` could look using Neuron DI:

```java
@Neuron
interface Greeting {

    default String message() { return formatter().format("world"); }

    Formatter formatter();
}

interface Formatter {

    String format(Object... args);
}
```

Here, I have decided to write a `Greeting` interface with a default method.
Alternatively, you could write an abstract class instead - it doesn't really 
matter as long as the type is abstract and has the `@Neuron` annotation.
Hence, a type like this is called a _neuron class_, _neuron interface_ or more
generally, _neuron type_.

One advantage of the interface design is that you can easily mix it into other 
types if you wish to use it's API - the subtype doesn't even have to be a neuron 
class or interface.

The `@Neuron` annotation on the interface (or class) signals to Neuron DI that 
it should implement all abstract, parameterless methods in this type at runtime 
in order to lazily resolve and return the neuron's dependencies.
A method like this is called a _synapse method_ because similar to its role 
model in biology, this is where a neuron interfaces with its dependencies.

In this example, there is only one synapse method, which is `formatter()`.
Note that there is no annotation required to mark a synapse method nor does its
return type have to be annoted with `@Neuron`.
In this example, the return type is `Formatter`, which is an ordinary 
(non-neuron) interface. 

In order to avoid repetitive dependency resolution, a caching strategy is 
automatically applied to the return value of any synapse method.
By default, the thread-safe caching strategy is applied, which is equivalent to
Scala's `lazy val` declaration.
You can configure another caching strategy by adding the `@Caching` annotation 
to the synapse method. 

In this example, the formatter gets cached because it's returned by a synapse
method while the greeting message is not.
This is not particularly useful, so let's change this:
 
```java
import static global.namespace.neuron.di.api.CachingStrategy.*;

@Neuron
interface Greeting {

    @Caching(THREAD_SAFE)
    default String message() { return formatter().format("world"); }

    @Caching(DISABLED)
    Formatter formatter();
}
```

Now the formatter doesn't get cached, but because the greeting message gets 
cached instead, the formatter needs to be resolved exactly only once.
Note that the `@Caching` annotation can be applied to any non-static, non-final, 
non-private, parameterless method, too!

Alternatively, you could refactor this code to:

```java
import static global.namespace.neuron.di.api.CachingStrategy.*;

@Neuron(cachingStrategy = DISABLED)
interface Greeting {

    @Caching(THREAD_SAFE)
    default String message() { return formatter().format("world"); }

    Formatter formatter();
}
```

Note that the caching strategy defined on the `@Neuron` annotation exactly only
applies to synapse methods without a `@Caching` annotation - `formatter()` in 
this example.

In all three versions of the `Greeting` class, using the `@Neuron` annotation
saves us from writing a field and a copy constructor or a private field (which 
is bad for testing).
The interface design also turns `Greeting` into a mix-in, which adds more 
options for reuse.

We still need an implementation of the `Formatter` class, however.
For simplicity, we could use exactly the same `RealFormatter` class from the 
JSR-330 example above.
However, let's go all the way and turn it into another neuron interface:

```java
@Neuron
interface RealFormatter extends Formatter {

    @Override
    default String format(Object... args) {
        return String.format(getFormat(), (Object[]) args);
    }

    String getFormat();
}
```

The same principles apply here, so it should not surprise you that the string 
dependency returned by the synapse method `getFormat()` gets resolved lazily and
at most once.
Again, this saves us from writing a field and a copy constructor or a private
field and fosters reuse by applying the mix-in pattern.

We're almost set now:
Using the domain specific language (DSL) provided by the `Incubator` class, we 
can construct an instance of the `RealFormatter` interface and inject it into an 
instance of the `Greeting` interface.
Because it's good practice to encapsulate binding definitions however, let's put
them into another mix-in interface:

```java
@Neuron
interface GreetingModule {

    @Caching
    default Greeting greeting() {
        return Incubator
                .stub(Greeting.class)
                .bind(Greeting::formatter).to(this::formatter)
                .breed();
    }

    default Formatter formatter() {
        return Incubator
            .stub(RealFormatter.class)
            .bind(RealFormatter::getFormat).to("Hello %s!")
            .breed();
    }
}
```

This is the equivalent to a Guice module, except that there are absolutely no
type or annotation requirements!
In this example however, the `@Neuron` annotation was applied so that we can 
apply the `@Caching` annotation to the `greeting()` method.
This makes the returned greeting effectively a singleton (within the scope of 
the module instance) without any additional annotation or configuration DSL 
statement!

Let's look at these strange looking calls to the `Incubator` class:
The chain of method calls beginning with `stub(...)` form a statement in the
pimp-my-constructor DSL to express the construction of an instance of the given 
neuron class or interface.
For example, in the `formatter()` method above, calling...

    return Incubator
        .stub(RealFormatter.class)
        .bind(RealFormatter::getFormat).to("Hello %s!")
        .breed();

... is equivalent to calling...

    return new RealFormatter("Hello %s!");

... on the `RealFormatter` class of the JSR-330 example above.

Compared to a regular constructor call, this is admittedly more typing overhead,
but this investment pays off quickly:
 
1. All parameters are named like with the builder pattern, except that lambda 
   expressions (method references, to be exact) are used to uniquely identify 
   the dependencies.
   So if you have a couple of dependencies of the same type, thanks to the 
   uniquely named method references, you are less likely to accidentally swap 
   them. 
1. The resolved dependencies can either be an object, a 
   `java.util.function.Supplier` of an object or a `java.util.function.Function` 
   which returns an object of an assignable type.
   In case of a supplier or a function, this provides lazy examination of method
   bindings.
   Furthermore, in case of a function, it's parameter is the breeded neuron.
   Overall, writing an invocation handler can't get much simpler!

In the `formatter()` method above, the method reference 
`RealFormatter::getFormat` is used to bind the return value to the string object 
`"Hello %s!"`.
In the `greeting()` method above, the method reference `Greeting::formatter` is
used to bind the return value to the return value of the `formatter()` method.
Because another method reference is used, the `GreetingModule.formatter()` 
method will be called just in time when the breeded neuron calls its 
`Greeting.formatter()` method instead of when the `GreetingModule.greeting()` 
method is called. 

Finally, let's write a JUnit test for the greeting module:

```java
public class GreetingModuleTest {

    @Test
    public void testGreetingModule() {
        final GreetingModule module = Incubator.breed(GreetingModule.class);
        final Greeting greeting = module.greeting();
        assertThat(module.greeting(), is(sameInstance(greeting)));
        assertThat(greeting.formatter(), is(instanceOf(RealFormatter.class)));
        assertThat(greeting.formatter(), is(not(sameInstance(greeting.formatter()))));
        assertThat(greeting.message(), is(sameInstance(greeting.message())));
        assertThat(greeting.message(), is("Hello world!"));
    }
}
```

Note the call to the incubator's `breed(...)` method.
This is the simplest form of breeding a neuron:
The `GreetingModule` has no synapse methods, so there is no need to stub 
anything and hence we can use this abbreviated statement form of the 
pimp-my-constructor DSL.

The rest is straightforward: 
We check that the `Greeting` neuron is really a singleton within the scope of 
the `GreetingModule` neuron, that the resolved `Formatter` instance is a 
`RealFormatter` neuron which doesn't get cached within the `Greeting` neuron, 
instead its greeting message gets cached and is `"Hello world!"`.

That's all there is to the core API of Neuron DI for Java. 
Now you are all set to write beautiful enterprise applications which benefit 
from lazy dependency resolution and caching!

## Comparing the pimp-my-constructor DSL

When comparing the pimp-my-constructor DSL in Neuron DI to the binding DSL in 
Guice 4, it looks very simple, if not naive at a first glimpse.
However, it's more powerful:

1. In the Guice example above, you can define at most one binding for the 
   `format` parameter of the constructor of the `RealFormatter` class.
   There is no such constraint in the Neuron DI example because the dependency
   is resolved by ordinary Java code which benefits from the context of the 
   enclosing `GreetingModule` class and its call stack.
   For example, to define another binding for this parameter, we could simply
   write...
    
        default Formatter anotherFormatter() {
            return Incubator
                .stub(RealFormatter.class)
                .bind(RealFormatter::getFormat).to("Hi %s!")
                .breed();
        }

   ... and call this method where appropriate.
   Obviously, we could also refactor the format string to be a parameter of this
   factory method. 

2. In Neuron DI, you can bind a synapse method to a function which accepts the
   neuron as its parameter.
   This lets you access the public elements of the neuron class or interface.
   For example, you could write the following to delegate the call to 
   `RealFormatter.getFormat()` to its `toString()` method:
   
        return Incubator
            .stub(RealFormatter.class)
            .bind(RealFormatter::getFormat).to(Object::toString)
            .breed();

3. In JSR-330, if you want lazy dependency resolution, you have to implement a 
   `javax.inject.Provider` class. 
   While it's easy to write and bind a provider, it's clumsy to call its `get()` 
   method in the dependent objects.
   More importantly, in Guice a provider has no idea of its associated injection 
   point nor its calling context - these are the same constraints as for 
   qualifier annotations.
   In comparison, there is no visible difference for a neuron as to whether the 
   binding definition statement `bind(...).to(...)` for a synapse method uses an 
   object, a supplier or a function because all dependency resolution is 
   inherently lazy.
   Furthermore, a binding definition is a pair of lambda expressions with full
   access to the enclosing module object and the stack trace as their calling 
   context. 

All in all, these features alleviate the need for qualifier annotations and 
provider classes.
Furthermore, conscious caching of resolved dependencies and computation results
can significantly reduce the need for scope annotations, at least it can make 
the `@Singleton` annotation redundant as shown in the Neuron DI example above.

[Guice]: https://github.com/google/guice
[Guice User Guide]: https://github.com/google/guice/wiki
[JSR-330]: https://jcp.org/en/jsr/detail?id=330
[JUnit]: https://junit.org/junit4/
[Spring]: https://spring.io