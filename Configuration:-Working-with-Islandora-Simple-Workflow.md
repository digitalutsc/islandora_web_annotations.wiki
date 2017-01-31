Currently, Islandora Web Annotations requires that annotations objects be created in an active state.  The [Islandora Simple Workflow](https://github.com/Islandora/islandora_simple_workflow) utility module, if enabled, sets all ingested objects to an inactive state until approved, thus causing issues with the interactive nature of annotating.   If you are using the Islandora Simple Workflow module, but wish to use Islandora Web Annotations, some additional configuration is required to provide annotation capabilities, while still maintaining the editorial workflow for non-annotation objects.

  1. Create a new user role specifically for users who are to annotate (active) objects.
  2. Apply appropriate permissions to this role. [More details forthcoming.]
  3. Assign this role to users who will be annotating objects. 
