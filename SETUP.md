# AutoGen Trip Planner Setup Guide

## Step 1: Install Ollama

### Windows
Download from: https://ollama.com/download/windows


## Step 2: Start Ollama and Pull Model

ollama serve

ollama pull gemma3:latest


## Step 3: Create Project Directory

mkdir autogen-planatrip
cd autogen-planatrip
```

## Step 4: Create Files

Save the three files I provided:
- trip_planner.py
- pyproject.toml
- README.md

## Step 5: Install Dependencies

pip install -e .
```

Or with virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -e .
```

## Step 6: Run

python trip_planner.py


Enter your trip request when prompted (e.g., "Plan a 3 day trip to Paris")