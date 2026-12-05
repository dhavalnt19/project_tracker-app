# CivilTrack — Complete Setup & Deployment Guide (Docker Desktop + VS Code + Kubernetes)

This guide covers everything you need to run **CivilTrack** on an 8 GB Windows laptop—from local **Docker Compose** and **Docker Watch** to **local Kubernetes (no cloud required)**, **team/LAN collaboration**, and optional **Google Cloud GKE** deployment.

## 1. Windows Laptop Setup (8 GB RAM Optimization & Tools)

### 1.1 Cap WSL 2 Memory (Recommended for 8 GB RAM)

Run this in PowerShell so WSL 2 stays within 3 GB and keeps Windows responsive:

```
@"
[wsl2]
memory=3GB
processors=2
swap=2GB
"@ | Out-File -Encoding ascii "$env:USERPROFILE\.wslconfig"

wsl --shutdown

```

### 1.2 Install Docker Desktop & VS Code

1. Install [Docker Desktop for Windows](https://www.google.com/search?q=https%3A%2F%2Fdocs.docker.com%2Fdesktop%2Fsetup%2Finstall%2Fwindows-install%2F) (or run `winget install -e --id Docker.DockerDesktop` in PowerShell). Keep **Use WSL 2 instead of Hyper-V** enabled.

2. Open **Docker Desktop** and wait until the bottom-left / tray status shows **Engine running**.

3. Open **VS Code** on your `civiltrack` folder (`File -> Open Folder`), press `Ctrl + Shift + X`, and install the **Docker** and **Kubernetes** extensions by Microsoft.

4. Verify in VS Code's terminal (`` Ctrl + ` ``):

```
docker version

```

## 2. Run CivilTrack Locally with Docker Compose & Watch

1. Extract `civiltrack-prototype.zip` (for example to `C:\Projects\civiltrack`).

2. Update your passwords in `secrets/db_password.txt` and `secrets/session_secret.txt`:

```
Set-Content -Path "secrets\db_password.txt" -Value "MyStrongDbPass#2026" -NoNewline
Set-Content -Path "secrets\session_secret.txt" -Value "MyLongRandomSessionKey#2026" -NoNewline

```

3. Start the app and PostgreSQL:

```
docker compose up --build

```

4. Open `http://localhost:8000` in your browser:

   * Sign in with **`admin` / `admin123`** or **`engineer1` / `eng123`**, or click **Register Engineer**.

   * **Add, Edit, and Delete** Civil Projects.

   * Open **Site Updates** to post an engineer milestone update with a **site photo** (JPG/PNG/WEBP, max 5 MB).

   * Check `http://localhost:8000/healthz` (`{"status":"ok","storage_backend":"local"}`).

### 2.1 Live Auto-Reload with Docker Compose Watch

To auto-sync code changes while developing, run:

```
docker compose watch

```

* Edits inside `app/` automatically sync and restart the web container (`sync+restart`).

* Edits to `requirements.txt` automatically rebuild the image (`rebuild`).

### 2.2 Verify Database & Photo Persistence

Press `Ctrl + C`, run `docker compose down` (without `-v`), then run `docker compose up`. Your projects and uploaded photos remain saved in `pgdata` and `uploads_data`.

## 3. Team & LAN Collaboration Workflow

### 3.1 Independent 3-Member Git Split

Lock these shared contracts on Day 1: app port `8000`, `GET /healthz` returning HTTP `200`, and secret paths `/run/secrets/db_password` and `/run/secrets/session_secret`.

* **Member 1 (App & Auth):** Works in `app/` and `requirements.txt` (`feat/app-auth`). Can run FastAPI directly against one throwaway Postgres container:

  ```
  docker run -d --name civiltrack-dev-db -e POSTGRES_USER=civiltrack -e POSTGRES_PASSWORD=devpass -e POSTGRES_DB=civiltrack -p 5432:5432 postgres:16-alpine
  $env:DB_HOST="localhost"; $env:DB_PASSWORD="devpass"
  uvicorn app.main:app --reload
  
  ```

* **Member 2 (Docker & Database):** Works on `Dockerfile`, `compose.yaml`, and `secrets/*.example` (`feat/docker-db`).

* **Member 3 (Kubernetes):** Works in `k8s/` and docs (`feat/k8s-deploy`).

Never commit `secrets/` or `uploads/` to GitHub (`.gitignore` excludes both).

### 3.2 Lightweight LAN Setup (1 Host + 2 Clients)

If teammates' 8 GB laptops struggle with Docker Desktop:

1. Run `docker compose up --build` on **one** Host PC on your Wi-Fi/LAN, find its IP (`ipconfig`), and allow TCP ports `8000` and `5432` on **Private** networks in Windows Firewall.

2. Teammates can test at `http://<HOST-IP>:8000`, and the Python developer can set `$env:DB_HOST="<HOST-IP>"`.

## 4. Local Kubernetes (No Cloud Required)

| Docker Compose Concept | Kubernetes Equivalent | Manifest File | 
| ----- | ----- | ----- | 
| `secrets:` (`db_password`, `session_secret`) | `Secret` (`civiltrack-secrets`) | `k8s/01-secret.example.yaml` | 
| `volumes:` (`pgdata`) | `PersistentVolumeClaim` (`civiltrack-pgdata`) | `k8s/01-postgres-pvc.yaml` | 
| `db` service (`postgres:16-alpine`) | `Deployment` + `Service` (`db`) | `k8s/02-postgres.yaml` | 
| `web` service (`civiltrack-web`) | `Deployment` (`replicas: 2`) + `Service` (`LoadBalancer`) | `k8s/03-webapp.yaml` | 
| `restart: unless-stopped` | `livenessProbe` + `readinessProbe` on `/healthz` | `k8s/03-webapp.yaml` | 

### Option A — Docker Desktop Built-In Kubernetes (Easiest on Windows)

1. Stop Docker Compose (`docker compose down`) to free RAM.

2. In **Docker Desktop**, go to **Settings -> Kubernetes**, check **Enable Kubernetes**, and click **Apply & Restart**.

3. In `k8s/03-webapp.yaml`, set these three values for local use:

   * `image: civiltrack-web:1.0`

   * `imagePullPolicy: IfNotPresent`

   * `STORAGE_BACKEND: local`

4. Build the image, create the Secret, and deploy in VS Code's terminal:

```
docker build -t civiltrack-web:1.0 .

kubectl create secret generic civiltrack-secrets `
  --from-file=db_password=secrets/db_password.txt `
  --from-file=session_secret=secrets/session_secret.txt

kubectl apply -f k8s/01-postgres-pvc.yaml
kubectl apply -f k8s/02-postgres.yaml
kubectl apply -f k8s/03-webapp.yaml

```

5. Watch pods start and open `http://localhost` (Docker Desktop exposes `LoadBalancer` port `80` on `localhost`):

```
kubectl get pods -w

```

### Option B — Local Kubernetes with Minikube (Alternative)

1. Install Minikube and `kubectl` directly if needed:

   ```
   winget install -e --id Kubernetes.minikube
   winget install -e --id Kubernetes.kubectl
   
   ```

2. Start Minikube, build inside its Docker daemon, and deploy:

   ```
   minikube start --driver=docker --cpus=2 --memory=2048
   & minikube -p minikube docker-env --shell powershell | Invoke-Expression
   docker build -t civiltrack-web:1.0 .
   kubectl create secret generic civiltrack-secrets --from-file=db_password=secrets/db_password.txt --from-file=session_secret=secrets/session_secret.txt
   kubectl apply -f k8s/01-postgres-pvc.yaml
   kubectl apply -f k8s/02-postgres.yaml
   kubectl apply -f k8s/03-webapp.yaml
   minikube service civiltrack-web --url
   
   ```

## 5. Crash Recovery Demo (Self-Healing)

1. Open the **Kubernetes** sidebar in VS Code (or run `kubectl get pods -w` in the terminal).

2. In CivilTrack, click **Simulate Crash** in the bottom **DevOps Self-Healing Demo** bar.

3. The crashed container exits (`os._exit(1)`), `readinessProbe` routes traffic to the healthy second replica, and `livenessProbe` restarts the crashed Pod automatically (`RESTARTS` increments to `1`, status returns to `Running`).

4. To hide the crash button in production, set `ENABLE_CRASH_DEMO: "false"` in `k8s/03-webapp.yaml`.

## 6. Optional: Deploy to Google Cloud (GKE Autopilot + Cloud Storage)

When you are ready to host CivilTrack publicly 24/7 on Google Cloud:

1. Install the [Google Cloud CLI](https://www.google.com/search?q=https%3A%2F%2Fcloud.google.com%2Fcli), then run `gcloud components install kubectl gke-gcloud-auth-plugin` and `gcloud init`.

2. Enable APIs and create a Cloud Storage bucket for site photos:

   ```
   export PROJECT_ID="your-gcp-project-id"
   export REGION="asia-south1"
   export BUCKET_NAME="${PROJECT_ID}-civiltrack-photos"
   gcloud config set project $PROJECT_ID
   gcloud services enable container.googleapis.com artifactregistry.googleapis.com storage.googleapis.com
   gcloud storage buckets create gs://${BUCKET_NAME} --location=${REGION}
   gcloud storage buckets add-iam-policy-binding gs://${BUCKET_NAME} --member=allUsers --role=roles/storage.objectViewer
   
   ```

3. Build via Cloud Build, create the GKE Autopilot cluster, update `REGION`, `PROJECT_ID`, and `YOUR_GCS_BUCKET_NAME` in `k8s/03-webapp.yaml`, and deploy:

   ```
   gcloud artifacts repositories create civiltrack --repository-format=docker --location=${REGION}
   gcloud builds submit --tag ${REGION}-docker.pkg.dev/${PROJECT_ID}/civiltrack/web:1.0 .
   gcloud container clusters create-auto civiltrack-cluster --region=${REGION}
   gcloud container clusters get-credentials civiltrack-cluster --region=${REGION}
   kubectl create secret generic civiltrack-secrets --from-file=db_password=secrets/db_password.txt --from-file=session_secret=secrets/session_secret.txt
   kubectl apply -f k8s/01-postgres-pvc.yaml
   kubectl apply -f k8s/02-postgres.yaml
   kubectl apply -f k8s/03-webapp.yaml
   kubectl get service civiltrack-web -w
   
   ```