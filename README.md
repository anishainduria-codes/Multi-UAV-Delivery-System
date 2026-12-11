Energy-Aware Multi-UAV Delivery Scheduling System

A Python-based simulation of a UAV delivery system that models package feasibility, delivery routes, UAV movement, and a 2D delivery environment.

Project Overview

This project explores how Unmanned Aerial Vehicles (UAVs) can be used for package delivery through a simple simulation environment.

The current implementation focuses on a single UAV, package payload validation, distance calculation, delivery and return routes, and graphical visualization.

It serves as an initial foundation for developing a more advanced multi-UAV delivery and scheduling system.

Features

UAV Management: Models UAV identification, position, payload capacity, battery level, and flight speed.

Package Management: Stores package weight, destination, priority, and delivery status.

Payload Feasibility: Checks whether a package is within the UAV's maximum payload capacity.

Route Generation: Generates outbound and return routes between the base and delivery destination.

Distance Calculation: Calculates Euclidean distance between two coordinates.

2D Visualization: Displays the UAV, delivery base, package destinations, and routes using Matplotlib.

Simulation Report: Summarizes successful deliveries, rejected packages, and total distance travelled.

Technologies Used

Python 3

Matplotlib

Object-Oriented Programming

Git and GitHub

Project Structure

multi-uav-delivery-system/
│
├── main.py
├── uav.py
├── package.py
├── environment.py
└── README.md

Module Description

File

Responsibility

main.py

Controls the simulation workflow

uav.py

UAV class, movement, distance and route calculations

package.py

Package class and payload feasibility

environment.py

2D environment visualization

Installation and Execution

1. Clone the repository

git clone https://github.com/anishainduria-codes/Multi-UAV-Delivery-System.git

2. Navigate to the project directory

cd Multi-UAV-Delivery-System

3. Install the dependency

pip install matplotlib

4. Run the simulation

python3 main.py

Sample Simulation

The current simulation uses:

Parameter

Value

UAV ID

UAV-01

Initial position

(10, 10)

Maximum payload

5 kg

Initial battery

80%

Flight speed

40 km/h

Sample Packages

Package

Weight

Priority

Expected result

P1

1.5 kg

High

Delivered

P2

2.0 kg

Normal

Delivered

P3

6.0 kg

Emergency

Rejected

Future Scope

The project can be extended with:

Multiple UAV coordination.

Battery-aware route planning and energy consumption modelling.

Priority-based package scheduling.

Collision avoidance and path planning.

Dynamic delivery allocation.

More advanced route optimization algorithms.

Current Implementation Status

This version implements single-UAV delivery simulation, payload validation, basic route generation, distance calculation, and 2D visualization.

Multi-UAV coordination, battery consumption modelling, collision avoidance, and priority-based scheduling are planned extensions.

Contributors

Developed as a collaborative project exploring UAV-based delivery systems and simulation.