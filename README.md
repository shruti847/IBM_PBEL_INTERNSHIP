# IBM PBEL Cloud Computing Internship

This repository documents the tools and services studied during the IBM Project Based Experiential Learning (PBEL) Cloud Computing internship. All commands were prepared for **Ubuntu Linux (x86-64)**.

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Watson Text to Speech](#2-watson-text-to-speech)
3. [Watson Speech to Text](#3-watson-speech-to-text)
4. [IBM Cloudant Database](#4-ibm-cloudant-database)
5. [Postman and Data Retrieval](#5-postman-and-data-retrieval)
6. [Docker Hub and Docker Desktop](#6-docker-hub-and-docker-desktop)
7. [Minikube](#7-minikube)
8. [IBM Cloud CLI](#8-ibm-cloud-cli)
9. [IBM Cloud Container Registry](#9-ibm-cloud-container-registry)
10. [IBM Cloud Code Engine](#10-ibm-cloud-code-engine)
11. [Security and Clean-up](#11-security-and-clean-up)

## 1. Prerequisites

- An IBM Cloud account: <https://cloud.ibm.com>
- A Postman account: <https://www.postman.com>
- A Docker Hub account: <https://hub.docker.com>
- Basic utilities:

```bash
sudo apt update
sudo apt install -y curl ca-certificates
```

> Replace every value written as `<...>` with your own. Some IBM Cloud services may require an upgraded account.

## 2. Watson Text to Speech
## 🔗 Live Demo

[View the Text to Speech and Speech to Text demo](https://lustrous-fenglisu-eea0c0.netlify.app/)

Text to Speech (TTS) converts written text into audio.

**Setup:** In the IBM Cloud catalog, create a *Text to Speech* instance. Open **Manage** and copy the **API key** and **URL**.

```bash
export TTS_APIKEY="<tts-api-key>"
export TTS_URL="<tts-service-url>"

curl -X POST -u "apikey:$TTS_APIKEY" \
  -H "Content-Type: application/json" \
  -H "Accept: audio/wav" \
  -d '{"text":"Welcome to the IBM Cloud internship."}' \
  --output speech.wav \
  "$TTS_URL/v1/synthesize?voice=en-US_MichaelV3Voice"

aplay speech.wav
```

## 3. Watson Speech to Text

Speech to Text (STT) converts audio into a written transcript.

**Setup:** Create a *Speech to Text* instance and copy its **API key** and **URL**.

```bash
export STT_APIKEY="<stt-api-key>"
export STT_URL="<stt-service-url>"

curl -X POST -u "apikey:$STT_APIKEY" \
  -H "Content-Type: audio/wav" \
  --data-binary @speech.wav \
  "$STT_URL/v1/recognize"
```


## 4. IBM Cloudant Database

Cloudant is a managed NoSQL database that stores data as JSON documents and is accessed through an HTTP API.

### 4.1 Create the instance

1. In the IBM Cloud catalog, select **Cloudant**.
2. Choose a region and plan, and select an authentication method that includes **IAM**.
3. After provisioning, open **Service credentials** and create a new credential.
4. Note the `apikey` and `url` values.

### 4.2 Create the database and add data

1. Open the **Cloudant Dashboard**.
2. Select **Create Database**, enter `students`, and choose **Non-partitioned**.
3. Select **Create Document** and save a record:

```json
{
  "_id": "student001",
  "name": "Asha",
  "course": "B.Tech CSE",
  "year": 4
}
```

## 5. Postman and Data Retrieval

Register at Postman, then install the desktop application:

```bash
sudo snap install postman
```

### 5.1 Generate an IAM access token

- **Method:** `POST`
- **URL:** `https://iam.cloud.ibm.com/identity/token`
- **Body** (`x-www-form-urlencoded`):

| Key | Value |
|---|---|
| `grant_type` | `urn:ibm:params:oauth:grant-type:apikey` |
| `apikey` | `<cloudant-api-key>` |

Copy `access_token` from the response. In each request below, select **Authorization → Bearer Token** and paste it. Tokens expire after about one hour.

### 5.2 Retrieve and manage data

| Operation | Method | URL |
|---|---|---|
| List databases | `GET` | `<cloudant-url>/_all_dbs` |
| Retrieve all documents | `GET` | `<cloudant-url>/students/_all_docs?include_docs=true` |
| Retrieve one document | `GET` | `<cloudant-url>/students/student001` |
| Search documents | `POST` | `<cloudant-url>/students/_find` |
| Add a document | `POST` | `<cloudant-url>/students` |
| Update a document | `PUT` | `<cloudant-url>/students/student001` |
| Delete a document | `DELETE` | `<cloudant-url>/students/student001?rev=<rev>` |

Search body (raw JSON):

```json
{ "selector": { "year": 4 } }
```

An update requires the current `_rev` value in the request body.

## 6. Docker Hub and Docker Desktop

Docker packages an application and its dependencies into a portable **image**. A **container** is a running instance of an image.

### 6.1 Install Docker Desktop

Docker Desktop requires Ubuntu 24.04 LTS or 26.04 LTS and virtualisation support. First, add Docker's repository:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
```

Download the package and install it:

```bash
curl -LO https://desktop.docker.com/linux/main/amd64/docker-desktop-amd64.deb
sudo apt install ./docker-desktop-amd64.deb
systemctl --user start docker-desktop
docker --version
```

### 6.2 Create an image and container

```bash
mkdir docker-demo && cd docker-demo
echo '<h1>Hello from IBM PBEL Internship</h1>' > index.html
cat > Dockerfile << 'EOF'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
EOF

docker build -t myapp:v1 .
docker run -d -p 8080:80 --name myapp-container myapp:v1
curl http://localhost:8080
```

### 6.3 Repository, tag and push

A **repository** holds versions of an image, and a **tag** identifies a version. Create a repository named `myapp` on Docker Hub, then run:

```bash
docker login
docker tag myapp:v1 <dockerhub-username>/myapp:v1
docker push <dockerhub-username>/myapp:v1
docker pull <dockerhub-username>/myapp:v1
```

### 6.4 Common commands

| Command | Purpose |
|---|---|
| `docker images` | List images |
| `docker ps -a` | List all containers |
| `docker logs myapp-container` | View container logs |
| `docker stop myapp-container` | Stop a container |
| `docker start myapp-container` | Start a container |
| `docker rm myapp-container` | Remove a stopped container |
| `docker rmi myapp:v1` | Remove an image tag |

## 7. Minikube

Minikube runs a local Kubernetes cluster for learning and testing.

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

minikube start --driver=docker
minikube status
minikube kubectl -- get nodes
```

Deploy the image built earlier:

```bash
minikube image load myapp:v1
minikube kubectl -- create deployment myapp --image=myapp:v1
minikube kubectl -- expose deployment myapp --type=NodePort --port=80
minikube service myapp --url
```

## 8. IBM Cloud CLI

```bash
curl -fsSL https://clis.cloud.ibm.com/install/linux | sh
ibmcloud --version

ibmcloud login -r us-south        # add --sso for a federated ID
ibmcloud target -g Default

ibmcloud plugin install container-registry
ibmcloud plugin install code-engine
ibmcloud plugin list
```

## 9. IBM Cloud Container Registry

Container Registry is a private registry for storing images in IBM Cloud.

```bash
ibmcloud cr region-set us-south
ibmcloud cr namespace-add <namespace>
ibmcloud cr login

docker tag myapp:v1 us.icr.io/<namespace>/myapp:v1
docker push us.icr.io/<namespace>/myapp:v1
ibmcloud cr image-list
```

## 10. IBM Cloud Code Engine

Code Engine is a serverless platform that runs containerised applications without server management.

Create an API key under **Manage → Access (IAM) → API keys**, then run:

```bash
ibmcloud ce project create --name pbel-project
ibmcloud ce project select --name pbel-project

ibmcloud ce secret create --format registry --name icr-secret \
  --server us.icr.io --username iamapikey --password <ibm-cloud-api-key>

ibmcloud ce application create --name myapp \
  --image us.icr.io/<namespace>/myapp:v1 \
  --registry-secret icr-secret --port 80

ibmcloud ce application get --name myapp
```

Open the URL shown in the output to view the deployed application.

## 11. Security and Clean-up

- Never commit API keys, tokens or service credentials to GitHub.
- Delete unused resources to avoid charges:

```bash
ibmcloud ce application delete --name myapp
ibmcloud ce project delete --name pbel-project
ibmcloud cr image-rm us.icr.io/<namespace>/myapp:v1
minikube delete
```

## Author

**Shruti Mishra**, B.Tech Computer Science
