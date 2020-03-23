* populate all models and examples in the API methods

* collection members in braces to lower case, eg. {ClientID} -> {clientid}

* url segments to lower case (and optionally kebab-case where the words are long)
  
    example:

    > GET /globalprojects/{globalprojectid}

* all changes will only cause the prior API signature to be marked as "deprecated", so no existing system will be impacted by these changes, until they attempt to upgrade their APIs.