Creating a Side Block Islandora Solr View for Annotations

Create an Islandora Solr View for your annotations. (Note: when annotations are created, the block will not update automatically. The page will need to be refreshed for changes to appear.)

Go to STRUCTURE > VIEWS > Islandora Solr View

Create a BLOCK View

Format: HTML List > Ordered List

FIELDS

* Islandora Solr: annotation_parent (annotation_parent)
* Islandora Solr: annotation_title (annotation_title)
* Islandora Solr: annotation_value (annotation_value)
* Islandora Solr: dc.identifier (dc.identifier)
* Islandora Solr: fgs_ownerId_ms (fgs_ownerId_ms)
* Islandora Solr: timestamp (timestamp)

FILTER CRITERIA

* Islandora Solr: RELS_EXT_hasModel_uri_ms (= "info:fedora/islandora:WADMCModel")

SORT CRITERIA

* Islandora Solr: fgs_createdDate_mdt (fgs_createdDate_mdt) - by Ascending

CONTEXTUAL FILTER

* Islandora Solr: annotation_parent (annotation_parent)
   * Settings: Use WHEN THE FILTER VALUE IS NOT IN THE URL> PROVIDE DEFAULT VALUE > TYPE: RAW VALUE FROM URL, PATH COMPONENT: 3
Note: You may need to use a PHP code filter (enable PHP filter and Views PHP):

```
$path = current_path();
$part = explode('/', $path);
return '"' .$part[2]. '"';
```

Go to Structure > Blocks to enable your block.

SHOW VIEWS BLOCK ONLY ON VIDEO.JS OBJECTS

To create a views block that only appears on video.js objects import the following context 

```
$context = new stdClass();
$context->disabled = FALSE; /* Edit this to true to make a default context disabled initially */
$context->api_version = 3;
$context->name = 'block4videosolr';
$context->description = 'show block only on video.js player';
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
        'islandora:collectionCModel' => 0,
        'islandora:sp_pdf' => 0,
        'islandora:entityCModel' => 0,
        'islandora:bookCModel' => 0,
        'islandora:newspaperCModel' => 0,
        'islandora:eventCModel' => 0,
        'islandora:placeCModel' => 0,
        'islandora:newspaperPageCModel' => 0,
        'islandora:sp_disk_image' => 0,
        'islandora:personCModel' => 0,
        'islandora:newspaperIssueCModel' => 0,
        'islandora:pageCModel' => 0,
        'islandora:sp_basic_image' => 0,
        'islandora:organizationCModel' => 0,
        'islandora:sp_web_archive' => 0,
        'islandora:compoundCModel' => 0,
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
      'views-d967590d4202728dd650fee7e518a7bd' => array(
        'module' => 'views',
        'delta' => 'd967590d4202728dd650fee7e518a7bd',
        'region' => 'highlighted',
        'weight' => '-10',
      ),
    ),
  ),
);
$context->condition_mode = 1;

// Translatables
// Included for use with string extractors like potx.
t('show block only on video.js player');
```