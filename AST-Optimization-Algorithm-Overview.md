The algorithm consists of 6 main functions and sub-algorithms, namely the Cycle_Generator (), High_Load (), OCV/Idling (), Point_Connector_Function (), RH_Cycling () and Voltage Cycling (). Each of these functions is explained in detail in its corresponding chapter.

* Cycle Generator (): The Cycle Generator initializes the whole algorithm, executes sub-algorithms, and guides the user through the use of the program.
* High_Load () : Determines if a load current is deemed degradation-inducing and will thus include it in the optimized load profile.
* OCV/Idling () : Determines if a point is degradation-inducing by comparing a modeled FER(Fluoride emission rate) to a pre-defined critical FER and will thus include it in the optimized load profile.
* RH_Cycling () : Calculates tensile stresses on the membrane, compares them to a user-defined critical stress, and includes the load points in the optimized load profile if they are equal or higher. 
* Voltage Cycling () :
* Point_Connector_Function () :
