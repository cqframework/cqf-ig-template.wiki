## Introduction
FHIR publisher templates define directories within the Implementation Guide (IG) where the publisher should look for and expect to find resource files to load, validate and generate appropriate content for as part of the build/publishing process. This CQF IG Template extends the base HL7 Template slightly in that in addition to expecting resources to be placed in the /resources directory they can also, and by convention should, be placed in resource-type-specific subdirectories of /resources. E.g., ./input/resources/plandefinition 

## Structure
As mentioned above, resource files should be placed in resource-type-specific subdirectories. There are a few exceptions to this. Vocabulary - value sets and code systems - are a couple of those exceptions. They belong in ./input/vocabulary/codesystem and ./input/vocabulary/valueset directories respectively. Resource profiles, including spreadsheets if they're being used to define the profile, are expected in the ./input/profiles directory. All of these resources can be included in the root of ./input/resources and the publisher will pick them up so that it technically possible, but does not adhere to the convention that this template establishes. 

The following files and directories are required:

```
/ig.ini
/input/ignoreWarnings.txt
/input/myigname.xml
/input/includes
/input/includes/menu.xml
/input/resources
/input/resources/<resourcetypename>
/input/pagecontent
```



