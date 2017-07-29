# Project Setup

To setup a project for using Neuron DI, it's generally required to add a single dependency to the project.
If your project is using Scala, it's also required to add the [Macro Paradise] plugin to the Scala compiler.
If your project is using SBT, both can be easily done by applying the Neuron DI SBT Plugin to your project.

## Project Setup With SBT

Assuming Neuron DI 5.2.1 is still the [latest release], add the following line to `project/plugins.sbt`:

```scala
addSbtPlugin("global.namespace.neuron-di" % "neuron-di-sbt-plugin" % "5.2.1")
```

Next, in `build.sbt`, you need to add one of the following plugins to your project, depending on the application 
environment and programming language: 

<table>
    <thead>
        <tr>
            <th/>
            <th>Java</th>
            <th>Scala</th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <th>Standalone</th>
            <td><a href="NeuronDIForJavaTutorial">NeuronDIForJavaPlugin</a></td>
            <td><a href="NeuronDIForScalaTutorial">NeuronDIForScalaPlugin</a></td>
        </tr>
        <tr>
            <th>Guice</th>
            <td><a href="NeuronDIAtGuiceForJavaTutorial">NeuronDIAtGuiceForJavaPlugin</a></td>
            <td><a href="NeuronDIAtGuiceForScalaTutorial">NeuronDIAtGuiceForScalaPlugin</a></td>
        </tr>
        <tr>
            <th>Play</th>
            <td>TODO</td>
            <td><a href="NeuronDIAtPlayForScalaTutorial">NeuronDIAtGuiceForScalaPlugin</a><sup>*</sup></td>
        </tr>
    </tbody>
</table>

<sup>*</sup> There is no specific plugin for Play. 

For example, to use Neuron DI in an application using Play For Scala with Guice, your `build.sbt` file should contain 
the following line:

```scala
lazy val root = (project in file(".")).enablePlugins(PlayScala, NeuronDIAtGuiceForScalaPlugin)
```

Note that this project definition enables two plugins, `PlayForScala` and `NeuronDIAtGuiceForScalaPlugin`.
The latter plugin modifies the project definition as follows:

1. It adds a dependency on Neuron DI @ Guice For Scala 5.2.1 and its transitive dependency Guice 4.1.0. 
1. It adds the Macro Paradise plugin to the Scala compiler.

## Project Setup Without SBT

If your project is not built using SBT, you need to manually apply these steps. 
The following assumes that your project is built using Maven.

### Adding A Dependeny On Neuron DI

Depending on your application environment and programming language, you need to add one of the following dependencies 
to your build, identified as Maven coordinates:

<table>
    <thead>
        <tr>
            <th/>
            <th>Java</th>
            <th>Scala</th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <th>Standalone</th>
            <td><a href="https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22global.namespace.neuron-di%22%20AND%20a%3A%22neuron-di%22">global.namespace.neuron-di:neuron-di:5.2.1</a></td>
            <td>
                2.11: <a href="https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22global.namespace.neuron-di%22%20AND%20a%3A%22neuron-di-scala_2.11%22">global.namespace.neuron-di:neuron-di-scala_2.11:5.2.1</a><br>
                2.12: <a href="https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22global.namespace.neuron-di%22%20AND%20a%3A%22neuron-di-scala_2.12%22">global.namespace.neuron-di:neuron-di-scala_2.12:5.2.1</a>
            </td>
        </tr>
        <tr>
            <th>Guice</th>
            <td><a href="https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22global.namespace.neuron-di%22%20AND%20a%3A%22neuron-di-guice%22">global.namespace.neuron-di:neuron-di-guice:5.2.1</a></td>
            <td>
                2.11: <a href="https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22global.namespace.neuron-di%22%20AND%20a%3A%22neuron-di-guice-scala_2.11%22">global.namespace.neuron-di:neuron-di-guice-scala_2.11:5.2.1</a><br>
                2.12: <a href="https://search.maven.org/#search%7Cga%7C1%7Cg%3A%22global.namespace.neuron-di%22%20AND%20a%3A%22neuron-di-guice-scala_2.12%22">global.namespace.neuron-di:neuron-di-guice-scala_2.12:5.2.1</a>
            </td>
        </tr>
    </tbody>
</table>

For example, to use Neuron DI in a Java application using Guice, your `pom.xml` file should contain the following XML 
element in the element with the path `/project/dependencies`:

```xml
<dependency>
    <groupId>global.namespace.neuron-di</groupId>
    <artifactId>neuron-di-guice</artifactId>
    <version>5.2.1</version>
</dependency>
```

This adds a dependency on Neuron DI @ Guice For Scala 5.2.1 and its transitive dependency Guice 4.1.0. 

### Adding The Macro Paradise Plugin

Last but not least, if your project is using Scala, you need to add the Macro Paradise plugin to the Scala compiler or 
otherwise it would not understand the `@Neuron` and `@Caching` annotations in the Scala API of Neuron DI.
Note that the plugin is solely required for compiling your Scala source code:
It's **not** a runtime dependency of the compiled byte code!

Follow the instructions on [this page][Macro Paradise] to add the plugin to the Scala compiler.

[Macro Paradise]: https://docs.scala-lang.org/overviews/macros/paradise.html
[Latest Release]: https://github.com/christian-schlichtherle/neuron-di/releases/latest
