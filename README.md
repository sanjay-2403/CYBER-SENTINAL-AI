# CyberSentinel AI

AI-based threat detection system for ransomware and malware behavior in resource-constrained MSME edge environments.

CyberSentinel AI combines:

- **Isolation Forest** for unsupervised anomaly detection.
- **XGBoost** for supervised malware/ransomware classification.
- **Lightweight edge inference** through a small runtime wrapper that can run on a gateway, mini-PC, or branch-office endpoint.

The project uses synthetic endpoint and network telemetry so the full workflow can be run without exposing private security logs.

## Features

- Generates realistic security telemetry samples for benign, malware, and ransomware behavior.
- Trains a hybrid detection pipeline using Scikit-learn and XGBoost.
- Exports model artifacts for edge deployment.
- Scores live telemetry events with low runtime overhead.
- Includes tests for feature generation, training, and inference.

## Tech Stack

- Python
- Scikit-learn
- XGBoost
- Pandas / NumPy
- Joblib
- Edge-computing friendly batch inference

## Project Structure

```text
.
├── configs/
│   └── edge_config.json
├── data/
│   └── .gitkeep
├── models/
│   └── .gitkeep
├── src/
│   └── cybersentinel_ai/
│       ├── cli.py
│       ├── data.py
│       ├── edge_detector.py
│       ├── features.py
│       └── train.py
├── tests/
│   ├── test_data.py
│   └── test_edge_detector.py
├── requirements.txt
└── README.md
```

## Quick Start

Create and activate a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

Generate synthetic telemetry:

```powershell
python -m cybersentinel_ai.cli generate-data --output data/telemetry.csv --rows 5000
```

Train the hybrid detector:

```powershell
python -m cybersentinel_ai.cli train --input data/telemetry.csv --model-dir models
```

Score sample events:

```powershell
python -m cybersentinel_ai.cli detect --model-dir models --input data/telemetry.csv --limit 10
```

Run tests:

```powershell
pytest
```

## Example Output

```text
event_id=evt-000042 label_prediction=ransomware risk=0.98 anomaly=true action=quarantine
event_id=evt-000043 label_prediction=benign risk=0.04 anomaly=false action=allow
```

## How It Works

1. Telemetry is normalized into numeric security features such as entropy, file-write rate, process count, outbound connections, failed login rate, and CPU spikes.
2. Isolation Forest scores unusual behavior without needing labels.
3. XGBoost classifies events as benign, malware, or ransomware.
4. The edge detector combines both model outputs into a final risk score and recommended action.

## Edge Deployment Notes

CyberSentinel AI is designed to keep inference close to the protected environment:

- Local scoring avoids sending sensitive telemetry to a cloud service.
- Small model artifacts can be copied to edge gateways.
- Batched inference keeps CPU and memory usage predictable.
- Thresholds can be tuned in `configs/edge_config.json`.

## Git Push

After installing Git, run:

```powershell
git init
git add .
git commit -m "Build CyberSentinel AI threat detection system"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/cybersentinel-ai.git
git push -u origin main
```

