**This is the first alpha release of the new pathvisiojs viewer. The notes below are for alpha testers. Please report issues [here](https://github.com/wikipathways/pathvisiojs/issues)**

### Features
* Rendered as SVG across all modern browsers (PNG for IE8 and older browsers)
* Conversion of GPML to a robust JSON model
* Architected to support editing (i.e., to replace the Applet editor)
* New annotations panel design
* Interactions with xrefs are now also clickable and will display in annotations panel
* New pan/zoom controls
* Typeahead search field
* "Pixel perfect" interaction arrowheads for better visuals
* ...

### Style Changes
* Citations in light-gray font per pathway element; Removed display of citations on "infobox" 
* Double-lined interactions are not rendered; Plan is to remove them from editor as well
* ...

### Known Issues
* Performance bottlenecks: converting to JSON, and rendering curve and elbow paths in SVG [will generate and cache server-side]
* Curve and Elbow paths don't precisely match Java renderings [will fix]
* Pathway Widget instances do not support datanode highlighting [yet]
* Lack of support for IE9 (GPML->JSON conversion) 
* ...

### Demo Pages
These are fake pathways on test3.wikipathways.org to highlight complete sets of rendered pathway elements.
* ...