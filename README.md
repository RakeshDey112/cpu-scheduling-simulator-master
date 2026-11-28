# 🖥️ CPU Scheduling Simulator

A comprehensive, multithreaded desktop application with an intuitive Graphical User Interface (GUI) to simulate, visualize, and benchmark classic Operating System CPU Scheduling algorithms in real-time.

---

## 📌 Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Supported Scheduling Algorithms](#supported-scheduling-algorithms)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & How to Run](#installation--how-to-run)
- [How It Works / User Guide](#how-it-works--user-guide)
- [Performance Metrics](#performance-metrics)
- [Development Team](#development-team)
- [License](#license)

---

## 📖 Overview

The **CPU Scheduling Simulator** is designed to provide students, educators, and developers with an interactive platform to understand how various CPU scheduling policies manage processes in an operating system.

Unlike static text-based simulations, this application uses **Java Swing** and **multithreading** (`Thread`, `Runnable`) to dynamically simulate CPU burst execution, context switching, queue manipulation, and waiting time accumulation with live animated progress bars and real-time metric updates.

---

## ✨ Key Features

- **Interactive GUI**: Sleek dark-mode interface built with Java Swing and AbsoluteLayout.
- **Real-Time Visualization**: Animated progress bars dynamically reflect process execution state (0% to 100%).
- **Multithreaded Simulation Engine**: Independent worker threads (`ComputationThread`) execute jobs concurrently with UI responsiveness.
- **Custom Data Structures**: Native implementations of `MaxPriorityQueue`, `Stack`, and linked-list `Queue` for educational transparency.
- **Comprehensive Analytics**:
  - Live per-process waiting time and burst time tracking.
  - Overall Average Waiting Time ($T_{wait}$).
  - Overall Average Turnaround Time ($T_{turnaround}$).
  - Total Simulation Execution Time.
- **Dynamic Scheduling Policies**: Support for non-preemptive and time-sliced scheduling policies.

---

## ⚙️ Supported Scheduling Algorithms

| Algorithm | Description | Criteria | Preemptive / Non-Preemptive |
| :--- | :--- | :--- | :--- |
| **FCFS** | First-Come, First-Served | Arrival Time | Non-preemptive |
| **Round Robin (RR)** | Time-sliced cyclical execution (Time Quantum = 140ms) | Time Quantum | Preemptive |
| **Priority Scheduling** | Processes executed based on assigned priority levels (Max-Heap) | Priority | Non-preemptive |
| **Shortest Job First (SJF)** | Shortest burst time is scheduled first | Burst Time | Non-preemptive |

---

## 🏗️ System Architecture

```text
+-------------------------------------------------------------+
|                       SchedulingGUI                         |
|   (Algorithm selection, Process count, File input, Credits) |
+------------------------------+------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|                       CalcSimulation                        |
|  (Process monitor, Progress bars, Time displays, Log area)  |
+------------------------------+------------------------------+
                               |
                               v
+-------------------------------------------------------------+
|                        CPUScheduler                         |
|  (Orchestrates job batch, Enqueues to Policy, Joins threads)|
+--------------+---------------+---------------+--------------+
               |               |               |
               v               v               v
         [FCFSPolicy] [RoundRobinPolicy] [PriorityPolicy]
               |               |               |
               +---------------+---------------+
                               |
                               v
+-------------------------------------------------------------+
|                      ComputationThread                      |
|       (Simulates CPU execution, decrements burst times,      |
|           updates progress bars, releases CPU locks)        |
+-------------------------------------------------------------+
```

---

## 📁 Project Structure

```text
CPU_Scheduling_Simulator_Master/
├── pom.xml                               # Maven project configuration & dependencies
├── README.md                             # Project documentation
├── .gitignore                            # Git ignore rules
├── src/
│   └── main/
│       └── java/
│           ├── SchedulingGUI.java        # Main launcher & welcome screen
│           ├── SchedulingGUI.form        # NetBeans GUI form for main window
│           ├── CalcSimulation.java       # Simulation dashboard & metric display
│           ├── CalcSimulation.form       # NetBeans GUI form for dashboard
│           ├── CPUScheduler.java         # Central scheduling dispatcher thread
│           ├── ComputationThread.java    # Per-job CPU computation worker thread
│           ├── TitleThread.java          # Animated UI title thread
│           ├── Scheduler.java            # Generic scheduler interface
│           ├── FCFSPolicy.java           # First-Come First-Served implementation
│           ├── RoundRobinPolicy.java     # Round Robin implementation
│           ├── PriorityPolicy.java       # Priority queue policy implementation
│           ├── Job.java                  # Process model (PID, Arrival, Burst, Wait)
│           ├── MaxPriorityQueue.java     # Binary Max-Heap implementation
│           ├── Node.java                 # Generic linked node
│           ├── Stack.java                # Custom stack structure
│           ├── AbsoluteLayout.java       # Swing AbsoluteLayout manager
│           ├── AbsoluteConstraints.java  # Layout constraint descriptor
│           ├── dark-abstract2.jpg        # GUI background asset
│           ├── dark-abstract-tech...jpg  # GUI background asset
│           └── planning.ico              # Application icon
```

---

## 📋 Prerequisites

Before running the project, ensure you have:
- **Java Development Kit (JDK)**: Version 8, 11, 15, 17, or 21 installed.
- **Apache Maven** (optional, recommended for build automation): 3.6+
- Any Java IDE such as **IntelliJ IDEA**, **NetBeans**, or **Eclipse** (or terminal execution).

Verify your Java installation:
```bash
java -version
javac -version
```

---

## 🚀 Installation & How to Run

### Method 1: Run with Maven (Recommended)

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd CPU_Scheduling_Simulator_Master
   ```

2. **Compile the project:**
   ```bash
   mvn clean compile
   ```

3. **Run the application:**
   ```bash
   mvn exec:java -Dexec.mainClass="SchedulingGUI"
   ```

4. **Package into an executable JAR:**
   ```bash
   mvn package
   java -jar target/CPUSchedulingSimulation-1.0-SNAPSHOT.jar
   ```

---

### Method 2: Compile & Run via CLI (Standard javac / java)

```bash
cd src/main/java
javac -cp . SchedulingGUI.java
java -cp . SchedulingGUI
```

---

### Method 3: Run from IDE (IntelliJ IDEA / NetBeans / Eclipse)

1. Open IDE and select **Open Project** -> select folder `CPU_Scheduling_Simulator_Master`.
2. Allow Maven to import dependencies (NetBeans `AbsoluteLayout`).
3. Locate `src/main/java/SchedulingGUI.java`.
4. Right-click and choose **Run 'SchedulingGUI.main()'**.

---

## 🕹️ How It Works / User Guide

1. **Launch Application**: The main menu appears with animated title effects.
2. **Select Algorithm**: Choose from `FCFS`, `Round Robin`, `Shortest Job First`, or `Priority Scheduling` from the dropdown.
3. **Choose Input Method**:
   - Provide a file with process arrival and burst times, OR
   - Enter the number of processes (e.g., 5, 8, 10) to generate random job batches.
4. **Start Simulation**: Click **Next** to open the real-time simulation window.
5. **Observe Execution**:
   - Visual progress bars fill up as each process executes on the CPU.
   - Process IDs transition through ready and execution states.
   - Dynamic counter outputs remaining burst time and elapsed waiting time.
6. **Analyze Output**: Once all jobs terminate, check the summarized:
   - **Average Waiting Time**
   - **Average Turnaround Time**
   - **Total Execution Time**

---

## 📊 Performance Metrics

The simulator evaluates scheduling efficiency using standard OS evaluation formulas:

- **Turnaround Time ($TAT$)**:
  $$TAT = \text{Completion Time} - \text{Arrival Time}$$
- **Waiting Time ($WT$)**:
  $$WT = TAT - \text{Burst Time}$$
- **Average Waiting Time**:
  $$\text{Average } WT = \frac{1}{n} \sum_{i=1}^{n} WT_i$$
- **Average Turnaround Time**:
  $$\text{Average } TAT = \frac{1}{n} \sum_{i=1}^{n} TAT_i$$

---

## 👥 Development Team

This project was developed by:

- **Parthasarathi Singh** (2201020101)
- **Rakesh Dey** (2201020112)
- **Sagar Kumar Behera** (2201020116)
- **Gurudatta Mohanty** (2201020715)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE) for academic and educational purposes.
