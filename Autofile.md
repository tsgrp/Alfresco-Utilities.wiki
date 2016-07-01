## Alfresco Autofiling

SVN Location:  http://svn.tsgrp.com/repos/AlfrescoModules/trunk/tsg/autofile 

### Configuration Folder
**Location must be created in Alfresco:**  `/Company Home/Data Dictionary/Autofile Configuration`

### Configuration Parameters:
- **name** (String, required) – name for the auto-file configuration object.  Can be anything, but must be unique.
- **rootPath** (String, required) – path to the root Alfresco folder where auto-filed content will be stored
- **types** (List<String>, required) – list of content types that the auto-file configuration applies to (must be in QName format, e.g. `{http://www.alfresco.org/model/content/1.0}content`)
- **propertiesList** (List<String>, required) – list of metadata properties that determines the folder path that content will be auto-filed into. For example, if you wanted to file documents by 2 metadata fields, "Project Name" and "Document Type", you’d configure auto-filing for these two properties, and then new content would be filed into the folder, `/{Root Path}/{Project Name}/{Document Type}` (must be in QName format, e.g. `{http://www.alfresco.org/model/content/1.0}content`)
- **autoCreateFolders** (Boolean, optional – default true) – indicates whether folders should be automatically created if they don’t already exist in the repository
- **autoCreateFolderType** (String, required if autoCreateFolders is true) – if folders are to be automatically created, this property is used to configure the content type that new folders will be created as (must be in QName format, e.g. `{http://www.alfresco.org/model/content/1.0}folder`)
- **inheritDocPropertiesList** (String, optional) - if folders will be autocreated, properties on the folder can be set based on common properties with the autofiled document.  To enable this, set this list of properties to the properties you'd like to inherit to the folder using the same format as `propertiesList`.  Note that properties will only be set if the folder is being created.  If a document is autofiled to an existing folder, properties are not updated.  Also note that you must ensure that any property you place in this list must actually exist on the `autoCreateFolderType`.
- **autoRenameDuplicates** (Boolean, optional – default true) – this flag tells the system whether or not to automatically rename a document if a document with the same name already exists in the target folder during auto-filing
- **dateFormat** (String, optional – default "MM-dd-yyyy") – if you will need to autofile by a date string property, you have the option to set the date format here

### Sample REST Call to Configure Autofiling

```http://<SERVER>:<PORT>/alfresco/service/tsgrp/autofile/createAutofileConfig?params={"name":"Department - Region","rootPath":"Company Home/Sites/tsg-add-ons-demo/documentLibrary/Autofiling","types":["{http://www.tsgrp.com/model/tao/1.0}tao:content"],"propertiesList":["{http://www.tsgrp.com/model/tao/1.0}department","{http://www.tsgrp.com/model/tao/1.0}region"],"autoCreateFolders":"true","autoCreateFolderType":"{http://www.alfresco.org/model/content/1.0}folder","autoRenameDuplicates":"true"}```

### Autofile Aspect
- The autofiled aspect, `af:autofiled`, must be applied to content in order for it to be autofiled.  The easiest way to do this is to make the autofiled aspect mandatory for any content types that are to be autofiled.  The aspect can also be applied manually.
