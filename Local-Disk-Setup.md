# Purpose

Purpose of this write-up is to enumerate local disk partitioning scheme to best fit lightweight OS principally for Docker execution:

## Swap
Swap is temporary out-of-memory process state storage when the system is under heavy load.  We need to make sure swap is appropriately sized for the amount of physical memory our servers have.

### Servers and Swap
We are not suspending the server like a laptop, so swap does not need to be bigger than physical ram.
Swap size can be guess work - It's hard to know the workload demand on memory and the more memory you need, the less swap space.

Systems with 16GB to 64GB of ram require a minimum of 8GB of swap space
Systems with 64GB to 256GB of ram require a minimum of 16GB of swap space
Systems with 256GB to 768GB of ram require a minimum of 32GB of swap space

### Monitoring swap
`cat /proc/swaps`
`swapon -s`
`free -m`
`top`

http://www.cyberciti.biz/tips/linux-swap-space.html

# Notes:

Find all of the physical disks on the system
`fdisk -l | grep sd*`

vgscan

lvscan

Display filesystem type for unknown partition
`file -s /dev/sd*`

