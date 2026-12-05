<p align="center">
  <img src="assets/repo-banner.png" alt="CPU Scheduling Simulator banner" width="100%">
</p>

# CPU Scheduling Simulator
ff ghhhgjh
A desktop application for learning and comparing CPU scheduling algorithms. Built with Python and PyQt6, it provides process configuration, step-by-step simulation, Gantt charts, performance metrics, algorithm comparison, and import/export tools.

## Goal

The project makes operating-system CPU scheduling behavior easier to understand through visual simulation. It calculates completion, turnaround, waiting, and response times while demonstrating ready-queue changes, arrivals, preemption, idle time, and context switches.

## Implemented CPU Schedulers

| Algorithm | Key | Type | Description |
|---|---|---|---|
| First Come First Serve | `FCFS` | Non-preemptive | Executes arrived processes in arrival order. |
| Shortest Job First | `SJF` | Non-preemptive | Runs the arrived process with the shortest burst time next. |
| Shortest Remaining Time First | `SRTF` | Preemptive | Continuously runs the process with the least remaining burst time. |
| Longest Job First | `LJF` | Non-preemptive | Runs the arrived process with the longest burst time next. |
| Longest Remaining Time First | `LRTF` | Preemptive | Continuously runs the process with the greatest remaining burst time. |
| Round Robin | `RR` | Preemptive | Uses a fixed time quantum and processes jobs in circular order. |
| Priority Scheduling | `PRIO_NP` | Non-preemptive | Runs the highest-priority arrived process to completion. |
| Priority Scheduling | `PRIO_P` | Preemptive | Runs the highest-priority process and allows a higher-priority arrival to preempt it. |
| Priority + Round Robin | `PRIO_RR` | Preemptive | Uses priority across groups and Round Robin for processes with equal priority. |
| Highest Response Ratio Next | `HRRN` | Non-preemptive | Selects the process with the highest `(waiting time + burst time) / burst time` ratio. |
| Multilevel Queue | `MLQ` | Queue-based | Assigns processes to fixed queues and uses a configured scheduling policy for each queue. |

Priority convention, priority aging, context-switch time, quantum, queue configuration, and other algorithm-specific options are configurable in the application.

## Features

- Enter, edit, add, delete, duplicate, clear, and randomly generate processes.
- Import process data from Excel (`.xlsx`) or CSV (`.csv`).
- Download an Excel process template.
- Run one algorithm or compare all 11 algorithms.
- Display Gantt charts in the main window or in a separate window.
- Replay scheduling decisions step by step.
- View waiting, turnaround, completion, response, utilization, throughput, idle time, and context-switch metrics.
- Export reports to Excel or CSV and export Gantt charts to PNG.
- Switch between light and dark themes.

## Screenshots

### FCFS in Light Mode

![FCFS light mode](assets/fcfs-light-mode.png)

The main FCFS view presents algorithm settings, process configuration, Gantt chart visualization, performance metrics, and the detailed results table in the light theme.

### Dark Mode

![Dark mode](assets/dark-mode.png)

Switch between light and dark themes to use the simulator in either interface style. The dark theme provides the same scheduling, chart, process, and comparison controls with a low-light appearance.

### Detailed FCFS Summary

![FCFS summary](assets/fcfs-summary.png)

The summary view explains the overall execution order and provides process-by-process details about completion, turnaround, waiting, and response results.

### Step-by-Step Execution

![FCFS step-by-step replay](assets/fcfs-steps.png)

Step-by-step mode lets you replay the simulation decision by decision. Each step shows the running process, ready queue, remaining burst times, context switches, and the reason for the scheduling outcome.

### Gantt Chart Export

![Gantt chart PNG export](assets/gantt-png.png)

The Gantt chart can be exported as a PNG image using a standard save dialog for use in reports, presentations, or coursework.

### Algorithm Comparison

![Algorithm comparison](assets/comparisons.png)

The comparison feature ranks all supported algorithms by selectable metrics such as average turnaround time, waiting time, response time, CPU utilization, or context switches.

### CSV Export

![CSV export](assets/export-csv.png)

Simulation results can be exported to CSV, making the process metrics and scheduling results available for spreadsheets and further analysis.

## Requirements

- Windows, Linux, or macOS
- Python 3.10 or newer
- PyQt6
- openpyxl
- matplotlib

## Installation

From a terminal, open the project directory:

```bash
cd CPU-Scheduling-Simulator-main
