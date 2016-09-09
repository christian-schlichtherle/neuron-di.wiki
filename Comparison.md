# Comparing the binding DSL

When comparing the binding DSL of Neuron DI 1 to the binding DSL of [Guice] 4, it 
looks very simple, if not naive at a first glimpse.
However, it's more powerful:

1. In the Guice binding DSL, we can define at most one binding for any injection 
   point.
   So when looking at the [Motivation] example again, in the Guice version, the 
   `format` parameter of the constructor of the `RealFormatter` class can have 
   only one binding.
   We even need to add a `@Named` annotation to discrimate it from other 
   constant bindings.

   There is no such constraint in the Neuron DI version because the dependency
   is resolved by ordinary Java code which benefits from the context of the 
   enclosing `GreetingModule` class and its call stack.
   For example, to define another binding for this parameter, we could simply
   add the following to the `GreetingModule`...
    
        default Formatter anotherFormatter() {
            return Incubator
                .stub(RealFormatter.class)
                .bind(RealFormatter::getFormat).to("Hi %s!")
                .breed();
        }

   ... and call this factory method where appropriate.
   Obviously, we could also refactor the format string to be a parameter of this
   factory method. 

2. In Neuron DI, we  can bind a synapse method to a function which accepts the
   neuron as its parameter.
   This lets us access the public elements of the neuron class or interface in 
   the function.
   For example, we could write the following to bind a call of the synapse 
   method `RealFormatter.getFormat()` to the method `toString()` which is 
   inherited from the `Object` class:
   
        Incubator
            .stub(RealFormatter.class)
            .bind(RealFormatter::getFormat).to(Object::toString)
            .breed();

3. In [JSR-330], if we want lazy dependency resolution, we have to implement a 
   `javax.inject.Provider` class. 
   While it's easy to write and bind a provider, it's clumsy to call its `get()` 
   method in the dependent objects.
   After all, this is a refactoring just for the sake of the DI framework.

4. In Guice, a provider has no idea of its associated injection point nor its 
   calling context.
   In comparison, there is no visible difference for a neuron as to whether the 
   binding definition statement `bind(...).to(...)` for a synapse method uses an 
   object, a supplier or a function because all dependency resolution is 
   inherently lazy.
   Furthermore, a binding definition is a pair of lambda expressions with full
   access to the enclosing module object and the stack trace as their calling 
   context. 

All in all, the Neuron DI binding DSL alleviates the need for qualifier 
annotations and provider classes.
Furthermore, conscious caching of resolved dependencies and computation results
can significantly reduce the need for scope annotations, at least it can make 
the `@Singleton` annotation redundant as shown in the Neuron DI version of the 
[Motivation] example.

[Guice]: https://github.com/google/guice
[JSR-330]: https://jcp.org/en/jsr/detail?id=330
