<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/MICHAE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/MICHAE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{background:yellow;
	mso-pattern:black none;}
.xl66
	{font-family:Calibri, sans-serif;
	mso-font-charset:238;
	text-align:left;
	vertical-align:middle;
	padding-left:45px;
	mso-char-indent-count:5;}
.xl67
	{font-family:Calibri, sans-serif;
	mso-font-charset:238;
	vertical-align:middle;}
.xl68
	{font-family:Calibri, sans-serif;
	mso-font-charset:238;}
.xl69
	{color:#24292F;
	font-size:10.0pt;
	font-family:Consolas, monospace;
	mso-font-charset:238;
	text-align:left;
	vertical-align:middle;
	padding-left:9px;
	mso-char-indent-count:1;}
.xl70
	{color:#0563C1;
	text-decoration:underline;
	text-underline-style:single;}
.xl71
	{background:#C6E0B4;
	mso-pattern:black none;}
.xl72
	{font-family:Calibri, sans-serif;
	mso-font-charset:238;
	vertical-align:middle;
	background:#C6E0B4;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Clarin5 | Clarin7 | Data | Mapped | Class | Api | Error | Notes
-- | -- | -- | -- | -- | -- | -- | --
bitstream | yes | yes |   |   | POST /api/core/bundles/<:uuid>/bitstreams |   |  
bitstreamformatregistry | yes | yes | yes | BitstreamFormatRestRepository | api/core/bitstreamformats |   | BitstreamFormatRest - extensions? Is it file extension?
bundle | yes | yes |   |   | POST /api/core/items/<:uuid>/bundles |   |  
bundle2bitstream | yes | yes |   |   |   |   |  
checksum_history | yes | no |   |   |   |   |  
checksum_results | yes | no |   |   |   |   |  
collection | yes | yes |   | CollectionRestRepository | /api/core/collections?parent=<:communityUUID> |   | dc.description   - metadata, POST /api/core/collections/<:uuid>/adminGroup, POST   /api/core/collections/<:uuid>/logo
collection2item | yes | no |   |   |   |   |  
collection_item_count | no | no |   |   |   |   |  
communities2item | no | no |   |   | /api/core/items/<:uuid>/mappedCollections |   |  
community | yes | error |   | CommunityRestRepository | POST /api/core/communities, POST   /api/core/communities/<:uuid>/logo, POST   /api/core/communities/<:uuid>/adminGroup | missing data  - error migration 1e |  
community2collection | yes | error or no |   |   |   |   |  
community2community | yes | yes |   |   | (/api/core/communities/<:uuid>/submittersGroup)POST   /api/core/communities?parent=<:communityUUID> |   |  
collection_item_count | no | no |   |   |   |   |  
doi | yes | no |   |   |   |   |  
eperson | yes | yes | yes | EPersonRestRepsitory | api/core/epersons |   |  
epersongroup | yes | yes | yes | GroupRestRepository | api/core/groups |   |  
epersongroup2eperson | yes | yes |   |   | POST /api/eperson/groups/<:groupuuid>/epersons |   |  
epersongroup2workspaceitem | yes | no |   |   |   |   |  
fileextenstion | yes | yes |   |   |   |   |  
group2group | yes | yes |   |   | /api/eperson/groups/<:parentgroupuuid>/subgroups |   |  
group2groupcache | yes | yes |   |   |   |   |  
handle | yes | yes |   |   |   |   |  
harvested_collection | yes | no |   |   |   |   |  
harvested_item | yes | no |   |   |   |   | POST /api/core/relationships?relationshipType=<:relationshipType>
item | yes | yes |   |   | POST /api/core/items?owningCollection=<:uuid>, POST   /api/core/collections/<:uuid>/itemtemplate |   | The properties inArchive, discoverable, withdrawn can be omitted or   false, but not true
item2bundle | yes | yes |   |   |   | 298 (getInarchive == false) |  
metadatafieldregistry | yes | yes | yes | MetadataFieldRestRepository | /api/core/metadatafields?schemaId=<:schemaId> |   |  
metadataschemaregistry | yes | yes | yes | MetadataSchemaRestRepository | api/cre/metadataschemas |   |  
metadatavalue | yes | yes |   |   |   |   |  
most_recent_checksum | yes | yes |   |   |   |   |  
registrationdata | yes | yes | yes | RegistrationrestRepository | api/eperson/registrations |   |  
requestitem | yes | no |   |   | POST /api/tools/itemrequests |   |  
resourcepolicy | yes | yes |   |   | POST   /api/authz/resourcepolicies?resource=<:uuid>&[eperson=<:uuid>\|group=<:uuid>],   PUT /api/authz/resourcepolicies/<:id>/group |   |  
schema_version | yes | yes |   |   |   |   |  
subscription | yes | yes |   |   |   |   |  
tasklistitem | no | yes |   |   |   |   |  
userconnection | no | yes |   |   |   |   |  
versionhistory | yes | no |   | VersionHistoryRestRepository |   |   |  
versionitem | yes | no |   |   | /api/versioning/versions[?summary=] |   |  
webapp | yes | yes |   |   |   |   |  
workflowitem | no | yes |   |   | /api/workflow/workflowitems |   |  
workspaceitem | yes | yes |   |   | POST   /api/submission/workspaceitems?owningCollection=<:collection-uuid> |   | RestContract/submission.md   at main · DSpace/RestContract (github.com)
  |   |   |   |   |   |   |  
license_definition | yes | yes | yes | ClarinLicenseImportController | api/import/licenses |   |  
license_file_download_statistic | no | yes |   |   |   |   |  
license_label | yes | yes | yes | ClarinLicenseImportController | api/import/labels |   |  
license_label_extended_mapping | yes | yes | yes | ClarinLicenseImportController | api/import/extendedMappings |   |  
license_resource_mapping | yes | yes |   |   |   |   |  
license_ressource_user_allowance | yes | yes |   |   |   |   |  
organization | no | yes |   |   |   |   |  
piwik_report | no | yes |   |   |   |   |  
shibboleth_attribute_mapping | no | yes |   |   |   |   |  
user_metadata | yes | yes |   |   |   |   |  
user_registration | yes | yes |   |   |   |   |  
verification_token | yes | yes |   |   |   |   |  



</body>

</html>
Clarin5	Clarin7	Data	Mapped	Class	Api	Error	Notes
bitstream	yes	yes			POST /api/core/bundles/<:uuid>/bitstreams		
bitstreamformatregistry	yes	yes	yes	BitstreamFormatRestRepository	api/core/bitstreamformats		BitstreamFormatRest - extensions? Is it file extension?
bundle	yes	yes			POST /api/core/items/<:uuid>/bundles		
bundle2bitstream	yes	yes					
checksum_history	yes	no					
checksum_results	yes	no					
collection	yes	yes		CollectionRestRepository	/api/core/collections?parent=<:communityUUID>		dc.description - metadata, POST /api/core/collections/<:uuid>/adminGroup, POST /api/core/collections/<:uuid>/logo
collection2item	yes	no					    
collection_item_count	no	no					
communities2item	no	no			 /api/core/items/<:uuid>/mappedCollections		
community	yes	error		CommunityRestRepository	POST /api/core/communities, POST /api/core/communities/<:uuid>/logo, POST /api/core/communities/<:uuid>/adminGroup	missing data  - error migration 1e	
community2collection	yes	error or no					
community2community	yes	yes			(/api/core/communities/<:uuid>/submittersGroup)POST /api/core/communities?parent=<:communityUUID>		
collection_item_count	no	no					
doi	yes	no					
eperson	yes	yes	yes	EPersonRestRepsitory	api/core/epersons		
epersongroup	yes	yes	yes	GroupRestRepository	api/core/groups		
epersongroup2eperson	yes	yes			POST /api/eperson/groups/<:groupuuid>/epersons		
epersongroup2workspaceitem	yes	no					
fileextenstion	yes	yes					
group2group	yes	yes			 /api/eperson/groups/<:parentgroupuuid>/subgroups		
group2groupcache	yes	yes					
handle	yes	yes					
harvested_collection	yes	no					
harvested_item	yes	no					POST /api/core/relationships?relationshipType=<:relationshipType>
item	yes	yes			POST /api/core/items?owningCollection=<:uuid>, POST /api/core/collections/<:uuid>/itemtemplate		The properties inArchive, discoverable, withdrawn can be omitted or false, but not true
item2bundle	yes	yes				298 (getInarchive == false)	
metadatafieldregistry	yes	yes	yes	MetadataFieldRestRepository	/api/core/metadatafields?schemaId=<:schemaId>		
metadataschemaregistry	yes	yes	yes	MetadataSchemaRestRepository	api/cre/metadataschemas		
metadatavalue	yes	yes					
most_recent_checksum	yes	yes					
registrationdata	yes	yes	yes	RegistrationrestRepository	api/eperson/registrations		
requestitem	yes	no			POST /api/tools/itemrequests		
resourcepolicy	yes	yes			POST /api/authz/resourcepolicies?resource=<:uuid>&[eperson=<:uuid>|group=<:uuid>], PUT /api/authz/resourcepolicies/<:id>/group		
schema_version	yes	yes					
subscription	yes	yes					
tasklistitem	no	yes					
userconnection	no	yes					
versionhistory	yes	no		VersionHistoryRestRepository			
versionitem	yes	no			 /api/versioning/versions[?summary=]		
webapp	yes	yes					
workflowitem	no	yes			/api/workflow/workflowitems		
workspaceitem	yes	yes			POST /api/submission/workspaceitems?owningCollection=<:collection-uuid>		[RestContract/submission.md at main · DSpace/RestContract (github.com)](https://github.com/DSpace/RestContract/blob/main/submission.md)
							
license_definition	yes	yes	yes	ClarinLicenseImportController	api/import/licenses		
license_file_download_statistic	no	yes					
license_label	yes	yes	yes	ClarinLicenseImportController	api/import/labels		
license_label_extended_mapping	yes	yes	yes	ClarinLicenseImportController	api/import/extendedMappings		
license_resource_mapping	yes	yes					
license_ressource_user_allowance	yes	yes					
organization	no	yes					
piwik_report	no	yes					
shibboleth_attribute_mapping	no	yes					
user_metadata	yes	yes					
user_registration	yes	yes					
verification_token	yes	yes