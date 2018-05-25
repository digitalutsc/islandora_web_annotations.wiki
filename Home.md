### Islandora Web Annotations Documentation Table of Contents - Release 7.x - 1.10
* [Overview](https://github.com/digitalutsc/islandora_web_annotations/blob/7.x/README.md#islandora-web-annotations)
* [Installation](https://github.com/digitalutsc/islandora_web_annotations/blob/7.x/README.md#installation)
* [Release Page](https://github.com/digitalutsc/islandora_web_annotations/releases)

### Configuring Solr

After installing the required modules, Solr must be modified to index annotations and settings need to be reviewed in the administrative interface.
* [Indexing annotations in Solr](https://github.com/digitalutsc/islandora_web_annotations/wiki/Indexing-annotations-in-Solr)
* [Setting the required Solr field value](https://github.com/digitalutsc/islandora_web_annotations/wiki/Setting-the-required-Solr-field-value)
* [Access Control and the Solr Index](https://github.com/digitalutsc/islandora_web_annotations/wiki/Access-Control-and-the-Solr-Index)
* [Using the Islandora Solr View Blocks](https://github.com/digitalutsc/islandora_web_annotations/wiki/Using-the-Islandora-Solr-View-Blocks)
* [Navigating to a Video or Audio Annotation's Segment from Solr Search Results](https://github.com/digitalutsc/islandora_web_annotations/wiki/How-to-Play-an-Audio-or-Video-Segment-when-Clicking-an-Annotation-in-Solr-Search) (Optional)
    

### Configuring Content Models and Solution Packs

Islandora contexts must be set for each content model you wish to enable annotation for. These pages describe the process for each of the following content types.

* [Basic Image](https://github.com/digitalutsc/islandora_web_annotations/wiki/Basic-Image)
* [Large Image](https://github.com/digitalutsc/islandora_web_annotations/wiki/Large-Image)
* [Page Content](https://github.com/digitalutsc/islandora_web_annotations/wiki/Page-Content)
* [Video, Audio, Oral History](https://github.com/digitalutsc/islandora_web_annotations/wiki/Video,-Audio,-Oral-History)

### Web Annotation User Workflows

Annotation workflows vary between installations. Enabling your workflow involves setting permissions and being aware of the behaviour when multiple users are creating annotations.

* [Annotation permissions](https://github.com/digitalutsc/islandora_web_annotations/wiki/Annotation-permissions)
* [Edge Case Behaviour](https://github.com/digitalutsc/islandora_web_annotations/wiki/Edge-Case-Behaviour)

### Using Web Annotations within the Islandora Ecosystem

The Web Annotation Utility works quite well with the Islandora ecosystem, but the integration is not seamless. Be aware of the following workarounds. 

* [Annotation CRUD Behaviour](https://github.com/digitalutsc/islandora_web_annotations/wiki/Annotation-CRUD-Behaviour)
* [Working with Islandora Simple Workflow](https://github.com/digitalutsc/islandora_web_annotations/wiki/Working-with-Islandora-Simple-Workflow)
* [Setting Annotation Namespaces](https://github.com/digitalutsc/islandora_web_annotations/wiki/Setting-Annotation-Namespaces)

### Resources

These pages may be useful for some. 

* [How is this module tested?](https://github.com/digitalutsc/islandora_web_annotations/wiki/How-is-this-module-tested%3F)
* [Sample Datastream Content](https://github.com/digitalutsc/islandora_web_annotations/wiki/Sample-Datastream-Content)
* [IslandoraCon Presentation](https://tspace.library.utoronto.ca/handle/1807/76732)

### Known Issues
* If 'Aggregate JavaScript files.' option is selected in 'admin/config/development/performance', it causes the video annotations not work. ([issue#255](https://github.com/digitalutsc/islandora_web_annotations/issues/255))