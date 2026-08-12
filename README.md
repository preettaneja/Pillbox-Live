<div align="center">

# 💊 Smart Pillbox — IoT Medication Monitoring Dashboard

### An IoT-connected pillbox and live analytics dashboard that tracks whether medication is actually taken

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![ThingSpeak](https://img.shields.io/badge/ThingSpeak-IoT%20Cloud-00A0DF?style=for-the-badge)](https://thingspeak.com/)
[![Altair](https://img.shields.io/badge/Altair-Visualisation-1F77B4?style=for-the-badge)](https://altair-viz.github.io/)
[![Competition](https://img.shields.io/badge/Circuitech-NIIT%20University-6C4AB6?style=for-the-badge)](#-project-context)

</div>

---

## 📖 Overview

Missed doses are one of the most common and most preventable causes of treatment failure. Reminders alone do not solve it, because nobody can tell afterwards whether the pill was actually taken.

**Smart Pillbox** closes that loop. A sensor-equipped pillbox reports every intake event to the cloud, and this **Streamlit dashboard** turns that raw stream into something a patient, a caregiver or a clinician can read at a glance: what was taken, when, how long ago, and how the week is trending.

---

## ✨ Features

| | Feature | Description |
| :--: | :-- | :-- |
| 🔐 | **Protected dashboard** | Login gate in front of the monitoring view |
| 📡 | **Live IoT data** | Intake events are pulled directly from the ThingSpeak cloud channel |
| 📅 | **Day selector** | Inspect any weekday, each mapped to its own sensor channel field |
| 📊 | **Intake timeline** | Bar chart of pill events plotted against the time of day |
| 🧾 | **Daily summary** | Total pills taken, time of the last dose, and hours elapsed since |
| 🔔 | **Alarm status** | Reads the reminder-alarm state reported by the device |
| 🗓️ | **Weekly overview** | Ordered Monday-to-Sunday adherence chart built with Altair |
| 🌏 | **IST time handling** | UTC timestamps from the cloud are converted to India Standard Time |

---

## 🏗️ System Architecture

```text
  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
  │  Pillbox +   │ ───► │  Controller  │ ───► │  ThingSpeak  │ ───► │  Streamlit   │
  │   sensors    │      │   (Wi-Fi)    │      │  IoT channel │      │  dashboard   │
  └──────────────┘      └──────────────┘      └──────────────┘      └──────────────┘
    intake event          publishes to           stores time            visualises
     detected              the cloud              series data          and analyses
```

### Channel field mapping

| Field | Purpose |
| :-- | :-- |
| `field1` – `field7` | Pill intake events for Monday through Sunday |
| `field8` | Reminder alarm status reported by the device |

---

## 🛠️ Tech Stack

| Layer | Technology |
| :-- | :-- |
| **Frontend / App** | Streamlit |
| **Data handling** | Pandas, NumPy |
| **Visualisation** | Streamlit charts, Altair |
| **IoT backend** | ThingSpeak REST API |
| **Networking** | Requests |
| **Time zones** | pytz (UTC to IST conversion) |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or newer
- A ThingSpeak channel receiving data from the pillbox device

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/preettaneja/Pillbox-Live.git
cd Pillbox-Live

# 2. (Recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install streamlit pandas numpy altair requests pytz

# 4. Launch the dashboard
streamlit run new.py
```

The app opens at `http://localhost:8501`.

---

## 🖥️ Using the Dashboard

| Step | Action |
| :--: | :-- |
| 1 | Sign in on the login screen |
| 2 | Pick a weekday to load its intake data |
| 3 | Read the timeline chart to see when doses were taken |
| 4 | Check the daily summary for totals and time since the last dose |
| 5 | Review the weekly chart to spot adherence patterns |

---

## 🔐 Security Note

> The current version keeps the login credentials and the ThingSpeak read key inside the script for demonstration purposes. Before any real deployment, move them into environment variables or a `.streamlit/secrets.toml` file, and rotate any key that has already been committed.

```python
# Recommended pattern
import os
CHANNEL_ID   = os.environ["THINGSPEAK_CHANNEL_ID"]
READ_API_KEY = os.environ["THINGSPEAK_READ_API_KEY"]
```

---

## 🎯 Impact

- **Patients** get a clear record of what they have already taken, which removes double-dosing guesswork.
- **Caregivers** can verify adherence remotely instead of relying on self-reporting.
- **Clinicians** gain objective adherence data to interpret alongside treatment outcomes.

---

## 🎓 Project Context

| | |
| :-- | :-- |
| **Event** | Circuitech |
| **Institution** | NIIT University |
| **Theme** | IoT for healthcare and medication adherence |
| **Deliverable** | Working pillbox prototype plus live monitoring dashboard |

---

## 🗺️ Roadmap

- [ ] Move secrets to environment variables and add a `.env.example`
- [ ] Add a `requirements.txt` for one-command installation
- [ ] Support multiple patients and multiple medications per box
- [ ] Push missed-dose alerts to caregivers over email or SMS
- [ ] Export adherence reports as PDF or CSV for clinical review
- [ ] Add dashboard screenshots and a short demo clip

---

<div align="center">

**Built by [Preet Taneja](https://github.com/preettaneja)** · AI & Data Science, NIIT University

Shared for academic and educational reference.

</div>
