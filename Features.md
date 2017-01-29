# Features and Benefits

## Support for Java and Scala

Neuron DI supports Java and Scala with individual, yet very similar APIs.
In fact, Neuron DI has been designed to close some gaps between Java and Scala.
For example, Neuron DI takes advantage of lambda expressions in Java 8 so that binding definitions look almost the same
in Java and Scala.

## Lazy Dependency Resolution

Neuron DI differs significantly from other dependency injection (DI) frameworks by featuring _eager dependency 
binding_ with _lazy dependency resolution_:
While many other DI frameworks eagerly resolve dependencies by injecting them into fields and method or constructor 
parameters, Neuron DI returns dependencies just-in-time from abstract, parameterless methods, called _synapse methods_.
This design provides many benefits:

+ You don't need to implement any provider interface because dependency resolution is inherently lazy anyway.
+ The application starts up faster because dependency resolution is happening just-in-time.
+ Dependency resolution may fail with an exception.
+ Applications can be composed from mix-in interfaces/traits, promoting the reusability of code.

## Configurable Dependency Caching

In order to avoid instantiating a new dependency on each call to a synapse method, applications can select from 
different _caching strategies_ by applying the `@Caching` annotation to the synapse method:
Its default behavior is to implement a thread-safe caching strategy.
In Scala, applications can simply use a `val` definition for the synapse method to get the same behavior.
So this feature closes a gap between Java and Scala.

## Eager Dependency Binding

In order to fail early, Neuron DI examines dependency bindings as soon as possible:
For example, if an application does not bind a dependency, then Neuron DI will report an error.
This happens at runtime by throwing an exception when instantiating the Neuron type, called _breeding a neuron_.
Scala applications can also use a feature called _compile-time auto-wiring_:
With compile-time auto-wiring, the Scala compiler will look up dependencies in the current scope by their name,
bind them to the synapse method and report an error if no dependency can be found or it's type isn't assignment-compatible. 

## Combinable with JSR 330

Because returning dependencies from abstract, parameterless methods is a completely complementary design compared to 
JSR 330, you can easily combine Neuron DI with many other DI frameworks in order to take advantage of their associated 
technology stack.
However, because Neuron DI is a fully fledged DI framework, you can also use it standalone.
For a seamless integration experience, Neuron DI employs a bridge design:
For example, a bridge is provided for Guice which enables applications to bind dependencies using the domain specific 
language (DSL) provided by Guice with some custom extensions provided by Neuron DI.

## Easy to Learn

The API of Neuron DI has been designed to have a minimal footprint: 
For example, in order to use Neuron DI for Java you only need to know the two annotation interfaces `@Neuron` and 
`@Caching` and the utility class `Incubator`.
When using Neuron DI for Scala, things are even easier thanks to auto-wiring and the Scala language:
Here you really only need to know the annotation interface `@Neuron` and the `neuron[T]` macro.
Of course it will be beneficial to learn about the rest, but there isn't really a lot more to know.

## Fast and Easy to Scale

Neuron DI uses ASM 5.X for generating proxy classes - no other libraries are used.
For each Neuron class (or interface), at most one proxy class is generated and becomes eligible for garbage collection 
again as soon as the original Neuron class becomes eligible for garbage collection. 
Runtime overhead for breeding a Neuron is noticeable, but small and the runtime overhead for resolving a dependency is 
below the signal noise which is incurred by the garbage collection and other processes running on the computer which is
running the JVM. 
