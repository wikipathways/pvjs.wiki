Themes give users control over the presentation layer for pathway models. A pathway model is made up of semantic and graphical elements. Each semantic element will be rendered using a skin (a shape and a set of style definitions). To control this rendering, every user will have the option to create their own custom theme, which will be a mapping between semantic element and skin for every semantic element, e.g. the semantic element "geneProduct" could be mapped to the skin "doeLabGeneProductDef."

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

If a shape scales uniformly in all ways (with the optional exception of stroke-width), it can be represented with an SVG symbol and a "use" element. Otherwise, it must be drawn as a new element. Any graphical feature in a shape, such as rounded edges and doubled perimeter lines, that does not scale uniformly along with the rest of shape must be drawn as a new element.

### Shapes that must be rendered as new elements
  * Cell
  * Nucleus
  * Organelle
  * Extracellular region
  * Rounded rectangle