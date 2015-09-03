Find all of the physical disks on the system
`fdisk -l | grep sd*`

vgscan

lvscan

Display filesystem type for unknown partition
`file -s /dev/sd*`

Local install of an rpm on centos
Allows for dependency resolution along with installing the desired package.
`yum localinstall <filename>.rpm`