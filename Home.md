yakbuild by RobertCNelson 

**BBB RS485 Example** 

This is a a tutorial on creating a BBB build on Ubuntu 17.04 for enabling RS485 Directional control drivers.  
This is enabling \KERNEL\drivers\tty\serial\omap-serial.c  
and using BB-UART4-RS485  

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

