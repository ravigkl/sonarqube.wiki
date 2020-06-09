#Homework to make the SonarQube up and Running
## Check the following for the system in Linux
`sudo sysctl vm.max_map_count
sudo sysctl fs.file-max
ulimit -n
ulimit -u`

### and set it to the below
`sysctl -w vm.max_map_count=262144
sysctl -w fs.file-max=65536
ulimit -n 65536
ulimit -u 4096`


## Now SonarQube needs Java 11, 

so set it as follows for dual Java Run on the machine and edit the file from the sonarquebe home folder ./conf/wrapper.conf

\#wrapper.java.command=java
 wrapper.java.command=C:\Program Files\Java\jdk-11.0.7\bin\java
 
#Start the server, stop, status check

`SONARQUBE_HOME/bin/OS/start.sh start | stop | status | restart`

## Check the logs at 
SONARQUBE_HOME/logs folder

# Change the port, context and DB info
`
vi SONARQUBE_HOME/conf/sonar/properties
sonar.web.port=9010
sonar.web.context=/sonarqb
`

#Login into the SonarQube, 

the default login user/password is admin/admin

After login, you can change it and create another user for the management
You can integrate with AD of the organization

# Create New Project
Click on + sign left to the User Name [extreme right and top]

## Select Create New Project
Choose a Project Kay
Choose a display name for project

Note: Your project key is a unique identifier for your project. If you are using Maven, make sure the key matches the "groupId:artifactId" format.

## Analyze your project
We initialized your project on SonarQube, now it's up to you to launch analyses!

## Next Create Token for code analysis and authentication
Give the token name and click on Generate button
Provide a token
containers: 2b06869dffe46a71dcd7415992acdc6f690c
The token is used to identify you when an analysis is performed. If it has been compromised, you can revoke it at any point of time in your user account.

Then Click on Continue button

### Run Analysis on your project
What is your project's main language

JavaC# or VB.NETOther (JS, TS, Go, Python, PHP, ...)

# Maven Build
`
mvn sonar:sonar \
  -Dsonar.projectKey=cbs \
  -Dsonar.host.url=http://104.211.245.140:9010/sonarqb \
  -Dsonar.login=2b06869dffe46a71dcd7415992acdc6f690c
 ` 

# Gradle Build
`  Execute the Scanner for Gradle from your computer
  Running an analysis with Gradle is straighforward. You just need to declare the org.sonarqube plugin in your build.gradle file:

  plugins {
    id "org.sonarqube" version "2.7"
  }
  and run the following command:

  ./gradlew sonarqube \
    -Dsonar.projectKey=cbs \
    -Dsonar.host.url=http://104.211.245.140:9010/sonarqb \
    -Dsonar.login=2b06869dffe46a71dcd7415992acdc6f690c
`
	
# C# and VB.Net

Download and unzip the Scanner for MSBuild
And add the executable's directory to the %PATH% environment variable

Download from https://sonarcloud.io/documentation/analysis/scan/sonarscanner-for-msbuild/

Execute the Scanner for MSBuild from your computer
Running a SonarQube analysis is straighforward. You just need to execute the following commands at the root of your solution.
`
SonarScanner.MSBuild.exe begin /k:"cbs" /d:sonar.host.url="http://104.211.245.141:9010/sonarqb" /d:sonar.login="2b06869dffe46a71dcd7415992acdc6f690c"
MsBuild.exe /t:Rebuild
SonarScanner.MSBuild.exe end /d:sonar.login="2b06869dffe46a71dcd7415992acdc6f690c"
`

# For Other programming languages
Download the Scanner wrt target OS
Linux - http://redirect.sonarsource.com/doc/install-configure-scanner.html
Download and unzip the Scanner for Linux
And add the bin directory to the PATH environment variable

## Execute the Scanner from your computer
Running a SonarQube analysis is straighforward. You just need to execute the following commands in your project's folder.
`
sonar-scanner \
  -Dsonar.projectKey=cbs \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://104.211.245.140:9010/sonarqb \
  -Dsonar.login=2b06869dffe46a71dcd7415992acdc6f690c
`
  
# Windows - http://redirect.sonarsource.com/doc/install-configure-scanner.html
Download and unzip the Scanner for Windows
And add the bin directory to the %PATH% environment variable

Execute the Scanner from your computer
Running a SonarQube analysis is straighforward. You just need to execute the following commands in your project's folder.

`
sonar-scanner \
  -Dsonar.projectKey=cbs \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://104.211.245.140:9010/sonarqb \
  -Dsonar.login=2b06869dffe46a71dcd7415992acdc6f690c
`

# MacOS - http://redirect.sonarsource.com/doc/install-configure-scanner.html

Download and unzip the Scanner for macOS
And add the bin directory to the PATH environment variable

Execute the Scanner from your computer
Running a SonarQube analysis is straighforward. You just need to execute the following commands in your project's folder.
`
sonar-scanner \
  -Dsonar.projectKey=cbs \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://104.211.245.140:9010/sonarqb \
  -Dsonar.login=2b06869dffe46a71dcd7415992acdc6f690c
`
