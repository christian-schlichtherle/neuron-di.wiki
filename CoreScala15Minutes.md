# Getting Started with Neuron DI for Scala in 15 minutes

## Macro Paradise

For compiling code using the Neuron DI for Scala API, you need to add the 
Macro&nbsp;Paradise plugin to the Scala compiler.
You only need to add this plugin when compiling your source code - it is 
not a runtime dependency of the byte code!
For more information, please refer to the documentation for 
[Macro Paradise]. 

## Ok, got it, let's go on

Assuming a system property is defined for `neuron-di.version` (see [releases]) and `scala.compat.version`, you need to 
add the following Maven coordinates to your build:

    <dependency>
        <groupId>global.namespace.neuron-di</groupId>
        <artifactId>neuron-di-scala_${scala.compat.version}</artifactId>
        <version>${neuron-di.version}</version>
    </dependency>

Next, import the Neuron DI for Scala API:

    import global.namespace.neuron.di.scala._

Now consider the following clock interface:

```scala
@Neuron
trait Clock {

  /** A synapse method which returns a new date on each call. */
  def now: Date
}
```

A class or trait annotated with `@Neuron` is called a "neuron class" or 
"neuron trait". 
The annotation signals that the neuron class or trait is subject to 
dependency injection using the `Incubator` class (see below).
Within a neuron class or trait, any abstract, parameterless method or value is 
called a "synapse method" or "synapse value".
No special annotation is required for synapse methods or values, however. 
Synapse methods are the injection points in Neuron DI, so the incubator will 
resolve and return an instance of the return type when the method is called.
As an implication of this design, all dependency resolution is inherently lazy.

Considering the example again, you can create and test a clock like this (using 
ScalaTest matchers):

    val clock = Incubator.breed[Clock]
    clock.now should not be theSameInstanceAs(clock.now)
    clock.now should be <= new Date

Note that we don't have to implement `Clock`!
When breeding an instance, the `Incubator` will introspect the given class or 
trait and figure what to do:
If the class or trait is annotated with `@Neuron`, the incubator will call 
itself recursively to the return type of any synapse method.
Otherwise, the incubator will call the public, parameterless constructor.
If neither is applicable, an exception is thrown.

In the example above, the incubator figures that `Clock` is a neuron trait 
so that it needs to recursively call itself when the synapse method `now` is 
called.
The synapse method `now` returns a `java.util.Date`, which isn't a neuron class,
so when called, the incubator simply calls `new Date()`, which is exactly what a 
clock is supposed to do.

If you want the clock to be a singleton, put it in another neuron class or
trait and use a `val` definition:

```scala
@Neuron
trait ClockModule {

  /** A synapse value which holds some clock. */
  val clock: Clock
}
```

Now you can get and test the singleton clock from the module like this:

    val module = Incubator.breed[ClockModule]
    val clock = module.clock
    clock should be theSameInstanceAs module.clock
    clock.now should not be theSameInstanceAs(clock.now)
    clock.now should be <= new Date

Again, when breeding a `ClockModule`, the incubator figures that it's a neuron
trait and lazily calls itself when the `clock` value is accessed for the 
first time.
Any subsequent access will yield the cached instance.

For testing purposes, you may want to fix the singleton clock like this:

```scala
object FixedClockModule extends ClockModule {

  lazy val clock: Clock = new Clock {
    def now: Date = new Date(0)
  }
}
```

Note that this is a plain Scala class without a dependency on Neuron DI, so the
incubator isn't required at all.

Now we can create and test a fixed clock module like this:

    val clock = FixedClockModule.clock
    clock should be theSameInstanceAs FixedClockModule.clock
    clock.now should not be theSameInstanceAs(clock.now)
    clock.now shouldBe new Date(0)

## The Neuron Binding DSL

In the example above, the method `FixedClockModule.clock` defines a binding
for the `Clock` interface using an anonymous class to implement the fixed clock.

This approach is perfectly fine.
However, you would have to write a subinterface or subclass.
This may be cumbersome and error-prone, so Neuron DI provides a simple, yet 
complete binding DSL to simplify this.

Consider the following trait for example:

```scala
@Neuron
trait WeatherStation extends Clock {

  def temperature: Temperature

  @Neuron
  trait Temperature {

    val value: Double

    val unit: String
  }
}
```

This trait has two abstract methods:
`temperature` and `now` - the latter being inherited from the `Clock`
trait.

Likewise, the enclosed trait `Temperature` has two abstract methods:
`value` and `unit`.
The `val` declaration on these members indicates that the implementation
should hold a stable value/unit on each call.

Now, let's see how a prototypical binding definition using Neuron DI looks:

```scala
@Neuron
trait AprilWeatherStation extends WeatherStation {

  def temperature: Temperature = Incubator
    .stub[Temperature]
    .bind(_.value).to(temperatureValue)
    .bind(_.unit).to("˚ Celsius")
    .breed

  private def temperatureValue: Double =
    ThreadLocalRandom.current.nextDouble(5D, 25D)
}
```

Note that we don't have to define a binding for the `now` method inherited 
from the `Clock` interface:
By default, Neuron DI simply returns a `new Date`, which is exactly what
a clock needs to do.
We have already taken advantage of this feature in the `ClockModule` above.

In the implementation of the `temperature` method, we're breeding a
neuron of the type `Temperature` where its `value` value is bound to a _by-name
parameter_ which calls `temperatureValue` to compute a random temperature 
between 5˚ and 25˚ Celsius inclusive/exclusive.
Also, the `unit` value is bound to another by-name parameter which yields the 
string literal `"˚ Celsius"`.

Because of the `val` defintions, the behavior is that any `Temperature`
instance will compute a random temperature value just in time upon the first 
access to its `value` value and cache it for subsequent calls.
If you wanted the temperature value to be computed eagerly when the temperature 
neuron is breeded instead, you could write the following:

    def temperature: Temperature = {
      val value = temperatureValue
      Incubator
        .stub[Temperature]
        .bind(_.value).to(value)
        .bind(_.unit).to("˚ Celsius")
        .breed
    }

Note that the by-name parameter of the `to(value)` call is now precomputed.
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

For this example we need to use the incubator again because we want it to apply
it's magic, which is returning `new Date()` on each call to `Clock.now` and 
caching the computed values for `Temperature.value` and `Temperature.unit`.
However, we don't need to stub anything and so we can use the simplified 
breeding statement `Incubator.breed[*]` instead of the stubbing statement
`Incubator.stub[*].bind(*).to(*)**.breed`. 

That's it, now you are ready to master the Neuron DI for Java API!

[Macro Paradise]: http://docs.scala-lang.org/overviews/macros/paradise
