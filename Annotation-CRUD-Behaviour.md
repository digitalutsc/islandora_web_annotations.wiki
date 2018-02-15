Create
- Annotation isMemberOf Annotation Collections (PID is islandora:annotations_collection)
- AnnotationContainer isMemberOf Annotation Collections (PID is islandora:annotations_collection)

Read
- Annotation is typically viewed through its parent object (an audio, video, basic image, large image, or page object)
- Annotation is an object, can be accessed via its own object URL

Update
- Annotations are typically updated through its parent object. Since annotations are a Fedora object, any updates are versioned.

Delete
- The default Annotation Collection (PID islandora:annotations_collection) is created upon install of the Web Annotations Utility Module in order to easily manage and purge multiple annotations
- Deleting the parent object does NOT delete the annotations. If a parent object is deleted, the AnnotationContainer and annotations remain in the repository, and in the Annotations Collection
- As of September 2017, deleting the AnnotationContainer does NOT delete its child annotations. Annotations remain in the repository, and in the Annotations Collection
- Annotations can be deleted through the parent object. They can also be removed by going to its object URL