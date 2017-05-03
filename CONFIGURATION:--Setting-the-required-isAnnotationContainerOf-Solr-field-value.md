In the Web Annotations administration interface, it is required to set the value for the The `isAnnotationContainerOf` Solr field.  A default value is provided. However, depending on your implementation you may need to modify this value, in particular the field type suffix.  Some potential values:

* `RELS_EXT_isAnnotationContainerOf_uri_s` -  a single valued string type
* `RELS_EXT_isAnnotationContainerOf_uri_ms` -  a multi valued string type

If the value for this setting is not set correctly, you will be unable to use annotation functionality provided by this module.
