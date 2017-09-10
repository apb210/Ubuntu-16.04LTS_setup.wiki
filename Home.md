Welcome to the Ubuntu-16.04LTS_setup wiki!

This Repository is meant to keep track of the installation instructions.

### Wifi Drivers

Please go to System Settings -> Software Settings -> Using Broadcom 802.11 Linux STA wireless driver source from bcmwl-kernel-source


### NVIDIA Graphics Drivers

This is the most confusing part. Since I am using GTX-960 Card I followed the steps below:

    sudo vim /etc/modprobe.d/blacklist.conf
    
    blacklist vga16fb
    blacklist nouveau
    blacklist rivafb
    blacklist nvidiafb
    blacklist rivatv
    blacklist lbm-nouveua
    options nouveau modeset=0
    alias nouveau off 
    alias lbm-nouveau off

Kill GUI:
    
    sudo service lightdm stop

Install the nvidia-361 drivers

    sudo apt-get install nvidia-361
    nvidia-xconfig

Start GUI again:
    
    sudo service lightdm start

Install CUDA drivers

    
     bash /home/Downloads/cuda_8.0.61_375.26_linux.run

Follow the instructions
     
    
 




