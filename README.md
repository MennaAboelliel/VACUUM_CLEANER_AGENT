# 🧹 Vacuum Cleaner AI Agent (BFS vs A* Search)

## 📌 Overview
This project implements an **Intelligent Vacuum Cleaner Agent** using Artificial Intelligence search algorithms.  
The agent operates in a grid-based environment where it must locate and clean dirt efficiently.

Two search strategies are implemented and compared:
- Breadth-First Search (BFS)
- A* Search Algorithm

---

## 🎯 Objective
- Simulate a vacuum cleaner in a 2D grid environment
- Automatically detect and clean dirt
- Compare different AI search strategies
- Evaluate performance based on actions and cost

---

## 🌍 Environment Description
- Grid-based world (e.g., 5x5)
- Randomly placed dirt cells
- Agent starts from a fixed position
- Agent can move:
  - Up
  - Down
  - Left
  - Right

---

## 🧠 Algorithms Used

### 🔹 Breadth-First Search (BFS)
- Explores all possible paths level by level
- Guarantees shortest path in unweighted grid
- Higher memory usage

---

### 🔹 A* Search Algorithm
- Uses heuristic (Manhattan distance)
- More efficient than BFS
- Finds optimal path faster in most cases

---

## 🧩 System Components

### 🟢 VacuumEnvironment
- Creates grid world
- Randomly places dirt
- Handles cleaning and validation

### 🟡 VacuumAgent
- Moves in environment
- Uses BFS or A* for decision making
- Tracks performance score

### 🔵 Pathfinding Functions
- `bfs_find_dirt()`
- `astar_find_dirt()`

---

## 📊 Performance Metric
Agent performance is calculated as:
- +10 for each cleaned cell
- -1 for each movement step

---

## 🔁 Workflow
1. Create environment with random dirt
2. Initialize agent at starting position
3. Choose search algorithm (BFS or A*)
4. Agent searches for nearest dirt
5. Moves step-by-step following path
6. Cleans dirt and updates score
7. Stops when all dirt is cleaned

---

## 📈 Key Features
- AI-based decision making
- Pathfinding comparison (BFS vs A*)
- Grid visualization in console
- Performance tracking system
- Fully automated cleaning process

---

## 🛠️ Technologies Used
- Python 🐍
- NumPy
- heapq (priority queue for A*)
- deque (BFS queue)

---

## 🚀 How to Run
1. Open the notebook in Google Colab or Jupyter
2. Run all cells
3. Watch the agent move and clean the environment

---

## 💡 Key Learnings
- Search algorithms in Artificial Intelligence
- BFS vs A* trade-offs
- Heuristic design (Manhattan distance)
- Agent-based system design
- Grid world simulation

---

## 📌 Future Improvements
- Add multiple agents
- Add obstacles in the environment
- Improve heuristic function
- Add reinforcement learning version (Q-learning)
- Create GUI visualization instead of console output

---

## 👩‍💻 Author
- Developed using Google Colab
- Project Type: Artificial Intelligence / Search Algorithms
- Focus: Intelligent Agent Simulation
