This part of wiki is for users of dspace



## Upload the files which are bigger than maximum upload size.
- If you want to upload file bigger than maximum upload size you must type the file URL to the input field: 
![image](https://user-images.githubusercontent.com/88670521/182344831-1f2bb603-0a59-4133-a508-4f9b197be05b.png)

- Only admin could see the input field where is typed file URL. NOTE: you must write **absolute path** to the file.
- After typing the file URL click on the **Save** button then you could see:
1. Loading bar near the `Save` button: 
![image](https://user-images.githubusercontent.com/90026355/178495316-33195c68-16f9-4b51-bfbc-35307d4dbc0d.png)
It means that the file is uploading
2. Error notification: ![image](https://user-images.githubusercontent.com/90026355/178491802-8e00bce0-0b34-43d1-ba0a-cf7dabbaac80.png)
Probably the local metadata field is not updated in the database, you should run `dspace database migrate force` in the _[dspace]/bin_. Check wiki: [dspace database migrate force](https://github.com/dataquest-dev/DSpace/wiki/Know-how#how-to-create-a-custom-local-metadata)
3. Warning and Successful notifications: 
![image](https://user-images.githubusercontent.com/90026355/178495640-d2bb364a-145c-43a3-92a2-9430667aa7ad.png)
It means you typed wrong path and the **file is not updating**!
- After uploading you should see the file in the Uploaded files.

**Pay attention**: 
* Do not forget to change upload limit size on Nginx
* Tomcat which is running on Docker could has a problem to load files from temp directory, in this case is needed to create some volume.

## Define autocomplete input field
Set input type to _`<input-type>autocomplete</input-type>`_ and the values will be loaded from the appropriate metadata field.