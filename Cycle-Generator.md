The Cycle Generator initializes the whole algorithm, executes sub-algorithms, and stores the resulting optimized driving cycle.
This will be the only function you must call upon since all other sub-algorithms are executed automatically.

An optimization can be started by calling the function `Cycle_Generator(vehicle, cyclename, Parameters, savingFolder, cycle)`, where the input Parameters need to be declared as following:
* _vehicle_ - String: Define a generic name for your test, e.g. the name of the Stack or vehicle you want to have an AST for.
* _cycleName_ - String: Define the name of your unoptimized cycle file (filetype: .csv). This file should follow the scheme of the example file with a time step of 0.1s: 

![image](https://github.com/user-attachments/assets/6df26ad4-0861-4d28-b0d6-99353a55a859)

* _Parameters_ - 1x1struct: Optional input for declaring threshold values at which certain load current points will be seen as degradation-inducing. If no input is given, example parameters will be used. If changed, name the parameters file according to the following scheme: Parameters_ _vehicle_.mat
* _savingFolder_ - path: Optional saving folder if results should be stored in an extra sub-folder in the 'Results' folder
* _cycle_ - String: Optional input to define the cycle (e.g. 'Example, 'WLTC' or 'NEDC') for storing the results in an extra sub-folder in the 'Results' folder

With all parameters set up correctly, the Cycle_Generator will execute the RH,HL,OCV and VC sub algorithms and output the optimized AST.


