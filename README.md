# UAV-Assisted Wireless Network Optimization

A research project that investigates the optimal deployment of Unmanned Aerial Vehicles (UAVs) as temporary wireless base stations using K-Means clustering and Mixed Integer Linear Programming (MILP). The objective is to maximize user coverage in a simulated wireless communication environment while efficiently utilizing available UAV resources.


## Overview

Wireless networks often experience coverage challenges during emergencies, large-scale events, and temporary capacity surges. UAVs can be rapidly deployed as aerial base stations to provide additional network coverage where traditional infrastructure may be insufficient.

This project combines machine learning and mathematical optimization techniques to determine efficient UAV placement strategies for maximizing network performance.



## Key Features

- Generate customizable wireless network scenarios.
- Simulate users, hotspots, and UAV deployments.
- Cluster users using K-Means clustering.
- Formulate UAV placement as a MILP optimization problem.
- Solve optimization models using Gurobi.
- Evaluate coverage efficiency across different scenarios.
- Export simulation datasets in JSON format.



## Technologies Used

- Python
- NumPy
- Scikit-Learn
- Gurobi Optimizer
- JSON
- Mathematical Optimization (MILP)


## Project Workflow

- Generate network topology.
-  Create user and hotspot distributions.
-   Apply K-Means clustering to group users.
-  Simulate the MILP optimization model.
-  Solve using Gurobi.
-  Determine optimal UAV deployment locations.
-   Analyze network coverage performance.


## Optimization Objective

The model aims to:

- Maximize user coverage.
- Minimize inefficient UAV deployment.
- Improve service availability in high-demand areas.
- Support scalable wireless network planning.



## Applications

- Emergency communication networks.
- Disaster recovery operations.
- Large public events.
- Rural and remote connectivity.
- Temporary network expansion.




## Results

The optimization process identifies UAV deployment locations that provide maximum coverage for clustered user groups while satisfying network constraints.

Performance is evaluated through:
- Coverage percentage
- Number of served users
- UAV utilization efficiency
- Computational runtime


## Future Enhancements

- 3D UAV positioning
- User mobility modeling
- Energy-aware UAV deployment
- Multi-objective optimization
- Real-world geographic datasets
- Interactive visualization dashboard


