# Realm

Use JPA or Mongo and disable realm cache. Support for cache invalidation will be added soon.

# User

Use JPA or Mongo and disable user cache. Support for cache invalidation will be added soon.

# Infinispan User Session Provider

## Configure in keycloak-server.json

### Local mode

    "userSessions": {
      "provider" : "infinispan"
    }

### Replicated mode

    "userSessions": {
      "provider" : "infinispan",
      "infinispan" : {
        "cacheMode" : "replicated",
        "async": false
      }
    }

### Distributed mode

    "userSessions": {
      "provider" : "infinispan",
      "infinispan" : {
        "cacheMode" : "distributed",
        "async" : false,
        "segments" : 60,
        "owners" : 2
      }
    }

## Configure in standalone*.xml

`keycloak-server.json`:

    "userSessions": {
      "provider" : "infinispan",
      "infinispan" : {
        "cacheContainer" : "java:jboss/infinispan/Keycloak"
      }
    }

`standalone.xml`:

### Local mode

    <subsystem xmlns="urn:jboss:domain:infinispan:2.0">
      <cache-container name="keycloak" jndi-name="infinispan/Keycloak" start="EAGER">
        <local-cache name="sessions"/>
      </cache-container>
      ...
    </subsystem>

### Replicated mode

    <subsystem xmlns="urn:jboss:domain:infinispan:2.0">
      <cache-container name="keycloak" jndi-name="infinispan/Keycloak" start="EAGER">
        <transport lock-timeout="60000"/>
        <replicated-cache name="sessions"/>
      </cache-container>
      ...
    </subsystem>

### Distributed mode

    <subsystem xmlns="urn:jboss:domain:infinispan:2.0">
      <cache-container name="keycloak" jndi-name="infinispan/Keycloak" start="EAGER">
        <transport lock-timeout="60000"/>
        <distributed-cache name="sessions" mode="SYNC" owners="1" segments="100"/>
      </cache-container>
      ...
    </subsystem>

# Log config

* `org.keycloak.connections.infinispan` - Infinispan container (debug)
* `org.keycloak.models.cache.InfinispanRealmCache` - adding/removing entries to realm cache (trace)