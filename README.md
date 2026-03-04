# 🐟 Aquaculture: Autonomous Smart Fish Feeding Research System

An IoT- and ML-driven smart fish-feeding system designed to enhance aquaculture efficiency and sustainability.

> **Selected as one of 6 students from a cohort of 3,000** to lead this research project on next-generation aquaculture practices.

---

## Overview

Traditional aquaculture feeding methods rely on fixed schedules and manual observation, leading to overfeeding, waste, and suboptimal growth rates. This project tackles these inefficiencies by combining **IoT sensor networks** with **Neural Network models** to create a fully autonomous feeding system that adapts in real time to fish behavior and environmental conditions.

## Key Features

- **Adaptive Feeding** — Automatically adjusts food dispensation based on fish size and feeding duration.
- **Behavioral Tracking** — Uses sensor data and ML models to monitor fish activity and feeding patterns.
- **Water Quality Monitoring** — Continuously tracks parameters like pH, temperature, dissolved oxygen, and turbidity.
- **Optimized Routines** — Data-driven scheduling that minimizes waste while maximizing feed conversion ratios.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                 Control Unit                     │
│          (Data Processing & ML Engine)           │
└──────────┬──────────────────┬────────────────────┘
           │                  │
     ┌─────▼─────┐    ┌──────▼──────┐
     │ IoT Sensors│    │ Feed Motor  │
     │            │    │ & Dispenser │
     └─────┬─────┘    └─────────────┘
           │
   ┌───────┴────────┐
   │  Fish Tank /   │
   │  Aquaculture   │
   │  Environment   │
   └────────────────┘
```

**Pipeline:**
1. IoT sensors collect real-time environmental and behavioral data.
2. Data is processed and fed into trained Neural Network models.
3. Models predict optimal feed quantity and timing.
4. The dispenser adjusts output accordingly, creating a closed-loop system.

## Tech Stack

| Layer | Technologies |
|---|---|
| Hardware | IoT sensors (pH, temperature, DO, turbidity), servo-controlled dispenser |
| Backend | Python, Flask |
| ML / DL | PyTorch, TensorFlow, Scikit-Learn |
| Data | Pandas, NumPy, Matplotlib |

## Results

- Reduced feed waste through adaptive dispensation tuned to fish size and behavior.
- Improved water quality stability via continuous monitoring and feedback.
- Delivered a scalable, data-driven solution supporting sustainable aquaculture practices.


**Ishan Gupta**
- Email: guptaishan114@gmail.com
- LinkedIn: [linkedin.com/in/ishan-gupta](https://linkedin.com/in/ishan-gupta)
