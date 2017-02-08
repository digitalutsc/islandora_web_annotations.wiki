## Installing the required Video.js version
* Download and install the following video js library in (drupal/sites/all/libraries/video-js): https://github.com/videojs/video.js/releases/tag/v4.12.14
* Replace the video.js file with this file https://github.com/digitalutsc/islandora_web_annotations/blob/7.x/lib/js/video.js (Originally from OpenVideoAnnotation library)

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

```
$context = new stdClass();
$context->disabled = FALSE; /* Edit this to true to make a default context disabled initially */
$context->api_version = 3;
$context->name = 'video_js';
$context->description = '';
$context->tag = '';
$context->conditions = array(
 'islandora_context_condition_collection_member' => array(
   'values' => array(
     0 => TRUE,
   ),
   'options' => array(
     'islandora_collection_membership' => array(
       'islandora:audio_collection' => 'islandora:audio_collection',
       'islandora:video_collection' => 'islandora:video_collection',
       'islandora:entity_collection' => 0,
       'islandora:bookCollection' => 0,
       'islandora:sp_disk_image_collection' => 0,
       'islandora:newspaper_collection' => 0,
       'islandora:compound_collection' => 0,
       'islandora:sp_large_image_collection' => 0,
       'islandora:sp_web_archive_collection' => 0,
       'islandora:sp_basic_image_collection' => 0,
       'islandora:sp_pdf_collection' => 0,
       'ir:citationCollection' => 0,
       'islandora:oralhistories_collection' => 0,
       'test:co1' => 0,
       'utsc:test' => 0,
       'tata:test' => 0,
     ),
   ),
 ),
);
$context->reactions = array(
 'css_module' => array(
   'sites/all/modules/islandora_web_annotations' => array(
     'sites/all/modules/islandora_web_annotations/lib/css/video-js/video-js.css' => 'sites/all/modules/islandora_web_annotations/lib/css/video-js/video-js.css',
     'sites/all/modules/islandora_web_annotations/lib/css/annotator.min.css' => 'sites/all/modules/islandora_web_annotations/lib/css/annotator.min.css',
     'sites/all/modules/islandora_web_annotations/lib/css/rangeslider.min.css' => 'sites/all/modules/islandora_web_annotations/lib/css/rangeslider.min.css',
     'sites/all/modules/islandora_web_annotations/lib/css/richText-annotator.min.css' => 'sites/all/modules/islandora_web_annotations/lib/css/richText-annotator.min.css',
     'sites/all/modules/islandora_web_annotations/lib/css/ova.css' => 'sites/all/modules/islandora_web_annotations/lib/css/ova.css',
   ),
 ),
 'js_module' => array(
   'sites/all/modules/islandora_web_annotations' => array(
     'sites/all/modules/islandora_web_annotations/lib/js/video.js' => 'sites/all/modules/islandora_web_annotations/lib/js/video.js',
     'sites/all/modules/islandora_web_annotations/lib/js/annotator-full.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/annotator-full.min.js',
     'sites/all/modules/islandora_web_annotations/lib/js/tinymce.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/tinymce.min.js',
     'sites/all/modules/islandora_web_annotations/lib/js/ova.js' => 'sites/all/modules/islandora_web_annotations/lib/js/ova.js',
     'sites/all/modules/islandora_web_annotations/lib/js/rangeslider.min.js' => 'sites/all/modules/islandora_web_annotations/lib/js/rangeslider.min.js',
   ),
 ),
 'js_path' => array(
   'sites/all/modules/islandora_web_annotations/lib' => array(),
   'sites/all/modules/islandora_web_annotations/js' => array(
     'sites/all/modules/islandora_web_annotations/js/video/video.js' => 'sites/all/modules/islandora_web_annotations/js/video/video.js',
   ),
 ),
);
$context->condition_mode = 0;
```

## Known Issues
* After creating a new annotation, the edit is positioned incorrectly.  Reload the annotations to edit the newly created annotation.  