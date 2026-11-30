# GNS3 VM running in Vagrant

Often GNS3 is run as a VM on VMware along side a GNS3 client running on Windows. 
This configuration takes a while to set up and doesnt always work if hte VM is Virtual Box based.

In this example, we are building a complete GNS3 image in VirtualBox which avoids the need for a separate GNS3 client in windows

# Instructions

building the VM for the first time will take some time.

```
cd gns3-vm
vagrant up
```

Once the VM is up, do not attempt to log in from the VirtualBox GUI. (The mouse and keyboard are not working).
Instead use RDP as descried below.

The machine can be accessed from your laptop using the windows `Remote Desktop Connection` application on ip address `192.168.56.10`

![alt text](../docs/images/RemoteDesktop1.png "Figure RemoteDesktop1.png")

username: vagrant
password: vagrant

You will be presented with a desktop.

Right click on the desktop and open a terminal

Type gns3 to start the application, and leave the terminal open while it is running.

![alt text](../docs/images/gns3-a.png "Figure gns3-a.png")

The router images should be in /vagrant/router-images

These are not imported into git

You will need to obtain the images from the gns3 folder on your lab pc. 

In the VM take the .bin image and extract it using unzip

```
unzip -p your-router.bin > your-router.image

e.g.

unzip -p c7200-adventerprisek9-mz.153-3.XB12.bin > c7200-adventerprisek9-mz.153-3.XB12.image

```

There is a problem running GNS3 on Ubuntu 24.04 See https://gns3.com/community/featured/gns3-2-2-48-path-is-not-allowed

You need to restart gns3 as the vagrant user to allow access to the path



## Original Project
This project has been modified from the original project at \[gns3-vm](https://github.com/Venoox/gns3-vm)

For more details on upstream project see the [ORIGINAL_README.md](.ORIGINAL_README.md)

* updated from Ubuntu 18 to Ubuntu 24.04
* modified provisioning script to avoid problems asking users for unput
* added gnome-terminal

