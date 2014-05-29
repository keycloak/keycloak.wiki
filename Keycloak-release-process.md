1. Get from github
```
$ git@github.com:keycloak/keycloak.git
```

2. Build everything to make sure its kosher.
```
$ cd keycloak
$ mvn install
```

3. Build javadoc and jaxrs-doc
```
$ mvn javadoc:javadoc
# This is for jaxrs-docs
$ cd services
$ mvn package
# back to root keycloak dir
$ cd ..
```

4. Upload to Nexus (from project root)
```
$ mvn -Pdistribution deploy
```

5. Login to Nexus and release the maven repository uploads in the staging area.

6. Upload src and distro zips to sf.net/projects/keycloak

7. Upload documentation to docs.jboss.org
```
$ sftp keycloak@filemgmt.jboss.org
> cd docs_htdocs/keycloak/docs
> mkdir 1.0.0.Final (or whatever version)
> quit

$ unzip distribution/examples-docs-zip/target/keycloak-examples-docs-dist.zip
$ cd docs
$ rsync -rv --protocol=28 * keycloak@filemgmt.jboss.org:/docs_htdocs/keycloak/docs/1.0.0.Final
```

8. tag release
```
$ git tag -a -m "1.0.0.Final" 1.0.0.Final
$ git push --tags
```

9. Update Magnolia site to link keycloak docs and announcements.
10. Write a blog and email about release including links to download, migration guide, docs, and blurb about what's new