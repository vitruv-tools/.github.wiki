We provide a metamodel for change descriptions. It provides metaclasses for all changes that can be performed in Ecore-based metamodels. 
The metamodel focusses on atomic changes (those that can be expressed by the modification of a single model value) and also provides some compound changes that are of common interest

== Atomic Changes ==
# Existence Changes
#* Creation of an EObject
#* Deletion of an EObject
# Attribute Changes
#* Single-valued EAttributes
#** Replacement of attribute value
#* Multi-valued EAttributes
#** Insertion of an EAttributeValue
#** Removal of an EAttributeValue
# Reference Changes
#* Single-valued EReferences value
#** Replacement of an EReference value
#* Multi-valued EReferences
#** Insertion of an EReference value
#** Removal of an EReference value

== Compound Changes ==
There are some compound changes that are essential as they provide further information about an Ecore change operation
# Unset Changes
#* Unsetting an EAttribute
#** Removes the value of the EAttribute or all values if it is multi-valued and sets an ''unset'' flag if the EAttribute is unsettable
#** Contains a list of EAttribute removal changes
#* Unsetting an EReference
#** Removes the value of the EReference or all values if it is multi-valued and sets an ''unset'' flag if the EReference is unsettable
#** Contains a list of arbitrary changes, as the removal of all references of an EReference can result in a cascade of arbitrary changes as the subtrees of contained elements are removed
# Move Changes
#* Moving an element from one EReference to another
#* Contains the EReference removal of the original container and the EReference insertion of the new container
#* There are no existence changes involved
#* Even on single-valued EReferences, the movement is only a removal or insertion, no replacement with another value

Some compound changes group changes that semantically belong together
# Create and insert EReference
#* Creation of an EObject and insertion into a multi-valued EReference
# Remove and delete EReference
#* Removal of an EReference from a multi-valued EReference and deletion of that EObject
# Create and replace and delete EReference
#* Creation of an EObject, replacement of a single-valued EReference with that value and deletion of the old EObject
