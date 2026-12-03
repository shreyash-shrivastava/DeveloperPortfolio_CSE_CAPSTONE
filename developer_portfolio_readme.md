# 🚀 Developer Portfolio — CS Fundamentals & Career Pathways Lab

[![B.Tech CSE](https://img.shields.io/badge/B.Tech-CSE-blue.svg)](#)
[![Institution](https://img.shields.io/badge/K.R.%20Mangalam%20University-Gurugram-teal.svg)](#)
[![Tech Stack](https://img.shields.io/badge/Focus-Linux%20%7C%20Bash%20%7C%20Git%20%7C%20Python%20%7C%20APIs-orange.svg)](#)

A centralized repository bringing together foundational exercises in **Linux system administration, Bash shell scripting, Git version control, REST API integration, and developer career readiness**. Built as part of the **CS Fundamentals & Career Pathways Lab (CSE103)**.

---

## 📁 Repository Structure

| Section / Directory | Course Outcome | Description & Key Topics |
| :--- | :---: | :--- |
| **[`Linux/`](Linux/)** | **Q1 / CO1** | System profile collection, hardware/OS diagnostics, file system navigation, and core CLI command practice. |
| **[`ShellScripts/`](ShellScripts/)** | **Q2 / CO2** | Bash scripting fundamentals: variables, conditional logic, loops, functions, debugging (`shellcheck`), and safe file automation. |
| **[`API/`](API/)** | **Q3 / CO3** | Python REST API client development, HTTP requests, and JSON payload parsing/manipulation. |
| **[`Portfolio/`](Portfolio/)** | **Q4 / CO4** | Career development assets, including a professional resume draft, developer profile checklist, and a 6-semester learning roadmap. |
| **[`Screenshots/`](Screenshots/)** | **Evidence** | Verification checklist and organized terminal/UI output captures demonstrating genuine execution. |

---

## 🛠️ Prerequisites

To run the scripts and exercises in this repository, ensure your environment has:
* **OS:** Linux (Ubuntu/Debian recommended) or **Windows Subsystem for Linux (WSL2)**
* **Shell:** Bash (`v4.0+`)
* **Python:** Python `3.8` or higher
* **Tools:** `git`, `curl`, `jq` (optional, for CLI JSON inspection)

---

## ⚡ Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shreyash-shrivastava/DeveloperPortfolio.git
   cd DeveloperPortfolio
   ```

2. **Run the starter implementations from the repository root:**
   ```bash
   # 1. Generate a system health and hardware profile report
   bash Linux/system_report.sh

   # 2. Execute the automated number analysis shell script
   bash ShellScripts/number_report.sh 5

   # 3. Fetch and parse live JSON data via Python
   python3 API/fetch_api.py
   ```

> **Note:** Refer to the individual `README.md` files inside each subdirectory for detailed instructions, expected outputs, and customization guidelines.

---

## 📝 Submission & Verification Guidelines

* **Authentic Execution:** The provided scripts and API clients are starter implementations. Execute them locally in your own environment and capture genuine terminal outputs before final submission.
* **System & Profile Evidence:** System diagnostics (`Linux/`) and developer profile screenshots (`Portfolio/`) must accurately reflect your personal machine and accounts. Review and update the resume draft prior to publishing.
* **Lab Submission Summaries:** Reference summaries for the [six supplied lab PDFs](Screenshots/LabSummaries/) are archived with personal identification redacted. Because these summaries only index referenced files, ensure you attach your original screenshots and raw command outputs separately.

---

## 👨‍💻 Author

**Shreyash Shrivastava**  
*B.Tech Computer Science & Engineering | K.R. Mangalam University, Gurugram*  
*Focus Areas: AI, Robotics, Autonomous Systems, Linux & Cloud Development*