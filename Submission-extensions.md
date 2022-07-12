## Define autocomplete input field
Set input type to _`<input-type>autocomplete</input-type>`_ and the values will be loaded from the appropriate metadata field.

## Upload the files which are bigger than maximum upload size.
- If you want to upload file bigger than maximum upload size you must type the file URL to the input field: PHOTO
- Only admin could see the input field where is typed file URL.
- After typing the file URL click on the `**Save**` button and the file will be uploading. **If submission UI throws warning notification probably was typed wrong file URL**.
- After uploading you should see the file in the bitstream.

**Pay attention**: 
* Do not forget change upload limit size on Nginx
* Tomcat which is running on Docker could has a problem to load files from temp directory, in this case is needed to create some volume.