# Architecture and Benefits

## Neuron DI is complementary

Neuron DI significantly differs from Guice, Spring et al by emphasizing the 
beauty and power of lazy dependency resolution and caching:
While traditional DI frameworks eagerly inject dependencies into fields and 
method parameters, including constructor parameters, **Neuron DI lazily returns
dependencies from abstract, parameterless methods!**

This design combines due diligence of bindings with lazy dependency resolution, 
which is perfect if the dependency resolution is expensive or terminates with 
an exception.

In order to avoid repetitive dependency resolution, different caching strategies
can be applied.
By default, the `@Caching` annotation applies the thread-safe caching strategy, 
which is equivalent to Scala's `lazy val` declaration.

## Neuron DI integrates seamlessly

Because returning dependencies from abstract, parameterless methods is a 
complementary design approach, you can easily combine Neuron DI with any
traditional DI framework and benefit from both worlds at the same time!
Because Neuron DI is a fully fledged DI framework however, you can also use it 
standalone.

In comparison to Guice and Spring, Neuron DI lacks an associated technology 
stack however, so it makes perfect sense to combine forces.
To provide a seamless integration experience, Neuron DI employs a plug-in 
design.
As of version 1.2, a plug-in is provided for Guice integration.
Other plug-ins for other frameworks should follow soon.

## Neuron DI is easy

As of version 1.2, the Java API of Neuron DI Core consists of the two annotation 
interfaces `@Neuron` and `@Caching`, the enum class `CachingStrategy` and the 
utility class `Incubator` - that's all it needs to kill the pain of proper DI 
in Java!

## Neuron DI scales nicely

Neuron DI generates proxy classes for any `@Neuron` class or interface at 
runtime.
Since version 1.2, in order to avoid polluting the Metaspace, a weak hash map is 
used to associate generated proxy classes with the neuron class or interface 
they implement.
As a result, for each neuron class or interface at most one proxy class is 
generated and is made eligible for garbage collection as soon as the neuron
class or interface becomes eligible for garbage collection.

Note that some small, albeit noticeable overhead is incurred when constructing 
and calling neurons.
Therefore, it's not recommended to annotate performance critical classes with 
`@Neuron`, e.g. model classes of the business domain.
OTOH, frameworks like Hibernate work similar to Neuron DI and do this all the 
time, so probably you shouldn't bother about the performance penalty too much.
