#### Method 1
>  
**Creating a default php-template:**

When Jenkins is set up, we normally start by creating a project, sometimes called a job. A project is typically one PHP project you got. Within a project, you will have several builds. You can configure Jenkins to analyze (build) your code at certain moments. This can be scheduled intervals or on pull requests from contributors, for example. So a project contains several builds over time, each being a separate analysis of your code. Thanks to the plugins we installed, you will be able to see the results of those builds in nice graphs. Within these graphs you can quickly spot if a certain build increased or decreased the quality of your project. We can also see where we need to improve our code according to all of our tools.


Always use the config.xml for all the php based projects. 
We can download the latest config.xml file from below link.
- `https://raw.github.com/sebastianbergmann/php-jenkins-template/master/config.xml`

We can follow the below procedure to install the default config.xml file in
Jenkins.

**Install Manually:**

```cd $JENKINS_HOME/jobs
mkdir php-template
cd php-template
wget https://raw.github.com/sebastianbergmann/php-jenkins-template/master/config.xml
cd ..
chown -R jenkins:jenkins php-template/```



**Install using Jenkins Cli:**

```curl -L https://raw.githubusercontent.com/sebastianbergmann/php-jenkins-template/master/config.xml | \
     java -jar jenkins-cli.jar -s http://localhost:8080 create-job php-template```

        
**After Installation:**

Goto Manage Jenkins and then click on Reload Configuration from Disk
Jenkins will now reload its configuration. When done, you should see the 
php-template project on the main overview page.

Based on the above instruction, now the default php-template job is created
in Jenkins.

Now for each PHP projects, we can use the existing php-template for new jobs
in jenkins.


**Create a New Job:**

Login to the Jenkins Server(http://localhost:8080/) using the 
required username and password.

After Login , we can see the "New Item" in the left side Menu. Click it. 

Enter an item name :  Name of the projects.
Scroll down and see "if you want to create a new item from other existing, 
you can use this option:"

Now we can type "php-template" and then click ok.


#### Method 2
>  
**Creating a default Jenkinsfile using Pipeline script:**

Please check the below projects and look for "Jenkinsfile"

**Example 1**

- Project: https://Habeeb.Mohamed@git.tusisobar.com/jenkins/jenkinsci.git
- Branch: configfiles

In the above project "configfiles" branch, look for "php-project-root" directory, this directory have quick start files and folders for 
php projects using jenkins. 

**Example 2**
- Project: https://Habeeb.Mohamed@git.tusisobar.com/jenkins/jenkins-php-test.git 
- Branch: dev

We are prefer to use the **Method 2 - Jenkinsfile using Pipeline script**

**Important Notes:**

All the plugins are working using the php-template method 1. 

Below mentioned plugins are not Compatible with PIPELINE Groovy Scripts method 2:
- `jdepend`
- `crap4j`
- `Plot`
- `Violations`
- `Warnings`
