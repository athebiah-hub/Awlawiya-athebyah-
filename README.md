# Awlawiya: Student Struggle Risk Prediction & Priority Scoring

## Project Overview

During my training at SDAIA Academy, I worked on Awlawiya, a machine learning service that predicts student struggle risk (normal or high) and calculates priority scores based on academic delay indicators.

The project is based on starter code provided by the workshop instructor. Throughout the three-day workshop, I reviewed, modified, tested, and improved the provided code while learning about FastAPI, Docker, and CI/CD using GitHub Actions.

## Data

The project uses 400 synthetic teaching examples with random seed 204.

| Feature | Description | Type |
|---|---|---|
| `days_late` | Number of days late (0–720) | Float |
| `missed_classes` | Number of missed classes (0–30) | Integer |
| `failed_midterm` | Whether the student failed the midterm | Boolean |

The dataset is synthetic and does not contain real student records.

## Model

- Model: Linear scoring model with sigmoid
- Model version: `synthetic-lr-v1`
- Model file: `model/priority.json`
- Score range: 0 to 1
- Decision threshold: 0.5

A score greater than or equal to 0.5 indicates high risk; otherwise, the risk is normal.

The score is not a calibrated probability.

## What I Learned & Practiced

- Understanding the structure of a machine learning service.
- Reviewing and modifying the provided starter code.
- Understanding API contracts and input validation.
- Testing student risk predictions and priority scores.
- Understanding error handling and model availability.
- Modifying Docker and Docker Compose configurations.
- Practicing automated testing using GitHub Actions.
- Working with pull requests, code reviews, and releases.

## Key Capabilities

- Student Risk & Priority Scoring
- Input Validation & Error Handling (422 / 503)
- Automated Testing & PR Checks
- Docker Deployment & Smoke Testing
- CI/CD & Release Validation

## Technologies Used

- Python
- FastAPI
- Pydantic
- Docker
- Docker Compose
- Pytest
- Ruff
- Mypy
- GitHub Actions
- Google Colab

## Quick Links

- [Google Colab Notebook](https://colab.research.google.com/drive/1y-raPY2qiBAkMqmFEgqdfnSiHZUCGalM)
- [GitHub Repository](https://github.com/athebiah-hub/Awlawiya-athebyah-)
- [GitHub Actions](https://github.com/athebiah-hub/Awlawiya-athebyah-/actions)
- [Commit History](https://github.com/athebiah-hub/Awlawiya-athebyah-/commits/main)
- [Pull Request #1](https://github.com/athebiah-hub/Awlawiya-athebyah-/pull/1)
- [Release v1.0.1](https://github.com/athebiah-hub/Awlawiya-athebyah-/releases/tag/v1.0.1)

## Project Evidence

## Project Evidence

- [Pull Request #1](https://github.com/athebiah-hub/Awlawiya-athebyah-/pull/1)
- [Red run (intended failure)](https://github.com/athebiah-hub/Awlawiya-athebyah-/actions/runs/49575128588)
- [Green run (after fix)](https://github.com/athebiah-hub/Awlawiya-athebyah-/actions/runs/49591378737)
- [Day 2 – Docker Compose](https://github.com/athebiah-hub/Awlawiya-athebyah-/actions/runs/49571669647)
- [Final main run](https://github.com/athebiah-hub/Awlawiya-athebyah-/actions/runs/49592814479)
- [Release v1.0.1](https://github.com/athebiah-hub/Awlawiya-athebyah-/releases/tag/v1.0.1)
- [Tag run: staging and stage-3 artifact](https://github.com/athebiah-hub/Awlawiya-athebyah-/actions/runs/49621549442)

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Checks service availability |
| GET | `/ready` | Checks model readiness |
| POST | `/v1/predict` | Predicts student risk and priority score |

### Example Request

```json
{
  "days_late": 2,
  "missed_classes": 0,
  "failed_midterm": false
}
```

### Example Response

```json
{
  "risk": "normal",
  "score": 0.004084,
  "model_version": "synthetic-lr-v1"
}
```

### Error Handling

| Status Code | Description |
|---|---|
| 200 | Successful request |
| 422 | Invalid input |
| 503 | Model unavailable |

## Project Structure

```text
Awlawiya/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── domain.py
│   ├── model_adapter.py
│   └── settings.py
│
├── model/
│   └── priority.json
│
├── tests/
│   ├── test_core.py
│   ├── test_api.py
│   └── test_behavior.py
│
├── scripts/
│   └── smoke.py
│
├── Dockerfile
├── compose.yaml
├── .dockerignore
├── .env.example
├── requirements.txt
├── requirements-dev.txt
├── pyproject.toml
├── REVIEW.md
└── README.md
```

## Run the Project

Clone the repository:

```bash
git clone https://github.com/athebiah-hub/Awlawiya-athebyah-.git
cd Awlawiya-athebyah-
```

Run using Docker Compose:

```bash
docker compose up --build
```

API documentation:

http://127.0.0.1:8081/docs

## Testing & Code Quality

Install the development dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

Run the tests:

```bash
python -m pytest -q
```

Run code quality checks:

```bash
ruff check app tests scripts
ruff format --check app tests scripts
mypy app
```

## GitHub Actions – CI/CD

During the workshop, I practiced working with an automated pipeline that includes:

- Python source compilation
- Ruff linting and formatting
- Mypy type checking
- Pytest automated testing
- Docker image build
- Docker Compose readiness checks
- HTTP smoke testing
- Release and staging validation

### Workflow Evidence

- [GitHub Actions Runs](https://github.com/athebiah-hub/Awlawiya-athebyah-/actions)
- [Pull Request #1](https://github.com/athebiah-hub/Awlawiya-athebyah-/pull/1)
- [Commit History](https://github.com/athebiah-hub/Awlawiya-athebyah-/commits/main)
- [Release v1.0.1](https://github.com/athebiah-hub/Awlawiya-athebyah-/releases/tag/v1.0.1)

## Final Results

- 13 automated tests passed.
- Ruff linting and formatting checks passed.
- Mypy type checking passed.
- Docker readiness and smoke tests passed.
- Pull Request #1 merged successfully.
- Release v1.0.1 published.
- Staging validation passed.

## Project Limitations

This project uses synthetic teaching data for educational purposes. The tests verify software behavior and API functionality but do not establish real-world prediction accuracy.

## Training-program attribution

This project was completed as part of the **Software Engineering Practices for AI Systems** workshop, delivered by **SDAIA Academy** as a three-day training program. Session: **December 2026**.

The starter code was provided by the workshop instructor. During the training, I reviewed, modified, and tested the provided code.

Training-program reference: [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy).

#SDAIAAcademy
