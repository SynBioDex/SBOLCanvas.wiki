# Services

[[/images/Service-Flows.png]]

### Graph Service
This is the main workhorse service of SBOLCanvas. It is responsible for manipulating the mxGraph structure that represents a diagram. It has been split into four classes to keep organization clean. These classes are
* [graph.service.ts](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/graph.service.ts) - Contains all of the public methods that components or other services may need access to.
* [graph-helpers.ts](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/graph-helpers.ts) - Contains all helper methods that shouldn't be public outside of the graph service.
* [graph-base.ts](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/graph-base.ts) - Contains all initialization code and extensions for mxGraph objects.
* [graph-edits.ts](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/graph-edits.ts) - Contains edit classes that are necessary for undo/redo history.

### [Files Service](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/files.service.ts)
The files service handles any REST requests that convert data models, loads and stores files locally or from SynBioHub, and querying SynBioHub for parts.

### [Glyph Service](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/glyph.service.ts)
The glyph service handles loading stencils for use in rendering.

### [Login Service](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/login.service.ts)
The Login service handles login to SynBioHub instances, and keeping track of user tokens.

### [Metadata Service](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/metadata.service.ts)
Used to share variables across multiple classes without causing blocking issues.

# Components

[[/images/Component-Flows.png]]

Components are Angular's way of defining graphical components.
### [banner](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/banner)
The SBOLCanvas logo on the toolbar.

### [canvas](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/canvas)
The main editing area of canvas.

### [collection-creation](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/collection-creation)
Popup that appears from the 'Create Collection' button on the Upload component. Used to create a new collection on SynBioHub.

[[/images/collection-creation.PNG]]

### [color-picker](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/color-picker)
A wrapper around the color picker that shows up under the design menu.

[[/images/color-picker.PNG]]

### [combinatorial-design-editor](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/combinatorial-design-editor)
A popup that allows editing of combinatorial designs. Can be opened by creating a new component design, selecting a component, and clicking 'Edit Combinatorial Design' in the bottom of the info menu.

[[/images/combinatorial-design-editor.PNG]]

### [confirm](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/confirm)
Generic confirm (yes/no). Mainly used to inform the user of a ownership change.

### [design-menu](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/design-menu)
Right Sidebar of SBOLCanvas under the 'Design' tab. Gathers information from all selected parts, and changes various design aspects, such as fill and stroke color, font size, arrow spacing, and line shape.

[[/images/design-menu.PNG]]

### [download-graph](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/download-graph)
Popup that appears after File->Download, clicking 'Import Part' at the bottom of the Info menu, or adding variants in the Combinatorial editor. Used to download a design from SynBioHub.

[[/images/download-graph.PNG]]

### [error](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/error)
Popup that appears when an error occurs. Primarily used in the http.interceptor to detect a problem with a REST request.

### [export-design](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/export-design)
Popup that appears after File->Export File. Used to export the current design to one of the supported formats.

[[/images/export-design.PNG]]

### [export-image](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/export-image)
Popup that appears after File->Export Image. Used to export the current design as one of the supported image types.

[[/images/export-image.PNG]]

### [func-comp-selector](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/func-comp-selector)
Popup that appears after selecting a design from the Download Component (assuming that any associated combinatorials were found for the design). Let's the user select which combinatorial to download, or none if cancelled.

[[/images/func-comp-selector.PNG]]

### [glyph-menu](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/glyph-menu)
Left sidebar of SBOLCanvas. Used to drag and drop parts into the main editing area.

[[/images/glyph-menu.PNG]]

### [home](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/home)
Root component of SBOLCanvas. Contains the toolbar, sidebars, and editing area.

### [info-editor](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/info-editor)
Right sidebar of SBOLCanvas under the Info tab. Automatically populated based on the selection in the Graph Service.

[[/images/info-editor.PNG]]

### [landing-page](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/landing-page)
Separate page opened by clicking the Help->About button on the toolbar. Contains information about SBOLCanvas' development and developers.

### [load-graph](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/load-graph)
Popup that appears after File->Load. Lets the user select a file to convert to mxGraph and load in the editing area.

### [login](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/login)
Popup that appears after clicking the "Login" button on various other popups. Lets the user login to a SynBioHub instance.

### [toolbar](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/toolbar)
The top bar of SBOLCanvas. 'File', 'View', 'Help', etc...

[[/images/toolbar.PNG]]

### [tutorial](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/toolbar)
Separate page opened by clicking the Help->Tutorial button on the toolbar. Contains a text/image tutorial on how to use SBOLCanvas.

### [upload-graph](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/app/upload-graph)
Popup opened after File->Upload. Used to upload a design to SynBioHub.

[[/images/upload-graph.PNG]]

# Data Containers
Primarily used to store and ferry data to the backend.
* [canvasAnnotation](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/canvasAnnotation.ts) - Translates to SBOL's Annotation
* [combinatorialInfo](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/combinatorialInfo.ts) - Translates to SBOL's Combinatorial
* [variableComponentInfo](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/variableComponentInfo.ts) - Translates to SBOL's VariableComponent
* [glyphInfo](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/glyphInfo.ts) - Translates to SBOL's ComponentDefinition
* [identifiedInfo](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/identifiedInfo.ts) - JSON esque data container that represents the results of a SynBioHub query, such as parts in a collection.
* [interactionInfo](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/interactionInfo.ts) - Translates loosely to SBOL's Interaction, and Participation
* [moduleInfo](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/moduleInfo.ts) - Translates to SBOL's ModuleDefinition
* [style-info](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/style-info.ts) - Passed to and from the design menu, and graph service.

# Other
* [CustomShapes](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/CustomShapes.ts) - Class used to create custom mxGraph shapes. Mainly used to create a custom Component shape that supports rendering indicators such as missing sequence, combinatorial part, and composite.
* [http.interceptor](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasFrontend/src/app/http.interceptor.ts) - Used to intercept http requests, and display the Error component if a request returned a not ok response.
* [environments/*](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasFrontend/src/environments) - In essence, global variables that will get swapped out depending on development/deployment builds. versions.ts will be automatically changed to contain the most recent git hash on docker build.