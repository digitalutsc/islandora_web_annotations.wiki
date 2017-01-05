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







 



```php
$context = new stdClass();
$context->disabled = FALSE; /* Edit this to true to make a default context disabled initially */
$context->api_version = 3;
$context->name = 'basic_image';
$context->description = '';
$context->tag = '';
$context->conditions = array(
  'islandora_context_condition_collection_member' => array(
    'values' => array(
      0 => TRUE,
    ),
    'options' => array(
      'islandora_collection_membership' => array(
        'islandora:sp_basic_image_collection' => 'islandora:sp_basic_image_collection',
        'islandora:entity_collection' => 0,
        'islandora:audio_collection' => 0,
        'islandora:bookCollection' => 0,
        'islandora:sp_disk_image_collection' => 0,
        'islandora:newspaper_collection' => 0,
        'islandora:compound_collection' => 0,
        'islandora:sp_large_image_collection' => 0,
        'islandora:video_collection' => 0,
        'islandora:sp_web_archive_collection' => 0,
        'islandora:sp_pdf_collection' => 0,
        'ir:citationCollection' => 0,
        'islandora:oralhistories_collection' => 0,
      ),
    ),
  ),
);
$context->reactions = array(
  'css_path' => array(
    'sites/all/libraries/web-annotaions/libs/annotorious/js' => array(),
    'sites/all/libraries/web-annotaions/libs/annotorious/css' => array(),
    'sites/all/modules/islandora_web_annotations/lib' => array(
      'sites/all/modules/islandora_web_annotations/lib/css/annotorious.css' => 'sites/all/modules/islandora_web_annotations/lib/css/annotorious.css',
    ),
    'sites/all/modules/islandora_web_annotations/css' => array(
      'sites/all/modules/islandora_web_annotations/css/base/base.css' => 'sites/all/modules/islandora_web_annotations/css/base/base.css',
      'sites/all/modules/islandora_web_annotations/css/basic_image/basic_image.css' => 'sites/all/modules/islandora_web_annotations/css/basic_image/basic_image.css',
    ),
  ),
  'js_path' => array(
    'sites/all/libraries/web-annotaions/libs/annotorious/js' => array(),
    'sites/all/modules/islandora_web_annotations/lib' => array(
      'sites/all/modules/islandora_web_annotations/lib/js/annotorious.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/annotorious.min.js',
    ),
    'sites/all/modules/islandora_web_annotations/js' => array(
      'sites/all/modules/islandora_web_annotations/js/base/base.js' => 'sites/all/modules/islandora_web_annotations/js/base/base.js',
      'sites/all/modules/islandora_web_annotations/js/basic_image/basic_image.js' => 'sites/all/modules/islandora_web_annotations/js/basic_image/basic_image.js',
    ),
  ),
);
$context->condition_mode = 0;
```

## Create a sample image and see if you are able to create annotations
Review [annotorious] (https://annotorious.github.io/)  for detail feature list.

