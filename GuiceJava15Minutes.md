# Getting Started with Neuron DI @ Guice for Java in 15 Minutes

This tutorial explains how to use Neuron DI @ Guice for Java.
It is assumed that you are already familiar with [Guice][1].
If not, please consult the [Guice User Guice][2] first or consider using [Neuron DI for Java][3] standalone.

Neuron DI @ Guice provides an API which extends Guice with lazy dependency resolution and caching.
It also extends the domain specific language (DSL) for Guice binding definitions to ease some pain.

Note that Neuron DI does not at all compete with Guice:
As you will see, Neuron DI is complementary to [JSR-330][4].
Guice is an implementation of JSR-330, so combining forces makes perfect sense if you are using Guice anyway.
If you are not using Guice however, Neuron DI @ Guice adds nothing which could not be done with standalone Neuron DI.

[1]: https://github.com/google/guice
[2]: https://github.com/google/guice/wiki
[3]: CoreJava15Minutes
[4]: https://jcp.org/en/jsr/detail?id=330

[JUnit]: https://junit.org/junit4/
