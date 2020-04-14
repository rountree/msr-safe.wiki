![Virtualbox at startup](file:///home/rountree/Pictures/virtualbox01.png)
### vm creation
* Assuming bridged network.
* v0 has ip 192.168.1.112
* Rebooting after install without shutdown will hang.  Just shutdown and then reboot.

### vboxmanage commands
vboxmanage startvm v0 --type=headless

### Ubuntu 18.04.4 Server
````
# Package selection per https://wiki.ubuntu.com/Kernel/BuildYourOwnKernel
# Beyond the build-dep, required packages are:
# libncurses-dev flex bison openssl libssl-dev dkms libelf-dev libudev-dev libpci-dev libiberty-dev autoconf
# For 18.04.4, only libtinfo-dev libncurses5-dev are needed.
sudo -s
mv /etc/apt/sources.list /etc/apt/sources.list.orig
sed -e "s/^# deb-src/deb-src/" /etc/apt/sources.list.orig | sed -e "s/^# deb/deb/" > /etc/apt/sources.list
apt-get --assume-yes update
apt-get --assume-yes upgrade
apt-get --assume-yes build-dep linux linux-image-$(uname -r)
exit

# The git repo does not have a copy of scripts/ubuntu-retpoline-extract-one, 
# so we have to pull one out of the headers.
# Hat tip to https://askubuntu.com/questions/1085411/unable-to-follow-kernel-buildyourownkernel
ln -s /usr/src/linux-headers-4.15.0-96/scripts/ubuntu-retpoline-extract-one ubuntu-bionic/scripts/


# Repository list at https://kernel.ubuntu.com/git-repos/ubuntu/ 
# UBUNTU_CODENAME found in /etc/os-release
export UBUNTU=ubuntu-`grep UBUNTU_CODENAME /etc/os-release | cut -d '=' -f 2

# e.g., uname -r gives "4.15.0-96-generic" but the git tag needs to be Ubuntu-4.15.0-96
export KERNELVERSION=`uname -r | cut -d "-" -f 1-2 
export KERNELTAG=`git tag -l | grep $KERNELVERSION`

git clone git://kernel.ubuntu.com/ubuntu/${UBUNTU}.git

cd ${UBUNTU}
git checkout $KERNELTAG
make oldconfig
make modules_prepare

cd ..

git clone https://github.com/LLNL/msr-safe.git

cd msr-safe
make 

````