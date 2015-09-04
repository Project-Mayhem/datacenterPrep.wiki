# Purpose

Purpose of this write-up is to enumerate local disk partitioning scheme to best fit lightweight OS principally for Docker execution:



# Notes:

Find all of the physical disks on the system
`fdisk -l | grep sd*`

vgscan

lvscan

Display filesystem type for unknown partition
`file -s /dev/sd*`

