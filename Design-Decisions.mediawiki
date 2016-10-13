== Reactions Language ==

The ''reactions language'' was formerly called ''response language''. Some of the documentation still following this naming scheme.

=== Separation of responses and repair routines ===
* The original response language allowed the definition of responses and repair routines with the following characteristics:
** Repair routines define reusable routines for restoring a specific consistency/semantic overlap after a certain kind of modification of its elements
** Responses define in reaction to which events (changes) a repair routine is called (i.e. when a semantic overlap may get inconsistent due to a change)
** Responses define an implicit repair routine that can call other reusable repair routine
* We changed the design as follows:
** Responses still define in reaction to which events a repair routine is called
** Responses do not define an implicit repair routine any more but simply delegate to explicit repair routines.
* Benefits:
** Reusability
*** Every repair routine is reusable and not potentially hidden as an implicit routine of a response
*** Also reduces the effort for extracting routines later
** Clear responsibilities
*** Responses and repair routines have completely distinct responsibilites
*** No need to think about which part of a responses belongs to the response and what belongs to its implicit repair routine
** Expressive naming of accessible model elements
*** In responses, model elements within the change are accessed by its properties like ''change.newValue'' without knowing what ''newValue'' is
*** Repair routines have named arguments, so that the model elements that are used in during repair have expressive names
* Drawbacks:
** Verboseness
*** It requires more effort to explicitly define the routine with its inputs and delegate to it from the response (if the repair routine is not reused)
*** More first-level elements blow up responses documents because several routines were hidden in responses before
