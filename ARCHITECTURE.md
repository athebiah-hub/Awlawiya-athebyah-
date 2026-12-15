# Awlawiya – System Architecture

## 1. System Overview

Awlawiya is a student risk prediction service built using the starter code provided during the workshop.

The service uses FastAPI and a simple model to identify students who may need additional support.

## 2. Request Flow

```mermaid
flowchart TD
    A[User] --> B[FastAPI]
    B --> C[Input Validation]
    C --> D[Scoring Logic]
    D --> E[Model Adapter]
    E --> F[Model File]
    F --> G[Risk and Score]
    G --> H[API Response]
```

The user sends student information to the API.
The API validates the input and uses the model to calculate a risk score.
The service returns the risk level, score, and model version.

## 3. System Components

| Component | Purpose |
|---|---|
| main.py | Handles API requests and responses |
| domain.py | Handles scoring and decision logic |
| model_adapter.py | Loads and uses the model |
| settings.py | Manages service settings |
| priority.json | Stores the provided model |
| tests/ | Checks API and model behavior |
| smoke.py | Checks the running service |
| Dockerfile | Packages the service |
| compose.yaml | Runs the container and checks readiness |

## 4. Docker Architecture

```mermaid
flowchart TD
    A[User] --> B[Host Port 8081]
    B --> C[Docker Container Port 8000]
    C --> D[FastAPI Service]
    D --> E[Model]
```

- Host address: 127.0.0.1:8081
- Container port: 8000
- Image title: Awlawiya student risk service
- The container runs as a non-root user.
- Readiness checks confirm that the model is available.

## 5. Build and Release Flow

```mermaid
flowchart TD
    A[Google Colab Notebook] --> B[GitHub Workshop Branch]
    B --> C[GitHub Actions]
    C --> D[Code Quality and Tests]
    D --> E[Docker Build and Compose]
    E --> F[Pull Request and Review]
    F --> G[Main Branch]
    G --> H[Release v1.0.1]
    H --> I[GHCR Image]
    I --> J[Staging Validation]
```

GitHub Actions checks the code, runs the tests,
builds the Docker image, and validates the service.

The release workflow publishes the checked image
to GitHub Container Registry (GHCR).

## 6. Project Source

The main project source is stored in:

- `notebooks/Awlawiya.ipynb`
- `.github/workflows/workshop.yml`

The notebook contains the workshop code and modifications.

[Google Colab Notebook](https://colab.research.google.com/drive/1y-raPY2qiBAkMqmFEgqdfnSiHZUCGalM)

[GitHub Repository](https://github.com/athebiah-hub/Awlawiya-athebyah-)

## 7. Generated Artifact

The application files, model, tests, and Docker files
are generated during the workshop workflow.

The final artifact is named `awlawiya-stage-3`
and is available through GitHub Actions.

[Stage 3 Artifact and Release Run](https://github.com/athebiah-hub/Awlawiya-athebyah-/actions/runs/49621549442)

[Release v1.0.1](https://github.com/athebiah-hub/Awlawiya-athebyah-/releases/tag/v1.0.1)

## 8. Production Limitation

The model uses synthetic data for learning purposes.
More validation is needed before using the service
with real student data.

## Training-program Attribution

This project was completed as part of the
Software Engineering Practices for AI Systems
workshop at SDAIA Academy.

The starter code was provided by the workshop instructor
and was reviewed, modified, and tested during the training.
Training-program reference: [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy).

#SDAIAAcademy

#SDAIAAcademy
