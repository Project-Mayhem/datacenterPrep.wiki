# User Permissions
## Give User SUDO Permissions
https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/2/html/Getting_Started_Guide/ch02s03.html
(https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/2/html/Getting_Started_Guide/ch02s03.html)

# Display
## X11 Forwarding
On target host: 
`vi /etc/ssh/sshd_config; X11Forwarding yes`
`export DISPLAY=<your IP>:0.0`
On your host:
* You must be running an X server (by default for centos, mac, etc.)

`ssh -X <username>@<target>`

# Git Setup
https://help.github.com/articles/setting-your-username-in-git/

# Git Branching
https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches