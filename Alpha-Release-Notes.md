**This is the first alpha release of the new pathvisiojs viewer. The notes below are for alpha testers. Please report issues [here](https://github.com/wikipathways/pathvisiojs/issues)**

### Features
* Rendered as SVG across all modern browsers; PNG for IE8 and older browsers
* Conversion of GPML to a robust JSON model
* Architected to support editing (i.e., to replace the Applet editor)
* New annotations panel design
* Annotations for interactions with xrefs
* New pan/zoom controls
* Typeahead search field
* "Pixel perfect" arrowhead-to-datanode joins for better visuals
* ...

### Style Changes
* Citations in light-gray font per pathway element; Removed display of citations on infobox 
* Double-lined interactions are not rendered; Plan is to remove them from editor as well
* ...

### Known Issues
* Performance bottlenecks: converting to JSON, and rendering curve and elbow paths in SVG [will generate and cache server-side]
* Curve and Elbow paths don't precisely match Java renderings [need help]
* Pathway Widget instances do not support datanode highlighting [yet]
* ...

### Demo Pages
These are fake pathways on test3.wikipathways.org to highlight complete sets of rendered pathway elements.
* ...