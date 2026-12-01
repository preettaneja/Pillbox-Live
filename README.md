# Smart Pillbox: IoT Medication Adherence Monitoring

An IoT-connected pillbox and a live Streamlit dashboard that records whether medication was actually taken, when, and how adherence trends across the week.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white)
![ThingSpeak](https://img.shields.io/badge/IoT-ThingSpeak-0B5FFF)
![Hardware](https://img.shields.io/badge/Hardware-ESP8266-444)

## Table of contents

1. [Overview](#overview)
2. [System architecture](#system-architecture)
3. [Data flow](#data-flow)
4. [Data model](#data-model)
5. [Features](#features)
6. [Technology stack](#technology-stack)
7. [Getting started](#getting-started)
8. [Configuration and security](#configuration-and-security)
9. [Repository layout](#repository-layout)
10. [Roadmap](#roadmap)

## Overview

Missed doses are among the most common and most preventable causes of treatment failure. Reminders alone do not close the loop, because nobody can verify afterwards that the pill was taken.

Smart Pillbox closes that loop. A sensor-equipped pillbox reports every intake event to the cloud, and the dashboard in this repository turns the raw event stream into a view that a patient, a caregiver or a clinician can read at a glance: what was taken, when, how long ago, and how the week is trending.

| Stakeholder | Benefit |
| --- | --- |
| Patient | A clear record of what has been taken, which removes double-dosing guesswork |
| Caregiver | Remote verification of adherence instead of self-reporting |
| Clinician | Objective adherence data to interpret alongside treatment outcomes |

## System architecture

```mermaid
flowchart LR
    subgraph Device["Pillbox prototype"]
        S["HC-SR04 ultrasonic sensor"] --> M["ESP8266 microcontroller"]
        R["RTC"] --> M
        M --> O["OLED display"]
    end
    M -- "HTTPS, Wi-Fi" --> T[("ThingSpeak channel<br/>field1-field8")]
    T -- "REST API, JSON feeds" --> A["Streamlit application<br/>new.py"]
    A --> U["Login gate"]
    U --> D["Dashboard: timeline, summary,<br/>weekly chart, CSV export"]
```

| Layer | Responsibility |
| --- | --- |
| Sensing | Detects an intake event at the compartment and timestamps it with the RTC |
| Connectivity | The ESP8266 publishes each event to a ThingSpeak channel over Wi-Fi |
| Storage | ThingSpeak retains the time series, one field per weekday plus an alarm field |
| Presentation | Streamlit retrieves, transforms and visualises the data on demand |

## Data flow

```mermaid
sequenceDiagram
    participant P as Pillbox
    participant TS as ThingSpeak
    participant App as Streamlit app
    participant User as User
    P->>TS: Publish intake event (weekday field)
    User->>App: Sign in
    User->>App: Select a date
    App->>App: Resolve weekday to field1..field7
    App->>TS: GET feeds (up to 100 recent entries)
    TS-->>App: JSON feeds, UTC timestamps
    App->>App: Convert UTC to IST, coerce integers, keep last 7 days
    App-->>User: Intake timeline, daily summary, alarm status
    App->>TS: Read all weekday fields
    App-->>User: Monday to Sunday weekly chart
```

1. **Login.** Access is gated behind a username and password check before the dashboard loads.
2. **Date selection.** The chosen date is resolved to its weekday and mapped to the matching channel field.
3. **Fetch.** The app calls the ThingSpeak REST API for that field and retrieves up to 100 recent feeds.
4. **Transform.** UTC `created_at` timestamps are converted to IST, values are coerced to integers, and the data is filtered to the last seven days into a Pandas DataFrame.
5. **Visualise.** A bar chart shows the intake timeline. The daily summary reports the total taken, the time of the last dose and the hours elapsed since. The log can be exported as CSV.
6. **Alarm status.** The latest value of `field8` shows whether the reminder alarm is on or off.
7. **Weekly summary.** All seven weekday fields are aggregated into an ordered Monday to Sunday Altair chart.

## Data model

| ThingSpeak field | Meaning |
| --- | --- |
| `field1` to `field7` | Pill intake events for Monday through Sunday |
| `field8` | Reminder alarm status reported by the device |

## Features

- Protected dashboard with a login gate in front of the monitoring view
- Live IoT data pulled directly from a ThingSpeak cloud channel
- Date selector, with each weekday mapped to its own channel field
- Intake timeline for the last seven days, plotted against time of day
- Daily summary: total pills, time of last dose, hours elapsed
- CSV export of the selected day's pill log
- Reminder alarm status read from the device
- Weekly adherence overview ordered Monday to Sunday
- India Standard Time handling of cloud timestamps
- Sidebar with project information, refresh and logout

## Technology stack

| Layer | Technology |
| --- | --- |
| Application | Streamlit |
| Data handling | Pandas, NumPy |
| Visualisation | Streamlit charts, Altair |
| IoT backend | ThingSpeak REST API |
| Networking | Requests |
| Time zones | pytz |
| Hardware | ESP8266, HC-SR04 ultrasonic sensor, RTC, OLED display |

## Getting started

**Prerequisites:** Python 3.10 or newer, and a ThingSpeak channel receiving data from the pillbox, with its channel ID and read API key.

```bash
git clone https://github.com/preettaneja/Pillbox-Live.git
cd Pillbox-Live
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run new.py
```

The application opens at http://localhost:8501.

## Configuration and security

The dashboard needs two values:

| Variable | Description |
| --- | --- |
| `THINGSPEAK_CHANNEL_ID` | ThingSpeak channel ID |
| `THINGSPEAK_READ_API_KEY` | Read API key of the channel |

The current version of `new.py` keeps the login credentials and the ThingSpeak read key inside the script for demonstration. Before any real deployment, move them to environment variables or `.streamlit/secrets.toml`, and rotate any key that has been committed.

```python
import os
CHANNEL_ID = os.environ["THINGSPEAK_CHANNEL_ID"]
READ_API_KEY = os.environ["THINGSPEAK_READ_API_KEY"]
```

## Repository layout

```text
Pillbox-Live/
|-- new.py             Streamlit dashboard: login, ThingSpeak fetch, charts, weekly summary
|-- requirements.txt   Python dependencies
|-- LICENSE            MIT license
|-- README.md          Project documentation
```

## Roadmap

- Move credentials and API keys to environment variables or Streamlit secrets
- Add missed-dose detection and caregiver alerts
- Add per-medication schedules in place of a single weekday field map
- Add automated tests for the data transformation layer

## Author

Preet Taneja, B.Tech in AI and Data Science, NIIT University.
