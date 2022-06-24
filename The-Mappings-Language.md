# The Mappings Language

The `Mappings` language is intended to be used for maintaining elements of models of two modelling language consistent by defining so called mappings. These mappings specify metaclasses and conditions in a mostly enforcement-agnostic and bidirectional way. It is, however, possible to specify explicitly how conditions should be enforced or what should be enforced in which direction.

The overall semantics of a mapping is that all instances of the mapped metaclasses are to be checked after every change in any model of one modelling language in order to enforce conditions in models of the other modelling language.

Further explanations of the concepts and goals of the mappings language can be found in [chapter 7 of a PhD thesis](http://dx.doi.org/10.5445/IR/1000069284).

## Reintegrating Previous Work
To reintegrate the bidirectionalization technique for the previous mapping language prototype, which was presented in a [paper](http://nbn-resolving.org/urn:nbn:de:0074-1571-4) and a [technical report](http://dx.doi.org/10.5445/IR/1000052702), you have to reuse the code of a [branch of the old svn repository](https://svnserver.informatik.kit.edu/i43/svn/code/Vitruvius/branches/inversion2/trunk/edu.kit.ipd.sdq.vitruvius.framework.mir/src/edu/kit/ipd/sdq/vitruvius/framework/mir/inferrer/).