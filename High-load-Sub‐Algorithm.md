This sub-algorithm is based on the PEMFC degradation model from the Paper by: Xi Chen, Jianghai Xu, Chen Yang, Ye Fang, Wenbin Li, Yan Zhang, Zhongmin Wan, Xiaodong Wang,
"Thermodynamic and economic study of PEMFC stack considering degradation characteristic" Energy Conversion and Management,Volume 235,2021,
https://doi.org/10.1016/j.enconman.2021.114016.

This sub-algorithm first creates a for loop over the stack current of the dataset and calculates `Current_Density_Rounded` for each driving cycle point. 
`Line 3-7:` \
`%Calculate voltage degradation rate for each driving cycle point` \
`for k = 1:numel(ChosenCycleTable(:,1))` \
`Current_Density(k,1) = ChosenCycleTable.Stack_Current(k,1) / Parameters.Fuel_Cell.Active_Area(1,1);` \
`%Round said current density - 2 Decimal places` \
`Current_Density_Rounded(k,1) = round(Current_Density(k,1),2);` \

Due to modelling limitations, the algorithm automatically assumes that if a driving cycle point has a current density of >1.5 A/cm^2, it will be degradation-accelerating, if the current density is <0.2 A/cm^2, it will be assumed irrelevant for degradation `Line 9 - 12 & 47 - 48`: \
`%Current densities above 1.5 get handled as if they were 1.5` \
`if Current_Density(k,1) > 1.5` \
`Current_Density(k,1) = 1.5;` \
`end` \
`%If current density of a given driving cycle point is < 0.2 A/cm^2, then, as explained before, its corresponding Deg_Rate is automatically set to 0` \
`Deg_Rate_Calculated_HL(k,1) = 0;`

When this is the case, the algorithm finds the position of the cell voltage points that correspond to the given current density, and then fits these data points using a 2nd degree polynomial function `Line 17 - 32` (corresponds to _Equations (3.22) - (3.27)_): \
`%Find position of the cell voltage points that correspond to the current density found in (k,1)` \
`Voltage_Constant_Current_Density_position = find(abs(Parameters.HL.LookUpTable_Current_Density_Vector(1,:) - Current_Density_Rounded(k,1)) < 0.001);` \
`% Find cell voltage points for a desired current density on the meshgird` \
`Voltage_Constant_Current_Density = Parameters.HL.LookUpTable(Voltage_Constant_Current_Density_position,:);` \
`%Vector needs to be transposed to be correctly fit` \
`Voltage_Constant_Current_Density_Transposed = transpose(Voltage_Constant_Current_Density);` \
`%%Fit found points with a 2nd degreed polynomial function` \
`Polyfit_current_voltage = fit(Parameters.HL.LookUpTable_Time_Vector(:,1),Voltage_Constant_Current_Density_Transposed,'poly2');` \
`HL_Voltage_Deg_Fit_CoefficientValues = coeffvalues(Polyfit_current_voltage);` \
`HL_Voltage_Deg_Fit_Coefficient_a = HL_Voltage_Deg_Fit_CoefficientValues(1,1);` \
`HL_Voltage_Deg_Fit_Coefficient_b = HL_Voltage_Deg_Fit_CoefficientValues(1,2);` \
`HL_Voltage_Deg_Fit_Coefficient_c = HL_Voltage_Deg_Fit_CoefficientValues(1,3);` 

With such a polynomial fit, it is possible to calculate U(𝑡_EoL,𝑖′′ ) by adapting the found polynomial function and finding its respective positive, real root (Its a 2nd degree polynomial function, so its only positive, real root must be the desired answer)`Line 34 - 41`: \
`%Calculate 𝑈𝑐𝑒𝑙𝑙(𝑡_EoL,𝑖′′ ) by adapting the found polynomial function and finding its respective positive, real root (Its a 2nd
%degree polynomial function, so its only positive, real root must be the desired answer)` \
`Corrected_Voltage_Deg_Fit_Coefficient_c = HL_Voltage_Deg_Fit_Coefficient_c-(Voltage_Constant_Current_Density(1,1)*0.9);` \
`%Finally, after having calcualted Uc𝑒𝑙𝑙(𝑡_EoL,𝑖′′), one can estimate the mean cell voltage degradation rate of the PEMFC when subjected to a
%constant current density:` \
`HL_Poly_Root_Calc_Deg_Rate_HL = [HL_Voltage_Deg_Fit_Coefficient_a HL_Voltage_Deg_Fit_Coefficient_b Corrected_Voltage_Deg_Fit_Coefficient_c];` \
`Root_Calc_Deg_Rate_HL = roots(HL_Poly_Root_Calc_Deg_Rate_HL);`

It should not be forgotten, that U𝑐𝑒𝑙𝑙(𝑡_EoL,𝑖′′ ) = 0.9 * U𝑐𝑒𝑙𝑙(𝑡_BoL,i′’) `Line 36`: \
`Corrected_Voltage_Deg_Fit_Coefficient_c = HL_Voltage_Deg_Fit_Coefficient_c-(Voltage_Constant_Current_Density(1,1)*0.9);` 

After having calculated U𝑐𝑒𝑙𝑙(𝑡_EoL,𝑖′′ ), the mean cell voltage degradation rate of the PEMFC when subjected to a constant current can be calculated `Line 42 - 43`: \
`Deg_Time_Calculated_HL = Root_Calc_Deg_Rate_HL(real(Root_Calc_Deg_Rate_HL) >= 0 & imag(Root_Calc_Deg_Rate_HL) == 0);` \
`Deg_Rate_Calculated_HL(k,1) = (Voltage_Constant_Current_Density(1,1)-(Voltage_Constant_Current_Density(1,1)*0.9)) / Deg_Time_Calculated_HL; `

If such rate surpasses a user-defined critical voltage degradation rate `Parameters.HL.Threshold`, the corresponding load point is deemed degradation-inducing and is thus included in the optimized profile `Line 53 - 62`: \
`HL_Complete_Filtered = ChosenCycleTable([], :);` \
`for k = 1:numel(ChosenCycleTable.Time_Vector)` \
    `if Deg_Rate_Calculated_HL(k,1) >= Parameters.HL.Threshold(1,1)` \
        `% Add the row to the filtered table if condition is met` \
        `HL_Complete_Filtered = [HL_Complete_Filtered; ChosenCycleTable(k,:)];` \
    `else` \
        `% Insert a row of NaNs if condition is not met` \
        `HL_Complete_Filtered = [HL_Complete_Filtered; array2table(NaN(1, width(ChosenCycleTable)), 'VariableNames', ChosenCycleTable.Properties.VariableNames)];` \
    `end` \
`end`


