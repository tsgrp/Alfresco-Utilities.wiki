SVN Alfresco Repository AMP Location: http://svn.tsgrp.com/repos/AlfrescoModules/branches/enhanced-versioning/

SVN Alfresco Share AMP Location: http://svn.tsgrp.com/repos/AlfrescoModules/branches/enhancedVersioningShare/

Maven build commands:

Share AMP:
`mvn clean package`

Alfresco AMP:
`mvn clean package`

To utilize chain versionable, ensure that your object model incorporates a type such that it contains the mandatory aspects of `cm:versionable` and `cvn:chainVersionable` in that order. That's it!

If you are using TSG Autofile make sure to add the af:autofiled entry to the end of the behaviors to disable property in your project-placeholders.properties: `chain.versionable.new.version.behaviors.disable=af:autofiled`