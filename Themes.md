Themes give you control over the presentation layer for pathway models. A pathway model is made up of semantic and graphical elements. Each semantic element will be rendered using a skin (a shape and a set of style definitions). To control this rendering, users will be able to create their own theme, which will be a mapping between every semantic element and a skin, e.g. the semantic element "geneProduct" could be mapped to the skin "doeLabGeneProductDef." A set containing a mapping between semantic element and skin element for every semantic element will be a theme.

### Sample Theme

| Semantic Element                  | Skin                  |
| --------------------------------- | --------------------- |
| geneProduct                       | doeLabGeneProductDef  |
| metabolite                        | prettyMetabolite      |
| pathway                           | doePathway            |
| protein                           | wikipathwaysProtein   |
| rNA                               | myRNAShape            |
| unknown                           | myQuestionMark        |
| cell                              | myCell                |
| nucleus                           | doe1                  |
| endoplasmicReticulum              | doe2                  |
| golgiApparatus                    | doe3                  |
| mitochondria                      | doe4                  |
| sarcoplasmicReticulum             | doe5                  |
| organelle                         | doe6                  |
| vesicle                           | doe7                  |
| extracellularRegion               | doe8                  |
| line                              | doe9                  |
| arrow                             | doe10                 |
| dashedLine                        | doe11                 |
| dashedArrow                       | doe12                 |
| tBar                              | doe13                 |
| mIMNecessaryStimulation           | doe14                 |
| mIMBinding                        | doe15                 |
| mIMConversion                     | doe16                 |
| mIMStimulation                    | doe17                 |
| mIMModification                   | doe18                 |
| mIMCatalysis                      | doe19                 |
| mIMInhibition                     | doe20                 |
| mIMCleavage                       | doe21                 |
| mIMCovalentBond                   | doe22                 |
| mIMBranchingLeft                  | doe23                 |
| mIMBranchingRight                 | doe24                 |
| mIMTranscriptionTranslation       | doe25                 |
| mIMGap                            | doe26                 |
| mIMDegradation                    | doe27                 |
| groupPathway                      | doe28                 |
| groupComplex                      | doe29                 |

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