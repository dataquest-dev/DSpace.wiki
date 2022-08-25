This part of wiki is for users of dspace

# Uploading  files which are bigger than maximum upload size.
- If you want to upload file bigger than maximum upload size you must type the file URL to the following input field: 

![image](https://user-images.githubusercontent.com/88670521/182344831-1f2bb603-0a59-4133-a508-4f9b197be05b.png)

- Only admin can see this field. NOTE: **absolute path** to the file must be used
- After typing the file URL and clicking on the **Save** button there are 3 possibilities:
1. Loading bar near the `Save` button: 

![image](https://user-images.githubusercontent.com/90026355/178495316-33195c68-16f9-4b51-bfbc-35307d4dbc0d.png)

That means that the file is uploading and everything is fine.

2. Error notification: 

![image](https://user-images.githubusercontent.com/90026355/178491802-8e00bce0-0b34-43d1-ba0a-cf7dabbaac80.png)

It's probable that the local metadata field is not updated in the database, you should run `dspace database migrate force` in the _[dspace]/bin_. 
See more: [dspace database migrate force](Developing-backend#Metadata)

3. Warning and Successful notifications: 

![image](https://user-images.githubusercontent.com/90026355/178495640-d2bb364a-145c-43a3-92a2-9430667aa7ad.png)

It means wrong path path was specified and the **file is not updating**!

- After uploading you should see the file in the Uploaded files.

**Important:**
 
- Do not forget to change upload limit size on Nginx
- Tomcat which is running on Docker could have limited size and therefore attempts to upload big file to _/temp_ directory would fail. In this case,
increase size or create new volume.
- If you want to test this functionality, you can check out [this page](Dataquest#create-big-file-in-tomcat)

# The Item Tombstones
**NOTE**: The admin do not see the tombstone just the Item with the withdrawal message.
The Item could have 2 tombstones:
1. If the Item is replaced the User/Anonym see: 
![image](https://user-images.githubusercontent.com/90026355/186650193-46829fa2-75c7-47dc-b7a9-f17b3dc31c7e.png)
2. If the Item is withdrawn without/with the reason the User/Anonym see: 
![image](https://user-images.githubusercontent.com/90026355/186650326-4653ad5b-e728-4819-95bf-69d24dd9e625.png)

**How to add the specific tombstone to the Item.**
1. Withdraw the Item

**2.1. Replaced tombstone**: 
- Add the new destination to the Items metadata: `dc.relation.isreplacedby` and `dc.description.provenance`

**2.2. Withdrawn tombstone**:
- Add the reason to the Items metadata: `local.withdrawn.reason`
