# Overview

`keycloak-server.json` contains server-wide configuration options for providers. The overall format is:

    {
      'spi-name':
        'provider': 'default-provider',
        'default-provider': {
          'config-option': 'value'
        }
    }

The `provider` attribute is optional and specifies the default provider to use if there is more than one provider available for an SPI. 

Each SPI has it's own section, with an optional section for each provider of each SPI. The options available for a specific provider is up to the provider itself and as these are pluggable there's no fixed schema available. The sections below lists the available SPI and our built-in providers (including their config options).
  
# account

### freemarker

No config

# connectionsJpa

### default

* unitName (string) - jpa unit-name
* dataSource (string)  - jpa data-source
* jta (boolean) - specify if data-source is jta enabled
* url (string) - jdbc url
* driver (string) - jdbc driver
* user (string) - jdbc username
* password (string) - jdbc password
* driverDialect (string) - set Hibernate dialect (not generally required)
* databaseSchema (string) - auto-update schema (update, validate, create-drop, drop)
* showSql (boolean) - show sql output for debug
* formatSql (boolean) - format sql output for debug

There are 3 ways to configure the database. Recommended way is to use a datasource (dataSource, jta). If datasources are not available in the environment you're using you can specify JDBC connection options directly (url, driver, user, password). Finally you can also use your own persistence.xml (unitName), in this case all other options are ignored.

# connectionsMongo

### default
    
* host (string) - mongodb hostname
* port (int) - mongodb port
* db (string) - mongodb db-name
* cleanOnStartup (boolean) - clear database on startup (used for testing/dev, default false)
* user (string) - mongodb username
* password (string) - mongodb password        