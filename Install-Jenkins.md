
Jenkins Downloads for different OS:
* https://jenkins.io/download/

**For windows:**

we are using Jenkins 2.46.2
We can download the msi file to install jenkins in our local system
Installation folder will be - C:\Program Files (x86)\Jenkins. This folder will be the JenkinsHome

**For Linux:**

You can install Jenkins on any popular operating system. we are going to install Jenkins on Ubuntu Server. If you are using a different operating system, you can check https://jenkins.io/download/ for the installation instructions per operating system. 

To install Jenkins on Ubuntu the easiest way would be by running this command.

- `sudo apt-get install jenkins`

However, you are now installing Jenkins which is located in Ubuntu’s repository. Jenkins itself suggests to install directly from the Jenkins repositories. First, we add the key to our system for the repository.

- `wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -`

Now we run the following command to add Jenkins to the sources.list file.

- `deb http://pkg.jenkins-ci.org/debian binary/` 

Now we are ready to install Jenkins.

- `sudo apt-get update
sudo apt-get install jenkins`

When finished, Jenkins is successfully installed on your server.

You can now reach Jenkins through your browser by adding port 8080 to the end of the URL. So imagine our server is named http://localhost you can reach Jenkins on http://localhost:8080