# Smart Traffic light automation

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Architecture](https://img.shields.io/badge/Design-Modular%20Simulation-0F766E?style=for-the-badge)
![Focus](https://img.shields.io/badge/Domain-Signal%20%26%20Concurrency%20Logic-1D4ED8?style=for-the-badge)

A modular Python simulation exploring intersection traffic flow, signal phase transitions, vehicle dynamics, and semaphore-guided coordination.

## Why This Project Matters
Static, fixed-interval traffic signals often create bottlenecks when traffic demand shifts across lanes or directions. This simulation separates road layout, vehicle behavior, signal states, and synchronization control into distinct Python modules so each layer of intersection logic can be inspected, tested, and refined independently.

## Architecture & Module Breakdown

| Module | Responsibility |
| :--- | :--- |
| `main.py` | Entry point that initializes the simulation environment and drives the main execution loop |
| `road.py` | Models road/lane structure and manages how vehicles are organized and routed |
| `vehicle.py` | Defines vehicle entities, movement steps, and response to road/signal conditions |
| `traffic_light.py` | Encapsulates signal phases, timing intervals, and state transitions |
| `semaphore_control.py` | Coordinates access/synchronization logic across shared intersection resources |

## Core Capabilities
- **Decoupled Simulation Layers:** Keeps traffic environment setup, vehicle movement, signal state management, and semaphore control cleanly separated.
- **Signal-to-Vehicle Interaction:** Connects signal state changes directly with vehicle progression and intersection access rules.
- **Zero Heavy Dependencies:** Built in pure Python so anyone can clone and run it locally without large datasets or GPU setup.

## Getting Started

### 1. Clone the Repository
git clone [https://github.com/Arishta06/smart-traffic-light-automation.git](https://github.com/Arishta06/smart-traffic-light-automation.git)
cd smart-traffic-light-automation

### 2.  Run the Simulation
Run `python main.py` in your terminal.
Future Enhancements
Add customizable traffic density profiles (peak vs. off-peak hours) and emergency-vehicle priority logic.

Export simulation metrics (average wait time, throughput per cycle, phase durations) for visual comparison.

Build an interactive dashboard or 2D grid visualizer to watch signal transitions in real time.
