The Cycle Generator is the main function to start the AST algorithm in order to optimize the test duration of a given load profile. It initializes the whole algorithm, executes sub-algorithms, and stores the resulting optimized driving cycle.
This will be the only function you must call upon since all other sub-algorithms are executed automatically.
We provided an example dataset and default parameters that can execute the code and show its function to the user.
An optimization can be started by calling the function `function Cycle_Generator(vehicle, cycleName)`, where the input Parameters need to be declared as following:
* Input _vehicle_: Define analyzed vehicle or stack. Default for example cycle optimization: 'Example'.
* Input _cycleName_: Define the name of the cycle file in the "Cycle_Data" subfolder (file type: .csv). Default for example cycle optimization: 'ChosenCycleTable_Example'.

To run the algorithm for your data, provide an excel sheet (filetype .csv) containing your operating conditions, following this scheme:

![image](https://github.com/user-attachments/assets/6df26ad4-0861-4d28-b0d6-99353a55a859)

You can also adjust the algorithms parameters such as time step, threshold values or active area by copying the Parameters_Example.mat file in the Input_Parameters folder, adjusting the parameters and naming it to the following scheme: Parameters_vehicle_.mat 

With all parameters set up correctly, the Cycle_Generator will execute the RH,HL,OCV and VC sub algorithms and output the optimized AST as a .csv in the Results subfolder.


