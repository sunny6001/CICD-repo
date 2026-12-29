# CICD-repo

A Python Flask web application packaged as a Docker container.

## Run locally

```bash
python -m pip install -r requirements.txt
python app.py
```

Open http://localhost:8080. The health endpoint is available at
http://localhost:8080/health.

## Run with Docker

```bash
docker build -t cicd-python-app .
docker run --rm -p 8080:8080 cicd-python-app
```

## Test

```bash
python -m unittest -v
```
