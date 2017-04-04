root@rescue-pro:/mnt/sdb1# cat ./root/scriptinstall.sh

# install JVM
* sudo yum install java
> Answer y

# install wget
* yum install wget
> Answer y

# install jenkins
* wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
* rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
* yum install jenkins
> Answer y

* firewall-cmd --zone=public --add-port=8080/tcp --permanent
* firewall-cmd --reload

## jenkins management
* echo service jenkins start/stop/restart
* echo chkconfig jenkins on

## access jenkins
http://host:8080/
* mot de passe dans : /var/lib/jenkins/secrets/initialAdminPassword

echo connecter a IHM jenkins et setuppé installation.

## Apache Server
* yum -y install httpd
* systemctl start httpd
### Be sure that Apache starts at boot:  systemctl enable httpd
* systemctl status httpd
* systemctl stop httpd
