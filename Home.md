Welcome to the jenkinsphpci wiki!

Initial server setup and its dependencies

#### 1. Server Info
- Ubuntu 16.04 64bit Headless
- Linode Account
  
#### 2. Server Setup

##### 2.1 Basic and required libs/apps installation
- `apt install ant python-software-properties wget unzip` 

#### Introduction:

**JENKINS SITE:**

https://jenkins.io/index.html

**Jenkins for PHP:**

http://jenkins-php.org/

https://modess.io/jenkins-php/


**Read Below articles:**

Continuous Integration with PHP-CI
* https://www.sitepoint.com/continuous-integration-php-ci/
* https://github.com/Block8/PHPCI/wiki


PHP Quality Assurance with Jenkins: - check this at first
* https://www.sitepoint.com/series/php-quality-assurance-with-jenkins/  

Installing and Securing Jenkins:
* https://www.sitepoint.com/installing-securing-jenkins/

Preparing and Building a PHP Project in Jenkins:
* https://www.sitepoint.com/preparing-building-php-project-jenkins/

PHP Quality Assurance Tools:
* https://www.sitepoint.com/8-must-have-php-quality-assurance-tools/

#### Pipelines Groovy Scripts:

Jenkins with pipeline groovy script for PHP Projects:
* https://www.sitepoint.com/re-introducing-jenkins-automated-testing-with-pipelines/

Here is a list of compatible plugins in Pipeline that have been updated:
* https://github.com/jenkinsci/pipeline-plugin/blob/master/COMPATIBILITY.md

And here is the documentation about how the plugins need to be updated to support Pipelines:
* https://github.com/jenkinsci/pipeline-plugin/blob/master/DEVGUIDE.md

Jenkins PipleLine Examples
* https://github.com/kitconcept/jenkins-pipeline-examples

PIPELINE SYNTAX:
* https://jenkins.io/doc/book/pipeline/syntax/


**Required PHP Tools**

* PHPUnit
* PHP_CodeSniffer
* PHPLOC
* PHP_Depend
* PHPMD
* PHPCPD
* phpDox
* PHPmetrics

**Needed Requirements:**
- `Initial server setup and its dependencies`
- `Install Jenkins`
- `Installing PHP, Composer and PHP tools`
- `Install Apache ANT, JAVA JDK, GIT.`
- `Install Jenkins Plugins for PHP`

**Two methods to automate the PHP Projects**
- `Create a default php-template using config.xml file`
- `Create a Pipeline groovy script using Jenkinsfile `