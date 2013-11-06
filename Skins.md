Skins are a presentation layer for the basic pathway model. We will have a collection of skins and each pathway will have a collection of semantic elements. It will be possible to create mappings between the semantic elements and the skin definitions, e.g. the semantic element "geneProduct" could be mapped to the skin definition "ucsfGeneProductDefinition." A set containing a mapping for every semantic element will be a skin.

## Configurable Properties
* groups
  * shape
  * padding
  * strokeWidth
  * strokeColor
  * strokeDashStyle
  * svgType (symbol or new element)
* nodes
  * shape
  * strokeWidth
  * strokeColor
  * strokeDashStyle
  * svgType (symbol or new element)
* edges
  * strokeWidth
  * strokeColor
  * strokeDashStyle
  * markerShape
  * svgType (symbol or new element)

## Notes for SVG

If a shape scales uniformly in all ways (with the optional exception of stroke-width), it can be represented with an SVG symbol and a "use" element. Otherwise, it must be drawn as a new element. Graphical features that require drawing a shape as a new element include rounded edges and double lines that do not scale uniformly along with the shape.

### Shapes that must be rendered as new elements
  * Cell
  * Nucleus
  * Organelle
  * Extracellular region
  * Rounded rectangle