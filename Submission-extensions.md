## Define autocomplete input field
Set input type to _`<input-type>autocomplete</input-type>`_ and the values will be loaded from the appropriate metadata field.

## Upload the files from the tomcat temp folder
Only admin could see the input field to add filename path

**Pay attention**: 
* Do not forget change upload limit size on Nginx
* Tomcat which is running on Docker could has a problem to load files from temp directory, in this case is needed to create some volume.