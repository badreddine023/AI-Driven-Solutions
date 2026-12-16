# AI-Driven Solutions

AI-Driven Solutions is a small Python experimentation repository for composing role-specific agents around two examples: tabular data analysis and rule-based vehicle scenarios. The code is local and deterministic. It does not connect to a deployed model, vehicle, sensor feed, or external service at runtime.

## Current status

The tabular analysis path is runnable through `main.py`. The vehicle agent modules currently exist at the repository root, while the vehicle entry points import them from `src.agents`; those package modules are not present in the current checkout. As a result, `vehicle_demo.py`, `self_driving_demo.py`, and the existing test suite do not run successfully without follow-up code changes.

## What is implemented

- **Agent base and orchestration:** `BaseAgent` stores an agent name, description, and state. `AgentOrchestrator` registers agents, runs a named sequence, records messages, and raises errors for unknown agents or failed execution.
- **Tabular analysis:** `DataAnalyzerAgent` accepts a CSV path, dictionary, or pandas `DataFrame`. It returns row and column counts, column names, missing-value counts, and numeric descriptive statistics.
- **Vehicle-focused rule-based agents:** The root-level `mechanic_agent.py`, `passenger_agent.py`, `electronic_engineer_agent.py`, `perception_agent.py`, `planning_agent.py`, and `control_agent.py` contain deterministic demonstrations for diagnostics, passenger comfort, telemetry checks, perception, planning, and actuator-command translation.
- **Example workflows:** `main.py` runs the data analyzer. `vehicle_demo.py` and `self_driving_demo.py` show the intended vehicle workflows, subject to the missing-package-module issue described above.

These agents use conditional Python logic. The repository does not currently implement model inference, training, persistent storage, a web service, real-time execution, or hardware control.

## Repository structure

```text
.
├── main.py                         # Runnable tabular-analysis workflow
├── vehicle_demo.py                 # Intended multi-perspective vehicle demo
├── self_driving_demo.py            # Intended perception/planning/control demo
├── test_agents.py                  # Unit tests for the vehicle agents
├── requirements.txt                # Pinned Python dependencies
├── control_agent.py                # Root-level vehicle agent implementations
├── electronic_engineer_agent.py
├── mechanic_agent.py
├── passenger_agent.py
├── perception_agent.py
├── planning_agent.py
└── src/
    ├── agent_framework/
    │   ├── base_agent.py            # BaseAgent and AgentMessage
    │   └── orchestrator.py          # Registration, workflow execution, logging
    └── agents/
        └── data_analyzer.py         # DataAnalyzerAgent
```

## Setup

Use Python 3.10 or newer and a virtual environment.

```bash
git clone https://github.com/badreddine023/AI-Driven-Solutions.git
cd AI-Driven-Solutions
python3 -m venv .venv
source .venv/bin/activate                 # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The dependency file pins pandas and NumPy, which are used by `DataAnalyzerAgent`. It also includes the remaining packages listed by the repository; the current examples do not require an API key or environment variable.

## Run the implemented example

Run the tabular workflow from the repository root:

```bash
python main.py
```

The script builds a five-row in-memory dataset, registers `DataAnalyzerAgent`, runs the `DataAnalyzer` workflow, and prints the row count, columns, and missing-value counts.

The other entry points express the intended vehicle scenarios:

```bash
python vehicle_demo.py
python self_driving_demo.py
```

On the current checkout these commands stop at import time because the entry points reference vehicle modules under `src.agents`, but those files are not present there. The implementations are currently at the repository root.

## Testing and validation

The repository provides a `unittest` file. Run it from the repository root with:

```bash
python -m unittest -v
```

Current validation results:

- `python main.py`: passes and prints the sample analysis.
- `python -m unittest -v`: fails during test collection with `ModuleNotFoundError` for `src.agents.mechanic_agent`.
- `python vehicle_demo.py`: fails during import for the same missing package module.
- `python self_driving_demo.py`: fails during import for the missing `src.agents.perception_agent` module.

## Roadmap

1. Align the vehicle module layout with the imports used by `vehicle_demo.py`, `self_driving_demo.py`, and `test_agents.py`, then rerun the complete test suite.
2. Add focused tests for orchestration behavior, including duplicate registration, unknown agents, workflow ordering, message logs, and error propagation.
3. Separate reusable agent implementations from demo scripts and define stable input/output schemas for each agent.
4. Add reproducible sample inputs and expected outputs for the data-analysis and vehicle scenarios.
5. Decide whether model-backed behavior is in scope. If it is, document provider configuration, credentials handling, failure behavior, and evaluation criteria before adding integrations.

## Limitations

- The vehicle workflows are illustrative rule-based logic, not autonomous-driving software or a safety-certified system.
- No code consumes live camera, LiDAR, vehicle, telemetry, or passenger data.
- No model training or model inference is wired into the current examples, despite the general repository name.
- The current vehicle import layout prevents the vehicle demos and existing tests from running.
- `DataAnalyzerAgent` reports basic counts, missing values, and numeric descriptive statistics. It does not validate schemas, clean data, persist results, or handle a production data pipeline.
- There is no command-line interface, service layer, configuration system, logging backend, or deployment setup.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
