Source Repo at: http://svn.tsgrp.com/repos/AlfrescoModules/trunk/tsg/aspectSecurity/

# Security Configurations in Alfresco
With the new Aspect-based security configuration in Alfresco, it's now possible to apply pre-configured permissions group to user groups, based on the properties of a document in Alfresco.

As the document's properties change, or the security configurations change, the module will automatically update the relevant documents' permissions.

Note that using the OpenContent Aspect Security and using this security are mutually exclusive; because the OC Aspect Security overwrites whatever security exists before, it will take precedence.
 
## Requirements

Setting up this configuration is a multi-step process, and before beginning, make sure that you have the following information:
- The permission groups you wish to apply. These need to be configured in Alfresco at the time the dynamic security is being setup. Here is an example of a permission group configuration: 

```
        <permissionGroup name="PermitGroupC" expose="false">
            <includePermissionGroup type="sys:base" permissionGroup="Read"/>
            <includePermissionGroup type="sys:base" permissionGroup="Write"/>
            <includePermissionGroup type="sys:base" permissionGroup="AddChildren" />
            <includePermissionGroup type="cm:lockable" permissionGroup="CheckOut" />
            <includePermissionGroup type="cm:workingcopy" permissionGroup="CheckIn" />
            <includePermissionGroup type="cm:workingcopy" permissionGroup="CancelCheckOut" />
        </permissionGroup>
```

This permission group allows Read, Write, Add Children, Checkout, Checkin, and CancelCheckout actions on a document.

- The user groups or usernames who receive which permission groups.
- The object types which you wish to apply dynamic security to have the new sec:aspectSecured aspect applied to them.
- In Data Dictionary, the folder "Security Configuration" is created. 

It is important to note that all documents with the sec:aspectSecured aspect applied to them will have the new security applied, when the configuration applies; if documents lack this aspect, they will be completely unaffected by any security configuration.

## Setting up the Security Template for the Security Configuration

The first step in setting up a security configuration is creating the template. The template file is a contentless object which holds information on the types which the configuration object applies to, as well as the attributes which apply to the configuration objects within it. 

To create a template file, once the amp has been successfully deployed to Alfresco, you can run the createSecurityTemplate webscript, with a "params" parameter which holds information regarding the template file. A template for the params parameter is provided below:

```
{
    "name": "genericTemplateName",
    "applicableTypes" : ["tsg:typeToApplySecurityTo"],
    "psAttributePatterns" : "ps_${tsg:attrToApplyOn}_${tsg:otherAttrToApplyOn}"
}
```

As many applicable types as necessary can be added; however, only one attribute pattern can be used per template. 

An example of a call to create a template is provided below:

```
http://localhost:8080/alfresco/service/tsgrp/security/createSecurityTemplate?params={     "name":"genericTemplateName",     "applicableTypes": ["tsg:typeToApplySecurityTo"],     "psAttributePatterns" : "ps_${tsg:attrToApplyOn}" }
```

Note that there is no security ticket along with this call - you'll need to perform some form of authorization with these requests.

## Setting up the Security Configuration Object

The configuration object itself holds the instructions on what authority values receive which permission group. Similar to the template object, the configuration object can be created by a call to a webscript with JSON which holds the information. An example of a "params" parameter which holds this information is provided below:

```
{
    "configName" : "${attrValue}_${otherAttrValue}",
    "templateName" : "genericTemplateName",
    "authorityValues" : [
        {"GROUP_group_a" : "PermitGroupA"},
        {"GROUP_group_b" : "PermitGroupA"},
        {"GROUP_group_c" : "PermitGroupB"},
        {"GROUP_group_d" : "PermitGroupC"}
    ]
}
```

Here, we specify the configName as the (bracketed) attribute values we want this security configuration to apply to. This will become the name (without brackets) of the configuration object, and is how the security behaviour knows which documents to apply the security configuration to. In our above example, any document with the type "tsg:typeToApplySecurityTo" and the attributes "attrValue" and "otherAttrValue" on the attributes "tsg:attrToApplyOn" and "tsg:otherAttrToApplyOn", respectively, will have the authority value configuration applied to it. 

The specific authority values given are the groups who receive which permission groups. Group A will receive Permission Group A on all documents which match the above criteria, Group B will receive PermitGroupA, etc.
Note that upon creation of the security object, it will query the repository, and apply the specified permission groups to the specified authority values(groups or usernames).

Note that an authorityValue key may be a fully qualified property attribute name. This allows you to do cool things like setting a username or a groupname dynamically to a given permission level based on an attribute value. Note this is not supported in a repeating value yet.

## What happens next?

For all objects which have the "sec:aspectSecured" aspect applied to them, upon checking in or property editing, the repo will be queried for any templates which have the document's type as applicable. If any are found, it proceeds to look for any configuration objects within those, matching the attribute pattern with the attributes of the document.

## Updating the security configuration object

The configuration object can be updated identically to how it is created; by calling the webscript with the updated authority values. Note that you can't update a configuration object by changing the name or the template name; if you wish to do that, create a new configuration object. 

Upon updating a configuration object, the repository will query the database for any documents of the applicable type which matches the attributes provided; if any are found, it will remove the old authority values the configuration object had, and apply the new authority values; this way, any removed authority values are removed, and any new ones are added. 

Note that at this time, editing the configuration object from within share is not supported.

# Deleting the Configuration Object

To delete security configurations, it is important to delete the configuration objects themselves. Upon deletion, a security configuration will remove any and all of its authority values from the applicable type which matches the attribute pattern; if something goes wrong while attempting to delete these, it will simply abort deletion of the object. 