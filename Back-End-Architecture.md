# Servlets
HTTPServlets used to respond to REST endpoints.
### [Convert](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasBackend/src/servlets/Convert.java)
Used to convert SBOL records to mxGraph, and mxGraph to SBOL records.

### [Data](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasBackend/src/servlets/Data.java)
Responds with the corresponding SBOL data needed. For instance possible role refinements of a sequence feature given the part role.

### [Echo](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasBackend/src/servlets/Echo.java)
Used to generate Images from a graph, as the javascript mxGraph library doesn't have this functionality.

### [Enumerate](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasBackend/src/servlets/Enumerate.java)
Used to generate an enumerated SBOL record from a combinatorial design.

### [Export](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasBackend/src/servlets/Export.java)
Used to convert a graph to a supported export format. (SBOL2, SBOL1, GenBank, GFF, Fasta)

### [SynBioHub](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasBackend/src/servlets/SynBioHub.java)
Any requests that interact with SynBioHub are in this servlet.

# [Data](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasBackend/src/data)
Data containers that exist in the frontend such as glyphInfo, interactionInfo, etc... 

# [Utils](https://github.com/SynBioDex/SBOLCanvas/tree/final/SBOLCanvasBackend/src/utils)
Various classes used in Servlets. Most notably the [MxToSBOL](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasBackend/src/utils/MxToSBOL.java) and [SBOLToMx](https://github.com/SynBioDex/SBOLCanvas/blob/final/SBOLCanvasBackend/src/utils/SBOLToMx.java) converters.