== Framework ==
The framework consists of the central elements for defining a virtual single underlying model (VSUM) and provides extension points for the different [[Project_structure#Domains domains]] and [[Project_strucutre#Applications applications]] to be used with the framework.

== Extensions == 
Extensions extend the framework with new functionality and can be used by different domains and applications.
* It depends on the used domains and applications if an extensions is required.
* There are [[Project_structure#DSLs DSL] extensions that are always required if the consistency specification in an [[Project_structure#Applications application]] is written with a DSL.

== DSLs ==
The provided DSLs can be used to specify consistency-restoring transformations between exactly two different [[Project_structure#Domains domains]]. They generate code that is used to extend the framework for keeping instancens of a specific pair of models consistent. These consistency specifications are used by an [[Project_structure#Applications application]] that defines the relationship and consistency between two metamodels.
* DSLs are only needed for developing applications, not for executing them. Thus, a user of Vitruv with an existing consistency specification does not need the DSLs.
* DSLs depend on DSL [[Project_structure#Extensions extensions] that are required both during developmend and during runtime.

== Domains == 
A domain defines the necessary concepts for one metamodel. It defines the metamodel namespaces a domain consists of, defines utilities specific for this metamodel and defines the way in which editors for this metamodel are watched for changes.

== Applications ==
An application is defined for a pair of domains. It essentially consists of the consistency-restoring transformations that keep model instances of these two domains consistent. It can also define further features for the domains, e.g. the integration of existing models.
** Applications can be defined using the provided [[Project_structure#DSLs DSLS].
** Applications depend on exactly two domains.

== Views ==
A view is defined for a single or a set of domains. It specifies a specifiy view on the models, e.g. a UML class diagram view on Java code.

== Build ==
Build projects define features of the Vitruv project and information for their continuous integration.