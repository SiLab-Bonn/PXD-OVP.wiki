## Upload firmware 

The CPLDs on the OVP-board can be configured by using ***ISE iMPACT*** and a [JTAG adapter](https://digilent.com/shop/xup-usb-jtag-programming-cable/).

1. Install [ISE 14.7 Lab Tools ](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/archive-ise.html) + ```fxload``` and ```libusb-dev```
```bash
sudo apt-get install fxload libusb-dev
```

2. To install the ***Xilinx Platform Cable USB-JTAG drivers*** follow the [instructions](https://wiki.archlinux.org/title/Xilinx_ISE_WebPACK#Xilinx_Platform_Cable_USB-JTAG_Drivers) in section 3.3.
3. Export file `libusb-driver.so`
```bash
export LD_PRELOAD=/path/to/your/file/usb-driver/libusb-driver.so 
```
4. Start ***iMPACT***
```bash
source /mnt/Data/Data/Xilinx/14.7/ISE_DS/settings64.sh
impact
```

5. Double-click on "Boundary Scan" and then right click and "Initialize Chain"

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/afd26ba8-8848-4445-a183-851a4b2d78ab" width="650" height="479">


6. Both CPLDs should show up

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/4f959217-eead-440c-9798-e75f0ca2c035" width="650" height="479">

7. Right click on the first CPLD (main) and press "Assign New Configuration File...". Select the `ftop144_prod_f.jed` file. 

8. Right click on the second CPLD (auxiliary) and press "Assign New Configuration File...". Select the `ftop144_aux_f.jed` file.

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/c1d4cc6c-a6c0-4d91-921d-8f72ca7a1ebf" width="650" height="479">

9. Right click on first CPLD (main) and press "Program". In the "Device Programming Properties" window, "Verify" and "Design-Specific Erase Before Programming" have to be selected.
Repeat the same for the second CPLD (auxiliary).

10. Done!



