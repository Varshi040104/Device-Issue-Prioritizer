<div align="center">

# 🩺 Device Issue Prioritizer

### Windows Device Health Monitor that detects issues, ranks them by urgency, and suggests fixes

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6)
![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B)
![Tests](https://img.shields.io/badge/Tests-PyTest-green)

</div>

---

## 📌 Overview

Devices constantly produce warnings, crashes, failed updates and performance dips, but not every issue deserves attention first. **Device Issue Prioritizer** reads Windows event logs and system performance data, detects common device issues, **ranks them by severity, frequency and impact**, and suggests a fix for each one.

The goal is simple: show a user or engineer **what to fix first, and why**.

> 🚧 **Status: In Progress.** Version 1 is under active development. See the [Roadmap](#-roadmap) for what is done and what is next.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔎 Issue detection | Finds crashes, failed updates, low disk space, high CPU and memory use, and battery drain |
| 📊 Priority ranking | Scores every issue from 0 to 100 using severity, frequency and impact |
| 🛠️ Fix suggestions | Maps each issue type to a clear recommended action |
| 📈 Dashboard | Streamlit interface that lists issues from most to least urgent |
| ✅ Before and after check | Compares device health before and after a fix to validate improvement |
| 🧪 Sample data mode | Runs on included sample logs, so it works without a Windows machine |

---

## 🧠 How It Works

```mermaid
flowchart LR
    A[Windows Event Logs] --> C[Collector]
    B[Performance Counters<br/>CPU, Memory, Disk, Battery] --> C
    C --> D[Issue Detector<br/>rule based]
    D --> E[Priority Scorer<br/>severity, frequency, impact]
    E --> F[Fix Suggester]
    F --> G[Streamlit Dashboard]
```

1. **Collect** event logs and performance data
2. **Detect** issues using clear, explainable rules
3. **Score** each issue by how urgent it is
4. **Suggest** a fix from a rule table
5. **Display** everything ranked in a dashboard

---

## 🎯 Priority Score

Each issue gets a score from 0 to 100:

```
priority = 100 * (0.5 * severity + 0.3 * frequency + 0.2 * impact)
```

| Factor | Meaning | Range |
|---|---|---|
| Severity | How serious the issue type is (crash is higher than warning) | 0 to 1 |
| Frequency | How often it happened in the chosen time window | 0 to 1 |
| Impact | How much it affects speed, stability or battery | 0 to 1 |

---

## 🧩 Issues Covered in Version 1

| Issue | Source | Example Suggested Fix |
|---|---|---|
| Application crash | Event log | Update or reinstall the app, check the faulting module |
| Failed Windows update | Event log | Retry update, run the update troubleshooter |
| Low disk space | Performance data | Clear temporary files, uninstall unused apps |
| High CPU usage | Performance data | Identify the top process and close or update it |
| High memory usage | Performance data | Close heavy apps, check for memory leaks |
| Battery drain | Performance data | Lower brightness, close background apps, review power plan |

---

## 🛠️ Tech Stack

- **Language:** Python
- **Data collection:** `psutil`, Windows Event Log (PowerShell or `pywin32`)
- **Data handling:** Pandas, NumPy
- **Dashboard:** Streamlit, Plotly
- **Testing:** PyTest
- **Version control:** Git and GitHub

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/Varshi040104/Device-Issue-Prioritizer.git
cd Device-Issue-Prioritizer

# 2. Create a virtual environment and install dependencies
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

# 3. Run with sample data (works on any machine)
python -m src.main --sample

# 4. Launch the dashboard
streamlit run app/dashboard.py
```

To analyze your own Windows device, run `python -m src.main --live` (may need administrator rights to read some logs).

---

## 📁 Project Structure

```
Device-Issue-Prioritizer/
├── app/
│   └── dashboard.py        # Streamlit dashboard
├── src/
│   ├── collector.py        # Reads event logs and performance data
│   ├── detector.py         # Rule based issue detection
│   ├── scorer.py           # Priority scoring
│   ├── fixes.py            # Issue to fix mapping
│   └── main.py             # Command line entry point
├── data/
│   └── sample_logs.csv     # Sample data for testing
├── tests/
│   └── test_scorer.py      # PyTest unit tests
├── requirements.txt
└── README.md
```

---

## 🗺️ Roadmap

- [x] Project idea and design
- [ ] Collector for event logs and performance data
- [ ] Rule based detection for core issue types
- [ ] Priority scoring
- [ ] Fix suggestion table
- [ ] Streamlit dashboard
- [ ] Before and after validation
- [ ] Unit tests with PyTest
- [ ] Screenshots and demo in this README
- [ ] Anomaly detection model (future)
- [ ] RAG based fix suggestions using local LLM (future)
- [ ] C# or C++ collector (future)

---

## 🖼️ Screenshots

_Coming soon, added when the dashboard is complete._

---

## 👩‍💻 Author

**M Varshini**
[LinkedIn](https://www.linkedin.com/in/varshini-m-657073275/) · [GitHub](https://github.com/Varshi040104)

---

<div align="center">
⭐ If you find this project interesting, consider giving it a star.
</div>
