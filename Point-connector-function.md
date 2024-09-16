The aim of the Point_Connector_Function() is to connect all relevant driving cycle points together and thus create the final optimized driving cycle. In a first step, all relevant driving cycle points caught by the 4 sub-algorithms are summarized in one big table. All points are then sorted in chronological order and all repeated points are deleted `Line 4 - 12`: \
`%'Master_Points_Vector' - All relevant driving cycle points concatenated` \
`All_Relevant_Degradation_Points_Vector = cat(1,RH_Output,HL_Output,VC_Output,OCV_Output);` \
`%'Master_Points_Vector_Sorted' - All relevant concatenated driving cycle points sorted in chronological order` \
`All_Relevant_Degradation_Points_Vector_Sorted = sortrows(All_Relevant_Degradation_Points_Vector);` \
`[C,ia] = unique(All_Relevant_Degradation_Points_Vector_Sorted(:,1));` \
`%'Master_Points_Vector_Sorted_No_Repeats' - All relevant driving cycle points sorted in chronological order without any repeated entries` \
`All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats = All_Relevant_Degradation_Points_Vector_Sorted(ia,:);`

The official point connecting process begins with the declaration of the `Optimized_Driving_Cycle` vector, which from there on stores all data regarding the optimized version of the driving cycle `Line 28`: \
`Optimized_Driving_Cycle = 1;`

Special attention should also be given to the `Double_Tolerance` parameter, which is used to detect time jumps between the relevant driving cycle points. As a safety measure, a further variable `Upper_Bound_Optimized_Cycle_Current` is also defined which is equal to the maximum current value found in the original driving cycle `Line 29`: \
`Upper_Bound_Optimized_Cycle_Current = max(ChosenCycleTable.Stack_Current); % No current within the optimized driving cycle can be bigger than the maximum current wihtin the original driving cycle`

If during the current definition process, any current value surpasses this variable, then it will be automatically replaced by this upper bound. Starting at `Line 34`, driving cycle points start to get added to the `Optimized_Driving_Cycle` vector: \
`%Point connector function keeps going until it has analyzed all degradation inducing points caught by the four sub-algorithms`

The whole process is enclosed in a while-loop. Every time a new point gets added, the code checks whether there has been a time jump between the added points, if no time jump is detected, the algorithm keeps adding points chronologically to the `Optimized_Driving_Cycle` vector `Line 37 - 50`: \
`%While there is no time jump between the driving cycle points, just keep adding them in chronological order to the so-called 'Optimized_Driving_Cycle' array:` \
`while abs(abs((All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,1)-All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,1)))-Parameters.Additional_Points.Time_Step) <= Double_Tolerance && k <= (numel(All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(:,1))-1)` \
`Optimized_Driving_Cycle(h,1) = Time_Optimized_Cycle_Start + Parameters.Additional_Points.Time_Step*(h)-Parameters.Additional_Points.Time_Step;` \
`Optimized_Driving_Cycle(h,2:HorizontalDimCycle) = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,2:end);` \
`h = h + 1;` \
`k = k + 1;` \
`if k == (numel(All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(:,1)))` \
`break` \
`end` \
`end` 

If a time jump >`Time_Step`(located in Parameters.Additional_Points) is detected, the algorithm goes into an if-loop `Line 55`: \
`if abs(abs((All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,1)-All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,1)))-Parameters.Additional_Points.Time_Step(1,1)) > Double_Tolerance %Time jump is bigger than 0.1s` 

The algorithm defines points before and after a time jump for each important value and then decides which voltage rate should be used when adding further points to the `Optimized_Driving_Cycle` `Line 54 - 81`: \
`%Here we find ourselves at the last point before a time jump between relevant driving cycle points - Thus, we now need to connect them together` \
`if abs(abs((All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,1)-All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,1)))-Parameters.Additional_Points.Time_Step(1,1)) > Double_Tolerance %Time jump is bigger than 0.1s` \
`PCF_Point_Time_Before_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,1); %Time point before jump` \
`PCF_Point_Time_After_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,1);%Time point after jump` \
`PCF_Point_Current_Before_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,2); % Current point before time jump` \
`PCF_Point_Current_After_Jump  = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,2); %Current point after time jump` \
`PCF_Point_Voltage_Before_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,3);% Voltage point before time jump` \
`PCF_Point_Voltage_After_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,3);%Voltage point after time jump` \
`Point_Humidity_Before_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,4); %Relative humidity point before time jump` \
`Point_Humidity_After_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,4); %Relative humidity point after time jump` \
`PCF_Point_Temp_Before_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,5);   %Air temperature point before time jump` \
`PCF_Point_Temp_After_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,5);  %Air temperature point after time jump` \
`PCF_Point_p_Air_In_Before_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,6); %Inlet air pressure point before time jump` \
`PCF_Point_p_Air_In_After_Jump  = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,6); %Inlet air pressure point after time jump` \
`PCF_Point_Coolant_Temp_Before_Jump =  All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,7); %Coolant temperature (downstream) point before time jump` \
`PCF_Point_Coolant_Temp_After_Jump =  All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,7);%Coolant temperature (downstream) point after time jump` \
`PCF_Point_Lambda_Before_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,8); %Calculated lambda point before time jump` \
`PCF_Point_Lambda_After_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,8); %Calculated lambda point after time jump` \
`PCF_Point_p_H2_In_Before_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,9); %Inlet hydrogen pressure point before time jump` \
`PCF_Point_p_H2_In_After_Jump = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k+1,9); %Inlet hydrogen pressure point after time jump` 

If either the `Point_Voltage_Before_Jump` or the `Point_Voltage_After_Jump` variables find themselves at the previously defined mass transportation region or activation region, then the voltage rate of the additionally added points will be 0.01 V/s. If this is not the case, then the voltage rate will be 0.05 V/s `Line 83 - 91`: \
`%If either the 'Point_Voltage_Before_Jump' or the %'Point_Voltage_After_Jump' find themselves at the the previously defined  mass transportation region or activation region - Voltage rate of additionally added points 0.01 V/s` \
`if PCF_Point_Voltage_Before_Jump > Parameters.PCF.PolCurve_Regions.Activation_Region || PCF_Point_Voltage_Before_Jump < Parameters.PCF.PolCurve_Regions.Mass_Transport_Region` \
`PCF_Voltage_rate = 0.01 *Parameters.Additional_Points.Time_Step;` \
`elseif PCF_Point_Voltage_After_Jump > Parameters.PCF.PolCurve_Regions.Activation_Region || PCF_Point_Voltage_After_Jump < Parameters.PCF.PolCurve_Regions.Mass_Transport_Region` \
`PCF_Voltage_rate = 0.01 *Parameters.Additional_Points.Time_Step;` \
`%If neither point finds itself in one of said regions - Voltage rate of added points = 0.05 V/s` \
`else` \
`PCF_Voltage_rate = 0.05* Parameters.Additional_Points.Time_Step;` \
`end`

Next, the amount of voltage points that must be added to the `Optimized_Driving_Cycle` for a specific time jump gets calculated `Line 93 - 96`: \
`%Calculate the amount of points that must be added to the optimized driving cycle` \
`PCF_Voltage_Gradient = abs(PCF_Point_Voltage_After_Jump - PCF_Point_Voltage_Before_Jump);` \
`PCF_Voltage_Gradient_Step_Amount_Double = PCF_Voltage_Gradient / PCF_Voltage_rate;` \
`PCF_Voltage_Gradient_Step_Amount_Whole_Number = fix(PCF_Voltage_Gradient_Step_Amount_Double);`

After doing this, this set amount of new driving cycle points starts to get added to `Optimized_Driving_Cycle` `Line 102 - 128`: \
`%Start adding connecting points to the optimized driving cycle` \
`for t = 1:PCF_Voltage_Gradient_Step_Amount_Whole_Number` \
`Optimized_Driving_Cycle(h+t,1) = Time_Optimized_Cycle_Start + Parameters.Additional_Points.Time_Step*(h+t)-Parameters.Additional_Points.Time_Step;` \
`if (PCF_Point_Voltage_After_Jump - PCF_Point_Voltage_Before_Jump) > 0 %Jump is positive, positive voltage gradient - Current is supposed to go down!` \
`Optimized_Driving_Cycle(h+t,3) = PCF_Point_Voltage_Before_Jump + PCF_Voltage_rate*t;` \
`%Calculate the current values for a given voltage - Use Polcurve_function` \
`PCF_Polroots_Calculated = roots([CoeffValuesPolCurve(1,1) CoeffValuesPolCurve(1,2) CoeffValuesPolCurve(1,3) (CoeffValuesPolCurve(1,4) -(PCF_Point_Voltage_Before_Jump + PCF_Voltage_rate*t))]);` \
`%Root needs to be real and positive` \
`PCF_Possible_Calculated_Current = PCF_Polroots_Calculated(real(PCF_Polroots_Calculated) >= 0 & imag(PCF_Polroots_Calculated) == 0);` \
`%If this isn't the case - Current point = str2double(VoltageRegions{3});` \
`if isempty(PCF_Possible_Calculated_Current) == 1` \
`Optimized_Driving_Cycle(h+t,2) = Parameters.PCF.Lower_Current_Limit;` \
`elseif numel(PCF_Possible_Calculated_Current) == 1` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Possible_Calculated_Current;` \
`%If more than one positive real root is found - My advice is to find a better fit for the polarization curve. Nevertheless, the algorithm does not break, instead choosing the minimum value as the point's corresponding current load` \
`else` \
`waitfor(msgbox("Multiple roots found, chosing the lowest current value","Polarization curve warning"));` \
`Calculated_Current = min(PCF_Possible_Calculated_Current);` \
`Optimized_Driving_Cycle(h+t,2) = Calculated_Current;` \
`end` \
`PCF_Polroots_Calculated = [];`

Although a polarization curve fit is implemented, system inertia does not allow the aforementioned current points to be perfectly calculated, possibly leading to current jumps. To avoid such problems, it should always be checked if the calculated current point makes sense. To do this, a linear function between `PCF_Point_Current_Before_Jump` and `PCF_Point_Current_After_Jump` is implemented `Line 137 - 138`: \
`Current_Difference = PCF_Point_Current_After_Jump - PCF_Point_Current_Before_Jump;` \
`Current_Step = Current_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` 

If there is a current increase (caused for example by system inertia or by the operating strategy of the vehicle) – The linear function values between both points is used instead of polarization curve, as values calculated by the polarization curve do not make sense `Line 140 - 142`: \
`% Although voltage goes up, current also goes up (caused by inertia or stack idling procedures). In this case, connect current points linearly, as the polarization curve calculations will not make sense` \
`if PCF_Point_Current_After_Jump >= PCF_Point_Current_Before_Jump` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Point_Current_Before_Jump + t*Current_Step;` 

If the current calculated by the polarization curve is higher than the current point preceding it or if the calculated current is bigger than `PCF_Point_Current_Before_Jump` (theoretical maximum) - Follow a linear function `Line 144 - 146`: \
`% If the there isn't an decrease in current with a higher voltage or if the calculated current is bigger than PCF_Point_Current_Before_Jump (theoretical maximum) - Follow linear connection` \
`elseif Optimized_Driving_Cycle(h+t,2) > Optimized_Driving_Cycle(h+t-1,2) || Optimized_Driving_Cycle(h+t,2) > PCF_Point_Current_Before_Jump` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Point_Current_Before_Jump + t*Current_Step;` 

If the current calculated by the polarization curve is smaller than `PCF_Point_Current_After_Jump` (theoretical minimum), but linear function still leads to decreasing current density – Follow a linear function `Line 148 - 150`: \
`% If calculated point is smaller than PCF_Point_Current_After_Jump  (Theoretical minimum), but linear function still leads to decreasing current density` \
`elseif Optimized_Driving_Cycle(h+t,2) <= PCF_Point_Current_After_Jump && (PCF_Point_Current_Before_Jump + t*Current_Step) <= Optimized_Driving_Cycle(h+t-1,2)` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Point_Current_Before_Jump + t*Current_Step;` 

If calculated point is smaller than `PCF_Point_Current_After_Jump` and the linear function would lead to a spike (current increase) - Cap at `PCF_Point_Current_After_Jump` `Line 152 - 155`: \
`% If calculated point is smaller than PCF_Point_Current_After_Jump (Theoretical minimum) and linear functiion would lead to a spike (current increase) - Cap at PCF_Point_Current_After_Jump` \
`elseif Optimized_Driving_Cycle(h+t,2) < PCF_Point_Current_After_Jump && (PCF_Point_Current_Before_Jump + t*Current_Step) > Optimized_Driving_Cycle(h+t-1,2)` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Point_Current_After_Jump;` \
`end`

The procedure is repeated but for a negative gradient. Again, the current points calculated by the polarization curve must be checked. This time we have a negative voltage jump, (`PCF_Point_Voltage_After_Jump` - `PCF_Point_Voltage_Before_Jump`) < 0 `Line 157 - 200`: \
`%Absolutely identical procedure, but this time for a negative gradient` \
`else` \
`Optimized_Driving_Cycle(h+t,3) = PCF_Point_Voltage_Before_Jump - PCF_Voltage_rate*t;` \
`PCF_Polroots_Calculated = roots([CoeffValuesPolCurve(1,1) CoeffValuesPolCurve(1,2) CoeffValuesPolCurve(1,3) (CoeffValuesPolCurve(1,4) -(PCF_Point_Voltage_Before_Jump - PCF_Voltage_rate*t))]);` \
`PCF_Possible_Calculated_Current = PCF_Polroots_Calculated(real(PCF_Polroots_Calculated) >= 0 & imag(PCF_Polroots_Calculated) == 0);` \
`if isempty(PCF_Possible_Calculated_Current) == 1` \
`Optimized_Driving_Cycle(h+t,2) = Parameters.PCF.Lower_Current_Limit;` \
`elseif numel(PCF_Possible_Calculated_Current) == 1` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Possible_Calculated_Current;` \
`else` \
`waitfor(msgbox("Multiple roots found, chosing the lowest current value","Polarization curve warning"));` \
`Calculated_Current = min(PCF_Possible_Calculated_Current);` \
`Optimized_Driving_Cycle(h+t,2) = Calculated_Current;` \
`end` \
`PCF_Polroots_Calculated = [];` \
`Current_Difference = PCF_Point_Current_After_Jump - PCF_Point_Current_Before_Jump;` \
`Current_Step = Current_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`% Although voltage goes down, current also goes down (caused by inertia or stack idling procedures). In this case, connect current points linearly, as the polarization curve calculations will not make sense` \
`if PCF_Point_Current_After_Jump <= PCF_Point_Current_Before_Jump` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Point_Current_Before_Jump + t*Current_Step;` \
`% If calculated current does not increase in relation to the previous point or if calculated current is smaller than PCF_Point_Current_Before_Jump (theoretical minimum) - Use linear function` \
`elseif Optimized_Driving_Cycle(h+t,2) < Optimized_Driving_Cycle(h+t-1,2) || Optimized_Driving_Cycle(h+t,2) < PCF_Point_Current_Before_Jump` \
`%Current_Difference = PCF_Point_Current_After_Jump - PCF_Point_Current_Before_Jump;` \
`%Current_Step = Current_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Point_Current_Before_Jump + t*Current_Step;` \
`% If calculated point is higher than PCF_Point_Current_After_Jump (Theoretical maximum) but linear function still leads to a steady current increase` \
`elseif Optimized_Driving_Cycle(h+t,2) >= PCF_Point_Current_After_Jump && (PCF_Point_Current_Before_Jump + t*Current_Step) >= Optimized_Driving_Cycle(h+t-1,2)` \
`%Current_Difference = PCF_Point_Current_After_Jump - PCF_Point_Current_Before_Jump;` \
`%Current_Step = Current_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Point_Current_Before_Jump + t*Current_Step;` \
`% If calculated point is higher than PCF_Point_Current_After_Jump (Theoretical maximum) and linear function would lead to current decrease - Cap at PCF_Point_Current_After_Jump` \
`elseif Optimized_Driving_Cycle(h+t,2) > PCF_Point_Current_After_Jump && (PCF_Point_Current_Before_Jump + t*Current_Step) < Optimized_Driving_Cycle(h+t-1,2)` \
`Optimized_Driving_Cycle(h+t,2) = PCF_Point_Current_After_Jump;` \
`end` \
`end` 

Next, for all other remaining variables, a linear function fit is established to calculate their respective values `Line 202 - 232`: \
`Humidity_Difference = Point_Humidity_After_Jump - Point_Humidity_Before_Jump;` \
`Humidity_step = Humidity_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`Optimized_Driving_Cycle(h+t,4) = Point_Humidity_Before_Jump + t*Humidity_step;` \
`Air_Temp_Difference = PCF_Point_Temp_After_Jump - PCF_Point_Temp_Before_Jump;` \
`Air_Temp_step = Air_Temp_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`Optimized_Driving_Cycle(h+t,5) = PCF_Point_Temp_Before_Jump + t*Air_Temp_step;` \
`%Linearly connecting p_Air_In points:` \
`p_Air_In_Difference = PCF_Point_p_Air_In_After_Jump - PCF_Point_p_Air_In_Before_Jump;` \
`p_Air_In_Step = p_Air_In_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`Optimized_Driving_Cycle(h+t,6) = PCF_Point_p_Air_In_Before_Jump + t*p_Air_In_Step;` \
`%Linearly connecting coolant temperature points:` \
`Coolant_Temp_Difference = PCF_Point_Coolant_Temp_After_Jump - PCF_Point_Coolant_Temp_Before_Jump;` \
`Coolant_Temp_Step = Coolant_Temp_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`Optimized_Driving_Cycle(h+t,7) = PCF_Point_Coolant_Temp_Before_Jump + t*Coolant_Temp_Step;` \
`%Linearly connecting Lambda points:` \
`Lambda_Difference = PCF_Point_Lambda_After_Jump - PCF_Point_Lambda_Before_Jump;` \
`Lambda_Step = Lambda_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`Optimized_Driving_Cycle(h+t,8) = PCF_Point_Lambda_Before_Jump + t*Lambda_Step;` \
`%Linearly connecting p_H2_In points:` \
`p_H2_In_Difference = PCF_Point_p_H2_In_After_Jump - PCF_Point_p_H2_In_Before_Jump;` \
`p_H2_In_Step = p_H2_In_Difference/(1+PCF_Voltage_Gradient_Step_Amount_Whole_Number);` \
`Optimized_Driving_Cycle(h+t,9) = PCF_Point_p_H2_In_Before_Jump + t*p_H2_In_Step;` \
`end` \
`end`

Now the final points are added to `Optimized_Driving_Cycle`. Furthermore, it is checked whether any current point may surpass `Upper_Bound_Optimized_Cycle_Current` or if there is any current point lower<0.01A `Line 234 - 262`: \
`%Add first point after time jump to the optimized driving cycle` \
`h = h + PCF_Voltage_Gradient_Step_Amount_Whole_Number + 1;` \
`k = k + 1;` \
`Optimized_Driving_Cycle(h,1) = Time_Optimized_Cycle_Start + Parameters.Additional_Points.Time_Step*(h)-Parameters.Additional_Points.Time_Step;` \
`Optimized_Driving_Cycle(h,2:HorizontalDimCycle) = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,2:end);` \
`k = k + 1;` \
`h = h + 1;` \
`%Special case to make sure we add the last degradation-inducing point to the optimized driving cycle` \
`elseif k == numel(All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(:,1)) %Special case to make sure we add the last vector point` \
`Optimized_Driving_Cycle(h,1) = Time_Optimized_Cycle_Start + Parameters.Additional_Points.Time_Step*(h)-Parameters.Additional_Points.Time_Step;` \
`Optimized_Driving_Cycle(h,2:HorizontalDimCycle) = All_Relevant_Degradation_Points_Vector_Sorted_No_Repeats(k,2:end);` \
`end` \
`end` \
`for i = 1: numel(Optimized_Driving_Cycle(:,1))` \
`%No added point should be bigger than the driving cycle's maximum current` \
`if Optimized_Driving_Cycle(i,2) >= Upper_Bound_Optimized_Cycle_Current` \
`Optimized_Driving_Cycle(i,2) = Upper_Bound_Optimized_Cycle_Current;` \
`end` \
`%Added as a safety percaution. If we want to test the optimized driving cycle in a testbench environment, we may have current limitations` \
`if Optimized_Driving_Cycle(i,2) < 0.01` \
`Optimized_Driving_Cycle(i,2) = 0.01;` \
`end` \
`end`

Finally, the user can admire the percentual time reduction of their AST `Line 264 - 270`: \
`Length_Optimized_Driving_Cycle = (numel(Optimized_Driving_Cycle(:,1))-1)/(1/Parameters.Additional_Points.Time_Step);` \
`Length_Optimized_Driving_Cycle_Percentage = (1-((numel(Optimized_Driving_Cycle(:,1))-1)/numel(ChosenCycleTable.Time_Vector)))*100;` \
`Percentage_Reduction_Cycle = ['The optimized driving cycle is ',num2str(Length_Optimized_Driving_Cycle),' seconds long, this represents a time reduction of ',num2str(Length_Optimized_Driving_Cycle_Percentage),'%.'];` \
`disp(Percentage_Reduction_Cycle);` \
`end`
