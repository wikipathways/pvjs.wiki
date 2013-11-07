Every pathway will have a collection of elements that make up its model. This collection will be arranged in the data structure below.

### Semantic vs. Graphical
The elements can be described as semantic or graphical. Semantic elements are those elements that will be skinned, ie. will be overlayed with a presentation layer when rendered, regardless of the shape type specified in GPML. Graphical elements will be rendered exactly as specified in GPML and as rendered in PathVisio (Java).

### Groups, Elements, Nodes, Edges and Anchors
Groups are containers for elements and anchors. Elements are nodes and edges. A node is an element that has a pre-defined set of anchors associated with it, but it cannot be attached to anchors (ie., it cannot be directly associated with any anchor other than the set of pre-defined anchors). Edges are elements with endpoints that can be attached to anchors. Anchors are defined points that can be used to specify the location of an endpoint of an edge.

* Anchors (graphical)
  * Circle
  * None
* groups
  * graphical
    * group
    * none
  * semantic
    * pathway
    * complex
* elements
  * semantic
    * nodes
      * geneProduct
      * metabolite
      * pathway
      * protein
      * rNA
      * unknown
      * cell
      * nucleus
      * endoplasmicReticulum
      * golgiApparatus
      * mitochondria
      * sarcoplasmicReticulum
      * organelle
      * vesicle
      * extracellularRegion
    * edges (interactions)
      * line
      * arrow
      * dashedLine
      * dashedArrow
      * tBar
      * mIMNecessaryStimulation
      * mIMBinding
      * mIMConversion
      * mIMStimulation
      * mIMModification
      * mIMCatalysis
      * mIMInhibition
      * mIMCleavage
      * mIMCovalentBond
      * mIMBranchingLeft
      * mIMBranchingRight
      * mIMTranscriptionTranslation
      * mIMGap
  * graphical
    * nodes
      * label
      * arc
      * rectangle
      * ellipse (Oval in GPML)
      * roundedRectangle
      * triangle
      * pentagon
      * hexagon
      * brace
      * mIMDegradation
    * edges (graphicalLines)
      * graphicalLines