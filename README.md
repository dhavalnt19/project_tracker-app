CivilTrack — Containerized Civil Project Records & Kubernetes App

A containerized Civil Engineering Project & Field Update web application built with FastAPI, PostgreSQL, Docker Compose (Secrets + Watch), and Kubernetes (livenessProbe / readinessProbe self-healing).

Features

Civil Project Records (CRUD): Add, edit, and delete civil projects with location, client, budget, status, lead engineer, and completion percentage.

Engineer Site Updates & Photo Uploads: Authenticated engineers post milestone logs with site photos (stored in a persistent Docker volume locally, or Cloud Storage / S3 in production).

Zero-Hardcoded-Secrets Auth: Multi-user scrypt password hashing, signed HttpOnly session cookies, and file-based secrets mounted read-only at /run/secrets/.

Kubernetes Self-Healing: 2-replica Deployment with /healthz readiness & liveness probes, PostgreSQL PersistentVolumeClaim, and a toggleable Simulate Crash demo bar (ENABLE_CRASH_DEMO).

Quickstart (Local Docker Compose)

Create your local secret files from the .example templates (ignored by .gitignore):

cp secrets/db_password.txt.example secrets/db_password.txt
cp secrets/session_secret.txt.example secrets/session_secret.txt


Replace the placeholder text inside both .txt files with your own strong passwords.

Start the app and PostgreSQL (or run docker compose watch for live code sync):

docker compose up --build


Open http://localhost:8000 and click Register Engineer to create your first account (the first registered user is automatically assigned the admin role).

Local Kubernetes Deployment (No Cloud Required)

Tested on Docker Desktop Kubernetes and Minikube:

Build the local container image:

docker build -t civiltrack-web:1.0 .


Create the Kubernetes Secret from your local files:

kubectl create secret generic civiltrack-secrets \
  --from-file=db_password=secrets/db_password.txt \
  --from-file=session_secret=secrets/session_secret.txt


Deploy PostgreSQL (PersistentVolumeClaim) and the 2-replica web app:

kubectl apply -f k8s/


Watch pods and test crash recovery:

kubectl get pods -w


Open http://localhost (or run kubectl port-forward service/civiltrack-web 8000:80) and click Simulate Crash in the bottom DevOps demo bar. Kubernetes detects the failed /healthz probe and restarts the crashed Pod automatically while the second replica keeps serving traffic.

Security & Privacy Notes

No real passwords, API keys, IP addresses, or .env files are stored in this repository.

secrets/*.txt and uploads/ are excluded in .gitignore.

Set ENABLE_CRASH_DEMO: "false" in k8s/03-webapp.yaml before exposing publicly.

Project Structure

civiltrack/
├── app/
│   ├── main.py              # FastAPI app, scrypt auth, CRUD & photo uploads
│   └── static/logo.svg      # App logo & favicon
├── k8s/                     # Local-ready Kubernetes manifests (PVC, Postgres, WebApp)
├── k8s-gcp-optional/        # Optional GCP GKE + Cloud Storage manifest
├── secrets/                 # *.example templates (real *.txt files are gitignored)
├── Dockerfile               # Non-root Python 3.12 container
├── compose.yaml             # Postgres + WebApp + Secrets + Compose Watch
├── requirements.txt
├── Setup.md                 # Full Windows, Team/LAN, K8s & optional GCP guide
└── README.md
