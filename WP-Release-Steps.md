### Files to update by FTP
* wpi/lib/css/
 * pathvisiojs.css 
 * annotation.css
 * pathway-diagram.css
* wpi/lib/js/
 * pathvisio.min.js
 * load-image.min.js
 * unchanged libs:
  * <s>uuid.js</s>
  * <s>strcase.min.js</s>
  * <s>jsonld.js</s>
  * <s>svg-pan-zoom.js</s>
  * <s>async.js</s>
  * <s>d3.min.js</s>
  * <s>jquery.min.js</s>
  * <s>jquery-ui.min.js</s>
  * <s>typeahead.min.js</s>
  * <s>modernizr.js</s>
  * <s>rgb-color.min.js</s>
* wpi/extensions/PathwayViewer/img/
 * loading.gif
 * fitscreen_icon.png
 * imageNotAvailable.jpg
* wpi/extensions/PathwayViewer/datasources.txt (temp until next release)

### Files to edit
* wpi/PathwayWidget.php
 * opacity: 0.5
 * css list
 * uncomment jquery script src??
 * comment out jsSrc Xref deps??
 * onload: "container" and new API args 
 * pathwayImage div "left:15px;"
* wpi/extensions/PathwayViewer/PathwayViewer.php
 * onload: "container" and new API args
 * css list
 * js list
* wpi/extensions/PathwayViewer/pathwayviewer.js
 * check for typeof img.get(0) != 'undefined'
 * check margin: 0 0 0 0 
 * check padding: 3 6 30 3

### Files to check
* wpi/lib/js/pathvisio.min.js
 * check uris for "external-data" and fix
 * check for "pathvisiojs.svg" and fix to "pathvisiojs.html"
 * check for "/src/img/" and fix "/wpi/extensions/PathwayViewer/img/"