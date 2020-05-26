In order to use the GitHub Packages Maven repository, you will need:

## ~/.m2/settings.xml
``` 
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
        http://maven.apache.org/xsd/settings-1.0.0.xsd">
        <servers>
                <server>
                        <id>github</id>
                        <username>MY_GITHUB_USER_NAME</username>
                        <password>MY_GITHUB_ACCESS_TOKEN</password>
                </server>
        </servers>
</settings>
```
See [Creating a personal access token for the command line](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line) for how to obtain a Github access token.
If you are basing your work code checked out from Github, this should work as-is.
If you're developing a new module in a different repository, you will have to add the following to your pom.xml (or, alternatively to your settings.xml, though the pom is preferred):

```
 <repositories>
          <repository>
                  <id>github</id>
                  <name>Github NordicWayInterchange Apache Maven Packages</name>
                  <url>https://maven.pkg.github.com/NordicWayInterchange/interchange</url>
          </repository>
  </repositories>
```