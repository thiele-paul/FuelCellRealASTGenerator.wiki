Welcome to the FuelCellRealASTGenerator wiki!

The function of this algorithm is to optimize load profiles for testing polymer electrolyte membrane (PEM) fuel cells. The load profiles are based on standardized driving cycles in mobile applications. More precisely, the algorithm decreases the length of a load profile while maintaining the same degradation behavior as the original load profile. Like this, a realistic accelerated stress test (AST) for PEM fuel cells used in mobile applications is created.

It consists of four sub-algorithms representing the four modes which are mostly responsible for degradation during operation in mobile applications: voltage cycling, idling conditions, humidity cycling and high load operation. The sub-algorithms analyze each point of the load profile taking the operation conditions as e.g. the temperature and pressure into account and evaluate if the point is degradation-accelerating regarding the respective sub-algorithm. If this is the case the point is included in the resulting AST and if not it is eliminated from the cycle. 

![Algorithm_Overview](https://github.com/user-attachments/assets/8dd31a34-8843-4329-a722-3023f61ee9d8)

A more detailed description of the algorithm's working principle can be found in the corresponding publication (DOI). **Please cite this publication if you use the algorithm in a publication as follows:**

Thiele, P.; Gouveia, L.; Ulrich, O.; Yang, Y.; Wick, M.; Pischinger, S. Realistic accelerated stress tests for PEM Fuel Cells: Operation Condition Dependent Load Profile Optimization. In: Journal of Power Sources XXX.X (2024). DOI: XXX.
