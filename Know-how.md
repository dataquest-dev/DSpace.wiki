# Metadata
## How to create a custom local metadata
### By configuration
1. Add the custom metadata to the _local-types.xml_ 
2. Run `mvn package` in the _[dspace-source]/dspace_
3. Run `ant fresh_install` in the _[dspace-source]/dspace/targer/dspace-installer_ 
4. Run `dspace database migrate force` in the _[dspace-source]/bin_

### By Admin UI
1. Login as an Administrator
2. In the side menu that appears, open the "Registries" menu.  Click on "Metadata".  This is where all your Metadata fields are defined
3. Now, you'll see a list of all the metadata schema that DSpace is initialized with.  click on the "local" schema to see its fields
4. The "local" schema is empty by default, so no fields should appear.  But, you can add a new field by minimally adding an Element & clicking Save.  For example, to create "local.myfield", place the text "myfield" in the Element and click Save.  To add a field named "local.myfield.other", add the text "myfield" in the Element and "other" in Qualifier and click Save.

### By REST API
- Here's the endpoint which is used: https://github.com/DSpace/RestContract/blob/main/metadatafields.md#creating-a-metadata-field

# Updating a testEnvironment.zip
Some changes are not pushed to the testEnvironment.zip after command `mvn package` because:
### '/target/' folder needs to be updated - run `mvn clean package` not just `mvn package`
### After running the test, the 'testEnvironment.zip' is loaded from the .m2 and not created - remove it from the .m2.
