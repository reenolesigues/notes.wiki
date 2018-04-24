
1. sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
2. sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
	OR
	Manual download https://jenkins-ci.org/redhat/jenkins-ci.org.key
	then rpm --import jenkins-ci.org.key
3. sudo yum install jenkins
4. sudo service jenkins start/stop/restart
5. Initial jenkins password (/var/lib/jenkins/secrets/initialAdminPassword)
	9083952392e1405e963abb70763d561f
6. Standard Installation

7. Download java jre for the cacerts (tar)
	http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
8. Download maven (tar)
	https://maven.apache.org/download.cgi
9. Move java and maven folders to /var/lib/jenkins (jenkins home)
10. Change owner to 'jenkins' for java and maven folders
11. Set JAVA_HOME (/var/lib/jenkins.jdk1.8-0) - java dir (Optional)
12. Set MAVEN_HOME (/var/lib/jenkins/apache-maven-3.5.0)- mvn dir (Optional)

13. Add to jenkins config new keystore
	JENKINS_HTTPS_KEYSTORE="/var/lib/jenkins/jdk1.8.0_144/jre/lib/security/cacerts"
	JENKINS_HTTPS_KEYSTORE_PASSWORD="changeit"
14. Manage Jenkins
	Install Maven, Gitlab M2(mvn release) dependencies
15. Manage Jenkins
	Add to Global mvn opts : -Djavax.net.ssl.trustStore=/var/lib/jenkins/jdk1.8.0_144/jre/lib/security/cacerts -Djavax.net.ssl.trustStorePassword=changeit
	Git Plugin
	JDK
		JAVA_HOME:/var/lib/jenkins/jdk1.8.0_144
	Maven
		MAVEN_HOME:/var/lib/jenkins/apache-maven-3.5.0
16. sudo chown -R jenkins: /var/lib/jenkins/ /var/log/jenkins/ /var/cache/jenkins/  [Optional - only if you will be changing the user instead of 'jenkins']



	
Notes :
Jenkin Configurations : /etc/sysconfig/jenkins
SU to jenkins : sudo su -s /bin/bash jenkins (not recommended)

Jenkins default home : /var/lib/jenkins/
Jenkins default logs : /var/log/jenkins/
====================================================================================


For adding git to known_hosts
git ls-remote -h git@ph-vx58.office.homecredit.ph:hcph-webservices/dawani-eureka.git

keytool -import -alias "jenkins_key" -keystore "/home/reeno.lesigues/.keystore/HCKeyStore.jks" -file ~/Documents/Certificates/jenkins-ci.org.key

#Import certificate to cacerts
keytool -import -alias "spring" -keystore "/home/reeno.lesigues/Documents/Applications/jdk1.8.0_144/jre/lib/security/cacerts" -file /home/reeno.lesigues/Documents/Certificates/root.cer
============================================