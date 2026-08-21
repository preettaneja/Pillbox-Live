# Smart Pillbox — IoT Medication Monitoring Dashboard

An IoT-connected pillbox and live Streamlit dashboard that tracks whether medication is actually taken.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/ThingSpeak-IoT%20Cloud-00A0DF?style=flat-square" alt="ThingSpeak">
  <img src="https://img.shields.io/badge/Pandas-Data-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Altair-Visualisation-1F77B4?style=flat-square" alt="Altair">
</p>

## Overview

Missed doses are one of the most common and most preventable causes of treatment failure. Reminders alone do not solve the problem, because nobody can tell afterwards whether the pill was actually taken.

**Smart Pillbox** closes that loop. A sensor-equipped pillbox reports every intake event to the cloud, and this Streamlit dashboard turns that raw stream into something a patient, a caregiver, or a clinician can read at a glance: what was taken, when, how long ago, and how the week is trending.

- **Patients** get a clear record of what they have already taken, which removes double-dosing guesswork.
- **Caregivers** can verify adherence remotely instead of relying on self-reporting.
- **Clinicians** gain objective adherence data to interpret alongside treatment outcomes.

## Features

- **Protected dashboard** — a login gate sits in front of the monitoring view.
- **Live IoT data** — intake events are pulled directly from a ThingSpeak cloud channel over its REST API.
- **Date selector** — inspect any date; each weekday is mapped to its own sensor channel field.
- **Intake timeline** — bar chart of pill events plotted against the time of day (last 7 days).
- **Daily summary** — total pills taken, time of the last dose, and hours elapsed since.
- **CSV export** — download the selected day's pill log as a CSV file.
- **Alarm status** — reads the reminder-alarm state reported by the device.
- **Weekly overview** — ordered Monday-to-Sunday adherence chart built with Altair.
- **IST time handling** — UTC timestamps from the cloud are converted to India Standard Time.
- **Sidebar controls** — project info, refresh, and logout.

## Tech stack

| Layer | Technology |
| :-- | :-- |
| Frontend / app | Streamlit |
| Data handling | Pandas, NumPy |
| Visualisation | Streamlit charts, Altair |
| IoT backend | ThingSpeak REST API |
| Networking | Requests |
| Time zones | pytz (UTC to IST conversion) |

On the hardware side, the pillbox prototype is built with an **ESP8266, HC-SR04 ultrasonic sensor, RTC, and OLED display**, publishing intake events to ThingSpeak over Wi-Fi.

## Getting started

### Prerequisites

- Python 3.10 or newer
- A ThingSpeak channel receiving data from the pillbox device (channel ID and read API key)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/preettaneja/Pillbox-Live.git
cd Pillbox-Live

# 2. (Recommended) create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install streamlit pandas numpy requests pytz altair
```

### Running

```bash
streamlit run new.py
```

The app opens at `http://localhost:8501`.

### Configuration

The app reads from a ThingSpeak channel and requires two values:

- `THINGSPEAK_CHANNEL_ID` — your channel ID
- `THINGSPEAK_READ_API_KEY` — the channel's read API key

The current version keeps the login credentials and the ThingSpeak read key inside the script for demonstration purposes. Before any real deployment, move them into environment variables or a `.streamlit/secrets.toml` file, and rotate any key that has already been committed.

```python
# Recommended pattern
import os
CHANNEL_ID   = os.environ["THINGSPEAK_CHANNEL_ID"]
READ_API_KEY = os.environ["THINGSPEAK_READ_API_KEY"]
```

The dashboard expects the channel fields to be mapped as follows:

| Field | Purpose |
| :-- | :-- |
| `field1` – `field7` | Pill intake events for Monday through Sunday |
| `field8` | Reminder alarm status reported by the device |

## How it works

```text
  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
  │  Pillbox +   │ ───► │  Controller  │ ───► │  ThingSpeak  │ ───► │  Streamlit   │
  │   sensors    │      │   (Wi-Fi)    │      │  IoT channel │      │  dashboard   │
  └──────────────┘      └──────────────┘      └──────────────┘      └──────────────┘
    intake event          publishes to           stores time            visualises
     detected              the cloud              series data          and analyses
```

1. **Login** — the app gates access behind a username/password check before the dashboard loads.
2. **Date selection** — the user picks a date; the weekday is resolved to its ThingSpeak field (`field1`–`field7`).
3. **Fetch** — the app calls the ThingSpeak REST API for that field, retrieving up to 100 recent feeds.
4. **Transform** — UTC `created_at` timestamps are converted to IST, values are coerced to integers, and the data is filtered to the last 7 days into a Pandas DataFrame.
5. **Visualise** — a Streamlit bar chart shows the intake timeline, and a daily summary reports the total taken, the last dose time, and hours since. The log can be exported to CSV.
6. **Alarm status** — the latest value of `field8` is read to show whether the reminder alarm is ON or OFF.
7. **Weekly summary** — all seven day-fields are aggregated and rendered as an ordered Monday-to-Sunday Altair bar chart.

## Project structure

```text
Pillbox-Live/
├── new.py       # Streamlit dashboard: login, ThingSpeak fetch, charts, weekly summary
└── README.md    # Project documentation
```

---

Built by [Preet Taneja](https://www.linkedin.com/in/preet-taneja-b01686325)
