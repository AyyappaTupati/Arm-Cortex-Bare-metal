# Arm-Cortex-Bare-metal
This Repo is for how to write a bare-metel programming for arm processor.

To read the commands which are used to execute the .c files of the specific arm target machine follow the below PDF as requred.
https://gcc.gnu.org/onlinedocs/gcc.pdf

To install the ARM GNU (GCC) tool chain go to this web site and dounload platform specific binary and install it.
https://developer.arm.com/downloads/-/gnu-rm
For linux based systems use the below command to install the package.
$ sudo apt update
$ sudo apt install gcc-arm-none-eabi binutils-arm-none-eabi gdb-multiarch

After succesfull installation use the below command to chack the proper instalation

$ arm-none-eabi-gcc
arm-none-eabi-gcc: fatal error: no input files
compilation terminated.


To check the varsion use the below command and it will show like this.
$ arm-none-eabi-gcc --version
arm-none-eabi-gcc (15:10.3-2021.07-4) 10.3.1 20210621 (release)
Copyright (C) 2020 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
