Vitruv is developed as a set of Maven packages, which can easily be included in Maven projects.
Releases are published on [Maven Central](https://central.sonatype.com/namespace/tools.vitruv), while nightly snapshot builds are published to the [Maven Central snapshot repository](https://central.sonatype.com/repository/maven-snapshots/).
No Eclipse installation is required to build or run a Vitruvius project.

## Roles

Vitruvius distinguishes two roles that work with a V-SUM (see [[The Virtual Single Underlying Model]]):

* **Methodologists** identify the semantic overlap between metamodels, define the consistency preservation rules (CPRs), e.g. in [[The Reactions Language]], and define the view types through which the models are accessed. In larger projects, this work is typically split among several people, e.g. one engineer per domain who provides the domain's metamodel, and others who specify how the domains relate and implement the corresponding CPRs and view types.
* **Developers** work with the models of a V-SUM exclusively through views (see [[Views]]). Changes made in a view are propagated to all other models by the CPRs.

In addition, **domain experts**, e.g. mechanical or software engineers, contribute their knowledge of a single discipline, usually as an information source for the methodologist.

If you are new to Vitruvius, you will most likely start in the methodologist role, by setting up a small V-SUM yourself, as described below.

## Your First V-SUM

**Prerequisites:** Java 21 and Git. Maven does not need to be installed, since all projects come with a Maven wrapper (`mvnw`, `mvnw.cmd` on Windows).
To edit metamodels graphically, an Eclipse installation with the EMF tools is helpful, but not required for building and running.

1. **Clone and build the Methodologist-Template.**
   It contains two small metamodels, a set of Reactions keeping them consistent, and tests.
   ```bash
   git clone https://github.com/vitruv-tools/Methodologist-Template.git
   cd Methodologist-Template
   ./mvnw clean verify
   ```
   The first build downloads all dependencies and takes a few minutes. It succeeds if all tests in `VSUMExampleTest` pass.
2. **Get to know the project structure.**
   * `model`: the metamodels (`.ecore`) and their genmodels, from which the EMF code is generated
   * `consistency`: the consistency preservation rules (`.reactions`) and OCL constraints (`.ocl`)
   * `viewtype`: the implementation of the view type used to access the models
   * `vsum`: the assembly of the V-SUM and the tests that check that the Reactions keep the models consistent
3. **Follow the [tutorial](https://github.com/vitruv-tools/Methodologist-Template/blob/main/tutorial.md).**
   It walks you through extending a metamodel with a new element, writing a Reaction that keeps the second model consistent, and testing it.
   Rebuild with `./mvnw clean verify` after each step.
4. **Use your own metamodels.**
   Replace the metamodels and Reactions in the template with your own, or generate a new V-SUM project from your metamodels and Reactions with the [Vitruv-CLI](https://github.com/vitruv-tools/Vitruv-CLI).
5. **Make the V-SUM available to developers (optional).**
   A V-SUM can be run in the [Vitruv-Server](https://github.com/vitruv-tools/Vitruv-Server) and accessed remotely, see [[Setting up Client and Server]] and [[REST API]].

Instead of steps 1 to 4, you can also use the web-based [Methodologist Dashboard](https://[2001:7c0:2313:1:f816:3eff:fe18:4ccf]/), where you upload your metamodels, edit Reactions in the browser, and build the V-SUM.
The Dashboard is currently only reachable via IPv6; a host name will follow.

## Using Vitruvius in Your Own Maven Project

We recommend inheriting from our parent POM, which manages plugin versions and the snapshot repository:

```xml
<parent>
  <groupId>tools.vitruv</groupId>
  <artifactId>parent</artifactId>
  <version>4.0.0</version>
</parent>
```

The required dependencies and the configuration for generating code from Reactions are best copied from the [POMs of the Methodologist-Template](https://github.com/vitruv-tools/Methodologist-Template).
An overview of the most important artifacts is given in the [organization README](https://github.com/vitruv-tools).

## Further Reading

* [[The Virtual Single Underlying Model]] and [[Multi Model Consistency]]: the concepts behind Vitruvius
* [[The Reactions Language]] and [[The Commonalities Language]]: languages for specifying consistency
* [[Views]]: how models are accessed
* [[Testing]]: how to test a V-SUM and its consistency preservation rules
* [[Applications]] and [[Publications]]: case studies and scientific background

## Developing Vitruvius

In case you want to develop Vitruv, clone the GitHub repository and open the project in an IDE of your choice.
Be aware that code needs to be generated for several of the projects, which can most easily be achieved by performing a Maven build as explained in [[Build and Continuous Integration]].

### Maven Build

To avoid incompatibilities of Maven versions, we provide a Maven wrapper (scripts `mvnw` and `mvnw.cmd`) in the repository to always use a version of Maven tested with Vitruv.
Since version 4.0.0, Vitruvius requires Java 21.

To build a project:
- Navigate with the console to the project's root directory
- Run `./mvnw clean verify`

In case there are problems:
- Set the encoding of your editors explicitly to `UTF-8`
- Use a Java 21 compiler (e.g., `openjdk-21`)
- Ensure that the code for all artifacts (meta-models, languages, etc.) has been generated, in the easiest case by running the Maven build
