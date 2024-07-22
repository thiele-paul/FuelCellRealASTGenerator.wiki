To identify critical OCV/idling operating conditions in the cycle, a semi-empirical model of the FER (fluoride emission rate) based on the following paper is used to compare the FER to a pre-defined critical FER: Chandesris, M., Vincent, R., Guetaz, L., Roch, J.-S., Thoby, D., Quinaud, M. (2017). "Membrane degradation in PEM fuel cells: From experimental results to semi-empirical degradation laws." International Journal of Hydrogen Energy; 42(12): 8139-8149. https://doi.org/10.1016/j.ijhydene.2017.02.116.


* Equation 3.8: ![image](https://github.com/user-attachments/assets/bbbdee70-f7a2-42ce-9199-123c3e828c84)

Since kF is a constant and currently there being no membrane thinning model implemented (∂mem,0/∂mem=1), the FER can be calculated by splitting Equation 3.8 up into 3 separate terms:
* Pressure dependant term: 
![image](https://github.com/user-attachments/assets/59475acc-8f77-4b09-8dfc-4bbb0de7dfb1)

First, the saturation pressure of water in air for a given air temperature needs to be calculated by using Buck's equation and converted into bar:
* Equation 3.10: `OCV_P_sat_T_Air_Stack_In_bar(k,1) = (Parameters.OCV.ModelParameters.OCV_Buck_Equation(1,1)*exp((Parameters.OCV.ModelParameters.OCV_Buck_Equation(2,1)-(ChosenCycleTable.T_Air_Stack_In(k,1)/Parameters.OCV.ModelParameters.OCV_Buck_Equation(3,1)))*(ChosenCycleTable.T_Air_Stack_In(k,1)/(Parameters.OCV.ModelParameters.OCV_Buck_Equation(4,1)+ChosenCycleTable.T_Air_Stack_In(k,1)))))*0.01;`
`OCV_Delta_Po2_In_Bar(k,1) = OCV_oxygen_partial_pressure_cathode(k,1);`

Then, the oxygen partial pressure is calculated, assuming that the oxygen partial pressure at the anode is negligible:
* Equation 3.9: `OCV_oxygen_partial_pressure_cathode(k,1) = Parameters.OCV.ModelParameters.OCV_xo_2(1,1)*ChosenCycleTable.p_Air_In(k,1)*(1-(ChosenCycleTable.RH_Air_In(k,1)/100)*(OCV_P_sat_T_Air_Stack_In_bar(k,1)/ChosenCycleTable.p_Air_In(k,1)));`

* Voltage dependant term:
![image](https://github.com/user-attachments/assets/245ebd2d-3c39-4238-8e13-8968554add77)

 `OCV_Exp_Voltage(k,1) = exp(Parameters.OCV.ModelParameters.OCV_Alpha_eq(1,1)*Parameters.OCV.ModelParameters.F(1,1)/(Parameters.OCV.ModelParameters.OCV_R_Gas(1,1)*(ChosenCycleTable.Coolant_Temp(k,1)+273.15))*ChosenCycleTable.Cell_Voltage_Mid(k,1));`

* Temperature dependant term:
![image](https://github.com/user-attachments/assets/4a7993f4-e2aa-436e-b057-4fbcf48c2a11)

 `OCV_Exp_Temp(k,1) = exp((-Parameters.OCV.ModelParameters.OCV_E_a(1,1)/Parameters.OCV.ModelParameters.OCV_R_Gas(1,1))*((1/(ChosenCycleTable.Coolant_Temp(k,1)+273.15))-(1/(273.15+Parameters.OCV.ModelParameters.OCV_Ref_Temp(1,1)))));`

Now the estimated FER can be calculated:

`OCV_Estimated_FRR(k,1) = Parameters.OCV.ModelParameters.OCV_A_1(1,1)*(OCV_Delta_Po2_In_Bar(k,1)/Parameters.OCV.ModelParameters.OCV_P_0_bar(1,1))*OCV_Exp_Voltage(k,1)*OCV_Exp_Temp(k,1)*Parameters.OCV.ModelParameters.Memb_Ratio_Model(1,1);`

The following loop compares the estimated FER to the threshold values and identifies the degredation-inducing OCV cycle points.




