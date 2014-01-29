**This is the first beta release of the new pathvisiojs viewer. The notes below are for beta testers. Please report issues [here](https://github.com/wikipathways/pathvisiojs/issues). And review testing protocol and notes [here](https://docs.google.com/document/d/1HCZQPERkdMuJt9kwO7Z85GGvBJRsCsmKcbphzjFLAW4/edit?usp=sharing).**

### Features
* Rendered as SVG across all modern browsers (PNG for IE8 and older browsers)
* Conversion of GPML to a robust JSON model
* Architected to support editing (i.e., to replace the Applet editor)
* New annotations panel design
* Interactions with xrefs are now also clickable and will display in annotations panel
* Pan/zoom mouse controls and fit-to-screen button
* Typeahead search field
* Redesigned and fine-tuned interaction arrowheads for better visuals
* Improved rendering of groups

### Style Changes
* Citations in light-gray font per pathway element; Removed display of citations on "infobox" 
* Double-lined interactions are not rendered; Plan is to remove them from editor as well
* Text overflow is not truncated; Same as existing PNG

### Known Issues
* <s>SVG is not centered and doesn't fill available space</s> [fixed]
* <s>Zoom functions are off-centered</s> [fixed]
* <s>PNGs are not loading (for old GPML)</s> [fixed]
* <s>Graphical lines are not rendered</s> [fixed]
* <s>Performance: still optimizing GPML and PNG handling, plus a test3-specific bug related to loading the CC logo that actual takes most of the observed loading time</s> [fixed]
* <s>Empty citations crash viewer</s> [fixed]
* <s>Data nodes without references are not clickable</s> [fixed]
* <s>Interactions are rendered on top of data nodes</s> [fixed]
* Backup PNG is not loading for old GPMLs [will fix before release]
* Pan/Zoom is broken in all IE versions [will address before release]
* Empty pathways (e.g., newly created, before adding elements) do not render [will fix before release]
* Pathway Widget instances do not support data node highlighting [will fix before release]
* Some label borders are not rendering [will try to fix before release]
* Node border and line stroke color issues in IE [might not be fixed in this release]
* Lack of support for IE9 (GPML->JSON conversion) [viewer will default to static PNG]

