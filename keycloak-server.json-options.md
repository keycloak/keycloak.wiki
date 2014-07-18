## connectionsJpa / default

### Configure database connection

Datasource (default)

* dataSource - specifies the name of the datasource to use
* jta - specifies whether or not the datasource is jta enabled or not

JDBC connection (testing)

* url - JDBC connection url to use to connect to the database
* driver - JDBC driver to use to connect to the database
* user - JDBC connection user name
* password - JDBC connection password

Persistence unit

* unitName - specify the name of a custom persistence unit name. If this is enabled all other options are ignored and it's required to create a custom persistence.xml with all configuration

### Common options

* databaseSchema - if specified the database schema is automatically verified or updated. Valid options are validate, update, create or create-drop
* showSql - enable writing SQL statements to the console (alternatively set log category org.hibernate.SQL to DEBUG)
* formatSql - enable pretty print of SQL statements to log or console