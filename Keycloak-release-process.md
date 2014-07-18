* [Keycloak-release-manual-testing](https://github.com/keycloak/keycloak/wiki/Keycloak-release-manual-testing)

* Get from github
```
$ git@github.com:keycloak/keycloak.git
```

* Build everything to make sure its kosher.
```
$ cd keycloak
$ mvn install
```

* Build javadoc and jaxrs-doc
```
$ mvn javadoc:javadoc
# This is for jaxrs-docs
$ cd services
$ mvn package
# back to root keycloak dir
$ cd ..
```

* Upload to Nexus (from project root)
```
$ mvn -Pdistribution deploy
```

* Login to Nexus and release the maven repository uploads in the staging area.

* Upload src and distro zips to sf.net/projects/keycloak

* Upload documentation to docs.jboss.org
```
$ sftp keycloak@filemgmt.jboss.org
> cd docs_htdocs/keycloak/docs
> mkdir 1.0.0.Final (or whatever version)
> quit

$ unzip distribution/examples-docs-zip/target/keycloak-examples-docs-dist.zip
$ cd docs
$ rsync -rv --protocol=28 * keycloak@filemgmt.jboss.org:/docs_htdocs/keycloak/docs/1.0.0.Final
```

* tag release
```
$ git tag -a -m "1.0.0.Final" 1.0.0.Final
$ git push --tags
```

* Update Magnolia site to link keycloak docs and announcements.
* Write a blog and email about release including links to download, migration guide, docs, and blurb about what's new

* Update Bower (instructions TBD)
* Update OpenShift Cartridge (instructions TBD)
* Update Docker image (instructions TBD)
* Run all integration tests against tag (instructions TBD)
* Wait for sync to maven central (instructions TBD)