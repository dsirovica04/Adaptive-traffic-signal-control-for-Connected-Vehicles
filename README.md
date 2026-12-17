# Adaptive Traffic Signal Control for Connected Vehicles

## Project Overview

This project focuses on the development of an adaptive traffic signal control system for signalized intersections using Connected Vehicle (CV) technology.

The system was developed in **C#** and integrated with **PTV Vissim** through its COM interface. Its purpose was to monitor traffic conditions and adjust traffic signal control based on traffic information obtained from the simulation environment.

The project was developed as part of a undergraduate thesis in Intelligent Transport Systems at the Faculty of Transport and Traffic Sciences, University of Zagreb.

## Technologies Used

- **C#** – Development of the adaptive traffic control algorithm.
- **Microsoft Visual Studio 2022** – Development environment.
- **PTV Vissim** – Microscopic traffic simulation.
- **COM Interface** – Communication between the C# application and PTV Vissim.

## Simulation Environment

The simulation model represents a road network in **Zaprešić, Croatia**, covering the Jarek–Bistra area.

The network consists of three intersections:
- Two signalized intersections.
- One roundabout.

The simulation was conducted over a period of 3,600 seconds (one hour).

Traffic conditions were monitored at 300-second intervals to provide input for the adaptive traffic signal control algorithm.

## Adaptive Traffic Signal Control

The developed system uses traffic information obtained through the PTV Vissim COM interface.

The adaptive control algorithm applies predefined thresholds and decision-making rules to evaluate traffic conditions and adjust signal control accordingly.

The main objective was to investigate whether the use of Connected Vehicle data could improve traffic performance compared to conventional fixed-time signal control.

## Simulation Scenarios

The evaluation consisted of two control approaches:

1. **Fixed-Time Traffic Signal Control** – Conventional traffic signal operation.
2. **Adaptive Traffic Signal Control** – Signal control based on traffic conditions and Connected Vehicle information.

Ten simulation scenarios with different Connected Vehicle penetration rates were evaluated under both control approaches.

## Simulation Results

The performance of both control approaches was evaluated using the **Total Travel Time (TravTmTot(All))** indicator.

| Control Approach | Total Travel Time |
|---|---:|
| Fixed-Time Control | 283,553 |
| Adaptive Control | 284,912 |

The simulation results showed that the adaptive control system did not achieve an improvement in total travel time compared to fixed-time control in the tested scenarios.

The adaptive approach produced approximately 0.48% higher total travel time.

These findings highlight the importance of further development, calibration and evaluation of adaptive traffic signal control algorithms.

## Project Structure

The repository includes a ZIP archive containing the organized C# source code and the PTV Vissim simulation model.

## Future Improvements

Potential directions for further development include:

- Refinement of adaptive control thresholds and decision-making rules.
- Improved utilization of Connected Vehicle data.
- Further calibration of traffic signal timing.
- Evaluation under additional traffic demand scenarios.
- Comparison using additional traffic performance indicators.

## Author

**David Sirovica**

Master's Student – Intelligent Transport Systems  
Faculty of Transport and Traffic Sciences  
University of Zagreb

## Screenshots

### Traffic Network Overview

The PTV Vissim simulation model representing the road network in Zaprešić, Croatia.

![Network Overview](Screenshots/network-overview.png)

### 3D Traffic Simulation

A 3D visualization of a signalized intersection within the simulation environment.

![Signalized Intersection](Screenshots/signalized-intersection-3d.png)
