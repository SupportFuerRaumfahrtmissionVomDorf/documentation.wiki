# setting up the operating system for the build server

1. A little older Ubuntu related OS will be used for compatibility reasons. A Ubuntu 20.04.04 LTS is preferred. I installed the budgie version: https://cdimage.ubuntu.com/ubuntu-budgie/releases/20.04.4/release/ubuntu-budgie-20.04.4-desktop-amd64.iso

2. install the OS on a VM or dedicated computer 20GB Disk minimum, 2048GByte RAM minimum. CPUs: as much you can share (this will be a build environment RAM and CPUs can help to speed up things)

3. install the updates

4. remove unneeded software:
```
sudo apt-get remove --purge libreoffice*
sudo apt-get clean
sudo apt-get autoremove
```
5. Follow advises from here https://docs.legato.io/latest/confLeaf.html   (i named the workspace leafWorkspace instead myWorkspace)


