The mappings language is intended to be used for maintaining elements of models of two modelling language consistent by defining so called mappings. These mappings specify metaclasses and conditions in a mostly enforcement-agnostic and bidirectional way. It is, however, possible to specify explicitly how conditions should be enforced or what should be enforced in which direction.

The overall semantics of a mapping is that all instances of the mapped metaclasses are to be checked after every change in any model of one modelling language in order to enforce conditions in models of the other modelling language.

A research prototype for the mappings language compiler is currently developed in the [mappingsLanguage branch of the Vitruv-Framework github repository](https://github.com/vitruv-tools/Vitruv/tree/mappingsLanguage).

Further explanations of the concepts and goals of the mappings language can be found in [chapter 7 of a PhD thesis](http://dx.doi.org/10.5445/IR/1000069284).

# Development Setup
First, get a clean new Eclipse Oxygen DSL Edition and install the following features from the Vitruvius update site:

1. Vitruv Consistency Specification DSLs	
1. Vitruv Core Framework
1. Vitruv Extension DSLs Runtime

(Its recommended to always also install the "Developer Resources" features which give you the source code in addition to the byte code :-)

Next, install the two metamodels that are used for testing the mappings language from the [SDQ DemoMetamodels update site](https://kit-sdq.github.io/updatesite/nightly/demometamodels).

Finally, clone the [Vitruv-Framework repo](https://github.com/vitruv-tools/Vitruv) and checkout the mappingsLanguage branch.
Import the following projects into your workspace:
1. All projects with a name that starts with "tools.vitruv.dsls.mappings" (take care of the last s, without it you get an old prototype of the language)
1. All projects with a name that starts with "tools.vitruv.dsls.mirbase"
1. The two demo domain projects "tools.vitruv.demo.domains.addresses" and "tools.vitruv.demo.domains.recipients"
1. The project with the platform code that is used by code generated for mappings: "tools.vitruv.extensions.dslsruntime.mappings"

# Testing Setup
To test you changes to the mappings language, start a new Eclipse from your first Eclipse (Debug Configurations ...) and import the following projects into the workspace of this second Eclipse:

1. tools.vitruv.demo.applications.addressesrecipients
1. tools.vitruv.dsls.mappings.tests.addressesXrecipients
1. tools.vitruv.framework.tests.util 

Run or debug the "AddressesXRecipientsTestSuite" as a JUnit Plug-In Test. All tests should always pass!

# Reintegrating Previous Work
To reintegrate the bidirectionalization technique for the previous mapping language prototype, which was presented in a [paper](http://nbn-resolving.org/urn:nbn:de:0074-1571-4) and a [technical report](http://dx.doi.org/10.5445/IR/1000052702), you have to reuse the code of a [branch of the old svn repository](https://svnserver.informatik.kit.edu/i43/svn/code/Vitruvius/branches/inversion2/trunk/edu.kit.ipd.sdq.vitruvius.framework.mir/src/edu/kit/ipd/sdq/vitruvius/framework/mir/inferrer/).