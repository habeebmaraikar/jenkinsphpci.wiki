Within Jenkins, Goto Manage Jenkins and then to Manage Plugins. Click the tab named available. Here you will see a complete list of all available plugins. With the filter at the top right corner, you can quickly search for every plugin. Make sure you install the complete list of the plugins mentioned below by checking the checkboxes.

**Install Jenkins Plugins in web frontend:**
- `checkstyle`
- `cloverphp`
- `crap4j`
- `dry`
- `htmlpublisher`
- `jdepend`
- `plot`
- `pmd`
- `violations`
- `xunit`

or Install Jenkins Plugins using Jenkins CLI:

```
wget http://localhost:8080/jnlpJars/jenkins-cli.jar

java -jar jenkins-cli.jar -s http://localhost:8080 install-plugin checkstyle cloverphp crap4j dry htmlpublisher jdepend plot pmd violations warnings xunit

java -jar jenkins-cli.jar -s http://localhost:8080 safe-restart
```

**Install other plugins in jenkins**
- `Sidebar Link`	
- `Description Setter Plugin`
