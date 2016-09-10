# Neuron DI for Java in 5 minutes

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

Now we can get and test the fixed clock from the mock module like this:

    ClockModule module = Incubator.breed(FixedClockModule.class);
    Clock clock = module.clock();
    assert clock == module.clock();
    assert clock.now() != clock.now();
    assert new Date(0).equals(clock.now());

## Binding

TODO
