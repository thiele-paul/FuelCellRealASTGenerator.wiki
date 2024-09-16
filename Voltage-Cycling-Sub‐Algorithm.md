The voltage cycling sub-algorithm is based on the Paper A. Kneer, N. Wagner, "A semi-empirical catalyst degradation model based on voltage cycling under automotive operating conditions in PEM fuel cells", J. Electrochem. Soc. 166 (2) (2019) F120–F127, https://doi.org/10.1149/2.0641902jes. 

For being relevant as a VC period in the AST, the cell voltage must follow a specific sequence. The definition of a voltage cycle is a lower potential period (LPP - below 0.75V `Parameters.VC.LPL`) followed by a upper potential period (UPP - above 0.8V `Parameters.VC.UPL`) and again an LPP. In order to not mistakenly exclude any relevant voltage cycling periods, a voltage tolerance factor `Parameters.VC.Tol` is introduced, meaning that a voltage point within a UPP which is slightly below `Parameters.VC.UPL` but still above `Parameters.VC.UPL` - `Parameters.VC.Tol` is still included in the UPP `Line 5 - 6`: \
`%Minimum voltage, in order for point to be part of UPL` \
`UPL_end_Value = Parameters.VC.UPL(1,1)-Parameters.VC.Tol(1,1);`

The UPP must be held for a period of at least 2 seconds `Line 8 - 9`: \
`%Definition of LPL points` \
`LPL_dwell_time = Parameters.VC.LPL_In_Seconds(1,1) / Parameters.Additional_Points.Time_Step(1,1);`

The algorithm now identifies all relevant VC periods and stores their indexes `Line 11 - 61`: \
`%Get indexes that can be start and end of UPL` \
`Voltage_Vector = ChosenCycleTable.Cell_Voltage_Mid;` \
`% Get all points whose voltage values are higher than the minimum UPL value` \
`isOverUPL = Voltage_Vector > Parameters.VC.UPL(1,1);` \
`% Get all points whose voltage values are higher than the minimum voltage, in order for point to be part of the UPL` \
`isOverUPLEnd = Voltage_Vector > UPL_end_Value;` \
`%Get all possible starts of UPL sequences (Voltage must be higher than Parameters.VC.UPL)` \
`isFirstOverUPL = [isOverUPL;0] & ~[0;isOverUPL];` \ 
`%Get all possible ends of UPL sequences (Voltage is for the first time lower than UPL_end_Value)` \ 
`isLastOverUPL = ~[isOverUPLEnd;0] & [0;isOverUPLEnd];` \ 
`%Find all relevant indexes` \
`idxFirstOverUPL = find(isFirstOverUPL);` \
`idxLastOverUPL = find(isLastOverUPL)-1;` \
`%% Erase indexes that won't be real starts and ends of an UPL sequence` \
`% will be real starts and ends of UPLs` \
`idxStartUPL=idxFirstOverUPL;` \
`idxEndUPL=idxLastOverUPL;` \
`% check for each idx if the idx before was from the other group. If that is the case, then it is a real start / end of an UPL sequence` \
`allIdxs=sort([idxFirstOverUPL; idxLastOverUPL]);` \
`for i=2:length(idxFirstOverUPL)` \
    `positionInAllIdxs=find(idxFirstOverUPL(i)==allIdxs);` \
    `previousIdx=allIdxs(positionInAllIdxs-1);` \
    `if any(previousIdx==idxFirstOverUPL)` \
        `idxStartUPL(i)=nan;` \
    `end` \
`end` \
`for i=1:length(idxLastOverUPL)` \
    `positionInAllIdxs=find(idxLastOverUPL(i)==allIdxs);` \
    `% if the first idx of all idxs is a "LastOverUPL" than it cannot be a real end of the UPL sequence` \
    `if positionInAllIdxs==1` \
        `idxEndUPL(1)=nan;` \
        `continue` \
    `end` \
   `previousIdx=allIdxs(positionInAllIdxs-1);` \
    `if any(previousIdx==idxLastOverUPL)` \
        `idxEndUPL(i)=nan;` \
    `end` \
`end` \
`% Remove all indexes that are not real starts of real ends of UPL sequences` \
`idxStartUPL=idxStartUPL(~isnan(idxStartUPL));` \
`idxEndUPL=idxEndUPL(~isnan(idxEndUPL));` \
`idx_UPL=[idxStartUPL,idxEndUPL];`

Now the algorithm identifies the mean voltages during, before and after the UPL sequences `Line 63 - 82`: \
`%% get mean voltage and time of UPL sequences` \
`mean_UPL_Volt = zeros(size(idx_UPL,1),1);` \
`for i=1:size(idx_UPL,1)` \
    `mean_UPL_Volt(i) = mean(Voltage_Vector(idx_UPL(i,1):idx_UPL(i,2)));` \
`end` \
`time_UPL = idx_UPL(:,2) - idx_UPL(:,1) + 1;` \
`%% get the mean voltages in the dwell time after each time step` \
`mean_Volt_dwell=Voltage_Vector;` \
`for i=1:length(Voltage_Vector)` \
    `if length(Voltage_Vector) - i + 1 > LPL_dwell_time` \
        `mean_Volt_dwell(i) = mean(Voltage_Vector(i:i+LPL_dwell_time-1));` \
    `else` \
        `mean_Volt_dwell(i) = mean(Voltage_Vector(i:end));` \
    `end` \
`end` \
`%% get all mean voltages in the dwell time before and after the UPL sequence` \
`mean_Volt_before = mean_Volt_dwell(idx_UPL(2:end,1) - LPL_dwell_time);` \
`mean_Volt_after = mean_Volt_dwell(idx_UPL(1:end-1,2) + 1);`

and makes two exceptions in `Line 84 - 94` as explained in _Appendix A-1_: \
`%% Exception First Value at the begin (if UPL is inside dwell time after start)` \
`if isempty(idx_UPL)==0  %If the VC sub-algorithm does not find any UP period` \
    `if idx_UPL(1,1)==1` \
        `mean_Volt_before_1=Parameters.VC.LPL(1,1);` \
   `elseif idx_UPL(1,1)<=LPL_dwell_time` \
        `mean_Volt_before_1=mean(Voltage_Vector(1:idx_UPL(1,1)-1));` \
    `else` \
        `mean_Volt_before_1=mean_Volt_dwell(idx_UPL(1,1) - LPL_dwell_time);` \
    `end` \
    `mean_Volt_before=[mean_Volt_before_1;mean_Volt_before];` \
`end`

and `Line 96 - 103` as explained in _Appendix A-2_: \
`%% Exception Last Value at the end (if UPL is inside dwell time before end)` \
`if isempty(idx_UPL)==0  %If the VC sub-algorithm does not find any UP period` \
    `if idx_UPL(end,2)==length(Voltage_Vector)` \
        `mean_Volt_after(end+1)=Parameters.VC.LPL(1,1);` \
    `else` \
       `mean_Volt_after(end+1)=mean_Volt_dwell(idx_UPL(end,2) + 1);` \
    `end` \
`end`

The CBT (cycle bewertungs table) is created in `Line 119-123`: \
`CBT = zeros(13, length(idx_UPL));` \
`min_Volt_bounds = min(mean_Volt_before,mean_Volt_after);` \
`CBT (1:6,:) = [idx_UPL(:,1)'- LPL_dwell_time; ...` \
    `min_Volt_bounds'; mean_UPL_Volt'; min_Volt_bounds'; ...` \
    `idx_UPL(:,2)' + LPL_dwell_time; time_UPL'];`

Short UPLs and UPLs that have no LPL next to them are deleted `Line 126 - 132`: \
`%% erase short UPL sequences and UPL sequences that have no LPL next to it` \
`hasLPL = mean_Volt_before<=Parameters.VC.LPL(1,1) | mean_Volt_after<=Parameters.VC.LPL(1,1);` \
`isTooShort = time_UPL==1;` \
`CBT = CBT(:,hasLPL & ~isTooShort);` \
`idx_UPL = idx_UPL(hasLPL & ~isTooShort,:);` \
`CBT(1,:) = max(1, CBT(1,:)); % first LPL can not start before idx 1` \
`CBT(5,:) = min(length(Voltage_Vector), CBT(5,:)); % last LPL can not end beyond length of vector` 

New voltage vector is created `Line 134 - 156`: \
`%% create new voltage vector and fulfill CBT` \
`Voltage_Filtered = nan(size(Voltage_Vector,1),1);` \
`for i=1:size(CBT,2)` \
    `startIdx=CBT(1,i);` \
    `endIdx=CBT(5,i);` \
    `LPL_Voltage=min(CBT(2,i),CBT(4,i));` \
    `% put LPL voltage in new vector only if there are no lower preexisting values at each idx` \
   `Voltage_Filtered(startIdx:endIdx)=min(LPL_Voltage,...` \
        `Voltage_Filtered(startIdx:endIdx));` \
    `CBT(7,i) = mean(ChosenCycleTable.RH_Air_In(startIdx:endIdx))./100;` \
    `CBT(8,i) = mean(ChosenCycleTable.Coolant_Temp(startIdx:endIdx))+273.15;` \
`end` \
`% add UPL voltage after all LPL voltages are inside new vector` \
`for i=1:size(CBT,2)` \
    `Voltage_Filtered(idx_UPL(i,1):idx_UPL(i,2)) = CBT(3,i);` \
`end` \
`CBT(9,:) = -0.37+1.37.*CBT(7,:); % k_RH` \
`CBT(10,:) = exp((Parameters.VC.E_a(1,1)/Parameters.VC.R_Gas(1,1)).*((1/Parameters.VC.T_sc(1,1))-(1./CBT(8,:)))); % k_T` \
`CBT(11,:) = exp(Parameters.VC.C_Constant(1,1).*(CBT(3,:)-Parameters.VC.UPL_sc(1,1))); % k_UPL` \
`CBT(12,:) = 0.38+0.29*(CBT(6,:)/(1/Parameters.Additional_Points.Time_Step(1,1))); % k_Dwell (1/Time_Step) - Frequency in Hz` \
`CBT(13,:) = Parameters.VC.k_sc(1,1)*prod(CBT(9:12,:));`

The final tables are created `Line 158 - 160`: \
`%% create final tables` \
`CBT = CBT(:,CBT(6,:)>=(Parameters.VC.Minimum_Time_UPL_In_Seconds(1,1)/Parameters.Additional_Points.Time_Step(1,1))); % time_UPL >= 2s` \
`CBT = CBT(:,CBT(13,:)>=Parameters.VC.Threshold); % critial Degradation`

All found VC cycles are put in a vector `Line 162 - 219`: \
`%% Create VC Output Table - All found VC cycles need to be put in a vector` \
`i = 1;` \
`j = 1;` \
`One_Cycle_Vectors =  ChosenCycleTable([], :);` \
`Cycle_Points = ChosenCycleTable([], :);` \
`Voltage_Cycling_Complete_Filtered = ChosenCycleTable([], :);` \
`for k = 1:size(CBT,2)` \
`Start_Cycle = CBT(1,k);` \
`End_Cycle   = CBT(5,k);` \
`j = 1;` \
`Cycle_Points = ChosenCycleTable([], :);` \
`%UPL sequence is smaller than or equal to 60s - All UPL Points are taken` \
`if  CBT(6,k) <= (60/Parameters.Additional_Points.Time_Step(1,1))` \
`for i = Start_Cycle:End_Cycle` \
`Cycle_Points(j,:) = ChosenCycleTable(i,:);` \
`j = j+1;` \
`end` \
`%UPL sequence is bigger than 60s - Do not take points after UPL reaches 60s` \
`else` \
`for i = Start_Cycle:(End_Cycle-LPL_dwell_time-(CBT(6,k)-(60/Parameters.Additional_Points.Time_Step(1,1)))) %Add all points from the beginning of the cycle until UPL = 60s` \
`Cycle_Points(j,:) = ChosenCycleTable(i,:);` \
`j = j+1;` \
`end` \
`for i = (End_Cycle-LPL_dwell_time+1):End_Cycle %Add the LPL of the cycle, whose UPL exceeds 60s` \
`Cycle_Points(j,:) = ChosenCycleTable(i,:);` \
`j = j+1;` \
`end` \
`end` \
`if k == 1 %If we're analyzing the first cycle - Initialize Voltage_Cycling_Complete_Filtered` \
 `Voltage_Cycling_Complete_Filtered =  Cycle_Points;` \
`else` \
  `One_Cycle_Vectors =  ChosenCycleTable([], :);` \
  `One_Cycle_Vectors =  Cycle_Points;` \
`%Add each analysed cycle to the 'Voltage_Cycling_Filtered_Vectors_Table' array` \
`Voltage_Cycling_Complete_Filtered = cat(1, Voltage_Cycling_Complete_Filtered,One_Cycle_Vectors);` \
`end` \
`end` \
`Voltage_Cycling_Complete_Filtered = table2array(Voltage_Cycling_Complete_Filtered);` \
`%Delete all points that have been identified more than once` \
`[C,ia] = unique(Voltage_Cycling_Complete_Filtered(:,1));` \
`Voltage_Cycling_Complete_Filtered = Voltage_Cycling_Complete_Filtered(ia,:);` \
`VC_Output = Voltage_Cycling_Complete_Filtered;` \
`end`

