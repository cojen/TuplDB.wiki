https://github.com/cojen/Tupl/pull/44

This prepares Tupl for publishing in the nexus maven repository.

Note, that you should have a valid gpg key for signing your artifacts (of course you also need to install gpg2 on the computer you're going to use to release artifacts). After installing a key your ``~/.gnupg`` directory may look as follows:

```
$ ls ~/.gnupg/
gpg.conf	pubring.gpg	secring.gpg	trustdb.gpg
```

> On Windows: C:\Users\\&lt;username&gt;\AppData\Roaming\gnupg

Also you need to modify your ``~/.m2/settings.xml`` a bit. This is important as it tells release plugin that you're going to release this to ``ossrh`` repository (note, that ossrh is also referenced in ``pom.xml``).

This is how it can look like (I'm copying mine with asterisks instead of passwords):

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
  http://maven.apache.org/xsd/settings-1.0.0.xsd">

  <!--
      See http://central.sonatype.org/pages/apache-maven.html and 
      http://maven.apache.org/guides/mini/guide-encryption.html and
      https://maven.apache.org/settings.html
  -->

  <servers>
    <server>
      <id>ossrh</id>
      <username>YOUR_USERNAME</username>
      <password>*</password>
    </server>
  </servers>

  <profiles>
    <profile>
      <id>ossrh</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.executable>gpg2</gpg.executable>
        <gpg.passphrase>*</gpg.passphrase>
      </properties>
    </profile>
  </profiles>
</settings>
```

You don't need to have gpg2 installed for any non-release work. The signing step (as well as attaching sources and generating javadoc) is performed only when 'release' profile is activated.

Feel free to ask if you have any questions related to maven.