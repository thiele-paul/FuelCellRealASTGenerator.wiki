To identify critical OCV/idling operating conditions in the cycle, a semi-empirical model of the FER (fluoride emission rate) based on the following paper is used to compare the FER(Fluoride Emission Rate) to a pre-defined critical FER: Chandesris, M., Vincent, R., Guetaz, L., Roch, J.-S., Thoby, D., Quinaud, M. (2017). "Membrane degradation in PEM fuel cells: From experimental results to semi-empirical degradation laws." International Journal of Hydrogen Energy; 42(12): 8139-8149. https://doi.org/10.1016/j.ijhydene.2017.02.116.

The semi-empirical model from Chandesris et al. is used to qualitatively estimate the fluoride emission rate (FER), as a function of the PEMFC’s operating variables to evaluate chemical membrane degradation as it is one consequence of OCV/idling operating conditions. A mathematical description of the model can be seen in _Equation (3.8 - 3.10)_. Since kF is a constant and ∂mem,0/∂mem=1 (currently there is no membrane thinning model implemented), the FER can be calculated by splitting _Equation (3.8)_ up into a pressure, voltage and temperature dependant term.
First, the pressure dependant term is calculated. The saturation pressure of water in air for a given air temperature needs to be calculated by using Buck's equation and is converted into bar _Equation (3.10)_ `Line 5 - 6`: \
`%Calculates aturation pressure of water in air for a specific air temperature T_Air_Stack_In in bar` \
`OCV_P_sat_T_Air_Stack_In_bar(k,1) = (Parameters.OCV.ModelParameters.OCV_Buck_Equation(1,1)*exp((Parameters.OCV.ModelParameters.OCV_Buck_Equation(2,1)-(ChosenCycleTable.T_Air_Stack_In(k,1)/Parameters.OCV.ModelParameters.OCV_Buck_Equation(3,1)))*(ChosenCycleTable.T_Air_Stack_In(k,1)/(Parameters.OCV.ModelParameters.OCV_Buck_Equation(4,1)+ChosenCycleTable.T_Air_Stack_In(k,1)))))*0.01;` 

Now the oxygen partial pressure at the cathode can be calculated by assuming the partial pressure of oxygen at the anode is = 0 _Equation (3.9)_ `Line 7 - 9`: \
`%Oxygen partial pressure - As estimated by Chandesris et al.` \
`OCV_oxygen_partial_pressure_cathode(k,1) = Parameters.OCV.ModelParameters.OCV_xo_2(1,1)*ChosenCycleTable.p_Air_In(k,1)*(1-(ChosenCycleTable.RH_Air_In(k,1)/100)*(OCV_P_sat_T_Air_Stack_In_bar(k,1)/ChosenCycleTable.p_Air_In(k,1)));` \
`OCV_Delta_Po2_In_Bar(k,1) = OCV_oxygen_partial_pressure_cathode(k,1); %oxygen_partial_pressure_anode is negligible (Vgl. Chandesris et al.)`

Keeping in mind that the unit is bar and p0 being atmospheric pressure = 1 bar, this calculation makes up for the pressure dependant term. The voltage dependant term is calculated utilizing variables stored in the parameters file and the cell voltage, assuming the cell temperature is equal to the temperature of the coolant `Line 11 - 12:` \
`%Voltage dependancy of the FRR semi-empirical model` \
`OCV_Exp_Voltage(k,1) = exp(Parameters.OCV.ModelParameters.OCV_Alpha_eq(1,1)*Parameters.OCV.ModelParameters.F(1,1)/(Parameters.OCV.ModelParameters.OCV_R_Gas(1,1)*(ChosenCycleTable.Coolant_Temp(k,1)+273.15))*ChosenCycleTable.Cell_Voltage_Mid(k,1));`

Similarly, the temperature dependant term is calculated `Line 14-15`: \
`%Cell temperature dependacy of the FRR semi-empirical model -- Cell temperature is estimated using the PEMFC's coolant temperature` \
`OCV_Exp_Temp(k,1) = exp((-Parameters.OCV.ModelParameters.OCV_E_a(1,1)/Parameters.OCV.ModelParameters.OCV_R_Gas(1,1))*((1/(ChosenCycleTable.Coolant_Temp(k,1)+273.15))-(1/(273.15+Parameters.OCV.ModelParameters.OCV_Ref_Temp(1,1)))));`

Finally, the FER can now be estimated `Line 17 - 18`: \
`%Estimated fluoride emission rate -  For each driving cycle point, a respective FRR is calculated` \
`OCV_Estimated_FRR(k,1) = Parameters.OCV.ModelParameters.OCV_A_1(1,1)*(OCV_Delta_Po2_In_Bar(k,1)/Parameters.OCV.ModelParameters.OCV_P_0_bar(1,1))*OCV_Exp_Voltage(k,1)*OCV_Exp_Temp(k,1)*Parameters.OCV.ModelParameters.Memb_Ratio_Model(1,1);`

Should it be higher than the pre-defined threshold value `Parameters.OCV.Threshold` it is included in the optimized AST profile `Line 21 - 30`: \
`OCV_Complete_Filtered = ChosenCycleTable([], :);` \
`for k = 1:numel(ChosenCycleTable.Time_Vector)` \
    `if OCV_Estimated_FRR(k,1) >= Parameters.OCV.Threshold(1,1)` \
        `% Add the row to the filtered table if condition is met` \
        `OCV_Complete_Filtered = [OCV_Complete_Filtered; ChosenCycleTable(k,:)];` \
    `else` \
        `% Insert a row of NaNs if condition is not met` \
        `OCV_Complete_Filtered = [OCV_Complete_Filtered; array2table(NaN(1, width(ChosenCycleTable)), 'VariableNames', ChosenCycleTable.Properties.VariableNames)];` \
    `end` \
`end` 





