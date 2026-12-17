# CI/CD Python Project

## Project Overview
This project demonstrates an end-to-end CI/CD pipeline for a Python Flask application using Jenkins and GitHub.

The objective is to automate application dependency installation, build preparation, automated testing and deployment.

## Technologies Used
- Python
- Flask
- Pytest
- Git
- GitHub
- Jenkins

## Project Structure

```text
cicd-python-project/
│
├── app/
│   └── app.py
│
├── tests/
│   └── test_app.py
│
├── build/
├── requirements.txt
├── Jenkinsfile
├── README.md
└── .gitignore
```

## Application Details

This project contains a simple Flask web application with two endpoints.

| Endpoint | Description |
|---|---|
| `/` | Displays the welcome message |
| `/health` | Returns application health status |

## Prerequisites
- Python 3
- pip
- Git

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/VaibhavRamteke-1/cicd-python-project.git
cd cicd-python-project
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

Linux:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app/app.py
```

Open:

- http://localhost:5000/
- http://localhost:5000/health

## Run Automated Tests

```bash
python -m pytest -v
```

## CI/CD Pipeline

Jenkins automates the following activities:

1. Checkout source code from GitHub.
2. Install Python dependencies.
3. Prepare application build files.
4. Execute automated tests.
5. Deploy the application

## Future Enhancements
- Docker containerization
- Kubernetes deployment
- Prometheus and Grafana monitoring
- Argo CD and GitOps integration

## Author
Vaibhav Ramteke
