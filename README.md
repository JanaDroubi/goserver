# Goserver 🚀

**A lightweight, configurable Go web server** built during the [Boot.dev Docker Course](https://www.boot.dev).  
Simple, fast, and containerized – perfect for learning Docker deployment!

[![Go Version](https://img.shields.io/badge/Go-1.24+-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://golang.org)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![Docker Hub](https://img.shields.io/badge/Docker_Hub-janadroubi%2Fgoserver-0db7ed?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/r/janadroubi/goserver)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

**Zero dependencies • Configurable port • Ready to deploy**

---

## ✨ Features

- ⚡ **Lightning fast** – Compiled Go binary, no runtime overhead
- 🔧 **Configurable** – Set port via environment variable
- 🐳 **Dockerized** – Run anywhere with Docker
- 📦 **Multi-version** – Tagged releases (latest, 0.1.0, 0.2.0)
- 🚀 **Production ready** – Health check endpoint included

---

## 🐳 **Run from Docker Hub (Easiest!)**

Pull and run instantly – no Go installation needed!

### Latest version:
```bash
# Pull the image
docker pull janadroubi/goserver:latest

# Run it!
docker run -p 8991:8991 janadroubi/goserver:latest
```

### Specific version:
```bash
# Version 0.2.0 (with updated message)
docker pull janadroubi/goserver:0.2.0
docker run -p 8991:8991 janadroubi/goserver:0.2.0

# Version 0.1.0 (original)
docker pull janadroubi/goserver:0.1.0
docker run -p 8991:8991 janadroubi/goserver:0.1.0
```

Open your browser: **http://localhost:8991**

---

## 🔧 **Configuration**

The server port is configurable via environment variable:

```bash
# Run on custom port (e.g., 8080)
docker run -p 8080:8080 -e PORT=8080 janadroubi/goserver:latest
```

Default port: `8991`

---

## 📦 **Available Tags on Docker Hub**

| Tag | Description | Message |
|-----|-------------|---------|
| `latest` | Most recent version | "Hi Docker, I pushed a new version." |
| `0.2.0` | Version 2 | "Hi Docker, I pushed a new version." |
| `0.1.0` | Original version | "Hello from Docker! I'm a Go server." |

---

## 🛠 **Build Locally**

Want to build from source?

### Prerequisites:
- Go 1.24+
- Docker (optional)

### Steps:

```bash
# 1. Clone the repository
git clone https://github.com/janadroubi/goserver.git
cd goserver

# 2. Build the binary
GOOS=linux GOARCH=amd64 go build -o goserver

# 3. Run locally
./goserver

# Or build Docker image
docker build -t janadroubi/goserver:local .
docker run -p 8991:8991 janadroubi/goserver:local
```

---

## 📡 **API Endpoint**

```
GET /
```

**Response:**
```html
<html>
<head></head>
<body>
    <p>Hi Docker, I pushed a new version.</p>
</body>
</html>
```

---

## 🚢 **Deployment Pipeline**

```mermaid
graph LR
    A[Write Code] --> B[Commit to GitHub]
    B --> C[Build Docker Image]
    C --> D[Push to Docker Hub]
    D --> E[Pull & Run Anywhere]
```

---

## 📋 **Commands Cheat Sheet**

```bash
# Docker Hub operations
docker pull janadroubi/goserver:latest
docker run -p 8991:8991 janadroubi/goserver:latest
docker push janadroubi/goserver:0.3.0

# Local development
go build -o goserver
./goserver
docker build -t janadroubi/goserver:local .

# View images
docker images | grep goserver
```

---

## 📜 **License**

MIT – Free for personal and commercial use.

---

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-janadroubi%2Fgoserver-181717?style=flat-square&logo=github)](https://github.com/janadroubi/goserver)
[![Docker Hub](https://img.shields.io/badge/Docker_Hub-janadroubi%2Fgoserver-0db7ed?style=flat-square&logo=docker)](https://hub.docker.com/r/janadroubi/goserver)

</div>
