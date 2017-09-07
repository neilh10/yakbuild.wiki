yakbuild by RobertCNelson 

**BBB RS485 Example** 

**BBB RS485 Example** 

This is a a tutorial on creating a BBB build on Ubuntu 17.04 for enabling RS485 Directional control drivers, including downloading compiler and code. The tutorial covers downloading the built image  via tftp to a BBB for testing. (This tutorial doesn't cover building an SDcard image)
 
This is enabling \KERNEL\drivers\tty\serial\omap-serial.c  
and using BB-UART4-RS485  
Some discussion  
[rs-485-for-beaglebone-a-quick-peek-at-the-omap-uart](https://blog.savoirfairelinux.com/en-ca/2013/rs-485-for-beaglebone-a-quick-peek-at-the-omap-uart/)  

Per the tutorials   

_Step 1: Clone repo_  

For a working copy I used the following directory  
`cd git\bb\yk4453`  
`git clone https://github.com/RobertCNelson/yakbuild`  
`cd ./yakbuild/`  

_Step 2: create recipe.sh_

`cp recipe.sh.sample recipe.sh`

_Step 3: edit recipe.sh_

Step 3a: Enable toolchain:

#toolchain="gcc_linaro_eabi_4_8" 
`#toolchain="gcc_linaro_eabi_4_9`  
#toolchain="gcc_linaro_eabi_5"  
#toolchain="gcc_linaro_eabi_6"  
#toolchain="gcc_linaro_eabi_7"  


Step 3b: Enable choosen kernel_tag (uname -r)

`kernel_tag="4.4.68-ti-r108"`

_Step 4: build_

./build_kernel.sh

Step 5
On first pass it clones the source tree locally and then shows Kconfig screen.
With " Linux/arm 4.4.68 Kernel Configuration"

This is modified to enable the RS485 driver as follows
From main screen step to 

Device_Drivers-> Character devices -> Serial drivers  

< > 8250/16550 and compatible serial support  #turnoff CONFIG_SERIAL_8250    
 ..  
<\*> OMAP serial port support  #CONFIG_OMAP_SERIAL which compiles omap_serial.c  
[\*]   Console on OMAP serial port  #need this   
(image here)  

Save and Exit  
Then builds the system - which took about 40minutes for me.

When completed 
cd deploy
extract am335x-boneblack.dtb from 4.4.54-ti-r93-dtbs.tar.gz  (I did it through the gui)

At some point setup the tftpd once on Ubuntu machine   
[Setup_TFTP_Server](http://wiki.beyondlogic.org/index.php?title=Setup_TFTP_Server)  
A TFTP (Trivial File Transfer Protocol) server can be used to test kernel images on your embedded target and speed up development.

To install a TFTP server on ubuntu, run:  

`sudo apt-get install tftpd`  
Then, create a file in /etc/xinetd.d/ called tftp and add the following :  
  
`# description: The tftp server serves files using the trivial file transfer`  
`#       protocol.  The tftp protocol is often used to boot diskless`  
`#       workstations, download configuration files to network-aware printers,`  
`#       and to start the installation process for some operating systems.`  
`service tftp`  
`{`  
        `socket_type             = dgram`  
        `protocol                = udp`  
        `wait                    = yes`  
        `user                    = root`  
        `server                  = /usr/sbin/in.tftpd`  
        `server_args             = -s /home/neilh77/export_tftpd`  
`#       disable                 = yes`  
        `per_source              = 11`  
        `cps                     = 100 2`  
`}`  
And to apply the changes, execute:  
  
`sudo service xinetd restart`  

Then provided linkages to expected (eg in the following ykXXX would be yk4454)  
`$ ln -s /home/neilh77/git/bb/ykXXX/arch/arm/boot/uImage  /home/neilh77/export_tftpd/uImage-BBB  `
`$ ln -s /home/neilh77/git/bb/ykXXXX/arch/arm/boot/dts/am335x-boneblack.dtb   /home/neilh77/export_tftpd/am335x-boneblack.dtb  `

Now remote login to BBB, check what ip its using on the local network
`$ ifconfig`  
and reboot - when it comes up with the Boot prompt hit space

then execute the following
=> setenv serverip 10.0.0.21  
=> setenv ipaddr 10.0.0.136  

=> setenv bootargs console=ttyO0,115200n8 root=/dev/mmcblk1p1 ro rootfstype=ext4 rootwait

When the build has finished
=> tftpboot 0x80F80000 am335x-boneblack.dtb  
=>tftpboot 0x80007FC0 zImage-BBB  
=> bootz 0x80007FC0 - 0x80F80000  

Hey presto ---- should now boot out of ram ---  
When complete login  
`debian@beaglebone:/$ uname -a   #for version`  
cat /sys/devices/platform/bone_capemgr/slots  
 0: PF----  -1  
 1: PF----  -1  
 2: PF----  -1  
 3: PF----  -1  

`debian@beaglebone:/$ sudo sh -c "echo 'BB-UART4-RS485' > /sys/devices/platform/bone_capemgr/slots"`

`debian@beaglebone:/$ cat /sys/devices/platform/bone_capemgr/slots  `
 `0: PF----  -1  `  
 `1: PF----  -1  `  
 `2: PF----  -1  `  
 `3: PF----  -1  `  
 `4: P-O-L-   0 Override Board Name,00A0,Override Manuf,BB-UART4-RS485  `  

`debian@beaglebone:/$ ls /dev/ttyO*`  
`/dev/ttyO0  /dev/ttyO4`  
`debian@beaglebone:/$`  

The device /dev/ttyO4  can be used in code and the specified hard coded line in BB-YART-RS485-00A0.dtbo is driven.  

Putting a salea logic anlayler on the pins P9.13 P9.11 & DE=P9.27 I can see it working.   
(image here)  




