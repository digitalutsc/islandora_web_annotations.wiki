Beyond standard Islandora user role permissions, Islandora Web Annotations introduces six additional permissions specifically for annotation objects.  These permissions can be applied to user roles via the standard Drupal permissions administration pages.  The Islandora Web Annotation specific permissions are outlined below:

### View web annotations 
The View web annotations permission allows a user to load and view annotations associated with an object.

### Create web annotations 
The Create web annotations permission allows a user to annotate an object of one of the supported content models.  When giving a user the ability to create web annotations, it is best to also provide view, edit own, and delete own web annotation permissions.

### Edit any web annotations 
The edit any web annotations permission is for administrators and others who need the ability to edit the annotations of other users.   When providing the edit any web annotation permission, it is best to consider also providing view, create, edit own, delete any, and delete own permissions based on the use-case. 

### Delete any web annotations
The delete any web annotations permission allows administrators and others who need the ability to delete annotations delete annotations of other users.  When providing the delete any web annotation permission, it is best to consider also providing view, create, edit own, and delete own permissions based on the use-case.

### Edit own web annotations 
The edit own web annotations permission allows a user to edit annotations they have previously created.  This permission is usually set along with view, create, and delete own permissions.
 
### Delete own web annotations 
The delete own web annotations permission allows a user to delete annotations they have created.  This permission is usually set along with view, create, edit own permissions.

## Use Cases
### Annotator and Annotation Administrator