In the testbench `ftop144_arc24_tb.vhd` created, the case of an OVP event can be simulated and the individual operations in the logic can be traced.
The necessary steps and settings for the two possible simulations are described here:
* **Behavioral Simulation**: The logical operations are simulated after synthesis.
* **Post-Fit Simulation**: The logical operations are simulated after fitting, which also includes signal propagation times.

### Behavioral Simulation
**1. Select Simulation and "Behavioral" in the drop-down menu**

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/d49d48d8-3fbe-46f1-a6f8-c92a8ea62468" width="450" height="470">

**2. Right-click on "Simulate Behavioral Model" -> Process Properties**

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/70863262-2ee0-4686-969c-8339cd6ed57a" width="650" height="500">

**3. Run "Simulate Behavioral Model" and ISim Gui should open**

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/996c82fa-04d8-4b80-9232-b31448494537" width="700" height="450">


### Post-Fit Simulation
**1. Select Simulation and "Post-Fit" in the drop-down menu**

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/7cc18ce6-4ef4-45b6-9cab-867667c09666" width="450" height="470">

**2. Right-click on "Simulate Post-Fit Model" -> Process Properties**

**Important**: The "Waveform Database Filename" has to be set (`ftop144_prod_F_tb_isim_fit.wdb`)

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/f1114146-fb6e-4b88-a172-0467cb62f6a4" width="750" height="450">

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/ea3365d8-48c0-4d19-a02a-ddbdef91bd1d" width="750" height="450">

**3. Run "Simulate Post-Fit Model" and ISim Gui should open**

<img src="https://github.com/SiLab-Bonn/PXD-OVP/assets/18530892/6d05bc40-584a-4698-8972-2597ed21ceb8" width="700" height="450">