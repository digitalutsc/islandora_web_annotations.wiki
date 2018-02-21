In order to play audio or video segment associated with an annotation when clicking a Solr search result, follow the following steps:

1.  Install the [list_annotation branch of the digitalutsc fork of Islandora Solr Search](https://github.com/digitalutsc/islandora_solr_search/tree/list_annotations) module. 
2.  Navigate to admin->Islanodra->Solr settings and then select the Solr settings tab.  In the primary display profiles, enable and select as default the 'List-Annotation' profile.   Also confirm that the 'annotation_parent' Solr field is present in the Default display settings options.  Add it if it is not present in the list of display fields.
3. Further customize your search as appropriate to you use cases.
