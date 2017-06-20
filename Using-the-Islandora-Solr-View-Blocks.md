Islandora Solr Views can be used with the Islandora Web Annotations Module in order to display annotations in a table or list in a Drupal Block. Two Solr Views are installed by default, and are called "Islandora Web Annotation Block - Audio, Video" and "Islandora Web Annotation Block - Image, Page".


**Default Display for Islandora Web Annotation Block - Audio, Video**
- Start Time in seconds
- End Time in seconds
- Annotation body
- Author of annotation (original creator)


**Default Display for Islandora Web Annotation Block - Image, Page**
- Annotation body
- Author of annotation (original creator)


These views can be modified by going to /admin/structure/views.

Using Islandora Context, different views display based on what content model is being used. To modify or disable the views, go to /admin/structure/context and modify the block. You may also adjust the weight of the block or region by using context.

Note: Unlike the default annotation javascript display provided with the module, when an annotation is added or updated, the page must be refreshed for the new annotation to appear in the Solr View Block.