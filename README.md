# CST8915 Lab 8: Algonquin Pet Store (On Steroids) on AKS

**Name:** Dhruvansh Zala

**Student ID:** 041214130

**Course:** CST8915 Full-stack Cloud-native Development

**Semester:** Fall 2026

## Demo Video

🎥 [Watch my demo](https://youtu.be/MGV2319h1hk)

## What I did

In this lab I deployed the Algonquin Pet Store (On Steroids) to Azure Kubernetes Service. For Task 1, I forked all 8 service repos, built the Docker images on an Azure VM, pushed them to my Docker Hub account, and updated the YAML files so the cluster runs my images instead of the instructor's.

## Files in this repo

- [`aps-all-in-one-Task1.yaml`](aps-all-in-one-Task1.yaml): the main deployment file, updated to use my 6 app images
- [`admin-tasks.yaml`](admin-tasks.yaml): the virtual customer and virtual worker, updated to use my 2 simulator images

`secrets.yaml` is **not** included because it holds the shared OpenAI keys.

## My Docker Hub images

All images use the `lab8` tag:

| Service | Image |
|---|---|
| store-front | [dzala0210/store-front:lab8](https://hub.docker.com/r/dzala0210/store-front) |
| store-admin | [dzala0210/store-admin:lab8](https://hub.docker.com/r/dzala0210/store-admin) |
| order-service | [dzala0210/order-service:lab8](https://hub.docker.com/r/dzala0210/order-service) |
| product-service | [dzala0210/product-service:lab8](https://hub.docker.com/r/dzala0210/product-service) |
| makeline-service | [dzala0210/makeline-service:lab8](https://hub.docker.com/r/dzala0210/makeline-service) |
| ai-service | [dzala0210/ai-service:lab8](https://hub.docker.com/r/dzala0210/ai-service) |
| virtual-customer | [dzala0210/virtual-customer:lab8](https://hub.docker.com/r/dzala0210/virtual-customer) |
| virtual-worker | [dzala0210/virtual-worker:lab8](https://hub.docker.com/r/dzala0210/virtual-worker) |

## My cluster

- Resource group: `AlgonquinPetStoreRG`
- Cluster: `AlgonquinPetStoreCluster` in Sweden Central
- Node pools: `masterpool` (System) and `workerspool` (User), 1 node each
- Node size: **Standard_B2as_v2**

The lab asked for D2as_v4, but my Azure for Students subscription had no quota for that size (or the other D-series sizes I tried). The portal also blocked B-series sizes for the system pool, so I created the cluster with the Azure CLI (`az aks create`) and added the worker pool with `az aks nodepool add`.

## How I tested it

- `kubectl get deployments -o wide` showed all deployments using my `dzala0210/...:lab8` images
- Placed an order in the Store Front and saw it in the Store Admin
- Checked the virtual customer and virtual worker logs to see orders being created and completed
- Scaled order-service to 3 replicas and checked usage with `kubectl top`
- Added a product called "Squeaky Bone" in the Store Admin. The AI wrote the description and generated the image, and it showed up in the Store Front
- Opened the RabbitMQ dashboard with `kubectl port-forward` and saw the orders queue
- Used `mongosh` inside the MongoDB pod to see the saved orders in `orderdb`

## Task 2: Azure managed services

Right now MongoDB and RabbitMQ run as pods inside my cluster. That means I'm responsible for keeping them running, backing them up, and scaling them. Azure has managed services that could take that work away.

### MongoDB → Azure Cosmos DB for MongoDB

**What it is:** A fully managed database from Azure that works with the MongoDB API. Apps can talk to it with the same MongoDB drivers and queries they already use.

**Why it's a good fit:**
- The makeline-service could switch to it just by changing the connection string. (The makeline-service code even has a `cosmosdb.go` file already.)
- Azure handles backups, patching, and high availability, so the data isn't lost if a pod or node dies.
- It can scale up when there are more orders, without me changing anything in the cluster.

**What problem it solves:** In my cluster, MongoDB is a single pod. If that pod or its storage has a problem, the order data is at risk, and I have to manage it myself.

### RabbitMQ → Azure Service Bus

**What it is:** A fully managed message broker from Azure with queues and topics, built for reliable messaging between services.

**Why it's a good fit:**
- The order flow works the same way: order-service puts orders in a queue and makeline-service takes them out.
- It has features like guaranteed delivery and dead-letter queues for messages that fail.
- There's no broker for me to run, update, or scale. It can also use Azure identity instead of a hard-coded username and password like `username` / `password` in my YAML file.

**What problem it solves:** Right now RabbitMQ is one pod. If it goes down, orders can't be placed, and I have to look after it. One thing to note is that Service Bus uses AMQP 1.0, so the order-service and makeline-service code would need some small changes.

## What I learned

- The quota page in Azure shows which VM families you can actually use. Picking a size from the list isn't enough if your quota for that family is 0.
- Cloud Shell was using a different subscription (AVD-Prod), so my first `az aks create` failed until I switched to Azure for Students with `az account set`.
- The product service stores new products in memory, so when I deleted and redeployed the app, the product I added was gone.
- LoadBalancer services get new public IPs every time they're recreated, so I always checked `kubectl get services` first.
- SSH refused my key on Windows until only my own account had read permission on the `.pem` file.
