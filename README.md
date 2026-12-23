
# ResQGrid

### Disaster Response, Resource Allocation & Dynamic Route Optimization System

ResQGrid is a disaster-response logistics simulation and decision-support project designed to improve the planning and allocation of emergency resources during disaster situations.

The system simulates a fictional city with road networks, resource depots, emergency incidents, and delivery vehicles. It uses graph algorithms, optimization techniques, and database management to generate feasible relief-delivery plans.

It also supports dynamic replanning when unexpected events occur, such as road closures, vehicle breakdowns, or newly reported incidents.

> **Project Status:** Under Development  
> **Project Type:** Disaster-Response Logistics Simulation

---

## Objectives

- Simulate disaster situations using a configurable city road network.
- Manage emergency incidents and their resource requirements.
- Maintain depot inventory for food, water, and medicine.
- Calculate efficient routes using graph algorithms.
- Allocate limited resources according to demand and availability.
- Assign delivery vehicles while respecting their capacity constraints.
- Recalculate delivery plans when unexpected events occur.
- Compare different resource-allocation and route-planning strategies.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| C (C11/C17) | Graph algorithms and optimization engine |
| Python 3 | Application logic and simulation |
| MySQL 8 | Database and data management |
| Streamlit | Interactive dashboard |
| Folium | Interactive maps |
| ctypes | Python and C integration |
| Pandas | Data processing and analysis |
| Matplotlib | Charts and visualization |
| pytest | Testing |
| Git & GitHub | Version control |

---

## Core Features

### 1. Disaster Management
- Create and manage disaster scenarios.
- Register affected locations.
- Assign incident severity levels.
- Define resource requirements for each incident.

### 2. Resource Management
- Manage food, water, and medicine inventory.
- Track stock availability at different depots.
- Monitor resource demand and shortages.

### 3. Route Optimization
- Represent the city as a weighted road network.
- Calculate shortest travel-time paths.
- Handle road closures and unavailable routes.
- Compare route-planning strategies.

### 4. Vehicle Management
- Maintain a fleet of delivery vehicles.
- Track vehicle weight and volume capacities.
- Assign deliveries while checking vehicle constraints.

### 5. Resource Allocation
- Allocate available resources to emergency incidents.
- Consider demand, inventory, and travel costs.
- Track fulfilled and unmet demand.

### 6. Dynamic Emergency Replanning
- Simulate road closures.
- Simulate vehicle breakdowns.
- Introduce new emergency incidents.
- Recalculate affected delivery plans.
- Compare previous and updated plans.

### 7. Analytics and Reporting
- Display resource fulfillment statistics.
- Track unmet demand.
- Analyze vehicle utilization.
- Compare route distances and travel times.
- Evaluate different optimization strategies.

---

## Algorithms

The planned algorithmic components include:

- Graph representation using Compressed Sparse Row (CSR).
- Binary Min-Heap Priority Queue.
- Dijkstra's Shortest Path Algorithm.
- Multi-source Shortest Path calculations.
- Min-Cost Flow for resource allocation.
- Greedy resource-allocation baseline.
- Clarke-Wright Savings Algorithm for vehicle routing.
- 2-opt local search for route improvement.

The project will also include a feasibility-checking system to ensure that generated plans respect resource availability, vehicle capacity, and road accessibility.

---

## Project Structure

```text
ResQGrid/
│
├── src/
│   ├── c_engine/
│   │   ├── graph.c
│   │   ├── graph.h
│   │   ├── priority_queue.c
│   │   ├── priority_queue.h
│   │   ├── dijkstra.c
│   │   ├── min_cost_flow.c
│   │   ├── vehicle_routing.c
│   │   └── resqgrid.h
│   │
│   └── resqgrid/
│       ├── config.py
│       ├── db.py
│       ├── validation.py
│       ├── city_generator.py
│       ├── engine.py
│       ├── allocation.py
│       ├── planning.py
│       └── simulation.py
│
├── dashboard/
│   ├── app.py
│   ├── pages/
│   ├── maps.py
│   └── charts.py
│
├── database/
│   ├── schema.sql
│   ├── views.sql
│   └── seed.sql
│
├── tests/
│   ├── c/
│   ├── test_graph.py
│   ├── test_engine.py
│   ├── test_allocation.py
│   ├── test_database.py
│   └── test_simulation.py
│
├── scripts/
│   └── build_engine.py
│
├── benchmarks/
├── data/
│   └── city/
├── docs/
├── build/
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Installation and Setup

### Prerequisites

Install the following software:

- Python 3 (64-bit)
- MySQL 8
- MySQL Workbench
- GCC compiler through MSYS2 UCRT64
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ResQGrid.git
cd ResQGrid
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a local `.env` file by copying `.env.example`.

Add your local MySQL credentials and configuration to `.env`.

Never upload your actual `.env` file to GitHub.

### 5. Configure the Database

Create the MySQL database and execute the SQL files in the following order:

1. `database/schema.sql`
2. `database/views.sql`
3. `database/seed.sql`

### 6. Build the C Engine

The C source files will be compiled into a shared Windows DLL using GCC.

The Python application will communicate with the compiled engine through `ctypes`.

### 7. Run the Dashboard

```bash
streamlit run dashboard/app.py
```

---

## Testing

Run the automated tests using:

```bash
pytest
```

Run tests with coverage:

```bash
pytest --cov=src/resqgrid
```

---

## Project Development Approach

The project will be developed incrementally:

1. Environment setup and project foundation.
2. Database design and implementation.
3. Synthetic city and road-network generation.
4. Python application logic.
5. C-based graph algorithms.
6. Python-C integration.
7. Resource allocation and vehicle routing.
8. Interactive dashboard.
9. Dynamic emergency simulation and replanning.
10. Testing, benchmarking, and documentation.

---

## Important Limitations

ResQGrid is an educational simulation and decision-support prototype.

- It uses synthetic disaster scenarios and estimated travel times.
- It does not connect to live emergency services.
- Its optimization algorithms use practical heuristics and do not guarantee globally optimal solutions.
- It is not intended to replace professional emergency-response systems.

---

## Future Improvements

- Support for larger simulated city networks.
- Additional resource-allocation strategies.
- Improved vehicle-routing heuristics.
- More detailed performance benchmarking.
- Enhanced scenario comparison and reporting.

---

## Author

Developed as a Computer Science and Engineering project focused on:

- Data Structures and Algorithms
- C Programming
- Python Development
- Database Management Systems
- Graph Theory
- Optimization
- Simulation and Problem Solving

**ResQGrid — Smarter Planning for Disaster Response.**
