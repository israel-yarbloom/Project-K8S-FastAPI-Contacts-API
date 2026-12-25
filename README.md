# Contacts API on Kubernetes

A REST API for managing contacts, built with **FastAPI** and **MongoDB**, containerized with **Docker** and deployed to **Kubernetes**.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7.0-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)

## Architecture

```
Client ──► api-service (NodePort 30080) ──► api pod (FastAPI :8000)
                                                 │
                                                 ▼
                           mongodb-service (ClusterIP) ──► mongodb pod (mongo:7.0 :27017)
```

- **API pod** runs the FastAPI app from the `israelyarbloom/contacts-api:v1` image on Docker Hub.
- **MongoDB pod** stores the contacts in the `contactsdb` database.
- The API finds the database through the internal `mongodb-service` DNS name. Connection settings come from environment variables (`MONGO_HOST`, `MONGO_PORT`, `MONGO_DB`).
- Only the API is exposed outside the cluster, through a NodePort service.

## Project structure

```
.
├── app/
│   ├── main.py                  # FastAPI routes
│   ├── data/data_interactor.py  # MongoDB access layer
│   ├── Dockerfile
│   └── requirements.txt
└── k8s/
    ├── api-pod.yaml
    ├── api-service.yaml
    ├── mongodb-pod.yaml
    └── mongodb-service.yaml
```

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/contacts` | List all contacts |
| POST | `/contacts` | Create a contact |
| PUT | `/contacts/{id}` | Update a contact |
| DELETE | `/contacts/{id}` | Delete a contact |

Interactive docs (Swagger UI) are available at `/docs`.

## Getting started

### Build and push the image

```bash
cd app
docker build -t <your-dockerhub-user>/contacts-api:v1 .
docker push <your-dockerhub-user>/contacts-api:v1
```

If you use your own image, update the `image` field in `k8s/api-pod.yaml`.

### Deploy to Kubernetes

```bash
kubectl apply -f k8s/
kubectl get pods,svc
```

The API is then available at `http://<node-ip>:30080` (with Minikube: `minikube service api-service --url`).

### Example

```bash
curl -X POST http://<node-ip>:30080/contacts \
  -H "Content-Type: application/json" \
  -d '{"fisrt_name": "Dana", "last_name": "Levi", "phone_num": "050-0000000"}'

curl http://<node-ip>:30080/contacts
```

## What I practiced

- Writing a Dockerfile for a Python web service and publishing the image to Docker Hub
- Writing Kubernetes manifests for Pods and Services
- Service discovery between pods through ClusterIP services
- Configuring an application through environment variables

## Possible next steps

- Replace Pods with Deployments, and add a PersistentVolumeClaim for MongoDB data
- Move connection settings to a ConfigMap and Secret
- Add liveness and readiness probes
