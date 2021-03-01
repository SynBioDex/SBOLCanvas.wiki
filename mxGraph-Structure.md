# Useful mxGraph Documentation
* [mxGraph github](https://github.com/jgraph/mxgraph)
* [example projects/features](https://jgraph.github.io/mxgraph/javascript/index.html)
* [source code of said examples](https://github.com/jgraph/mxgraph/tree/master/javascript/examples)
* [documentation](https://jgraph.github.io/mxgraph/docs/js-api/files/index-txt.html)

# Root of the Graph
mxGraph creates two cells in a given graph by default. These cells are cell0 (mxGraph id of '0') at the root of the design, and cell1 (mxGraph id of '1') as it's child. Each cell has a .value field. We use the value of cell0 to store our infoDictonary, and combinatorialDictionary. We store all viewCells as the children of cell1.

# Extra Graph Service variables
### viewStack
Used to keep track of views that have been entered. There should always be one viewCell on the viewstack, and it should represent the root view of the design.
### selectionStack
Used to keep track of selected cells in previous views. At the root view of the design it is empty. When entering a sub-view the selected component/module get's pushed to the selection stack.
### showingScars
Boolean used to determine if scars should have default width, or zero width.

# Cell types
There are no canonical classes related to these cells. They are differentiated based on their root style. The list of root cell types are
* ViewCell with extension of ComponentView and ModuleView
* Interaction
* MolecularSpecies
* Module
* CircuitContainer
* Backbone
* SequenceFeatureGlyph
* Text

The cell type can be determined by calling '.isCircuitContainer', 'isMolecularSpecies', etc.. as defined by the mxCell extensions in graph-base.ts.

### View Cell
While mxGraph may have a notion of a root of the graph at cell0, that doesn't mean it has to show only what can be seen from cell0's perspective. To that end we came up with the idea of a view cell to represent what can be seen by entering a component or module. When starting a new design a default component/module view is created, put at the top of the view stack, and shown to the user. View cells can have interactions, molecularSpecies, circuitContainers, modules, and text cells as children.

In order to find the view cell that corresponds to a sequenceFeature or module, the id of the viewCell is set to the URI of that part.

There are two kinds of view cells. Module view cells, and component view cells. Because of the way Modules and Components work in SBOL, components can't have modules, interactions, molecular species, or multiple circuit containers.

### Interaction
In essence this is just an edge. An edge has a corresponding InteractionInfo that's stored as that cells '.value' (prior to interaction nodes). Can only exist in module views.

[[/images/Interaction.png]]
An interaction on the canvas.

[[/images/InteractionsMenu.png]]
Available interactions.

### MolecularSpecies
Any of the parts under the molecular species tab in the info menu. Can only exist in module views.

[[/images/MolecularSpecies.png]]
A molecular species on the canvas.

[[/images/MolecularSpeciesMenu.png]]
Available molecular species.

### Module
Similar to a MolecularSpecies, but can be resized, and zoomed into. Zooming in takes you to a module view. Can only exist in module views.

[[/images/Module.png]]
A module on the canvas

### CircuitContainer
Represents a component definition. Has a single backbone, and any number of sequence feature cells as children. Doesn't have any visualization, but does have a size.

[[/images/CircuitContainer.png]]
Note that the solid black line is a backbone, but the selection boundary defines the size of the circuit container.

### Backbone
Basically just a straight line that's a child of circuit containers, and has sequence features sit on it.

### SequenceFeature
Any of the parts under the Sequence Feature tab in the info menu. Represents a SBOL Component. can be zoomed into. Zooming in takes you to a component view.

[[/images/SequenceFeature.png]]
A sequence feature on top of a backbone on the canvas.

[[/images/SequenceFeatureMenu.png]]
Available sequence features.

### Text
Just a boring old textbox.

# Info Dictionaries
As stated previously we use the '.value' field of cell0 to store our infoDictonary and combinatorialDictionary. Each should only be modified by their respective methods in the graph-helpers.ts. (updateInfoDict, removeFromCombinatorialDict, etc...)

