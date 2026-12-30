<p align="center">
  <img src="docs/dashboard.png" width="700" alt="Exam-Scheduler-GA"/>
</p>

<h1 align="center">🗓️ Exam Scheduler — Genetic Algorithm Timetabling</h1>

<p align="center">
  <strong>Constraint Optimisation · Live Progress · Interactive Calendar</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Academic%20Project-6C757D?style=for-the-badge"/>
</p>

---

## 📖 Overview

A research project that builds university exam timetables with a **Genetic Algorithm**, avoiding student clashes and room conflicts.

### 🎯 What It Does

1. 📥 **Imports** course and student data from CSV
2. 🧬 **Evolves** timetables with selection, crossover and mutation
3. 📡 **Streams** fitness progress while running
4. 📅 **Shows** the result on an interactive calendar
5. 🚨 **Detects** conflicts

---

## 🏗️ System Architecture

```
┌──────────────┐   CSV    ┌──────────────────┐        ┌──────────────┐
│  React UI    │─────────▶│  FastAPI         │───────▶│  GA Engine   │
│  Dashboard   │◀─────────│  REST + progress │◀───────│  Fitness     │
└──────────────┘          └──────────────────┘        └──────────────┘
```

---

## 📸 Screenshots

### GA run and fitness curve
<p align="center">
  <img src="docs/result.png" width="700" alt="GA run and fitness curve"/>
</p>

### Exam calendar
<p align="center">
  <img src="docs/calendar.png" width="700" alt="Exam calendar"/>
</p>

---

## ✨ Key Features

### 🧬 Algorithm
| Feature | Description |
|---------|-------------|
| **Population / Generations** | 100 / 200 by default |
| **Crossover rate** | 0.8 |
| **Mutation rate** | 0.04 |
| **Elitism** | 5 best kept each generation |

### 🖥️ Interface
| Feature | Description |
|---------|-------------|
| **Dashboard** | Courses, students, rooms overview |
| **GA configuration** | Tune parameters from the UI |
| **Calendar** | Drag-and-drop timetable |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Backend** | Python, FastAPI |
| **Frontend** | React, Vite |
| **Algorithm** | Custom Genetic Algorithm |

---

## 📂 Project Structure

```
src/
├── ga_engine.py       # Genetic algorithm
├── fastapi_main.py    # API server
├── models.py          # Data models
└── frontend/          # React app
```

---

## ⚠️ Disclaimer

> This is a **showcase repository**. Source code is not included.  
> Academic project using sample data.

---

## 📄 License

All rights reserved.

---

<p align="center">
  <strong>Nguyễn Mạnh Dũng</strong>
  <br/>
  <a href="https://github.com/nguyendunghd69-hash">github.com/nguyendunghd69-hash</a>
</p>
