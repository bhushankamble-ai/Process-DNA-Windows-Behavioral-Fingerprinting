# 🧬 Process DNA — Windows Application Behavioral Fingerprinting System

**Process DNA** is an Operating Systems telemetry, behavioral fingerprinting, and drift-detection framework built natively for Windows 11. It combines a high-performance **C++17 Windows System Programming Engine** (leveraging Win32 APIs and Event Tracing for Windows) with a **Python Analytics & Visualization Pipeline** to capture how applications interact with the Windows kernel, convert resource usage into normalized numerical vectors, and detect behavioral anomalies across executions.

---

## 📋 Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Automated End-to-End Pipeline](#automated-end-to-end-pipeline)
3. [Operating System Concepts Demonstrated](#operating-system-concepts-demonstrated)
4. [Repository Structure](#repository-structure)
5. [Prerequisites & Environment Setup](#prerequisites--environment-setup)
6. [Compilation Instructions (MSVC x64)](#compilation-instructions-msvc-x64)
7. [Execution Guide](#execution-guide)
8. [Controlled Workload Experiments](#controlled-workload-experiments)
9. [Limitations & Scope](#limitations--scope)

---

## 🏗️ Architecture Overview

+-------------------------------------------------------------------+
|                     TARGET WINDOWS APPLICATION                    |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               C++17 WINDOWS MONITORING ENGINE (x64)               |
|  - Process Collector (ToolHelp32 Snapshots)                       |
|  - Resource & Harness Profiler (Psapi, GetProcessTimes, I/O)      |
|  - ETW Real-Time Kernel Consumer (StartTrace, TDH Payload Parser) |
+-------------------------------------------------------------------+
                                  |
                         Structured JSON Telemetry
                                  v
+-------------------------------------------------------------------+
|                  PYTHON BEHAVIORAL ANALYTICS ENGINE               |
|  - Time-Normalized Feature Extraction (Rates & Bounds)            |
|  - Log1p Vector Scaling & Fingerprint Generation                  |
|  - Cosine Similarity & Feature-Level Drift Analysis               |
+-------------------------------------------------------------------+
                                  |
                         Normalized Feature Vectors
                                  v
+-------------------------------------------------------------------+
|                  INTERACTIVE STREAMLIT DASHBOARD                  |
|  - Execution Comparison, Drift Alerts & Plotly Vector Charts      |
+-------------------------------------------------------------------+

## ⚡ Automated End-to-End Pipeline

run_all.ps1 (PowerShell Orchestrator)
   │
   ├──► 1. Invokes auto_profiler.exe <ExecID> <AppName> <TargetExe>
   │         ├── Spawns target via CreateProcessW() (zero attachment race)
   │         ├── Polls Working Set, Threads & Modules every 100ms
   │         ├── Reads final CPU times, Peak RAM & I/O counters post-exit
   │         └── Serializes telemetry to data/raw/<ExecID>.json
   │
   ├──► 2. Invokes python analyzer/fingerprint.py --input data/raw/<ExecID>.json
   │         └── Outputs Log1p vector to data/fingerprints/<ExecID>_fingerprint.json
   │
   └──► 3. Launches streamlit run analyzer/dashboard.py on http://localhost:8501


🧠 Operating System Concepts Demonstrated

Process & Thread Management: Inspects kernel EPROCESS and ETHREAD accounting metadata via CreateToolhelp32Snapshot, Process32FirstW, and Thread32First.

Kernel Handles & RAII: Manages opaque OS kernel handles (HANDLE) safely using C++ Resource Acquisition Is Initialization (RAII) wrappers to prevent handle leaks.

Security Boundaries & WOW64: Enforces access-right validation (PROCESS_QUERY_INFORMATION | PROCESS_VM_READ), handles ERROR_ACCESS_DENIED (5) on protected system processes, and crosses the 32-bit/64-bit WOW64 boundary via native x64 compilation and EnumProcessModulesEx.

Virtual Memory & Demand Paging: Distinguishes physical RAM occupancy (Working Set) from virtual address guarantees (Committed Memory / Pagefile Usage) and demonstrates page-fault allocation via VirtualAlloc.

CPU Accounting & Scheduling: Separates User Mode execution time from Kernel Mode system-call overhead using GetProcessTimes (100-nanosecond FILETIME intervals).

I/O Accounting: Tracks process-level I/O Request Packet (IRP) read/write operation counts and byte transfer volumes via GetProcessIoCounters.

Event-Driven Kernel Tracing (ETW): Implements a real-time ETW Controller, Provider enabler (Microsoft-Windows-Kernel-Process), and Consumer using StartTraceW, EnableTraceEx2, OpenTraceW, ProcessTrace, and the Trace Data Helper (TDH) API to decode raw binary event payloads.


📁 Repository Structure

ProcessDNA/
├── collector/
│   ├── process_collector.cpp    # System-wide process snapshot enumerator (ToolHelp32)
│   ├── resource_monitor.cpp     # Single-PID memory, CPU, I/O, module & thread inspector
│   ├── etw_collector.cpp        # Real-time ETW kernel trace consumer with TDH decoding
│   └── auto_profiler.cpp        # Automated child-process harness & JSON telemetry exporter
│
├── analyzer/
│   ├── fingerprint.py           # Time-normalization & Log1p behavioral vector generator
│   ├── compare.py               # CLI Cosine Similarity & per-feature drift analyzer
│   └── dashboard.py             # Interactive Streamlit & Plotly visualization dashboard
│
├── experiments/
│   ├── memory_workload.cpp      # Allocates & touches 500 MB via VirtualAlloc (Page Fault test)
│   ├── file_workload.cpp        # Performs 50 cycles of 1 MB file create/write/read/delete
│   ├── thread_workload.cpp      # Spawns 15 concurrent compute threads via CreateThread
│   └── process_workload.cpp     # Spawns 5 child processes via CreateProcessW
│
├── data/
│   ├── raw/                     # Raw JSON execution telemetry files
│   └── fingerprints/            # Standardized Log1p behavioral fingerprint vectors
│
├── reports/                     # Exported analysis reports and screenshots
├── run_all.ps1                  # One-click PowerShell automated end-to-end pipeline
└── README.md                    # Project documentation


⚙️ Prerequisites & Environment Setup

Operating System: Windows 11 (x64)
Compiler: Microsoft Visual C++ (cl.exe) via Visual Studio 2022 or Build Tools for Visual Studio 2022 (Desktop development with C++ workload)
Terminal: x64 Native Tools Command Prompt for VS 2022 (must be launched as Administrator for ETW tracing)
Python: Python 3.10+ Install the required Python packages: pip install streamlit plotly pandas numpy


🔨 Compilation Instructions (MSVC x64)

Open the Start Menu, search for x64 Native Tools Command Prompt for VS 2022, right-click it, and select Run as administrator.
Navigate to the project root directory:

DOS
cd C:\Users\<YourUsername>\Desktop\ProcessDNA

Compile all C++ collectors, the automated profiler harness, and the workload generators:

DOS
cl.exe /EHsc /std:c++17 /W4 collector\process_collector.cpp /link /out:collector\process_collector.exe
cl.exe /EHsc /std:c++17 /W4 collector\resource_monitor.cpp Psapi.lib /link /out:collector\resource_monitor.exe
cl.exe /EHsc /std:c++17 /W4 collector\etw_collector.cpp tdh.lib advapi32.lib /link /out:collector\etw_collector.exe
cl.exe /EHsc /std:c++17 /W4 collector\auto_profiler.cpp Psapi.lib /link /out:collector\auto_profiler.exe
cl.exe /EHsc /std:c++17 /W4 experiments\memory_workload.cpp /link /out:experiments\memory_workload.exe
cl.exe /EHsc /std:c++17 /W4 experiments\file_workload.cpp /link /out:experiments\file_workload.exe
cl.exe /EHsc /std:c++17 /W4 experiments\thread_workload.cpp /link /out:experiments\thread_workload.exe
cl.exe /EHsc /std:c++17 /W4 experiments\process_workload.cpp /link /out:experiments\process_workload.exe


🚀 Execution Guide

Run all four controlled workloads, automatically capture their JSON telemetry via auto_profiler.exe, generate normalized fingerprint vectors, and launch the interactive Streamlit dashboard in a single command:

DOS
powershell -ExecutionPolicy Bypass -File .\run_all.ps1

Once completed, open http://localhost:8501 in your browser to compare executions and inspect behavioral drift.


🧪 Controlled Workload Experiments
+-------------------+----------------------+------------------------+----------------------------------------------------------+
| Experiment        | Executable           | OS Subsystem Stressed  | Expected Behavioral Drift                                |
+-------------------+----------------------+------------------------+----------------------------------------------------------+
| Memory Workload   | memory_workload.exe  | Virtual Memory Manager | Commits & faults 500 MB via VirtualAlloc; sharp spike in |
|                   |                      |                        | peak_memory_kb (~515 MB Working Set).                    |
+-------------------+----------------------+------------------------+----------------------------------------------------------+
| File I/O Workload | file_workload.exe    | Windows I/O Manager    | 50 cycles of 1 MB write/read/delete; sharp spike in      |
|                   |                      |                        | io_read_rate_bps, io_write_rate_bps, and                 |
|                   |                      |                        | file_event_rate.                                         |
+-------------------+----------------------+------------------------+----------------------------------------------------------+
| Thread Workload   | thread_workload.exe  | CPU Thread Scheduler   | Spawns 15 concurrent worker threads; sharp spike in      |
|                   |                      |                        | thread_count and cpu_usage_rate.                         |
+-------------------+----------------------+------------------------+----------------------------------------------------------+
| Process Workload  | process_workload.exe | Process Manager & ETW  | Spawns 5 child ping.exe instances via                    |
|                   |                      |                        | CreateProcessW; triggers real-time ETW Start/Stop        |
|                   |                      |                        | kernel events.                                           |
+-------------------+----------------------+------------------------+----------------------------------------------------------+


⚠️ Limitations & Scope
ETW Coverage Boundaries: The ETW consumer subscribes specifically to Microsoft-Windows-Kernel-Process for process lifecycle telemetry. It does not hook raw SSDT system calls or capture every file/network packet at the driver filter level.

UWP / Packaged App Lifecycle: Modern Windows 11 packaged applications (e.g., UWP Notepad/Calculator) use suspended background host processes; resuming a suspended UWP process does not always trigger a fresh Win32 process-creation event.

Anomaly vs. Malware: High behavioral drift (low Cosine Similarity) indicates a statistically significant change in workload or execution state—not proof of malicious intent.
