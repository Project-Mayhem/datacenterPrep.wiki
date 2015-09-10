# Notes on software package installation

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
rpm -iv http://files.vagrantup.com/packages/a40522f5fabccb9ddabad03d836e120ff5d14093/vagrant_1.3.5_x86_64.rpm

See http://barry.coffeesprout.com/virtualbox-vagrant-on-centos/ for more details 
