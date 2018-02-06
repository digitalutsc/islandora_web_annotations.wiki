The following instructions assume you have installed the Web Annotations module and all of its dependencies, and have successfully made the required changes to Solr. It also assumes a working Islandora installation with the Simple Image Solution Pack installed and configured. In these instructions, you will learn to add annotation capabilities to large image objects.




## Updating OpenSeadragon version
### 7.x.-1.9 or before
Islandora Web Annotations uses the [Annotorious](http://annotorious.github.io/) JS library.  Annotorious does not work with the OpenSeadragon versions less than 1.0. Version 2.0.0 of OpenSeadragon is recommended. Note that this is NOT the recommended version for [islandora_openseadragon](https://github.com/Islandora/islandora_openseadragon) module.

1. Backup and remove the old version of OpenSeadragon located at `/var/www/drupal/sites/all/libraries/openseadragon`
2. Download or clone [Version 2.0.0. of OpenSeadragon](https://github.com/openseadragon/openseadragon/releases/tag/v2.0.0) from https://github.com/openseadragon/openseadragon/releases
3. Move version 2.0.0. of OpenSeadragon `/var/www/drupal/sites/all/libraries/openseadragon` - note that the folder name and path must be the same as the older version that you removed.

### 7.x.-1.10
* Please get the dev version of the [islandora_openseadragon](https://github.com/Islandora/islandora_openseadragon) module.  

## Creating the context needed by large_image annotations

### Adding Islandora Web Annotation assets
In the Drupal administration interface got to Structure > Context > Assets.   Click the Index Module Assets header link, then select the Islandora Web Annotations checkbox.  Click "Save configuration" so that the CSS and JavaScript assets distributed with Islandora Web Annotations will be available to select when configuring reactions in the steps that follow.

### Adding the Islandora Large Image context condition and reactions: Method 1
Go to Structure > Context > Import.  Copy the code below and past into the "Context code" box.
```
$context = new stdClass();
$context->disabled = FALSE; /* Edit this to true to make a default context disabled initially */
$context->api_version = 3;
$context->name = 'large_image';
$context->description = '';
$context->tag = '';
$context->conditions = array(
  'islandora_context_condition_content_models' => array(
    'values' => array(
      0 => TRUE,
    ),
    'options' => array(
      'islandora_cmodels' => array(
        'islandora:sp_large_image_cmodel' => 'islandora:sp_large_image_cmodel',
        'fedora-system:FedoraObject-3.0' => 0,
        'fedora-system:ServiceDeployment-3.0' => 0,
        'fedora-system:ServiceDefinition-3.0' => 0,
        'fedora-system:ContentModel-3.0' => 0,
        'islandora:sp_pdf' => 0,
        'islandora:entityCModel' => 0,
        'islandora:organizationCModel' => 0,
        'islandora:bookCModel' => 0,
        'islandora:newspaperCModel' => 0,
        'islandora:eventCModel' => 0,
        'islandora:placeCModel' => 0,
        'islandora:newspaperPageCModel' => 0,
        'islandora:sp-audioCModel' => 0,
        'islandora:sp_disk_image' => 0,
        'islandora:personCModel' => 0,
        'islandora:sp_videoCModel' => 0,
        'islandora:newspaperIssueCModel' => 0,
        'islandora:collectionCModel' => 0,
        'islandora:pageCModel' => 0,
        'islandora:sp_basic_image' => 0,
        'islandora:sp_web_archive' => 0,
        'islandora:compoundCModel' => 0,
        'ir:thesisCModel' => 0,
        'ir:citationCModel' => 0,
        'islandora:WADMCModel' => 0,
        'islandora:WADMContainerCModel' => 0,
      ),
    ),
  ),
);
$context->reactions = array(
  'block' => array(
    'blocks' => array(
      'views-2311609f0bf3cb72feb08a3542345a82' => array(
        'module' => 'views',
        'delta' => '2311609f0bf3cb72feb08a3542345a82',
        'region' => 'content',
        'weight' => '-10',
      ),
    ),
  ),
  'css_module' => array(
    'sites/all/modules/islandora_web_annotations' => array(
      'sites/all/modules/islandora_web_annotations/lib/css/theme-dark/annotorious-dark.css' => 'sites/all/modules/islandora_web_annotations/lib/css/theme-dark/annotorious-dark.css',
      'sites/all/modules/islandora_web_annotations/css/large_image/large_image.css' => 'sites/all/modules/islandora_web_annotations/css/large_image/large_image.css',
      'sites/all/modules/islandora_web_annotations/css/base/base.css' => 'sites/all/modules/islandora_web_annotations/css/base/base.css',
    ),
  ),
  'js_module' => array(
    'sites/all/modules/islandora_web_annotations' => array(
      'sites/all/modules/islandora_web_annotations/lib/js/jquery.blockUI.js' => 'sites/all/modules/islandora_web_annotations/lib/js/jquery.blockUI.js',
      'sites/all/modules/islandora_web_annotations/lib/js/annotorious.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/annotorious.min.js',
      'sites/all/modules/islandora_web_annotations/js/large_image/large_image.js' => 'sites/all/modules/islandora_web_annotations/js/large_image/large_image.js',
      'sites/all/modules/islandora_web_annotations/js/base/base.js' => 'sites/all/modules/islandora_web_annotations/js/base/base.js',
    ),
  ),
);
$context->condition_mode = 0;
```
Press continue.  The necessary conditions and reactions (as listed in method 2) should not be set.

### Adding the Islandora Large Image context condition and reactions: Method 2
#### Adding the Islandora Large Image Content Model condition
In the Drupal administration interface got to Structure > Context > Add.  In the name field, provide your context with a name - we will use large_image.  

Under the Conditions heading, in the drop-down box, select "Islandora Content Models".  When you select "Islandora Content Models", you should see a list of content modules under the "Content models to activate this condition".  Check the checkbox with the "Islandora Large Image Content Model" label.  

#### Adding needed CSS as a Reaction
Under the Reactions heading in the drop-down box, select "CSS from Modules".  You will see a list of paths to CSS assets with checkboxes.  Check the checkboxes for the following paths:
  1. `sites/all/modules/islandora_web_annotations/lib/css/annotorious.css` 
  2. `sites/all/modules/islandora_web_annotations/css/large_image/large_image.css`  
  3. `sites/all/modules/islandora_web_annotations/css/base/base.css`

#### Adding needed JS as a Reaction
Under the Reactions heading in the drop-down box, select "JS from Modules".  You will see a list of paths to JS assets with checkboxes.  Check the checkboxes for the following paths:
  1. `sites/all/modules/islandora_web_annotations/lib/js/annotorious.min.js` 
  2. `sites/all/modules/islandora_web_annotations/js/large_image/large_image.js`  
  3. `sites/all/modules/islandora_web_annotations/js/base/base.js`
  4. `sites/all/modules/islandora_web_annotations/lib/js/jquery.blockUI.js`

Scroll to the bottom of the page and click save.  On save, you will be brought to the list of available contexts.  You should see large_image in the list.  Should you need to edit or make any other modifications to this context reaction, you can click the edit link.

### Last Steps
It is advised that you clear your sites cache (if possible) to insure that all the CSS and JS assets included in the large_image context are properly loaded and served.  

You should now be able to add and view annotations to large_image content model objects in Islandora.



