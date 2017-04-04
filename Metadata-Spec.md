BASIC IMAGE
AnnotationContainer - WADMContainerCModel - RDF relationships

```
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:fedora="info:fedora/fedora-system:def/relations-external#" xmlns:fedora-model="info:fedora/fedora-system:def/model#" xmlns:islandora="http://islandora.ca/ontology/relsext#">
  <rdf:Description rdf:about="info:fedora/annotation:1">
    <fedora-model:hasModel rdf:resource="info:fedora/islandora:WADMContainerCModel"></fedora-model:hasModel>
    <fedora:isMemberOfCollection rdf:resource="info:fedora/islandora:WADMContainerCModel"></fedora:isMemberOfCollection>
    <fedora:isAnnotationContainerOf rdf:resource="info:fedora/doug-sundseth"></fedora:isAnnotationContainerOf>
  </rdf:Description>
</rdf:RDF>
```

AnnotationContainer - WADMContainerCModel - metadata & body

```json
{
    "@context": [
        "http://www.w3.org/ns/anno.jsonld",
        "http://www.w3.org/ns/ldp.jsonld"
    ],
    "@id": "06ECD72C-26C3-4E97-8D3E-89A7E370832B",
    "@type": [
        "BasicContainer",
        "AnnotationCollection"
    ],
    "total": "0",
    "label": "annotationContainer for doug-sundseth",
    "first": {
        "id": "http://localhost:8000/woods/doug-sundseth/annotations/?page=0",
        "type": "AnnotationPage",
        "items": [
            "annotation:2",
            "annotation:3",
            "annotation:4",
            "annotation:5",
            "annotation:6"
        ]
    }
}
```

Annotation - WADMCModel - WADMSearch indexing

```
<?xml version="1.0" encoding="utf-8"?>
<annotation><title>Annotation for doug-sundseth</title><target>doug-sundseth</target><creator>admin</creator><textvalue>3</textvalue></annotation>
```

Annotation - WADMCModel - RDF relationships

```
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:fedora="info:fedora/fedora-system:def/relations-external#" xmlns:fedora-model="info:fedora/fedora-system:def/model#" xmlns:islandora="http://islandora.ca/ontology/relsext#">
  <rdf:Description rdf:about="info:fedora/annotation:4">
    <fedora-model:hasModel rdf:resource="info:fedora/islandora:WADMCModel"></fedora-model:hasModel>
    <fedora:isMemberOfCollection rdf:resource="info:fedora/islandora:WADMCModel"></fedora:isMemberOfCollection>
    <fedora:isMemberOfAnnotationContainer rdf:resource="info:fedora/annotation:1"></fedora:isMemberOfAnnotationContainer>
  </rdf:Description>
</rdf:RDF>
```

Annotation - WADMCModel - metadata & body

```
{
    "@context": [
        "http://www.w3.org/ns/anno.jsonld"
    ],
    "@id": "D94FF59F-BD53-41AC-BC51-BFE835D4EBCB",
    "@type": "Annotation",
    "body": {
        "src": "http://localhost:8000/islandora/object/islandora%3A32/datastream/MEDIUM_SIZE/view",
        "text": "3",
        "shapes": [
            {
                "type": "rect",
                "geometry": {
                    "x": "0.058",
                    "y": "0.156",
                    "width": "0.102",
                    "height": "0.052"
                }
            }
        ],
        "context": "http://localhost:8000/woods/doug-sundseth"
    },
    "target": "http://localhost:8000/woods/doug-sundseth",
    "pid": "New",
    "creator": "admin",
    "created": "2017-04-03 20:46:23"
}
```



LARGE IMAGE

AUDIO, VIDEO, ORAL HISTORY
