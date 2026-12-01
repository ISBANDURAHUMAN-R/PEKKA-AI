# ◈ PEKKA AI — Transformer Intelligence & Risk Monitoring

<p align="center">
  <img src="assets/banner.png" alt="PEKKA-AI Banner" width="100%">
</p>

<p align="center">
  An autonomous decision-support platform for real-time electrical transformer monitoring and predictive risk analysis.
</p>


<p align="center">
  <img src="https://img.shields.io/badge/AI-Machine_Learning-8A2BE2?style=for-the-badge" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Anomaly-Detection-DC143C?style=for-the-badge" alt="Anomaly Detection">
  <img src="https://img.shields.io/badge/Predictive-Maintenance-008080?style=for-the-badge" alt="Predictive Maintenance">
  <img src="https://img.shields.io/badge/Real--Time-Telemetry-2563EB?style=for-the-badge" alt="Real Time Telemetry">
  <img src="https://img.shields.io/badge/Human--in--the--Loop-Decision_Support-2E8B57?style=for-the-badge" alt="Human in the Loop">
</p>

---

## ✴︎ About

PEKKA AI is an autonomous decision-support system designed to monitor critical electrical infrastructure, focusing on power grid transformers.

It processes 18 real-time sensor streams to identify operational anomalies, predict potential component failures, and calculate composite risk scores. The platform follows a human-in-the-loop approach, providing preventive recommendations while leaving operational switching decisions to qualified operators.

## ❖ Key Features

- **18-Stream Telemetry Ingestion:** Processes top-oil temperature, winding temperature, vibration, and dissolved gas analysis (DGA) data.
- **Rule-Based Validation:** Checks telemetry against physical safety limits.
- **AI Anomaly Detection:** Uses Isolation Forest to identify unusual operating patterns.
- **Predictive Failure Classification:** Uses a Random Forest model to classify potential failure conditions.
- **Composite Risk Scoring:** Calculates operational disruption risk on a scale of 0–100.
- **Operator Command Center:** Interactive dashboard with telemetry charts, warning levels, and recommendations.
- **Java Simulation Harness:** Generates reproducible normal, warning, and critical operating scenarios.
- **Human-in-the-Loop:** Supports operator decisions without automatically controlling electrical switching.

## ➴ System Architecture

```mermaid
flowchart TD
    A["18 Real-Time Sensor Streams"] --> B["Java Spring Boot Simulator"]
    B --> C["FastAPI Ingestion Pipeline"]

    C --> D["Feature Engineering"]

    D --> E["Rule-Based Physical Limits"]
    D --> F["Isolation Forest Anomaly Detection"]
    D --> G["Random Forest Classification"]

    E --> H["Composite Risk Scoring"]
    F --> H
    G --> H

    H --> I["Risk Score 0–100"]
    I --> J["Operator Recommendations"]
    J --> K["React and Vite Dashboard"]

    K --> L["Telemetry Charts"]
    K --> M["Warning Levels"]
    K --> N["Decision Support"]
```

## ⬢ Technologies Used

- **Backend:** Python 3.10+, FastAPI
- **Machine Learning:** Scikit-Learn
- **Data Processing:** Pandas, NumPy
- **Simulator:** Java 17+, Spring Boot
- **Frontend:** React 18, Vite
- **Styling:** Tailwind CSS

## ⟡ Requirements

- Python 3.10 or higher
- Java Development Kit (JDK) 17 or higher
- Node.js 18 or higher
- Maven

## ▲ Installation

**1. Start the Backend**

```bash
cd backend
python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate
```

Install dependencies and start the API:

```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8001
```

**2. Run the Java Simulator**

```bash
cd ../simulator
mvn clean test-compile
mvn exec:java -Dexec.mainClass="com.pekka.simulator.SimulatorApplication"
```

**3. Start the Frontend**

```bash
cd ../frontend/pekka-ai
npm install
npm run dev
```

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)


PEKKA AI is an independently developed transformer monitoring and predictive risk decision-support platform.
