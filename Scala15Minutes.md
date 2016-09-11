# Neuron DI for Scala in 15 minutes

## First, a grain of salt

As of Neuron DI 2.0 and Scala 2.11.8, annotating a Scala trait which implements
some methods with `@Neuron` will not work!
If you try this, then the implementation in the Scala trait will get discarded.
Depending on how you use the binding DSL (see below), either you will get an
exception when breeding the neuron instance or the Incubator will simply apply
itself recursively, that is, it will try to breed an instance of the method's
return type.
This is most likely not what you want!
For a detailed discussion of the reasons, please refer to the top-voted answer
for this question on stackoverflow.com:
[Using Scala traits with implemented methods in Java](http://stackoverflow.com/questions/7637752/using-scala-traits-with-implemented-methods-in-java).

To solve this problem, please either refactor your trait so that it contains
only abstract members, or declare it to be an abstract class - see examples
below and also this article:
[How to wrap Scala traits so they can be used from Java code](http://alvinalexander.com/scala/how-to-wrap-scala-traits-used-accessed-java-classes-methods).

This issue should be resolved in a future version of Neuron DI or Scala.

## Ok, got it, let's go on

First, import the Neuron DI for Scala API:

    import global.namespace.neuron.di.scala._

Now, given the following clock interface...

```scala
@Neuron
trait Clock {

  /** A synapse method which returns a new date on each call. */
  def now: Date
}
```

... you can create and test a `Clock` like this (using ScalaTest):

    val clock = Incubator.breed[Clock];
    clock.now should not be theSameInstanceAs(clock.now)
    new Date should be <= clock.now

If you want the clock to be a singleton, put it in another neuron class or
trait and let Neuron DI apply its default (thread-safe) caching strategy for
synapse methods:

```scala
@Neuron
trait ClockModule {

  /** A synapse method which returns the same clock on each call. */
  @Caching
  val clock: Clock
}
```

Now you can get and test the singleton clock from the module like this:

    val module = Incubator.breed[ClockModule];
    val clock = module.clock
    module.clock should be theSameInstanceAs clock
    clock.now should not be theSameInstanceAs(clock.now)
    new Date should be <= clock.now

For testing purposes, you may want to fix the singleton clock like this:

```java
class FixedClockModule extends ClockModule {

  lazy val clock: Clock = new Clock {
    def now: Date = new Date(0)
  }
}
```

Note that this is a conventional Scala trait.

Now we can create and test a fixed clock module like this:

    val module = new FixedClockModule
    val clock = module.clock
    clock should be theSameInstanceAs module.clock
    clock.now should not be theSameInstanceAs(clock.now)
    new Date(0) shouldBe clock.now

## The Neuron Binding DSL

In the example above, the method `FixedClockModule.clock()` defines a binding
for the `Clock` interface using an anonymous class to implement the fixed clock.

This approach is perfectly fine.
However, you would have to write a subinterface or subclass.
Regardless, this may be cumbersome and error-prone, so Neuron DI provides a
simple, yet complete binding DSL to simplify this.

Consider the following trait for example:

```java
@Neuron
trait WeatherStation {

  def temperature: Temperature

  @Neuron
  trait Temperature {

    @Caching
    val value: Double

    @Caching
    val unit: String
  }
}
```

This interface actually has two abstract methods:
`temperature` and `now` - the latter being inherited from the `Clock`
interface.

Likewise, the enclosed interface `Temperature` has two abstract methods:
`value` and `unit`.
The `@Caching` annotations on these methods indicate that the implementation
should return the same value/unit on each call.
This is a typical indication for the [value object pattern], however, for the
purpose of this demo, there is no requirement to implement `equals(AnyRef)` and
`hashCode()`.

Now, let's see how a prototypical binding definition using Neuron DI could look:

```java
@Neuron
abstract class AprilWeatherStation extends WeatherStation {

  def temperature: Temperature = Incubator
    .stub[Temperature]
    .bind(_.value).to(temperatureValue)
    .bind(_.unit).to("˚ Celsius")
    .breed

  private def temperatureValue: Double = 
    ThreadLocalRandom.current.nextDouble(5D, 25D)
}
```

Note that we don't have to define a binding for the `now` method from the
`Clock` interface:
By default, Neuron DI will simply return a `new Date`, which is exactly what
a clock needs to do.
We have already taken advantage of this feature in the `ClockModule` above.

In the implementation of the `temperature` method, we're breeding a
neuron of the type `Temperature` where its `value` method is bound to a by-name
parameter which calls `temperatureValue` to compute a random temperature 
between 5˚ and 25˚ Celsius inclusive/exclusive.
Also, the `unit` method is bound to a by-name parameter yielding the string
literal `"˚ Celsius"`.

Because of the `@Caching` annotations, the behavior is that any `Temperature`
instance will compute a random temperature just in time upon the first call to
its `value` method and cache it for subsequent calls.
If you wanted the temperature to be computed when the temperature neuron is
breeded instead, you could write the following:

    def temperature: Temperature = {
      val value = temperatureValue
      Incubator
        .stub[Temperature]
        .bind(_.value).to(value)
        .bind(_.unit).to("˚ Celsius")
        .breed
    }

Note that the by-name parameter of the `to(value)` statement is now
precomputed.
Note also that we did not have to change the `Temperature` interface to alter
the behavior!

Finally, lets write a test for the `AprilWeatherStation`:

    val station = Incubator.breed[AprilWeatherStation]
    station.now should not be theSameInstanceAs(station.now)
    new Date should be <= station.now
    val temperature = station.temperature
    temperature should not be theSameInstanceAs(station.temperature)
    temperature.value shouldBe temperature.value
    temperature.value should be >= 5D
    temperature.value should be < 25D
    temperature.unit shouldBe temperature.unit
    temperature.unit shouldBe "˚ Celsius"

Similar to the `ClockModule` example above, we need to use the `Incubator` class
because we want the `@Caching` annotations to be considered and we want `now`
to return a `new Date` on each call.
However, we don't need to stub anything and so we don't need to write an
`Incubator.stub[...].bind(...).to(...)...breed` statement and can use its
simplified form `Incubator.breed[...]` instead.

That's it, now you are ready to master the Neuron DI for Java API!

[Java Language Specification]: https://docs.oracle.com/javase/specs
[Value Object Pattern]: https://en.wikipedia.org/wiki/Value_object
