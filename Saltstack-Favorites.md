http://thomason.io/automating-application-deployments-across-clouds-with-salt-and-docker/
# Minion management
## Listing minion inventory
`salt-key -L`

## Accepting a new minion
`salt-key -a <host pattern>` or
`salt-key -A` to accept all minions

## Delete a minion
`salt-key -d <host pattern>`

# Status of minions
## Check minion
Run a cmd from the status Salt module to get some feedback from a minion
`sudo salt '*' status.procs`
## Get services running on minions
`sudo salt '*' service.get_all`

# Remote Execution Commands
## Add User
Ok, ok, go get an LDAP or something.  
`%salt '*' cmd.run 'useradd <username> -G <secondary group>'`

## Change Password
Of course, we are sending the password across the wire - this is bad in the sense we can detect it in the process table when the command executes, but it is encrypted during transport via 0MQ.
`%salt '*' cmd.run 'echo "newPass\nnewpass" | passwd <username>'`

# Salt States
## Apply a Salt State
`salt '*' state.apply <sls file name without the .sls>`

