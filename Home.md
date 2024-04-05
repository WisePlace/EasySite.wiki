# Commands
### EasySite
**Usage:** EasySite [option]
- `help`
- `version`
- `version-raw`
- `apache`
- `mysql`
- `remove`
- `init`
### EasyMySQL
*EasyMySQL functions require EasySite environment variables: `EasySite init`*

**Usage:** EasySite mysql [option] {arguments}
- `help`
- `version`
- `version-raw`
- `easymysql_check`

***Following commands require those non-empty variables to be initiated:** $easymysql_host $easymysql_user $easymysql_password*
- `easymysql_connection`
- `easymysql_database_show`
- `easymysql_database_create $easymysql_database_name`
- `easymysql_database_drop $easymysql_database_name`
- `easymysql_database_table_show $easymysql_database_name`
- `easymysql_database_backup $easymysql_database_name $easymysql_backup_File`
- `easymysql_database_import $easymysql_database_name $easymysql_backup_File`
- `easymysql_user_show`
- `easymysql_user_create $easymysql_user_name $easymysql_user_host $easymysql_user_password`
- `easymysql_user_drop $easymysql_user_name $easymysql_user_host`
- `easymysql_user_grant $easymysql_user_name $easymysql_user_host $easymysql_database_name`
- `easymysql_flush`
### EasyApache
*EasyApache functions require EasySite environment variables: `EasySite init`*

**Usage:** EasySite apache [option] {arguments}
- `help`
- `version`
- `version-raw`
- `easyapache_check`
- `easyapache_site_list_show`
- `easyapache_site_status_get $easyapache_site_file`
- `easyapache_site_status_switch $easyapache_site_file`
- `easyapache_site_create $easyapache_site_file $easyapache_site_DocumentRoot $easyapache_site_ServerName $easyapache_site_Alias`
- `easyapache_site_delete $easyapache_site_file`
- `easyapache_site_get $easyapache_site_file`
- `easyapache_site_show $easyapache_site_file`
- `easyapache_site_SSL_enable $easyapache_site_file [1 (let's encrypt)/2 (OpenSSL)]`
- `easyapache_site_SSL_disable $easyapache_site_file`
- `easyapache_site_modify_file $easyapache_site_file $easyapache_site_new_file`
- `easyapache_site_modify_DocumentRoot $easyapache_site_file $easyapache_site_new_DocumentRoot`
- `easyapache_site_modify_ServerName $easyapache_site_file $easyapache_site_new_ServerName`
- `easyapache_site_modify_Alias $easyapache_site_file $easyapache_site_new_Alias $easyapache_site_DocumentRoot $easyapache_site_Alias $easyapache_site_AliasDir`
- `easyapache_site_modify_SSLCertificateFile $easyapache_site_file $easyapache_site_new_SSLCertificateFile`
- `easyapache_site_modify_SSLCertificateKeyFile $easyapache_site_file $easyapache_site_new_SSLCertificateKeyFile`