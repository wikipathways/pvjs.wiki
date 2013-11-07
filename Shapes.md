Every semantic element in any given pathway model will be rendered using a pre-defined shape. WikiPathways will host a library of shapes and will generate an initial shape for every semantic element. Users will be welcome to add their own custom shapes to this library. Pathvisio.js will choose from this shape library one shape for every semantic element as the default shape for that element, but every user will have the option to specify a different shape for any given semantic element as the default for that user, e.g. the shape for the  semantic element "geneProduct" could be "wikipathways-default-gene-product-shape.svg," but a member of the Doe Lab could create a new gene product shape "doe-lab-gene-product-shape.svg" and set it to display as their default. 

## Notes for SVG

If a shape scales uniformly in all ways (with the optional exception of stroke-width), it can be represented with an SVG symbol and a "use" element. Otherwise, it must be drawn as a new element. Any graphical feature in a shape, such as rounded edges and doubled perimeter lines, that does not scale uniformly along with the rest of shape must be drawn as a new element.

### Shapes that must be rendered as new elements
  * Cell
  * Nucleus
  * Organelle
  * Extracellular region
  * Rounded rectangle