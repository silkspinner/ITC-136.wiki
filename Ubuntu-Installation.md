# Ubuntu Installation on Hyper-V VM

This section describes how to install Ubuntu version of Linux on a Microsoft Hyper-V based virtual machine.

Down Load [Ubuntu 16 lts](releases.ubuntu.com)
Choose the 64 bit PC (AMD64) desktop image for our installation
Run Hyper-V console


## STEP 1 - Choose the name and location for the virtual machine

![Hyper-V configuration screen 1](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/hyperv-vm-1.PNG)

Check the box to "Store the virtual machine in a different location" and navigate to the directory
where you want the VM to be created. In this example we are choosing the documents folder
for the current user.  

## STEP 2 - Choose the generation for the virtual machine

![Hyper-V configuration screen 1](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/hyperv-vm-2.PNG)

For the purposes of our class we will choose Generation 1 for greater compatibility. In general, if you know it can support the OS you intend for your VM, Generation 2 is prefered as it supports more features. Additional information [here](https://technet.microsoft.com/windows-server-docs/compute/hyper-v/plan/should-i-create-a-generation-1-or-2-virtual-machine-in-hyper-v)

## STEP 3 - Assign the amount of memory to allocate

![Hyper-V configuration screen 1](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/hyperv-vm-3.PNG)

Determine the amount of memory that will be assigned to this VM, in our case 4096mb.  Also disable the Dynamic Memory feature as we won't need to have the memory allocation managed by Hyper-V.  Detailed discussion about Dynamic Memory [here](https://technet.microsoft.com/en-us/library/ff817651(v=ws.10).aspx)    

## STEP 4 - Select Networking Configuration

![Hyper-V configuration screen 1](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/hyperv-vm-4.PNG)

Select the type of network connection for this VM, we are using **Ext (Internet Connection)**  

## STEP 5 - Create the virtual hard disk for this VM

![Hyper-V configuration screen 1](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/hyperv-vm-5.PNG)

Leave the default option _Create a virtual hard disk_ selected. The default values for name and location can remain, but lower the size value to 20GB which should be plenty for our purposes.  

## STEP 6 - Choose the OS image to be used to create the VM

![Hyper-V configuration screen 1](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/hyperv-vm-6.PNG)

Click the second radio button to choose the _Install from a bootable CD/DVD-ROM_ option. The select the _Image file(.iso)_ option and navigate to the Ubuntu 16 lts iso file previously downloaded.


## STEP 7 - Review the new Virtual Machine configuration

![Hyper-V configuration screen 1](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/hyperv-vm-7.PNG)

Carefully review the configuration details for the new Virtual Machine, then press Finish to create the VM.


***

# Ubuntu Lili Installation on a Thumb drive with persistence

This section describes how to install a bootable Ubuntu OS with data persistence on a USB thumb drive _**(10mb minimum size)**_.  

Download the Lili installer software, _**Linux Live USB Creator**_, from [here](http://www.linuxliveusb.com/en/download)

Launch the Lili software and it will bring up the installer configuration screen.

![Lili installer configuration screen](https://github.com/silkspinner/ITC-136/blob/master/ubuntu-install/lili.PNG)

**STEP 1** - Choose the USB key on  which Linux is to be installed.

**STEP 2** - Choose the source for the Linux image. Select the ISO/IMG/ZIP option and navigate to the Ubuntu 16 lts image downloaded previously.

**STEP 3** - Use the slider to assign the maximum persistence space of 4090mb by sliding all the way to the right.

**STEP 4** - Review options, the default settings are usually fine. Choose the format option to wipe USB drive before installing.

**STEP 5** - Click the lighting bolt when ready to begin the Linux install.

The installation will take a few minutes to complete.  When finished the USB stick is now ready to boot into a fresh Ubuntu OS.

Detailed documentation for Lili is available [here](http://www.linuxliveusb.com/en/help/guide)

