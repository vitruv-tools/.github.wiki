Vitruv is developed as a set of Maven packages, which can easily be included in Maven projects.
Releases are published on [Maven Central](https://central.sonatype.com/namespace/tools.vitruv), while nightly snapshot builds are also published on [Maven Central](https://central.sonatype.com/service/rest/repository/browse/maven-snapshots).

## Using Vitruvius
Vitruvius provides a model-driven foundation for building and maintaining software systems. It is designed to help different kinds of users work with synchronized views of a system, so changes in one representation can be propagated consistently to others.

Vitruvius is especially useful for the following user groups:

* **Methodologists**, who define and refine the modeling approach, synchronization rules, and overall structure of a Vitruvius-based solution.
* **Application engineers**, who integrate Vitruvius into a concrete software system and adapt it to project-specific requirements.
* **Model users**, who work with the models and views provided by the system and benefit from automated consistency management.

When using Vitruvius, start by identifying the models and views that are relevant for your project. Define how these artifacts relate to each other, and configure the synchronization behavior so changes can be tracked and transformed correctly. In practice, Vitruvius is especially useful when you want to keep different system representations aligned without manually updating each one.

A typical workflow is:

* Set up the required models and view definitions.
* Connect the synchronization rules or transformations.
* Make changes in one view and let Vitruvius propagate them.
* Verify that all affected representations remain consistent.

For a concrete starting point, see the [Methodologist Template](https://github.com/vitruv-tools/methodologist-template) project (or visit the [Methodologist Dashboard](https://mwa.sdq.kastel.kit.edu)) , which demonstrates how Vitruvius can be structured and used in practice. It can serve as a reference for organizing your own project and understanding how the framework is applied in a real setup.

## Developing Vitruvius

In case you want to develop Vitruv, clone the GitHub repository and open the project in an IDE of your choice.
Be aware that code needs to be generated for several of the projects, which can most easily be achieved by performing a Maven build as explained in [[Build and Continuous Integration]].

### Maven Build

To avoid incompatibilities of Maven versions, we provide a Maven wrapper (scripts `mvnw` and `mvnw.cmd`) in the repository to always use a version of Maven tested with Vitruv.
The minimal required Java version is 17, since version 4.0.0 Java 21 is used.

To build a project:
- Navigate with the console to the project's root directory
- Run `./mvnw clean verify`

In case there are problems:
- Set the encoding of your editors explicitly to `UTF-8`
- Use a Java 21 compiler (e.g., `openjdk-21`)
- Ensure that the code for all artifacts (meta-models, languages, etc.) has been generated, in the easiest case by running the Maven build
