The RH cycling sub-algorithm is based on a research paper published by Lai et al. DOI: 10.1115/1.2971045

In Lai et al’s research paper, three distinct hydration rates (0.1, 0.2, 0.6) are considered. For each of these hydration rates, three different RH swings between a specific λmin and λmax = 12 are calculated, as can be seen in figure 13. 

<img src="https://github.com/user-attachments/assets/0032fe5d-0bae-4363-9f52-cbf674895fcf" alt = "drawing" width="600"/>

By fitting the points found in fig.13 of Lai et al’s paper with polynomial functions, a polynomial fit of each of the three considered curves is established with which the tensile stresses in the membrane can be calculated.

* Equation 3.16: `Polynomial_0_1_12 = @(x)((Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_1_12(1,1))*(x).^2 +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_1_12(1,2))*(x) +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_1_12(1,3)));`

* Equation 3.17: `Polynomial_0_2_12 = @(x)((Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_2_12(1,1))*(x).^2 +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_2_12(1,2))*(x) +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_2_12(1,3)));`

* Equation 3.18: `Polynomial_0_6_12 = @(x)((Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_6_12(1,1))*(x).^2 +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_6_12(1,2))*(x) +(Parameters.RH_Cycling.Fit_Curve_Polynomials.Fit_0_6_12(1,3)));`

Boundary conditions are declared:
* Equation 3.20 & 3.21: `Stress_Curve_0_0_fit_Calculated(k,1) = 0;`

The code now loops over each driving cycle point and calculates the membrane tensile stresses.
By fitting the calculated tensile stresses to the polynomials, a multivariate model can be established.

* Figure 4: `Membrane_Tensile_Stress(k,1) = Fit_Membrane_Tensile_Stress_Lin_Function(1,1).*Del_Lambda(k,1)+Fit_Membrane_Tensile_Stress_Lin_Function(1,2);`

![image](https://github.com/user-attachments/assets/2fc86ed2-2a46-46ac-bff4-34527c9c8563)

The code now loops over the `Membrane_Tensile_Stress` vector, if a calculated tensile stress is equal to or higher than the user-defined tensile stress threshold σ_crit, then the respective current load point is considered degradation-inducing and is thus included in the optimized load profile.


