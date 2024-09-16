The Cycle Generator is the main function to start the AST algorithm in order to optimize the test duration of a given load profile. It initializes the whole algorithm, executes sub-algorithms, and stores the resulting optimized driving cycle.
This will be the only function you must call upon since all other sub-algorithms are executed automatically.
We provided an example dataset and default parameters that can execute the code and show its function to the user.
An optimization can be started by calling the function `function Cycle_Generator(vehicle, cycleName)`, where the input Parameters need to be declared as following:
* Input _vehicle_: Define analyzed vehicle or stack. This variable identifies the Parameters and Polcurve files. Default for example cycle optimization: 'Example'.
* Input _cycleName_: Define the name of the cycle file in the "Cycle_Data" subfolder (file type: .csv). Default for example cycle optimization: 'ChosenCycleTable_Example'.

You can run the algorithm for your data. To do this, you need to provide an excel sheet (filetype .csv) containing your operating conditions, following the scheme from the example file:

![image](https://github.com/user-attachments/assets/6df26ad4-0861-4d28-b0d6-99353a55a859)

Define the input _cycleName_ as the name of your Excel sheet and store it in the Cycle_Data subfolder. The variable Calculated_Lambda_Min is defined as _Equation (2.10)_ in the paper and needs to be estimated or assumed constant to neglect the sub-algorithm. You must also provide a parameters file to define a **constant** time step, threshold values and active area. Try copying the Parameters_Example.mat file in the Input_Parameters folder, adjust individual sub-algorithm parameters and name it to the following scheme, matching your variable _vehicle_: Parameters_vehicle.mat and storing it in the input_parameters/parameters subfolder.
* `RH_Cycling` - Defines threshold value and coefficients for the polynomial fit.
* `HL` - Defines threshold value and Lookuptables.
* `OCV` - Defines threshold value and constants for the calculation of the FER.
* `VC` - Defines threshold value, constants and LPL,UPL time steps and tolerance.
* `Fuel Cell` - Defines the active area and stochiometry of the cell.
* `PCF` - Defines constants and values necessary for the point connector function
* `Additional_Points` - Define your time step \

You also need to provide your individual polcurve file as exemplified in the polcurve_example and name it to the following scheme, matching your variable _vehicle_: Polcurve_vehicle.mat and store it in the input_parameters/polcurve subfolder.

With all parameters set up correctly, the Cycle_Generator will execute the RH,HL,OCV and VC sub algorithms and output the optimized AST as a .csv in the Results subfolder.


