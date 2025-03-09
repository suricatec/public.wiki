Welcome to Kalahari wiki,

Kalahari is a little standalone java framework

### Maven dependency
To use it, add this dependency on your pom.xml file.
```
<dependency>
  <groupId>net.suricatec.kalahari</groupId>
  <artifactId>kalahari-full</artifactId>
  <version>[the version to use]</version>
</dependency>
```
In your maven settings file, add the suricatec public repository on your repository list.
```
<repositories>
  [...]
  <repository>
    <id>suricatec</id>
    <url>https://maven.pkg.github.com/suricatec/public</url>
  </repository>
  [...]
</repositories>
```