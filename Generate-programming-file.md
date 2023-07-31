This section provides the instructions to implement the design.
The settings of the project should be saved in the project files `OVP_new.xise` and `OVP_aux_new.xise`. If this is not the case, you must first set the design properties. These are the same for both CPLDs.

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/84895451-f7c0-450f-9cdc-c98f1eabad41" width="650" height="479">

## Main CPLD (Xilinx_main)
The CPLD with the control logic requires the file `ftop144_arc24.vhd` and the pin assignment file `ftop144_prod_f.ucf`.

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/40fbeb47-972f-4533-bee9-4b7cce9ea72a" width="450" height="470">

First, the synthesis options have to be adjusted (***right click on "Synthesize - XST" -> "Process Properties"***).

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/e891f28f-e5e9-437c-be7c-b8194706726e" width="650" height="479">

Second, the settings for the fitting have to be adjusted (***right click on "Fit" -> "Process Properties"***).

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/15704699-01c7-4607-9a9d-62f9109f0388" width="650" height="479">

The process should now be started by double-clicking on "Generate Programming File".
Finally, a `.jed` file is created which is used to configure the CPLD.

## Auxiliary CPLD (Xilinx_aux)
Several files are required for the auxiliary CPLD in order to use it as an I2C slave. 
The original project can be found in the [link](https://opencores.org/projects/i2cslave).

The settings for the fitting have to be adjusted (***right click on "Fit" -> "Process Properties"***).

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/ac0d16ca-776f-4b12-ac9f-cce9343e3461" width="650" height="479">

**Important: Default Powerup Value of Registers has to be set to High**

The process should now be started by double-clicking on "Generate Programming File".
Finally, a `.jed` file is created which is used to configure the CPLD.