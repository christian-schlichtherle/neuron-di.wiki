# Getting Started with Neuron DI for Java in 15 minutes

Assuming a system property is defined for `neuron-di.version` (see [releases]), you need to add the following Maven 
coordinates to your build:

    <dependency>
        <groupId>global.namespace.neuron-di</groupId>
        <artifactId>neuron-di</artifactId>
        <version>${neuron-di.version}</version>
    </dependency>

Next, import the Neuron DI API:

    import global.namespace.neuron.di.java.*;

Now consider the following clock interface:

```java
@Neuron
interface Clock {

    /** A synapse method which returns a new date on each call. */
    Date now();
}
```

A class or interface annotated with `@Neuron` is called a "neuron class" or 
"neuron interface". 
The annotation signals that the neuron class or interface is subject to 
dependency injection using the `Incubator` class (see below).
Within a neuron class or interface , any abstract, parameterless method is 
called a "synapse method".
No special annotation is required for synapse methods, however. 
Synapse methods are the injection points in Neuron DI, so the incubator will 
resolve and return an instance of the return type when the method is called.
As an implication of this design, all dependency resolution is inherently lazy.

Considering the example again, you can create and test a clock like this:

    Clock clock = Incubator.breed(Clock.class);
    assert clock.now() != clock.now();
    assert clock.now().compareTo(new Date()) <= 0;

Note that we don't have to implement `Clock`!
When breeding an instance, the `Incubator` will introspect the given class or 
interface and figure what to do:
If the class or interface is annotated with `@Neuron`, the incubator will call 
itself recursively to the return type of any synapse method.
Otherwise, the incubator will call the public, parameterless constructor.
If neither is applicable, an exception is thrown.

In the example above, the incubator figures that `Clock` is a neuron interface
so that it needs to recursively call itself when the synapse method `now` is 
called.
The synapse method `now` returns a `java.util.Date`, which isn't a neuron class,
so when called, the incubator simply calls `new Date()`, which is exactly what a 
clock is supposed to do.

If you want the clock to be a singleton, put it in another neuron class or 
interface and apply the `@Caching` annotation to the synapse method:

```java
@Neuron
interface ClockModule {

    /** A synapse method which returns the same clock on each call. */
    @Caching
    Clock clock();
}
```

Now you can get and test the singleton clock from the module like this:

    ClockModule module = Incubator.breed(ClockModule.class);
    Clock clock = module.clock();
    assert clock == module.clock();
    assert clock.now() != clock.now();
    assert new Date().compareTo(clock.now()) <= 0;

Again, when breeding a `ClockModule`, the incubator figures that it's a neuron
interface and lazily calls itself when the `clock` method is called for the 
first time.
Any subsequent call will return the cached instance.

For testing purposes, you may want to fix the singleton clock like this:

```java
@Neuron
interface FixedClockModule extends ClockModule {

    @Caching
    default Clock clock() { return () -> new Date(0); }
}
```

Note that this is a conventional Java 8 interface with a default method and a
lambda expression.
It has just been annotated with `@Neuron` so that we can apply the `@Caching` 
annotation and take advantage of the thread-safe caching strategy provided by 
Neuron DI.
This is necessary because in Java 8, interfaces are stateless so you couldn't 
even add a field to hold the cached dependency!
The `@Caching` annotation of Neuron DI alleviates this constraint. 

Now we can create and test a fixed clock module like this:

    ClockModule module = Incubator.breed(FixedClockModule.class);
    Clock clock = module.clock();
    assert clock == module.clock();
    assert clock.now() != clock.now();
    assert clock.now().equals(new Date(0));

## The Neuron Binding DSL

To implement a 
[functional interfaces](https://docs.oracle.com/javase/8/docs/api/java/lang/FunctionalInterface.html),
you can generally use a lambda expression, a method reference or a constructor 
reference.

For example, the method `FixedClockModule.clock()` above defines a binding
for the `Clock` interface using the lambda expression `() -> new Date(0)` to
implement the fixed clock.

This approach is perfectly fine and even recommended when defining bindings for 
functional interfaces.
For non-functional interfaces and classes however, you would have to write a
subinterface or subclass.
To apply caching, you would also have to write a copy constructor or a field to 
hold the resolved dependency or, when applying lazy resolution, a provider 
thereof.
Again, you couldn't even do that with an interface.
This may be cumbersome and error-prone, so Neuron DI provides a simple, yet 
complete binding DSL to simplify this.

Consider the following non-functional interface for example:

```java
@Neuron
interface WeatherStation extends Clock {

    Temperature temperature();

    @Neuron
    interface Temperature {

        @Caching
        double value();

        @Caching
        String unit();
    }
}
```

This interface is non-functional because it has two abstract methods: 
`temperature()` and `now()` - the latter being inherited from the `Clock`
interface.

Likewise, the enclosed interface `Temperature` is non-functional because it has
two abstract methods: `value()` and `unit()`.
The `@Caching` annotation on these methods indicates that the implementation 
should return the same value/unit on each call.

Now, let's see how a prototypical binding definition using Neuron DI looks:

```java
@Neuron
interface AprilWeatherStation extends WeatherStation {

    default Temperature temperature() {
        return Incubator
                .stub(Temperature.class)
                .bind(Temperature::value).to(this::temperatureValue)
                .bind(Temperature::unit).to("˚ Celsius")
                .breed();
    }

    default double temperatureValue() {
        return ThreadLocalRandom.current().nextDouble(5D, 25D);
    }
}
```

Note that we don't have to define a binding for the `now()` method inherited 
from the `Clock` interface: 
By default, Neuron DI simply returns a `new Date()`, which is exactly what 
a clock needs to do.
We have already taken advantage of this feature in the `ClockModule` above.

In the default implementation of the `temperature()` method, we're breeding a 
neuron of the type `Temperature` where its `value()` method is bound to a 
method reference which calls `temperatureValue()` to compute a random 
temperature between 5˚ and 25˚ Celsius inclusive/exclusive.
Also, the `unit()` method is bound to the string literal `"˚ Celsius"`.

Because of the `@Caching` annotations, the behavior is that any `Temperature` 
instance will compute a random temperature value just in time upon the first 
call to its `value()` method and cache it for subsequent calls.
If you wanted the temperature value to be computed eagerly when the temperature 
neuron is breeded instead, you could write the following:

    return Incubator
            .stub(Temperature.class)
            .bind(Temperature::value).to(temperatureValue())
            .bind(Temperature::unit).to("˚ Celsius")
            .breed();

Note that there is no lambda expression in the `to(temperatureValue())` call.
Note also that we did not have to change the `Temperature` interface to alter 
the behavior!

Finally, lets write a test for the `AprilWeatherStation`:

    WeatherStation station = Incubator.breed(AprilWeatherStation.class);
    assert station.now() != station.now();
    assert new Date().compareTo(station.now()) <= 0;
    WeatherStation.Temperature temperature = station.temperature();
    assert temperature != station.temperature();
    assert temperature.value() == temperature.value();
    assert temperature.value() >= 5D;
    assert temperature.value() < 25D;
    assert temperature.unit().equals(temperature.unit());
    assert temperature.unit().equals("˚ Celsius");

For this example we need to use the incubator again because we want it to apply
it's magic, which is returning `new Date()` on each call to `Clock.now()` and 
caching the computed values for `Temperature.value()` and `Temperature.unit()`.
However, we don't need to stub anything and so we can use the simplified 
breeding statement `Incubator.breed(*)` instead of the stubbing statement
`Incubator.stub(*).bind(*).to(*)**.breed()`. 

That's it, now you are ready to master the Neuron DI for Java API!

[Releases]: https://github.com/christian-schlichtherle/neuron-di/releases
[Java Language Specification]: https://docs.oracle.com/javase/specs
