# Creating Views from V-SUM

The `VirtualModel` interface representing a V-SUM implements the `ViewProvider` interface, such that views can be created from a `VirtualModel`. The interface provides the `createSelector` method, from which you receive a selector that allows you to select the elements you want to have in your view. You can then call `createView` on that selector to finally receive a view onto the `VirtualModel`. 

_This documentation needs to be and will be extended in the future._

# Projective UML Editor for Java (ProjUmlEd4J)

The Projective UML Editor for Java (ProjUmlEd4J) is a Sirius-based editor that display ordinary Java code as a UML model. It does not require an explicit UML model as it extracts all necessary information from the Java code and adds additional information, like multiplicities of associations, as annotations to the code. Therefore, this UML editor is only a projection from the Java code, resulting in an always consistent representation of UML class diagram and Java code.

## Setup Development/Usage Environment
The source code and further information on the development can be found in the [GitHub-Repository for Vitruv-Views](https://github.com/vitruv-tools/Vitruv-Views).

## Using the editor
Assuming you have installed the editor in your Eclipse, you simply need to do the following:
1. Right click on a package in the package explorer -> Select _Create UML class diagram_
1. The editor will open and is ready to use. After saving any changes in the UML editor, the source code is automatically updated. After modifying the underlying source code, the UML editor is reloaded.
