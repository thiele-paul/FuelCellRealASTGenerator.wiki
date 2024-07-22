The algorithm mainly consists of 6 functions and sub-algorithms:
* Cycle_Generator (vehicle, cycleName, Parameters, savingFolder, cycle): Main function to execute the algorithm
* High_Load (ChosenCycleTable,Parameters): Sub-algorithm for high load occurrences in the driving cycle
* OCV/Idling (ChosenCycleTable,Parameters): Sub-algorithm for OCV occurrences in the driving cycle
* RH_Cycling (ChosenCycleTable,Parameters): Sub-algorithm for humidity cycling occurrences in the driving cycle
* Voltage Cycling (ChosenCycleTable,Parameters): Sub-algorithm for voltage cycling occurrences in the driving cycle
* Point_Connector_Function (ChosenCycleTable,RH_Output,HL_Output,OCV_Output,VC_Output,CoeffValuesPolCurve,Parameters): Function to connect the found occurrences by the algorithm

Each of these functions is explained in detail in its corresponding chapter.
