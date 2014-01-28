### Files to update by FTP
* wpi/lib/css/
 * pathvisiojs.css 
 * annotation.css
 * pathway-diagram.css
* wpi/lib/js/
 * pathvisio.min.js
 * load-image.min.js
 * svg-pan-zoom.js
 * load-image.min.js
 * uuid.js
 * strcase.min.js
 * jsonld.js
 * async.js
 * d3.min.js
 * jquery.min.js
 * jquery-ui.min.js
 * typeahead.min.js
 * modernizr.js
 * rgb-color.min.js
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
 * check uris for "external-data" and fix (should be none, now)
 * check for "/src/img/" and fix "/wpi/extensions/PathwayViewer/img/"