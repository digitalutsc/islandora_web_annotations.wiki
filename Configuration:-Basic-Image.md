[DRAFT - this page is currently under construction.]

The following discussion assumes you have installed and enabled the required modules [ provide link when README.md is updated].  It provides a basic example of how to add annotation capabilities basic image objects.
 
## Creating the context needed by basic_image annotations

### Adding Islandora Web Annotation assets
In the Drupal administration interface got to Structure > Context > Assets.   Click the Index Module Assets header link, then select the Islandora Web Annotations checkbox.  Click "Save configuration" so that the CSS and JavaScript assets distributed with Islandora Web Annotations will be available to select when configuring reactions in the steps that follow.

### Adding the Islandora Basic Image Content Model condition
In the Drupal administration interface got to Structure > Context > Add.  In the name field, provide your context with a name - we will use basic_image.  

[add image]

Under the Conditions heading, in the drop-down box, select "Islandora Content Models".  When you select "Islandora Content Models", you should see a list of content modules under the "Content models to activate this condition".  Check the checkbox with the "Islandora Basic Image Content Model" label.  Scroll to the bottom of the page and click save before continuing.

[add image]

On save, you will be brought to the list of available contexts.  You should see basic_image in the list.  Click the edit link in the row for the basic_image context.



