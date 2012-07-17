## As Maven dependency
> The sync with maven central is not active now, so this setup won't work. Issue is linked here: [Issue 2](https://github.com/l0rdn1kk0n/wicket-bootstrap/issues/2)

Just add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>de.agilecoders.wicket</groupId>
    <artifactId>bootstrap</artifactId>
    <version>0.4.1</version>
</dependency>
```

### Stay up2date

To use always the latest stable version, you can use the [versions-maven-plugin](http://mojo.codehaus.org/versions-maven-plugin/). Just add the plugin to your build section inside your pom.

```xml
<build>
    <plugins>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>versions-maven-plugin</artifactId>
                <version>1.3.1</version>
                <inherited>true</inherited>
            </plugin>
    </plugins>
</build>
```

Now you are able to use the following (shortened) list of mvn goals:
* `versions:display-dependency-updates` scans a project's dependencies and produces a report of those dependencies which have newer versions available.
* `versions:display-plugin-updates` scans a project's plugins and produces a report of those plugins which have newer versions available.
* `versions:display-property-updates` scans a projectand produces a report of those properties which are used to control artifact versions and which properies have newer versions available.
* [more](http://mojo.codehaus.org/versions-maven-plugin/)

## As a library

Download and add the latest bootstrap-?.?.?.jar to your library path. You can use the github rss feed to stay up2date.