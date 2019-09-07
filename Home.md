# How to install this demo in a latest centos 7 guest, with latest rundeck, using Virtualbox provider, on a Linux Host

`cd ; mkdir vagrantVMs ; cd vagrantVMs`
`git clone https://github.com/rundeck/anvils-demo.git`
`cd anvils-demo`

Modify Vagrantfile:
vi Vagrantfile
config.vm.box_version = "201907.24.0"
config.vm.box = "bento/centos-7"

Modify the scripts install-rundeck.sh and add-projects.sh according to this:

Comment in "add-project.sh" line 3:
`#set -eu`
That prevents in Centos 7.3 the creation of the nodes in the "for" statement

And in file "install-rundeck.sh, line 170, correct the file to have:
`rd adhoc -p $PROJECT --follow --filter 'tags: anvils' -- whoami \&\& hostname`
instead of
`rd adhoc -p $PROJECT --follow --filter 'tags: anvils' -- whoami \&\& "echo -- \${node.description}"`

Also modify the file "install-rundeck.sh" to have:
`if ! grep "Grails application running" /var/log/rundeck/service.log`
line 144