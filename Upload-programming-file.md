## Upload firmware 

The CPLDs on the OVP-board can be configured by using ***ISE iMPACT*** and a [JTAG adapter](https://digilent.com/shop/xup-usb-jtag-programming-cable/).

1. To install the ***Xilinx Platform Cable USB-JTAG drivers*** follow the [instructions](https://wiki.archlinux.org/title/Xilinx_ISE_WebPACK#Xilinx_Platform_Cable_USB-JTAG_Drivers) in section 3.3.
2. Export file `libusb-driver.so`
```bash
export LD_PRELOAD=/path/to/your/file/usb-driver/libusb-driver.so 
```
3. Start ***iMPACT***