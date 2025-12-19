# linux-system-monitoring-toolkit
A Bash-based Linux system monitoring toolkit that tracks CPU load, memory usage, and disk utilization using native Linux commands. Built as part of a 100-Day Linux Challenge.
# Linux System Monitoring Toolkit

## 📊 Project Overview

The **Linux System Monitoring Toolkit** is a Bash-based project designed to monitor the health of a Linux system by tracking **CPU load, memory usage, and disk utilization** using native Linux commands.

This project was built as part of a **100-Day Linux Challenge** with the goal of developing strong foundational Linux administration and scripting skills.

---

## 🎯 Project Goals

* Understand how Linux reports system health metrics
* Practice using native Linux monitoring commands
* Build reusable Bash scripts
* Learn modular script design
* Lay the foundation for future automation and alerting

---

## 🛠 Tools & Technologies

* **Bash** (Shell scripting)
* **Linux system utilities**:

  * `uptime` – CPU load monitoring
  * `free` – Memory usage monitoring
  * `df` – Disk usage monitoring

---

## 📁 Project Structure

```text
linux-system-monitoring-toolkit/
├── cpu_check.sh
├── memory_check.sh
├── disk_check.sh
├── system_monitor.sh
└── README.md
```

---

## 📜 Script Descriptions

### `cpu_check.sh`

* Displays current CPU load using the `uptime` command
* Helps identify CPU stress on the system

### `memory_check.sh`

* Displays memory usage using `free -h`
* Shows used and available RAM

### `disk_check.sh`

* Displays disk usage using `df -h`
* Helps prevent disk-full issues

### `system_monitor.sh`

* Aggregates CPU, memory, and disk checks into a single script
* Provides a centralized view of system health

---

## ▶️ How to Run

Make all scripts executable:

```bash
chmod +x *.sh
```

Run the main monitoring script:

```bash
./system_monitor.sh
```

---

## 📌 Current Status

This version of the project focuses on **manual execution** of monitoring scripts to establish a strong understanding of Linux system metrics and Bash scripting.

---

## 🚀 Planned Enhancements

* Automate execution using `cron`
* Add logging to store historical system metrics
* Implement threshold-based alerts
* Extend monitoring to cloud environments (AWS EC2)

---

## 🧠 Skills Demonstrated

* Linux system monitoring fundamentals
* Bash scripting
* Resource utilization analysis
* Modular script design
* Command-line proficiency

---

## 📚 Learning Context

This project is part of a structured **100-Day Linux Challenge**, progressing from beginner to intermediate Linux administration concepts.

---

## ✅ Author
Julian Flemons 
**Julian Flemons**
Aspiring Linux, Cloud, and Data Engineer
