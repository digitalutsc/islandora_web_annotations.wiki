The following instructions assume you have installed the Web Annotations module and all of its dependencies, and have successfully made the required changes to Solr. It also assumes a working Islandora installation with the Simple Image Solution Pack installed and configured. In these instructions, you will learn to add annotation capabilities to video, audio, and oral history objects.

## Installing the required Video.js version
* Download and install the following video js library in drupal/sites/all/libraries/ (You will need to replace the existing drupal/sites/all/libraries/video-js): https://github.com/videojs/video.js/releases/tag/v4.12.14
* Replace the video.js file with this file https://raw.githubusercontent.com/digitalutsc/islandora_web_annotations/7.x/lib/js/video.js (Originally from OpenVideoAnnotation library). Open after copying to ensure this is valid js.

## Creating the context needed for Video annotations

### Adding Islandora Web Annotation assets
In the Drupal administration interface got to Structure > Context > Assets.   Click the Index Module Assets header link, then select the Islandora Web Annotations checkbox.  Click the Index Path Assets link, then add the following path:
```
sites/all/modules/islandora_web_annotations/lib/js
```

as well as 

```
sites/all/modules/islandora_web_annotations/js
```

Click "Save configuration" so that the CSS and JavaScript assets distributed with Islandora Web Annotations will be available to select when configuring reactions in the steps that follow.

### Adding the Islandora Video/Audio context condition and reactions

```php
$context = new stdClass();
$context->disabled = FALSE; /* Edit this to true to make a default context disabled initially */
$context->api_version = 3;
$context->name = 'video_js';
$context->description = '';
$context->tag = '';
$context->conditions = array(
  'islandora_context_condition_content_models' => array(
    'values' => array(
      0 => TRUE,
    ),
    'options' => array(
      'islandora_cmodels' => array(
        'islandora:sp-audioCModel' => 'islandora:sp-audioCModel',
        'islandora:sp_videoCModel' => 'islandora:sp_videoCModel',
        'islandora:oralhistoriesCModel' => 'islandora:oralhistoriesCModel',
        'fedora-system:FedoraObject-3.0' => 0,
        'fedora-system:ServiceDefinition-3.0' => 0,
        'fedora-system:ContentModel-3.0' => 0,
        'fedora-system:ServiceDeployment-3.0' => 0,
        'islandora:compoundCModel' => 0,
        'islandora:sp_pdf' => 0,
        'islandora:entityCModel' => 0,
        'islandora:eventCModel' => 0,
        'islandora:bookCModel' => 0,
        'islandora:newspaperCModel' => 0,
        'islandora:placeCModel' => 0,
        'islandora:newspaperPageCModel' => 0,
        'islandora:sp_disk_image' => 0,
        'islandora:personCModel' => 0,
        'islandora:newspaperIssueCModel' => 0,
        'islandora:collectionCModel' => 0,
        'islandora:pageCModel' => 0,
        'islandora:sp_basic_image' => 0,
        'islandora:organizationCModel' => 0,
        'islandora:sp_web_archive' => 0,
        'islandora:sp_large_image_cmodel' => 0,
        'ir:citationCModel' => 0,
        'ir:thesisCModel' => 0,
        'islandora:WADMCModel' => 0,
        'islandora:WADMContainerCModel' => 0,
      ),
    ),
  ),
);
$context->reactions = array(
  'block' => array(
    'blocks' => array(
      'views-a39ac53385ec2465993d7b4c2353afc7' => array(
        'module' => 'views',
        'delta' => 'a39ac53385ec2465993d7b4c2353afc7',
        'region' => 'content',
        'weight' => '-10',
      ),
    ),
  ),
  'css_module' => array(
    'sites/all/modules/islandora_solution_pack_oralhistories' => array(),
    'sites/all/modules/islandora_web_annotations' => array(
      'sites/all/modules/islandora_web_annotations/css/video/video.css' => 'sites/all/modules/islandora_web_annotations/css/video/video.css',
      'sites/all/modules/islandora_web_annotations/lib/css/video-js/video-js.css' => 'sites/all/modules/islandora_web_annotations/lib/css/video-js/video-js.css',
      'sites/all/modules/islandora_web_annotations/lib/css/richText-annotator.min.css' => 'sites/all/modules/islandora_web_annotations/lib/css/richText-annotator.min.css',
      'sites/all/modules/islandora_web_annotations/lib/css/annotator.min.css' => 'sites/all/modules/islandora_web_annotations/lib/css/annotator.min.css',
      'sites/all/modules/islandora_web_annotations/lib/css/rangeslider.min.css' => 'sites/all/modules/islandora_web_annotations/lib/css/rangeslider.min.css',
      'sites/all/modules/islandora_web_annotations/lib/css/ova.css' => 'sites/all/modules/islandora_web_annotations/lib/css/ova.css',
    ),
  ),
  'js_module' => array(
    'sites/all/modules/islandora_solution_pack_oralhistories' => array(),
    'sites/all/modules/islandora_web_annotations' => array(
      'sites/all/modules/islandora_web_annotations/js/video/video.js' => 'sites/all/modules/islandora_web_annotations/js/video/video.js',
      'sites/all/modules/islandora_web_annotations/lib/js/annotator-full.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/annotator-full.min.js',
      'sites/all/modules/islandora_web_annotations/lib/js/tinymce.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/tinymce.min.js',
      'sites/all/modules/islandora_web_annotations/lib/js/jquery.blockUI.js' => 'sites/all/modules/islandora_web_annotations/lib/js/jquery.blockUI.js',
      'sites/all/modules/islandora_web_annotations/lib/js/ova.js' => 'sites/all/modules/islandora_web_annotations/lib/js/ova.js',
      'sites/all/modules/islandora_web_annotations/lib/js/richText-annotator.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/richText-annotator.min.js',
      'sites/all/modules/islandora_web_annotations/lib/js/rangeslider.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/rangeslider.min.js',
    ),
  ),
);
$context->condition_mode = 0;


```
## Making adjustments to the closed captions position
If you have the `Enable captions/subtitles display` configuration option checked, you may notice that the closed captions appear at the top the video or audio player rather than the bottom.  To make the closed captions appear at the bottom of the media player, you will need to edit the context above and uncheck `sites/all/modules/islandora_web_annotations/lib/css/video-js/video-js.css` from the 'CSS from Modules' in the Reactions section of the context edit form and then save.  There is a known issue where long captions may extend beyond the media player when unchecking `sites/all/modules/islandora_web_annotations/lib/css/video-js/video-js.css` from the 'CSS from Modules' in the context.
