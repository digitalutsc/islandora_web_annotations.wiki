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