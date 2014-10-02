# Realm

Used shared database for clustering.

## Realm Cache

Use Infinispan realm cache for clustering. Only recommended modes are local or invalidation.

Enable in `keycloak-server.json` with:

    "realmCache": {
      "provider": "infinispan"
    }


# User

Used shared database for clustering.

## User cache

Not support in clustering yet. Disable user cache with:


# User Sessions

Use Infinispan user sessions for clustering. Enable with:

    "userSessions": {
      "provider" : "infinispan"
    }


# Configure Infinispan

Infinispan can be configured in `keycloak-server.json` or `standalone*.xml`.

## Configure in keycloak-server.json

Non-clustered (default values, so not required):

    "connectionsInfinispan": {
        "default": {
            "caches": {
                "sessions": {
                    "cacheMode": "local"
                },
                "realms": {
                    "cacheMode": "local"
                }
            }
        }
    }

Clustered:

    "connectionsInfinispan": {
        "default": {
            "transport": true,
            "caches": {
                "sessions": {
                    "cacheMode": "distributed",
                    "async": false,
                    "segments": 60,
                    "owners": 2,
                },
                "realms": {
                    "cacheMode": "invalidation"
                }
            }
        }
    }

In distributed cache mode segments configure number of shards, and owners configure how many nodes each shard is replicated to. Sessions cache can also be used in `replicated` mode.

## Configure in standalone.xml

`keycloak-server.json`:

    "userSessions": {
      "provider" : "infinispan",
      "infinispan" : {
        "cacheContainer" : "java:jboss/infinispan/Keycloak"
      }
    }

`standalone.xml`:

Non-clustered:

    <subsystem xmlns="urn:jboss:domain:infinispan:2.0">
      <cache-container name="keycloak" jndi-name="infinispan/Keycloak" start="EAGER">
        <local-cache name="sessions"/>
        <local-cache name="realms"/>
      </cache-container>
      ...
    </subsystem>

Clustered:

    <subsystem xmlns="urn:jboss:domain:infinispan:2.0">
      <cache-container name="keycloak" jndi-name="infinispan/Keycloak" start="EAGER">
        <transport lock-timeout="60000"/>
        <distributed-cache name="sessions" mode="SYNC" owners="2" segments="60"/>
        <invalidation-cache name="realms" mode="SYNC"/>
      </cache-container>
      ...
    </subsystem>

# Log config

* `org.keycloak.connections.infinispan` - Infinispan container (debug)
* `org.keycloak.models.cache.InfinispanRealmCache` - adding/removing entries to realm cache (trace)

# Encrypt JGroups

`keytool -genseckey -alias myKey -keypass changeit -storepass changeit  -keyalg Blowfish -keysize 56 -keystore defaultStore.keystore -storetype  JCEKS`

[JGroups manual](http://www.jgroups.org/manual/index.html#Security)

        <subsystem xmlns="urn:jboss:domain:jgroups:2.0" default-stack="udp">
            <stack name="udp">
                <transport type="UDP" socket-binding="jgroups-udp"/>
                <protocol type="PING"/>
                <protocol type="MERGE3"/>
                <protocol type="FD_SOCK" socket-binding="jgroups-udp-fd"/>
                <protocol type="FD_ALL"/>
                <protocol type="VERIFY_SUSPECT"/>
                <protocol type="pbcast.NAKACK2"/>
                <protocol type="UNICAST3"/>
                <protocol type="pbcast.STABLE"/>
                <protocol type="pbcast.GMS"/>
                <protocol type="ENCRYPT">
                    <property name="key_store_name">
                        ${jboss.server.config.dir}/defaultStore.keystore
                    </property>
                    <property name="store_password">
                        changeit
                    </property>
                    <property name="alias">
                        myKey
                    </property>
                </protocol>
                <protocol type="UFC"/>
                <protocol type="MFC"/>
                <protocol type="FRAG2"/>
                <protocol type="RSVP"/>
            </stack>
            <stack name="tcp">
                <transport type="TCP" socket-binding="jgroups-tcp"/>
                <protocol type="MPING" socket-binding="jgroups-mping"/>
                <protocol type="MERGE2"/>
                <protocol type="FD_SOCK" socket-binding="jgroups-tcp-fd"/>
                <protocol type="FD"/>
                <protocol type="VERIFY_SUSPECT"/>
                <protocol type="pbcast.NAKACK2"/>
                <protocol type="UNICAST3"/>
                <protocol type="pbcast.STABLE"/>
                <protocol type="pbcast.GMS"/>
                <protocol type="ENCRYPT">
                    <property name="key_store_name">
                        ${jboss.server.config.dir}/defaultStore.keystore
                    </property>
                    <property name="store_password">
                        changeit
                    </property>
                    <property name="alias">
                        myKey
                    </property>
                </protocol>
                <protocol type="MFC"/>
                <protocol type="FRAG2"/>
                <protocol type="RSVP"/>
            </stack>
        </subsystem>