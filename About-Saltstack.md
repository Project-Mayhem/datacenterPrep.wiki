https://www.youtube.com/watch?v=mXjLhFUruzA

## Configuration Management
 - Like Puppet / Chef / Ansible

## Remote Execution
 - Like Capistrano 

## Why SaltStack??
 - Written in Python (have pip and virtualenv)
 - Jinja2 templates 
 - YAML config
 - Very responsive
 - Backed by for-profit org

## Why not Salt?
 - young product, moving fast
 - Doesn't use SSH (duh, what's wrong with that.)  Uses 0MQ

## Vocabulary
Master - server that manages everything
Minion - connects to Master
State - declarative representation of system state
Grain - Static info about the minion - don't change regularly
Pillar - variables - things that may change between deployments


Master              Minion               Minion
 - pillars           - grains             - grains
 - states

top.sls - matches states or pillars to minions
highstate - subset of states that belong to a particular minion

## highstate
 - when highstate is invoked on a minion, 
1. the minion sends its grains to the master
2. the master combines minion grain info with pillars and states on the master
3. the master filters this info through the top file
4. highstate is achieved for the minion and commanded to the minion

## Installation
Use bootstrap.saltstack.org
`//Install master
%apt-get install salt-master`

`//Install Minion
%apt-get install salt-minion`

`//Add info on master location to minion
vi /etc/salt/minion  - add hostname for master here'

`//Give master auth key for minion
$salt-key -a <minion hostname>`

## first state
/srv/salt/nginx.sls
`nginx:
  - pkg.installed
`

## top file
/srv/salt/top.sls
`base:
  myserver:
    - nginx

## highstate
can push from master
`%salt 'myserver' state.highstate`

or, can pull from the minion
`%salt-call state.highstate`

or, run masterless
`salt-call state.highstate --local`

## More advanced states
pete:
  user.present:
    - shell: /bin/bash
    - home:  /home/pete
    - groups:
      - sudo
ssh_auth.present:
    - user: pete
    - source: salt://pete.pub   # this resource is in /srv/salt on the master
    - require:        # ssh auth requires user-state 'pete' explicitly before running
      - user: pete
git@github.com/project/mysite.git:  # checking out a project from Github
  git.latest:
    - rev: develop
    - target: /usr/local/src/mysite
    - require: 
      - pkg: git-core
cmd.run:              # run an arbitrary command
  - cwd: /usr/local/src/mysite
  - require: 
    - git: git@github.com/project/mysite.git
  
## Pillars
/srv/pillar/mysite.sls  # matches what is in top file
`mysite:
  - branch:develop`

/srv/pillar/top.sls
`base:
  'myserver':
    - mysite`  # server pillar applies to

### more advanced top.sls
/srv/pillar/top.sls
`base:
  '*':     # applies to all servers
   - default
  '*.hosts.com':     # globbing - applies to a set of servers
   - mysite
  'os:Ubuntu':       # apply to a server OS type
   - match: grain
   - pkgs.ubuntu

### apply pillar to modify our state:
git@github.com/project/mysite.git:  # checking out a project from Github
  git.latest:
    - rev: {{ pillar.mysite.branch }}  # given the pillar above, this value is 'develop'
    - target: /usr/local/src/mysite
    - require: 
      - pkg: git-core

## Other 
Salt-cloud
custom modules
scheduler
renderers - custom renders - instead of jinja and yaml, can write in python or other python dsl
returners - instead of returning to the console, can return to syslog, etc.
reactor   - lets you plug into events on the event bus, causing other things to happen or audit them.

## tips
output_mode: mixed  - not so nuts
update your salt code often
Test before deploy

