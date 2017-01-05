[DRAFT - this page is currently under construction.]

The following discussion assumes you have installed and enabled the required modules [ provide link when README.md is updated].  It provides a basic example of how to add annotation capabilities basic image objects.
 
## Creating the context needed by basic_image annotations

### Adding Islandora Web Annotation assets
In the Drupal administration interface got to Structure > Context > Assets.   Click the Index Module Assets header link, then select the Islandora Web Annotations checkbox.  Click "Save configuration" so that the CSS and JavaScript assets distributed with Islandora Web Annotations will be available to select when configuring reactions in the steps that follow.

### Adding the Islandora Basic Image Content Model condition
In the Drupal administration interface got to Structure > Context > Add.  In the name field, provide your context with a name - we will use basic_image.  

[add image]

Under the Conditions heading, in the drop-down box, select "Islandora Content Models".  When you select "Islandora Content Models", you should see a list of content modules under the "Content models to activate this condition".  Check the checkbox with the "Islandora Basic Image Content Model" label.  

[add image]

### Adding needed CSS as a Reaction
Under the Reactions heading in the drop-down box, select "CSS from Modules".  You will see a list of paths to CSS assets with checkboxes.  Check the checkboxes for the following paths:
  1. `sites/all/modules/islandora_web_annotations/lib/css/annotorious.css` 
  2. `sites/all/modules/islandora_web_annotations/css/basic_image/basic_image.css`  
  3. `sites/all/modules/islandora_web_annotations/css/base/base.css`

### Adding needed JS as a Reaction
Under the Reactions heading in the drop-down box, select "JS from Modules".  You will see a list of paths to JS assets with checkboxes.  Check the checkboxes for the following paths:
  1. `sites/all/modules/islandora_web_annotations/lib/js/annotorious.min.js` 
  2. `sites/all/modules/islandora_web_annotations/js/basic_image/basic_image.js`  
  3. `sites/all/modules/islandora_web_annotations/js/base/base.js`

Scroll to the bottom of the page and click save.  On save, you will be brought to the list of available contexts.  You should see basic_image in the list.  Should you need to edit or make any other modifications to this context reaction, you can click the edit link.

It is advised that you clear your sites cache (if possible) to insure that all the CSS and JS assets included in the basic_image context are properly loaded and served.  

You should now be able to add and view annotations to basic_image content model objects in Islandora.



