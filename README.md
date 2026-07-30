Forked repo link: https://github.com/kasunkosala/devops-cicd.git

# 🐳 Docker + Jenkins CI/CD Pipeline

Automatically build a Docker image from my repo and push it straight to Docker Hub. 🚀

---

## 📦 What I'll Build

```
GitHub Repo ──▶ Jenkins Pipeline ──▶ Docker Build ──▶ Docker Hub Push 📤
```

Push code → Jenkins clones it → builds a Docker image → ships it to Docker Hub. No manual `docker build` / `docker push` ever again.

---

## 🧰 Prerequisites

Before setting up the pipeline, make sure I have:

- ✅ A forked/cloned GitHub repo (e.g. `devops-cicd`) with a `Dockerfile` in the root
- ✅ **Docker Desktop** installed and running on Jenkins server (Windows)
- ✅ A **Docker Hub Access Token** (see below)
- ✅ Jenkins running locally, e.g. `http://localhost:8080`

### Creating a Docker Hub Access Token
1. Go to **Docker Hub → Account Settings → Security → Personal Access Tokens**
2. Click **New Access Token**
3. Description: `jenkins-token`
4. Expiration: `90 days` (or preference)
5. Access permissions: **Read & Write**
6. Click **Generate** → ⚠️ **copy it immediately**, it won't be shown again

---

## Step 1: Add Docker Hub Credentials to Jenkins

`Manage Jenkins → Credentials → System → Global credentials → Add Credentials`

| Field | Value |
|---|---|
| Kind | Username with password |
| Username | Docker Hub username |
| Password | The Access Token generated above |
| ID | `dockerhub-credentials` |

> ⚠️ The ID must be **exactly** `dockerhub-credentials` — the pipeline script references it directly.

---

## Step 2: Create a New Pipeline Job

1. Jenkins Dashboard → **New Item**
2. Give it a name (e.g. `docker-cicd`)
3. Select **Pipeline** → **OK**

---

## Step 3: Add the Pipeline Script

Scroll to the **Pipeline** section, choose **Pipeline script**, and paste:

```groovy

pipeline {
    agent any
    environment {
        // Define Docker Hub username and image name 
        DOCKER_IMAGE = "piyumali123/gscomp367"
        DOCKER_TAG = "latest"
    }
    stages {
        // ---------- STAGE 1: Pull Git Repository ----------
        stage('Clone Repository') {
            steps {
                echo 'Cloning the forked repository...'
                git branch: 'master', 
                    url: 'https://github.com/hirunikasiriardhana/devops-cicd.git'
            }
        }
        // ---------- STAGE 2: Build Docker Image ----------
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t %DOCKER_IMAGE%:%DOCKER_TAG% .'
            }
        }
        // ---------- STAGE 3: Push it to the Docker Hub  ----------
        stage('Push to Docker Hub') {
    steps {
        echo 'Pushing image to Docker Hub...'
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-credentials', 
            usernameVariable: 'DOCKER_USER', 
            passwordVariable: 'DOCKER_PASS'
            )]) 
            {
            bat '''
                docker login -u %DOCKER_USER% -p %DOCKER_PASS%
                docker push %DOCKER_IMAGE%:%DOCKER_TAG%
            '''
                
            }
        
    }
            
        }
        
    }
    
}

```

> 🔧 Replace `<dockerhub-username>/<image-name>` and `<username>/<repo>` with your actual values.

Click **Save**.

---

## Step 4: Run the Pipeline

1. Open pipeline job
2. Click **Build Now**
3. Watch **Console Output** for progress through all 3 stages:

| Stage | What Happens | Success Marker |
|---|---|---|
| 1️⃣ Clone Repository | Pulls forked repo | `git branch: 'master', url: '...'` |
| 2️⃣ Build Docker Image | Builds the image locally | `docker build` completes |
| 3️⃣ Push to Docker Hub | Logs in & pushes the image | `docker login` + `docker push` succeed |

---

## ✅ Troubleshooting Checklist

If a build fails, check these first:

- [ ] Is Docker installed on the Jenkins server? Run `docker --version` to confirm
- [ ] Does the Jenkins credential ID exactly match `dockerhub-credentials`?
- [ ] Is `DOCKER_IMAGE` in the correct format `username/image-name` (one slash, not two)?
- [ ] Is there a `Dockerfile` in the root of the repository?
- [ ] Is Jenkins server Windows-based? If so, confirm using `bat` and `%VAR%` syntax (not `sh` / `$VAR`, which are for Linux agents)

---

## 🔒 Security Reminder

- **Never hardcode Docker Hub username/password or token** directly in the pipeline script — always use Jenkins Credentials (`withCredentials`) like shown above.
- Set a reasonable **expiration date** on the Docker Hub access token, and rotate it periodically.
- If a token is ever exposed accidentally (e.g. pasted in a chat, committed to Git), **revoke it immediately** in Docker Hub → Security settings and generate a new one.
- Add a `.gitignore` for any local `.env` or secret files so they never get committed.

---

## 🎉 That's It!

Every time this pipeline runs, code gets cloned, containerized, and shipped to Docker Hub — fully automated. 🚢

<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/f36834b4-cffe-41bc-a927-0c1581fca1e0" />



