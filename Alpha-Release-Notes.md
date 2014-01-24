**This is the first alpha release of the new pathvisiojs viewer. The notes below are for alpha testers. Please report issues [here](https://github.com/wikipathways/pathvisiojs/issues). And review testing protocol and notes [here](https://docs.google.com/document/d/1HCZQPERkdMuJt9kwO7Z85GGvBJRsCsmKcbphzjFLAW4/edit?usp=sharing).**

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

### Known Issues
* SVG is not centered and doesn't fill available space [will fix]
* Zoom functions are off-centered [fixed; see next version]
* PNGs are not loading (for old GPML) [fixed; see next version]
* Pathway Widget instances do not support datanode highlighting [yet]; also odd sizing issue
* Lack of support for IE9 (GPML->JSON conversion); Viewer will default to static PNG 
* Grouped edges might be getting lost [will fix]
* Performance: still optimizing GPML and PNG handling, plus a test3-specific bug related to loading the CC logo that actual takes most of the observed loading time.
* Text overflow is not truncated. This will be addressed in a later release. (By comparison, current SVG viewer clips overflowing text at both start and end, and current PNG viewer renders overflowing text the same way pvjs does at present.)

