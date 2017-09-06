yakbuild by RobertCNelson 

**BBB RS485 Example** 

This is a a tutorial on creating a BBB build on Ubuntu 17.04 for enabling RS485 Directional control drivers.  
This is enabling \KERNEL\drivers\tty\serial\omap-serial.c  
and using BB-UART4-RS485  
Some discussion  
[rs-485-for-beaglebone-a-quick-peek-at-the-omap-uart](https://blog.savoirfairelinux.com/en-ca/2013/rs-485-for-beaglebone-a-quick-peek-at-the-omap-uart/)  

Per the tutorials   

_Step 1: Clone repo_  

For a working copy I used the following directory  
`cd git\bb\yk4468`  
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

< > 8250/16550 and compatible serial support  #CONFIG_SERIAL_8250  remove  
[ ]   Support 8250_core.* kernel options (DEPRECATED)  
<> Support for OMAP internal UART (8250 based driver)  
[ ]   Support 8250_core.* kernel options (DEPRECATED)  
< > Devicetree based probing for 8250 ports  
(6)   Maximum number of 8250/16550 serial ports  
(6)   Number of 8250/16550 serial ports to register at runtime  
<*> OMAP serial port support  #CONFIG_OMAP_SERIAL which compiles omap_serial.c  
[*]   Console on OMAP serial port  #need this   


