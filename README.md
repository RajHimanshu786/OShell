This project implements a custom shell in C, with the core functionality contained in the file oshell.c. It serves as the main entry point and contains the complete implementation of the shell.
In addition to the core shell, the project includes several supporting files used for evaluating the shell’s performance and reliability across different environments, specifically Linux Bash and Windows PowerShell.

Project Components:

1. Shell Implementation
- shell.c: Main project file containing the complete shell implementation.

2. Testing on PowerShell
- powershell_benchmark_high_process_overhead.c: Benchmarking C code to test process overhead in PowerShell.
- powershell_benchmark.ps1: PowerShell script for performance testing.
- latency_check_powershell.ps1: PowerShell script to measure latency.

3. Testing on Bash
- benchmark.c: Benchmarking code for shell performance.
- latency_check.sh: Shell script to check latency.
- raw_c_benchmark.c: Basic C benchmarking code.
- short_benchmark.c: Short benchmark test in C.

4. Project Report
- project_report.tex: LaTeX source file for the full project report.
- Group_13_Final_Report.pdf: Actual final report for the project in pdf form