# Neuron DI for Java in 15 minutes

First, import the Neuron DI for Java API:

    import global.namespace.neuron.di.api.*;
    import global.namespace.neuron.di.api.java.*;

Now, given the following clock interface...

```java
@Neuron
interface Clock {

    /** A synapse method which returns a new date on each call. */
    Date now();
}
```

... you can create and test a clock like this:

    Clock clock = Incubator.breed(Clock.class);
    assert clock.now() != clock.now();
    assert new Date().compareTo(clock.now()) <= 0;

If you want the clock to be a singleton, put it in another neuron class or 
interface and let Neuron DI apply its default (thread-safe) caching strategy for 
synapse methods:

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
It has just been annotated with `@Neuron` and `@Caching` so that we can take 
advantage of the default thread-safe caching strategy provided by Neuron DI.
This is necessary because in Java 8, interfaces are stateless so you couldn't 
even add a field to hold the cached dependency!
Neuron DI alleviates this constraint. 

Now we can create and test a fixed clock module like this:

    ClockModule module = Incubator.breed(FixedClockModule.class);
    Clock clock = module.clock();
    assert clock == module.clock();
    assert clock.now() != clock.now();
    assert new Date(0).equals(clock.now());

## The Neuron Binding DSL

For [functional interfaces](https://docs.oracle.com/javase/8/docs/api/java/lang/FunctionalInterface.html),
you can use a lambda expression, a method reference or a constructor reference 
as defined by the [Java Language Specification], section&nbsp;9.8 
"Functional&nbsp;Interfaces", in order to implement them.
In the example above, the method `FixedClockModule.clock()` defines a binding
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
Regardless, this would be cumbersome and error-prone, so Neuron DI provides a 
simple, yet complete binding DSL to simplify this.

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

This interface is non-functional because it actually has two abstract methods: 
`temperature()` and `now()` - the latter being inherited from the `Clock`
interface.

Likewise, the enclosed interface `Temperature` is non-functional because it has
two abstract methods: `value()` and `unit()`.
The `@Caching` annotations on these methods indicate that the implementation 
should return the same value/unit on each call.
This is a typical indication for the [value object pattern], however, for the 
purpose of this demo, there is no requirement to implement `equals(Object)` and 
`hashCode()`.

Now, let's see how a prototypical binding definition using Neuron DI could look:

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

Note that we don't have to define a binding for the `now()` method from the 
`Clock` interface: 
By default, Neuron DI will simply return a `new Date()`, which is exactly what 
a clock needs to do.
We have already taken advantage of this feature in the `ClockModule` above.

In the default implementation of the `temperature()` method, we're breeding a 
neuron of the type `Temperature` where its `value()` method is bound to the 
`temperatureValue()` method which computes a random temperature between 5˚ and 25˚ Celsius 
inclusive/exclusive.
Also, the `unit()` method is bound to the string literal `"˚ Celsius"`.

Because of the `@Caching` annotations, the behavior is that any `Temperature` 
instance will compute a random temperature just in time upon the first call to 
its `value()` method and cache it for subsequent calls.
If you wanted the temperature to be computed when the temperature neuron is 
breeded instead, you could write the following:

    return Incubator
            .stub(Temperature.class)
            .bind(Temperature::value).to(temperatureValue())
            .bind(Temperature::unit).to("˚ Celsius")
            .breed();

Note that there is no lambda expression in the `.to(...)` calls anymore.
Note also that you do not have to change the `Temperature` interface to alter 
the behavior!

Finally, lets write a test for the `AprilWeatherStation`:

    WeatherStation station = Incubator.breed(AprilWeatherStation.class);
    assert station.now() != station.now();
    assert new Date().compareTo(station.now()) <= 0;
    assert station.temperature() != station.temperature();
    WeatherStation.Temperature temperature = station.temperature();
    assert temperature.value() == temperature.value();
    assert temperature.value() >= 5D;
    assert temperature.value() < 25D;
    assert temperature.unit().equals(temperature.unit());
    assert temperature.unit().equals("˚ Celsius");

Similar to the `ClockModule` example above, we need to use the `Incubator` class
because we want the `@Caching` annotations to be considered and we want `now()` 
to return a `new Date()` on each call.
However, we don't need to stub anything and so we don't need to write an 
`Incubator.stub(...).bind(...).to(...)...breed()` statement and can use its 
simplified form `Incubator.breed(AprilWeatherStation.class)` instead. 

That's it, now you are ready to master the Neuron DI for Java API!

[Java Language Specification]: https://docs.oracle.com/javase/specs
[Value Object Pattern]: https://en.wikipedia.org/wiki/Value_object
