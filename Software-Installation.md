# Notes on software package installation
## Adding Yum Repos to Centos
http://www.rackspace.com/knowledge_center/article/install-epel-and-additional-repositories-on-centos-and-red-hat

### Install EPEL Repo (Extra Packages for Enterprise Linux)
`sudo yum install epel-release`

### Import the REPO key if needed
Repo keys are found under /etc/pki/rpm-gpg.  You can add a new key if needed using the following command:
`sudo rpm --import <KEY>`
Repos usually require gpgckecking and so will fail an install if its respective key has not been imported.


## Local use of YUM

Local install of an rpm on centos
Allows for dependency resolution along with installing the desired package.
`yum localinstall <filename>.rpm`

## For Development
### Install virtualbox and stand-alone ansible
`yum install -y virtualbox ansible`

### Install Vagrant
Download the latest build from http://downloads.vagrantup.com

%sudo yum localinstall <vagrant>.rpm

or
rpm -iv http://files.vagrantup.com/packages/a40522f5fabccb9ddabad03d836e120ff5d14093/vagrant_1.7.4_x86_64.rpm

See http://barry.coffeesprout.com/virtualbox-vagrant-on-centos/ for more details 
