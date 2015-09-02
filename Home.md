Welcome to the bridge-base wiki!

To import this into maven projects, insert the following snippets into your pom.xml.

    <repositories>
        <repository>
            <id>org-sagebridge-repo-maven-releases</id>
            <name>org-sagebridge-repo-maven-releases</name>
            <url>https://repo-maven.sagebridge.org/</url>
        </repository>
    </repositories>

        <dependency>
            <groupId>org.sagebionetworks</groupId>
            <artifactId>bridge-base</artifactId>
            <version>0.1.201508282331</version>
        </dependency>

Repositories should go directly under project. Dependency should go under dependencies along with your other dependencies.