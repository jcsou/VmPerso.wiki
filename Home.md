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
#Be sure that Apache starts at boot:  systemctl enable httpd
* systemctl status httpd
* systemctl stop httpd

## security  http://dev.antoinesolutions.com/openssl
#init
mkdir /root/apacheCA/pki/CA
mkdir /root/apacheCA/pki/CA/certs
mkdir /root/apacheCA/pki/CA/crl
mkdir /root/apacheCA/pki/CA/newcerts
mkdir /root/apacheCA/pki/CA/private
touch index.txt
echo '01' > serial
echo '01' > crlnumber
cp /etc/pki/tls/openssl.cnf openssl.cnf

vi openssl.cnf =>
dir             = /root/apacheCA/pki/CA
certificate     = $dir/certs/ca.crt
private_key     = $dir/private/ca.key

chmod 0600 openssl.cnf

#Certificat Autority
cd /root/apacheCA/pki/CA
openssl req -config openssl.cnf -new -x509 -extensions v3_ca -keyout private/ca.key -out certs/ca.crt -days 3650

Enter PEM pass phrase: vps374203pempass
Country Name (2 letter code) [XX]:fr
State or Province Name (full name) []:sarthe
Locality Name (eg, city) [Default City]:mans
Organization Name (eg, company) [Default Company Ltd]:lacompanie
Organizational Unit Name (eg, section) []:72
Common Name (eg, your name or your server's hostname) []:vps374203
Email Address []:jcsouvignet@free.fr

chmod 0400 private/ca.key

#Certificate Request
openssl req -config openssl.cnf -new -nodes -keyout private/lacompanie.key -out lacompanie.csr -days 1000

Country Name (2 letter code) [XX]:fr
State or Province Name (full name) []:sarthe
Locality Name (eg, city) [Default City]:mans
Organization Name (eg, company) [Default Company Ltd]:lacompanie
Organizational Unit Name (eg, section) []:72
Common Name (eg, your name or your server's hostname) []:vps374203
Email Address []:jcsouvignet@free.fr
pwd: mypass72+

chown root:apache private/lacompanie.key
chmod 0440 private/lacompanie.key

#Sign a Certificate Request
openssl ca -config openssl.cnf -policy policy_anything -out certs/lacompanie.crt -infiles lacompanie.csr
Enter the ca.key password: $password
Sign the certificate: y
1 out of 1 certificate requests certified, commit: y

rm -f lacompanie.csr

#Certificate Revocation List
openssl ca -config openssl.cnf -gencrl -out crl/ca.crl
Enter pass phrase for /root/apacheCA/pki/CA/private/ca.key:

#Revoke Certificate
openssl ca -config openssl.cnf -revoke certs/$domain.crt
Enter pass phrase for ./private/ca.key: $password

#Verify Certificate
openssl x509 -subject -issuer -enddate -noout -in certs/lacompanie.crt
openssl x509 -in certs/lacompanie.crt -noout -text
-->Verify that the certificate is valid for server authentication
openssl verify -purpose sslserver -CAfile certs/ca.crt certs/lacompanie.crt


##Gestion SSL Apache
yum install mod_ssl

vi /etc/httpd/conf.d/ssl.conf
SSLCertificateFile /root/apacheCA/pki/CA/certs/ca.crt
SSLCertificateKeyFile /root/apacheCA/pki/CA/private/ca.key
root@rescue-pro:/mnt/sdb1#
