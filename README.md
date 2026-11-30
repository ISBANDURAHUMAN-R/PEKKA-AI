## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/PEKKA-AI/actions"><img src="https://img.shields.io/badge/CI-GitHub%20Actions-blue.svg" alt="CI"></a>   <img src="https://img.shields.io/badge/Python-3.10%2B-blue.svg" alt="Python">   <img src="https://img.shields.io/badge/FastAPI-Backend-009688.svg" alt="FastAPI">   <img src="https://img.shields.io/badge/Java-17%2B%20Simulator-orange.svg" alt="Java">   <img src="https://img.shields.io/badge/React-18%20%2B%20Vite-61DAFB.svg" alt="React">   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
```text
PEKKA-AI/
├── .github/
│   └── workflows/
├── app/
│   ├── api/
│   ├── detection/
│   ├── ingestion/
│   ├── prediction/
│   ├── processing/
│   ├── recommendation/
│   ├── risk/
│   ├── schemas/
│   ├── storage/
│   ├── config.py
│   └── main.py
├── assets/
│   └── banner.png
├── data/
│   ├── model_evaluation_metrics.json
│   └── synthetic_transformer_telemetry.csv
├── frontend/
│   └── pekka-ai/
├── models/
│   ├── failure_rf.joblib
│   ├── isolation_forest.joblib
│   ├── metadata.joblib
│   └── scaler.joblib
├── simulator/
│   ├── pekka_backend/
│   ├── src/
│   ├── mvnw
│   └── pom.xml
├── tests/
│   ├── conftest.py
│   ├── test_anomaly_detection.py
│   ├── test_end_to_end.py
│   ├── test_feature_engineering.py
│   ├── test_health.py
│   ├── test_ml_pipeline.py
│   ├── test_readings.py
│   ├── test_risk_and_recommendations.py
│   └── test_storage.py
├── training/
│   ├── evaluate_models.py
│   ├── generate_dataset.py
│   ├── run_pipeline.py
│   ├── train_anomaly_model.py
│   └── train_failure_model.py
├── .env.example
├── LICENSE
├── README.md
└── requirements.txt
```
```

❖ Key Features

- **18-Stream Telemetry Ingestion**: Continuous ingestion of live transformer telemetry including top-oil temperature, winding temperature, vibration, and dissolved gas analysis (DGA).
- **Dual-Layer Anomaly Detection**: Combines rule-based physical safety limit validation with an Isolation Forest machine learning detector.
- **Predictive Failure Classification**: Random Forest classifier trained to anticipate component degradation and failure modes.
- **Composite Risk Scoring (0–100)**: Aggregates rule breaches, anomaly scores, and failure probabilities into an actionable risk index.
- **Operator Command Center**: Interactive React and Vite web dashboard displaying telemetry charts, warning levels, and preventive recommendations.
- **Java Telemetry Simulator**: Spring Boot simulation harness for reproducible stress testing across normal, warning, and critical scenarios.

➵ Quick Start



⌘ REST API

*Document endpoints.*

⬢ Technologies Used

- **Backend & API**: Python 3.10+, FastAPI, Pydantic, Uvicorn
- **Machine Learning & Data**: Scikit-Learn (Isolation Forest, Random Forest), Pandas, NumPy, Joblib
- **Simulation Harness**: Java 17+, Spring Boot, Apache Maven
- **Frontend**: React 18, Vite, Tailwind CSS
- **Testing & CI**: Pytest, GitHub Actions

➴ System Architecture

```mermaid
flowchart TD
    subgraph Ingestion ["Telemetry Ingestion"]
        Sensors["18 Live Sensor\nFeeds<br/>DGA, Oil,\nTemp, Vib"] --> Harness["Java Spring\nBoot<br/>Simulator\nHarness"]
        Harness --> Ingest["FastAPI\nIngestion<br/>Pipeline\n"]
    end

    subgraph Analytics ["Dual-Layer Analytics"]
        Ingest --> FE["Feature\nEngineering<br/>Engine\n"]
        FE --> Rule["Rule-Based\nLimits<br/>Physical\nBounds"]
        FE --> ML["Isolation\nForest<br/>Anomaly\nDetector"]
        FE --> RF["Random\nForest<br/>Failure\nClassifier"]
    end

    subgraph Decision ["Decision & Risk\nEngine"]
        Rule --> Risk["Composite\nRisk<br/>Scoring\n(0-100)"]
        ML --> Risk
        RF --> Risk
        Risk --> Rec["Operator\nAction<br/>Recommendat\nions"]
    end

    Rec --> UI["React and\nVite<br/>Command\nCenter"]
```

```mermaid
flowchart LR
    Start["Stream Start"] --> Sim["Simulate 18\nSensor<br/>Telemetry\nStreams"]
    Sim --> Val["Validate Schema\nand<br/>Store\nReadings"]
    Val --> Feat["Extract\nRolling<br/>Thermal &\nGas Features"]
    Feat --> Detect["Run Rule Limits\nand<br/>ML Anomaly\nModels"]
    Detect --> Score["Compute\n0-100<br/>Composite\nRisk Score"]
    Score --> Advise["Generate\nPreventive<br/>Operato\nr Actions"]
    Advise --> Dash["Render Live\nAlerts<br/>in Web\nDashboard"]
```

⟡ Requirements

- Python 3.10 or higher
- Java Development Kit (JDK) 17 or higher
- Node.js 18 or higher

▲ Installation



※ Developer

**Isbandu Rahuman R.**

## About The Project

PEKKA AI is an autonomous decision-support system designed for monitoring critical electrical infrastructure with a focus on power grid transformers. It continuously processes 18 real-time sensor streams to detect operational anomalies, predict potential component failures, and calculate composite risk scores. The platform functions strictly as a human-in-the-loop decision-support tool, providing preventive recommendations while leaving operational switching decisions to qualified operators.

## System Architecture

```mermaid
flowchart TD
    subgraph Ingestion ["Telemetry Ingestion"]
        Sensors["18 Live Sensor Feeds<br/>DGA, Oil, Temp, Vib"] --> Harness["Java Spring Boot<br/>Simulator Harness"]
        Harness --> Ingest["FastAPI Ingestion<br/>Pipeline"]
    end

    subgraph Analytics ["Dual-Layer Analytics"]
        Ingest --> FE["Feature Engineering<br/>Engine"]
        FE --> Rule["Rule-Based Limits<br/>Physical Bounds"]
        FE --> ML["Isolation Forest<br/>Anomaly Detector"]
        FE --> RF["Random Forest<br/>Failure Classifier"]
    end

    subgraph Decision ["Decision & Risk Engine"]
        Rule --> Risk["Composite Risk<br/>Scoring (0-100)"]
        ML --> Risk
        RF --> Risk
        Risk --> Rec["Operator Action<br/>Recommendations"]
    end

    Rec --> UI["React and Vite<br/>Command Center"]
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Start["Stream Start"] --> Sim["Simulate 18 Sensor<br/>Telemetry Streams"]
    Sim --> Val["Validate Schema and<br/>Store Readings"]
    Val --> Feat["Extract Rolling<br/>Thermal & Gas Features"]
    Feat --> Detect["Run Rule Limits and<br/>ML Anomaly Models"]
    Detect --> Score["Compute 0-100<br/>Composite Risk Score"]
    Score --> Advise["Generate Preventive<br/>Operator Actions"]
    Advise --> Dash["Render Live Alerts<br/>in Web Dashboard"]
```

## Setup

```bash

## 1. Clone The Repository

git clone https://github.com/ISBANDURAHUMAN-R/PEKKA-AI.git
cd PEKKA-AI

## 2. Setup Python Virtual Environment And Install Backend Dependencies

python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

## 3. Install Frontend Dependencies

cd frontend/pekka-ai
npm install
cd ../..
```

## Usage

```bash

## 1. Start Fastapi Backend (From Repository Root)

uvicorn app.main:app --reload --port 8001

## 2. Start Java Telemetry Simulator

cd simulator
mvn clean test-compile
mvn exec:java -Dexec.mainClass="com.pekka.simulator.SimulatorApplication"

## 3. Start React Frontend

cd ../frontend/pekka-ai
npm run dev
```

*(Optional)* Retrain ML models using the training pipeline:
```bash
python -m training.run_pipeline
```

## Testing

Run the automated test suite covering anomaly detection, feature engineering, ML pipelines, risk scoring, storage, and end-to-end API behavior:
```bash
pytest tests/ -v
```

## Future Improvements

- Real-time MQTT / OPC-UA industrial protocol adapters for live substation hardware integration.
- Time-series forecasting (LSTM/Transformer) for remaining useful life (RUL) estimation.
- Multi-transformer fleet comparison views and automated alert webhook integrations.

## Contribution

Contributions are welcome. Please fork the repository, create a feature branch, ensure all tests pass with `pytest tests/ -v`, and submit a pull request with a clear description of your changes.

## License

This project is licensed under the [MIT License](LICENSE).

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

