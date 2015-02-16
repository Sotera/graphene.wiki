# Commonly overriden properties for system integrators
--------------------
This is a list of properties which can be overridden in CATALINA_HOME/conf/catalina.properties
You can also override these as JVM arguments if you are not using Tomcat, using the -D notation.
There are other options available, but changing them is usually not necessary.

## Memory options
* Xmx=8g 
* Xms=2g

## General options
* graphene.application-name = Graphene
* graphene.application-contact = Sotera Defense Solutions, DFA

## Menu options
* graphene.enable-experimental = false
* graphene.enable-misc = false
* graphene.settings-misc = true
* graphene.admin-misc = true

## Security options
* security.loginurl = /graphene/pub/login
* security.unauthorizedurl = /graphene/infrastructure/pagedenied
* security.successurl = /graphene/index
* security.redirecttosavedurl = true
* graphene.enable-federated-login = false
* tapestry.hmac-passphrase = ad4c17c4ec6da4afe3aad15660abaf8e
* graphene.enable-auto-login = false;
* graphene.auto-login-name = "daniel"
* graphene.require-authentication = true

## Generic Search options:
* graphene.default-max-search-results =200

## Generic graph generation options
* graphene.enable-graph-query-path = false
* graphene.enable-free-text-extraction = false
* graphene.default-graph-traversal-degree = 2
* graphene.default-max-graph-nodes = 1000
* graphene.default-max-graph-edges-per-node = 100

## Userspace options
* graphene.enable-workspaces = true
* graphene.enable-delete-users = true

* graphene.enable-delete-workspaces = true
* graphene.enable-delete-user-workspaces = true

* graphene.enable-delete-groups = true
* graphene.enable-delete-user-groups = true

* graphene.enable-delete-roles =false
* graphene.enable-delete-user-roles = true

* graphene.enable-delete-logs = false
* graphene.enable-delete-datasources = false

* graphene.default-admin-account = admin
* graphene.default-admin-password = adminPassword
* graphene.default-admin-email admin@yourcompany.com


## ElasticSearch options
### ElasticSearch general options
* graphene.es-server = http://myelasticsearchserver:9200/
* graphene.es-search-index = mysearchIndex
* graphene.es-enable-discovery=false
* graphene.es-enable-multithreaded=false
* graphene.es-read-delay-ms = 1000
* graphene.es-default-timeout = 30s

### ElasticSearch userspace 
#### (note that elastic search index names MUST be lower case!!!!)
* graphene.es-user-index = grapheneuser
* graphene.es-group-index = graphenegroup
* graphene.es-usergroup-index = grapheneusergroup
* graphene.es-role-index = graphenerole
* graphene.es-userrole-index = grapheneuserrole
* graphene.es-workspace-index = grapheneworkspace
* graphene.es-userworkspace-index = grapheneuserworkspace
* graphene.es-persisted-graph-index = graphenepersistedgraphs
* graphene.es-persisted-graph-type = csgraph

### ElasticSearch Logging settings 
* graphene.es-logging-index = graphenelogging
* graphene.es-logging-search-type = search
* graphene.es-logging-graph-query-type = graphquery
* graphene.es-logging-report-view-type = reportview
* graphene.es-logging-export-type = export
* graphene.es-logging-user-login-type = userlogin



## NLP options
* mitie.enabled = false
* mitie.basic-auth = username:password
* mitie.base-url=http://mitieserver/mitie




## Report/Document view options
* graphene.enable-tag-clouds = false
	
## If using a memory database
* graphene.memorydb-maxIndexRecords = 0
* graphene.memorydb-useMemDB = false
* graphene.cache-file-location = data/EntityRefCache.data
	
## If using a SQL database
* graphene.midtier-database-url = jdbc\:mysql\://10.1.1.10/example
* graphene.midtier-database-username = sa
* graphene.midtier-database-password = password
* graphene.midtier2-database-url = jdbc\:mysql\://10.1.1.11/example
* graphene.midtier2-database-username = sa
* graphene.midtier2-database-password = password
	