Tested with CentOS 6.2, Vagrant 1.0.2, VirtualBox 4.1.14 on Ubuntu 10.04 (s031).

I did locally on my laptop as you need the VirtualBox GUI and then copied the final centos62-32.box file up to s031.

1. Download and install VirtualBox
2. Download the CentOS 6.2 LiveCD
3. Make a new VM in VirtualBox:
4. Call it "vagrant-centos62-32"
5. Set OS to Linux and version to Red Hat
6. Go into the new VM's settings and disable audio and usb
7. Boot the VM and install CentOS 6.2 on it
   * Set the root password to "vagrant":
   * For the non-root desktop user give username "vagrant" and password "vagrant"
   * Set the hostname to "vagrant-centos62

1. Boot the VM into the CentOS, login to desktop as vagrant user, open terminal, su, install and enable openss
`
root@vagrant-centos62$ yum install openssh-server
root@vagrant-centos62$ service sshd start
root@vagrant-centos62$ chkconfig sshd on
root@vagrant-centos62$ netstat -tulpn | grep :22
`


`