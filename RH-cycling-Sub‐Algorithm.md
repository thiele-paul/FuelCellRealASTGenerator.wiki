The RH cycling sub-algorithm is based on the following research paper: Lai, Y., Mittelsteadt, C. K., Gittleman, C. S., and Dillard, D. A. (February 20, 2009). "Viscoelastic Stress Analysis of Constrained Proton Exchange Membranes Under Humidity Cycling." ASME. J. Fuel Cell Sci. Technol. May 2009; 6(2): 021002. https://doi.org/10.1115/1.2971045

Every driving cycle point has a corresponding membrane RH water content, and thus, a corresponding λ and Del_λ  ̇Vector. The λ-vector `Calculated_Lambda_Min` is given by a semi-empirical PEMFC membrane model, which will not be further described. The Del_λ Vector `Del_Lambda` is estimated using MatLab’s built-in gradient function `Line 4-8`: \
`%Calculate corresponding hydration rate for every driving cycle point` \
`Del_Lambda = gradient(ChosenCycleTable.Calculated_Lambda_min,Parameters.Additional_Points.Time_Step(1,1));` \
`%Only account for positive hydration rates - This means only the absolute value of a hydration cycle is important` \
`Del_Lambda = abs(Del_Lambda);`

In Lai et al.’s research paper, three distinct hydration rates (0.1, 0.2, 0.6) are considered which are stored in the hydration rate vector `Line 10-14`:
`%Create hydration rate vector - Necessary for fit` \
`Hydration_Rate_Vector(1,1) = 0;` \
`Hydration_Rate_Vector(2,1) = 0.1;` \
`Hydration_Rate_Vector(3,1) = 0.2;` \
`Hydration_Rate_Vector(4,1) = 0.6;`

By fitting the points found in figure 13 of Lai et al. Paper with polynomial functions, a polynomial fit of each of the three considered curves is established `Line 16-19` (corresponds to _Equations (3.16) - (3.18)_): \
`%Declare Polynomials using the Coefficients found in the Parameters struct` \
`Polynomial_0_1_12 = @(x)((Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_1_12(1,1))*(x).^2 +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_1_12(1,2))*(x) +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_1_12(1,3)));` \
`Polynomial_0_2_12 = @(x)((Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_2_12(1,1))*(x).^2 +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_2_12(1,2))*(x) +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_2_12(1,3)));` \
`Polynomial_0_6_12 = @(x)((Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_6_12(1,1))*(x).^2 +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_6_12(1,2))*(x) +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_6_12(1,3)));`

After adding a boundary condition which states that for every hydration rate ̇= 0, the calculated membrane stress σ must be = 0, since in this case the membrane is not subjected to any humidity cycling (corresponds to _Equation (3.20))`Line 23`: \
`Stress_Curve_0_0_fit_Calculated(k,1) = 0; %For a hydration rate = 0 - σ=0, regardless of the Calculated_Lambda_min(a,1)`

The membrane tensile stresses can be calculated and stored `Line 21 - 41`: \
`%Calculate membrane tensile stress for each driving cycle point` \
`for k = 1:numel(ChosenCycleTable(:,1))` \
`Stress_Curve_0_0_fit_Calculated(k,1) = 0; %For a hydration rate = 0 - σ=0, regardless of the Calculated_Lambda_min(a,1)` \
`Stress_Curve_0_1_fit_Calculated(k,1) = Parameters.RH_Cycling.Fit_Curve_Polynomials.LinFit_0_1_12(1,1)+Parameters.RH_Cycling.Fit_Curve_Polynomials.LinFit_0_1_12(2,1)*Polynomial_0_1_12(ChosenCycleTable.Calculated_Lambda_min(k,1)); % σ(Calculated_Lambda_min(a,1), dot_Lambda = 0.1, Lambda_max = 12)` \
`Stress_Curve_0_2_fit_Calculated(k,1) = Parameters.RH_Cycling.Fit_Curve_Polynomials.LinFit_0_2_12(1,1)+Parameters.RH_Cycling.Fit_Curve_Polynomials.LinFit_0_2_12(2,1)*Polynomial_0_2_12(ChosenCycleTable.Calculated_Lambda_min(k,1)); % σ(Calculated_Lambda_min(a,1), dot_Lambda = 0.2, Lambda_max = 12)` \
`Stress_Curve_0_6_fit_Calculated(k,1) = Parameters.RH_Cycling.Fit_Curve_Polynomials.LinFit_0_6_12(1,1)+Parameters.RH_Cycling.Fit_Curve_Polynomials.LinFit_0_6_12(2,1)*Polynomial_0_6_12(ChosenCycleTable.Calculated_Lambda_min(k,1)); % σ(Calculated_Lambda_min(a,1), dot_Lambda = 0.6, Lambda_max = 12)` \
`Stress_Curve_Matrix(1,k) = Stress_Curve_0_0_fit_Calculated(k,1);` \
`Stress_Curve_Matrix(2,k) = Stress_Curve_0_1_fit_Calculated(k,1);` \
`Stress_Curve_Matrix(3,k) = Stress_Curve_0_2_fit_Calculated(k,1);` \
`Stress_Curve_Matrix(4,k) = Stress_Curve_0_6_fit_Calculated(k,1);` \
`%The Polyfix function makes sure, that if Del_Hyd_MovMean(a,1) = 0, σ = 0. Coefficients change every loop` \
`Fit_Membrane_Tensile_Stress_Lin_Function = polyfix(Hydration_Rate_Vector,Stress_Curve_Matrix(:,k),1,0,0);` \
`% Polyfix from: Are Mjaavatten (2024). polyfix(x,y,n,xfix,yfix,xder,dydx) ` \
`% (https://www.mathworks.com/matlabcentral/fileexchange/54207-polyfix-x-y-n-xfix-yfix-xder-dydx), ` \
`% MATLAB Central File Exchange. Accessed on July 4th, 2024.` \
`%Calculation of the membrane tensile stress` \
`Membrane_Tensile_Stress(k,1) = Fit_Membrane_Tensile_Stress_Lin_Function(1,1).*Del_Lambda(k,1)+Fit_Membrane_Tensile_Stress_Lin_Function(1,2);  ` \
`end`

The code now loops over the `Membrane_Tensile_Stress` vector, if a calculated tensile stress is equal to or higher than the user-defined tensile stress threshold `Parameters.RH_Cycling.Threshold`, then the respective current load point is considered degradation-inducing and is thus included in the optimized load profile `Line 43 - 59`: \
`%If The Tensile stress calculated is equal to or bigger than a user-definec threshold, then said point will be filtered out. All other points are seen as NaN` \
`RH_Complete_Filtered = ChosenCycleTable([], :);` \
`for k = 1:numel(ChosenCycleTable.Time_Vector)` \
    `if Membrane_Tensile_Stress(k,1) >= Parameters.RH_Cycling.Threshold(1,1)` \
        `% Add the row to the filtered table if condition is met` \
        `RH_Complete_Filtered = [RH_Complete_Filtered; ChosenCycleTable(k,:)];` \
    `else` \
        `% Insert a row of NaNs if condition is not met` \
        `RH_Complete_Filtered = [RH_Complete_Filtered; array2table(NaN(1, width(ChosenCycleTable)), 'VariableNames', ChosenCycleTable.Properties.VariableNames)];` \
    `end` \
`end` \
`%Use InertiaPoints Function to get complete table of relevant RH cycle points` \
`RH_Complete_Filtered = InertiaPoints(ChosenCycleTable,Parameters,RH_Complete_Filtered);` \
`RH_Output = RH_Complete_Filtered;` \
`end`

