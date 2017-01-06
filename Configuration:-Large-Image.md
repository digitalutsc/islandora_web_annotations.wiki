The following discussion assumes you have installed and enabled the [required modules](https://github.com/digitalutsc/islandora_web_annotations/blob/master/README.md#requirements).  It provides a basic example of how to add annotation capabilities large image objects.
 
## Creating the context needed by large_image annotations

## Updating OpenSeadragon version
Islandora Web Annotations uses the [Annotorious](http://annotorious.github.io/) JS library.  Annotorious does not work with the OpenSeadragon versions less than 1.0. Version 2.0.0 of OpenSeadragon is recommended. Note that this is NOT the recommended version for [islandora_openseadragon](https://github.com/Islandora/islandora_openseadragon) module.

1. Backup and remove the old version of OpenSeadragon located at `/var/www/drupal/sites/all/libraries/openseadragon`
2. Download or clone Version 2.0.0. of OpenSeadragon from https://github.com/openseadragon/openseadragon/releases
3. Move version 2.0.0. of OpenSeadraon `/var/www/drupal/sites/all/libraries/openseadragon` - note that the folder name and path must be the same as the older version that you removed.

### Adding Islandora Web Annotation assets
In the Drupal administration interface got to Structure > Context > Assets.   Click the Index Module Assets header link, then select the Islandora Web Annotations checkbox.  Click "Save configuration" so that the CSS and JavaScript assets distributed with Islandora Web Annotations will be available to select when configuring reactions in the steps that follow.

### Adding the Islandora Large Image Content Model condition
In the Drupal administration interface got to Structure > Context > Add.  In the name field, provide your context with a name - we will use large_image.  

Under the Conditions heading, in the drop-down box, select "Islandora Content Models".  When you select "Islandora Content Models", you should see a list of content modules under the "Content models to activate this condition".  Check the checkbox with the "Islandora Large Image Content Model" label.  

### Adding needed CSS as a Reaction
Under the Reactions heading in the drop-down box, select "CSS from Modules".  You will see a list of paths to CSS assets with checkboxes.  Check the checkboxes for the following paths:
  1. `sites/all/modules/islandora_web_annotations/lib/css/annotorious.css` 
  2. `sites/all/modules/islandora_web_annotations/css/large_image/large_image.css`  
  3. `sites/all/modules/islandora_web_annotations/css/base/base.css`

### Adding needed JS as a Reaction
Under the Reactions heading in the drop-down box, select "JS from Modules".  You will see a list of paths to JS assets with checkboxes.  Check the checkboxes for the following paths:
  1. `sites/all/modules/islandora_web_annotations/lib/js/annotorious.min.js` 
  2. `sites/all/modules/islandora_web_annotations/js/large_image/large_image.js`  
  3. `sites/all/modules/islandora_web_annotations/js/base/base.js`

Scroll to the bottom of the page and click save.  On save, you will be brought to the list of available contexts.  You should see large_image in the list.  Should you need to edit or make any other modifications to this context reaction, you can click the edit link.

It is advised that you clear your sites cache (if possible) to insure that all the CSS and JS assets included in the large_image context are properly loaded and served.  

You should now be able to add and view annotations to basic_image content model objects in Islandora.



