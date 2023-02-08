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
.xl63
	{background:yellow;
	mso-pattern:black none;}
.xl64
	{font-family:Calibri, sans-serif;
	mso-font-charset:238;
	text-align:left;
	vertical-align:middle;
	padding-left:45px;
	mso-char-indent-count:5;}
.xl65
	{font-family:Calibri, sans-serif;
	mso-font-charset:238;
	vertical-align:middle;}
.xl66
	{font-family:Calibri, sans-serif;
	mso-font-charset:238;}
.xl67
	{color:#24292F;
	font-size:10.0pt;
	font-family:Consolas, monospace;
	mso-font-charset:238;
	text-align:left;
	vertical-align:middle;
	padding-left:9px;
	mso-char-indent-count:1;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



  |   |   |   |   | Clarin5 | Clarin7 | Data | Mapped | Class | Api | Error | Notes
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
  |   |   |   |   | bitstream | yes | yes |   |   |   |   |  
  |   |   |   |   | bitstreamformatregistry | yes | yes | yes | BitstreamFormatRestRepository | api/core/bitstreamformats |   | BitstreamFormatRest - extensions?
  |   |   |   |   | bundle | yes | yes |   |   |   |   |  
  |   |   |   |   | bundle2bitstream | yes | yes |   |   |   |   |  
  |   |   |   |   | checksum_history | yes | no |   |   |   |   |  
  |   |   |   |   | checksum_results | yes | no |   |   |   |   |  
  |   |   |   |   | collection | yes | yes |   | CollectionRestRepository |   |   | dc.description   - metadata
  |   |   |   |   | collection2item | yes | no |   |   |   |   |  
  |   |   |   |   | collection_item_count | no | no |   |   |   |   |  
  |   |   |   |   | communities2item | no | no |   |   |   |   |  
  |   |   |   |   | community | yes | error |   | CommunityRestRepository |   | missing data    - error migration 1e
  |   |   |   |   | community2collection | yes | error or no |   |   |   |   |  
  |   |   |   |   | community2community | yes | yes |   |   |   |   |  
  |   |   |   |   | collection_item_count | no | no |   |   |   |   |  
  |   |   |   |   | doi | yes | no |   |   |   |   |  
  |   |   |   |   | eperson | yes | yes | yes | EPersonRestRepsitory | api/core/epersons |   |  
  |   |   |   |   | epersongroup | yes | yes | yes | GroupRestRepository | api/core/groups |   |  
  |   |   |   |   | epersongroup2eperson | yes | yes |   |   | POST /api/eperson/groups/<:groupuuid>/epersons |   |  
  |   |   |   |   | epersongroup2workspaceitem | yes | no |   |   |   |   |  
  |   |   |   |   | fileextenstion | yes | yes |   |   |   |   |  
  |   |   |   |   | group2group | yes | yes |   |   | /api/eperson/groups/<:parentgroupuuid>/subgroups |   |  
  |   |   |   |   | group2groupcache | yes | yes |   |   |   |   |  
  |   |   |   |   | handle | yes | yes |   |   |   |   |  
  |   |   |   |   | harvested_collection | yes | no |   |   |   |   |  
  |   |   |   |   | harvested_item | yes | no |   |   |   |   |  
  |   |   |   |   | item | yes | yes |   |   | POST /api/core/collections/<:uuid>/itemtemplate |   | The properties inArchive, discoverable, withdrawn can be omitted or   false, but not true
  |   |   |   |   | item2bundle | yes | yes |   |   |   | 298   (getInarchive == false)
  |   |   |   |   | metadatafieldregistry | yes | yes | yes | MetadataFieldRestRepository | api/core/metadatafields |   |  
  |   |   |   |   | metadataschemaregistry | yes | yes | yes | MetadataSchemaRestRepository | api/cre/metadataschemas |   |  
  |   |   |   |   | metadatavalue | yes | yes |   |   |   |   |  
  |   |   |   |   | most_recent_checksum | yes | yes |   |   |   |   |  
  |   |   |   |   | registrationdata | yes | yes | yes | RegistrationrestRepository | api/eperson/registrations |   |  
  |   |   |   |   | requestitem | yes | no |   |   |   |   |  
  |   |   |   |   | resourcepolicy | yes | yes |   |   |   |   |  
  |   |   |   |   | schema_version | yes | yes |   |   |   |   |  
  |   |   |   |   | subscription | yes | yes |   |   |   |   |  
  |   |   |   |   | tasklistitem | no | yes |   |   |   |   |  
  |   |   |   |   | userconnection | no | yes |   |   |   |   |  
  |   |   |   |   | versionhistory | yes | no |   | VersionHistoryRestRepository |   |   |  
  |   |   |   |   | versionitem | yes | no |   |   |   |   |  
  |   |   |   |   | webapp | yes | yes |   |   |   |   |  
  |   |   |   |   | workflowitem | no | yes |   |   |   |   |  
  |   |   |   |   | workspaceitem | yes | yes |   |   |   |   |  
  |   |   |   |   |   |   |   |   |   |   |   |  
  |   |   |   |   | license_definition | yes | yes | yes | ClarinLicenseImportController | api/import/licenses |   |  
  |   |   |   |   | license_file_download_statistic | no | yes |   |   |   |   |  
  |   |   |   |   | license_label | yes | yes | yes | ClarinLicenseImportController | api/import/labels |   |  
  |   |   |   |   | license_label_extended_mapping | yes | yes | yes | ClarinLicenseImportController | api/import/extendedMappings |   |  
  |   |   |   |   | license_resource_mapping | yes | yes |   |   |   |   |  
  |   |   |   |   | license_ressource_user_allowance | yes | yes |   |   |   |   |  
  |   |   |   |   | organization | no | yes |   |   |   |   |  
  |   |   |   |   | piwik_report | no | yes |   |   |   |   |  
  |   |   |   |   | shibboleth_attribute_mapping | no | yes |   |   |   |   |  
  |   |   |   |   | user_metadata | yes | yes |   |   |   |   |  
  |   |   |   |   | user_registration | yes | yes |   |   |   |   |  
  |   |   |   |   | verification_token | yes | yes |   |   |   |   |  
  |   |   |   |   |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |   |   |   |   |  
  |   |   |   |   | Summary yes: | 45 |   |   |   |   |   |  
  |   |   |   |   | Summary no: | 7 |   |   |   |   |   |  
  |   |   |   |   | Summary no empty: | 34 |   |   |   |   |   |  



</body>

</html>
