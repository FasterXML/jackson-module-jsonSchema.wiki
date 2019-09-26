# Jackson Module: JSON Schema (generator)

## License

Project is licensed under Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0.txt)

## Documentation

### Javadocs for 2.x:

* [2.10](http://fasterxml.github.io/jackson-module-jsonSchema/javadoc/2.10/)
* [2.9](http://fasterxml.github.io/jackson-module-jsonSchema/javadoc/2.9/)
* [2.8](http://fasterxml.github.io/jackson-module-jsonSchema/javadoc/2.8/)
* 2.7 (Not published; build from source)
* [[2.6 | http://fasterxml.github.io/jackson-module-jsonSchema/javadoc/2.6/]]
* [[2.5 | http://FasterXML.github.io/jackson-module-jsonSchema/javadoc/2.5/]]
* [[2.4 | http://FasterXML.github.io/jackson-module-jsonSchema/javadoc/2.4.0/]]
* [[2.3 | http://FasterXML.github.io/jackson-module-jsonSchema/javadoc/2.3.0/]]
* [[2.2 | http://FasterXML.github.io/jackson-module-jsonSchema/javadoc/2.2.0/]]
* [[2.1 | http://FasterXML.github.io/jackson-module-jsonSchema/javadoc/2.1.0/]]

## Download

### Stable versions for 2.x

_Note: See the [Maven Repo](http://mvnrepository.com/artifact/com.fasterxml.jackson.module/jackson-module-jsonSchema) for a complete list of available versions._

* [2.10.0](http://central.maven.org/maven2/com/fasterxml/jackson/module/jackson-module-jsonSchema/2.10.0/jackson-module-jsonSchema-2.10.0.jar) (26-Sep-2019)
* [2.9.10](http://central.maven.org/maven2/com/fasterxml/jackson/module/jackson-module-jsonSchema/2.9.10/jackson-module-jsonSchema-2.9.10.jar) (September 2019)
* [2.8.9](http://central.maven.org/maven2/com/fasterxml/jackson/module/jackson-module-jsonSchema/2.8.9/jackson-module-jsonSchema-2.8.9.jar) (12-Jun-2017)
* [[2.7.4 | http://central.maven.org/maven2/com/fasterxml/jackson/module/jackson-module-jsonSchema/2.7.4/jackson-module-jsonSchema-2.7.4.jar ]] (29-Apr-2016)

### Build Script Dependency

_Note: Older documents may indicate the wrong artifact location of <strike>`com.fasterxml.jackson.databind`</strike>. It is now under `com.fasterxml.jackson.module`._

#### Releases

> **Maven:**

    <dependency>
        <groupId>com.fasterxml.jackson.module</groupId>
        <artifactId>jackson-module-jsonSchema</artifactId>
        <version>2.7.4</version>
    </dependency>

> **Gradle:**

    compile group: 'com.fasterxml.jackson.module', name: 'jackson-module-jsonSchema', version: '2.9.10'

#### Snapshots

_Note: Snapshots are pushed to the Sonatype Maven Snapshot repository._

> **Maven:**

    <snapshotRepository>
        <id>sonatype-nexus-snapshots</id>
        <name>Sonatype Nexus Snapshots</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots</url>
    </snapshotRepository>
    
    <dependency>
        <groupId>com.fasterxml.jackson.module</groupId>
        <artifactId>jackson-module-jsonSchema</artifactId>
        <version>2.7.4-SNAPSHOT</version>
    </dependency>

> **Gradle:**

    repositories {
        maven { url 'https://oss.sonatype.org/content/repositories/snapshots' }
    }
    
    compile group: 'com.fasterxml.jackson.module', name: 'jackson-module-jsonSchema', version: '2.10.0-SNAPSHOT'

