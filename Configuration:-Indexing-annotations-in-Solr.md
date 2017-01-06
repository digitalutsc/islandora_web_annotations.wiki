[DRAFT]
The following discussion provides steps for basic indexing of annotations in Solr and is meant as a guide.  The example paths are based off of those found in the development VM created by [islandora_vagrant](https://github.com/Islandora-Labs/islandora_vagrant).  Paths on your system may vary depending on your Islandora environment.  As Islandora setup vary, please seek the assistance of your local system administrator and Solr expert on how to best implement indexing of annotations in your local Islandora instance.


--------
--------
2 Configure the Solr
- Copy the xslt 
```
> cd /var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/
> cp /var/www/drupal/sites/all/modules/islandora_web_annotations/xsl/annotation_solr.xslt ./
```
- Edit foxmlToSolr.xslt, and add the following line
```
<xsl:include href="/var/lib/tomcat7/webapps/fedoragsearch/WEB-INF/classes/fgsconfigFinal/index/FgsIndex/islandora_transforms/annotation_solr.xslt"/>
```

- Edit /usr/local/solr/collection1/conf/schema.xml and add the following dynamicfield:
```
<dynamicField name="annotation_*" type="text" indexed="true" stored="true" multiValued="true"/>
```

- Restart the tomcat

3. Create a new annotation.  Search for that annotation in Solr using the PID.  Ensure that the annotation related fields are added: example:
```
   <arr name="annotation_title">
      <str>Annotation for islandora%3A218</str>
    </arr>
    <arr name="annotation_value">
      <str>test annotation value</str>
    </arr>
```

4. Alternatively you can add the annotation related fields to Advanced Search and search it via the Drupal UI.