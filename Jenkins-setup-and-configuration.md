#### 1. Manage Jenkins
##### 1.1 Global Tool Configuration
Note: paths could be different on different installations.
- Set the JDK path to:
 - `/usr/lib/jvm/java-1.8.0-openjdk-amd64`
- Set the ant path to:
 - `/usr/share/ant`
- Set git path to:
 - `git`
- Set Gradle path to:
 - `/opt/gradle/` [Refer to Gradle installation](https://git.tusisobar.com/isobar/jenkinsci/wikis/gradle-installation)
- Set Maven path to:
 - `/opt/maven/` [Refer to Maven installation](https://git.tusisobar.com/isobar/jenkinsci/wikis/maven-installation)
- Set Docker path to:
 - `/etc/docker/`
- Set Nodejs path to:
 - `/usr/share/nodejs`

##### 1.2 Configure System
Env variable for jenkins in manage jenkins -> configure System -> global properties.
- name
 - `PATH`
- value
 - `$PATH:vendor/bin:/home/jenkinsci/.config/composer/vendor/bin`