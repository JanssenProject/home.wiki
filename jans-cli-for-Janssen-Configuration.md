Janssen project introduces jans-cli, a Command Line Interface (CLI) for configuration. This interface supports following two modes of performing the configuration:
1. Interactive Mode (Menu Driven) and
1. Command Line Argument Mode 

This will be a series of pages focuses on using menu driven interactive mode to perform various configuration activities. This is a simple interface and its operations are intuitive. To make it further easier, this page mainly discusses the common details applicable to all configurations settings.
    
1. There are two levels of menu options and at level one it has following configuration option:
     
	**Main Menu**

	**------- -------**

		1 Attribute

		2 Default Authentication Method

		3 Cache Configuration

		4 Cache Configuration – Memcached

		5 Cache Configuration – Redis

		6 Cache Configuration – in-Memory
	
		7 Cache Configuration – Native-Persistence
	
		8 Configuration – Properties
	
		9 Configuration – Fido2
	
		10 Configuration – SMTP
	
		11 Configuration – Logging
	
		12 Configuration – JWK - JSON Web Key (JWK)
	
		13 Custom Scripts
	
		14 Database - LDAP configuration
	
		15 Database - Couchbase configuration
	
		16 OAuth - OpenID Connect - Clients
	
		17 OAuth - OpenID Connect - Sector Identifiers
	
		18 OAuth - UMA Resources
	
		19 OAuth - Scopes

1. On the next level, each of these categories has a smaller sub menu to manage (retrieve, add, update and/ or delete) different supported configurations settings related to the particular category. During menu display each option is given a number and to select a particular option input the corresponding number. 
1. While performing the configuration the brief description and its expected type of value (string, boolean, integer etc.) of each prompted value is displayed for the user’s  information. 
1. There are several fields that will accept any value of given type for the input field like name, description and there are some fields that will accept values from a predefined set of values like the programming language of the script can only be either PYTHON or JAVASCRIPT. The correct value of the dataType field of an attribute should be one of the STRING, NUMERIC, BOOLEAN, BINARY, CERTIFICATE, DATE and JSON. Similarly scriptType field can only have any one value out of the PERSON_AUTHENTICATION, INTROSPECTION, RESOURCE_OWNER_PASSWORD_CREDENTIALS, APPLICATION_SESSION, CACHE_REFRESH, UPDATE_USER, USER_REGISTRATION, CLIENT_REGISTRATION, ID_GENERATOR, UMA_RPT_POLICY, UMA_RPT_CLAIMS, UMA_CLAIMS_GATHERING, CONSENT_GATHERING, DYNAMIC_SCOPE, SPONTANEOUS_SCOPE, END_SESSION, POST_AUTHN, SCIM, CIBA_END_USER_NOTIFICATION, PERSISTENCE_EXTENSION and IDP. 

	Note: These fields are case sensitive and correct values will be in uppercase. There is no need to remember these values, jans-cli will display all the correct possible values if a user inputs a wrong value for any of these fields. 
1. A boolean value may take _true  or _false as value (note the underscore before true/ false). 
1. There is a special option to read value for a question from a file using _file tag. This option is the most suitable choice to input the large text (e.g., interception script source code or JSON file content). To use this option input _file /path/of/file e.g. _file /home/user/interceptionscript.py. 
1. jans-cli will display the Default value (if any)  of the input fields after the field name and before the colon symbol. 

	«Script level. Type: integer»

	level  [1]: 

	«boolean value indicating if script enabled. Type: boolean»

	enabled  [false]:
	To accept the default value just press enter key and to change it, input new value and press enter key.
1. Besides the displayed number of the choices within the menu, there are certain additional choices q, b and w. Where q stands for Quit, b for back to previous menu and w to write the displayed information to a file. Upon selecting the w choice file name will be prompted. 
1. There are certain questions that should be answered with y/n values in lowercase. For example, continue? or the questions related to user confirmation like  Add SimpleCustomProperty? or Add SimpleExtendedCustomProperty? or Add another SimpleExtendedCustomProperty?, etc. 
1. While performing adding or updating a configuration setting after getting answer to all the questions, jans-cli will display all the input values and ask for user’s confirmation to continue the selected operation with these values. 
1. If you select to delete any configuration setting, you will be asked for its inum and then prompted for confirmation of the deletion (only once) and then deletion will be performed. 
