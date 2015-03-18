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

# connectionsFile

### default

* directory (string) - Directory for JSON file persistence
* fileName (string)  - File name for JSON file persistence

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


# connectionsJpaUpdater

### liquibase

No config


# connectionsMongo

### default
    
* host (string) - mongodb hostname
* port (int) - mongodb port
* db (string) - mongodb db-name
* cleanOnStartup (boolean) - clear database on startup (used for testing/dev, default false)
* user (string) - mongodb username
* password (string) - mongodb password        

# email

### freemarker

No config


# eventsListener

### jboss-logging

No config


# email

* include-events (string) - comma-separated list of event names to include
* exclude-events (string) - comma-separated list of event names to exclude


# eventsStore

### jpa

* include-events (string) - comma-separated list of event names to include
* exclude-events (string) - comma-separated list of event names to exclude

### mongo
* include-events (string) - comma-separated list of event names to include
* exclude-events (string) - comma-separated list of event names to exclude


# export

### dir

No config

### singleFile

No config

### zip

No config


# import

### dir

No config

### singleFile

No config

### zip

No config


# login

### freemarker

No config


# picketlink-idm

### ldap

No config


# realm

### jpa

No config

### mongo

No config


# realmCache

### mem

No config

### none

No config


# theme

* cacheThemes (boolean) - enable/disable caching of themes
* cacheTemplates (boolean) - enable/disable caching of FreeMarker templates
* default (string) - default theme if none specified for realm (default 'keycloak')
* staticMaxAge (int) - cache max-age for static resources (default -1)
* welcomeTheme (string) - theme for welcome pages

### default

No config

### extending

No config

### folder

* dir (string) - path to directory with themes


# timer

### basic

No config


# user

### jpa

No config

### mongo

No config


# userCache

### mem

* maxSize (int) - maximum users to cache

### none

No config


# userFederation

### ldap

No config


# scheduled

* interval (long) - default interval in seconds for running scheduled tasks (default 60)