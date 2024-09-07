This sub-algorithm is based on the Paper by: Xi Chen, Jianghai Xu, Chen Yang, Ye Fang, Wenbin Li, Yan Zhang, Zhongmin Wan, Xiaodong Wang,
"Thermodynamic and economic study of PEMFC stack considering degradation characteristic" Energy Conversion and Management,Volume 235,2021,
https://doi.org/10.1016/j.enconman.2021.114016.

The algorithm works by determining a corresponding mean degradation rate ΔUdegr, with the help of a multidimensional function U(t, I) (3.27) and the measured mean cell voltage of the fuel cell stack. If such rate surpasses a user-defined critical voltage degradation rate ΔUdegr_crit, the corresponding Istack(tn) is deemed degradation-inducing and is thus included in the optimized load profile.

