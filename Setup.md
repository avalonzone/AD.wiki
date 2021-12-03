### How to configure install this tool

Setup is very simple : 

First include the autoloader file (ADAutoload.php) in your project and modify the ADConfig.php file.

`const DEFAULT_DN = "dc=domain,dc=extention";`

`const PASSWORD = 'ldap_reader_password';`

`const DOMAIN_NAME = 'domain.extention';`

`const PRIMARY_DOMAIN_CONTROLLER = 'pdc.domain.extention';`

`const DEFAULT_SEARCH_DN = "dc=domain, dc=extention";`

`const SAM_ACCOUNT_NAME = 'ldap_reader_samaccountname';`

Just replace the default value of these 6 constant and your good to go !

