# 🚀 Three-Tier Application Deployment & Monitoring on AWS

## 📌 Overview

This project demonstrates the deployment of a **production-style three-tier web application** on AWS along with **infrastructure monitoring and observability**.

The system is designed with clear separation of concerns:

* **Frontend Layer** – User Interface
* **Backend Layer** – API & Business Logic
* **Database Layer** – Persistent Storage

Additionally, the system is monitored using **Prometheus, Grafana, and Node Exporter** to track performance and system health.

---

## 🏗️ Architecture

```
User → Frontend (React + Node) → Backend (Node API) → Database (MySQL)
```

### Key Components:

* **Frontend:** React + Node.js (served on EC2)
* **Backend:** Node.js API server (separate EC2)
* **Database:** MySQL (separate EC2 instance)
* **Monitoring Stack:**

  * Prometheus
  * Grafana
  * Node Exporter

---

## ☁️ AWS Infrastructure

* **EC2 Instances:**

  * Frontend Server
  * Backend Server
  * Database Server

* **Networking:**

  * All instances deployed within the same **VPC**
  * Controlled communication between tiers

* **Security Groups:**

  * Frontend → Public (HTTP access)
  * Backend → Restricted access (only frontend)
  * Database → Accessible only from backend

---

## ⚙️ Deployment Steps

### 1. Infrastructure Setup

* Launched multiple EC2 instances for each tier
* Configured security groups for controlled communication
* Ensured proper network isolation between tiers

---

### 2. Frontend Deployment

* Installed Node.js and required dependencies
* Built React application
* Served application on port 80
* Configured API endpoint to communicate with backend

---

### 3. Backend Deployment

* Installed Node.js and dependencies
* Cloned backend repository
* Started API server
* Ensured backend is accessible from frontend

---

### 4. Database Setup

* Installed MySQL on EC2 instance
* Configured database for backend connectivity
* Ensured database access is restricted to backend only

---

### 5. Integration & Validation

* Verified frontend-to-backend communication
* Ensured backend can query database successfully
* Tested full end-to-end application flow

---

## 📊 Monitoring & Observability

### Tools Used:

* **Node Exporter** – Collect system-level metrics
* **Prometheus** – Metrics collection & storage
* **Grafana** – Visualization dashboards

---

### Monitoring Setup:

1. Installed Node Exporter on EC2 instances
2. Configured Prometheus to scrape metrics
3. Integrated Prometheus with Grafana
4. Created dashboards to visualize:

   * CPU Usage
   * Memory Usage
   * Disk Utilization
   * System Performance Metrics

---

## 🔐 Security & Best Practices

* Implemented **tier-based access control**
* Restricted backend and database exposure
* Used **security groups** for controlled communication
* Ensured minimal public exposure (only frontend)

---

## 🧠 Key Learnings

* Understanding of **multi-tier architecture on cloud**
* Practical experience with **AWS infrastructure setup**
* Importance of **network isolation and security**
* Hands-on exposure to **monitoring and observability tools**
* Debugging real-world deployment issues

---

## 📌 Future Improvements

* Use **RDS instead of MySQL on EC2**
* Implement **Load Balancer (ALB)**
* Add **Auto Scaling**
* Containerize application using **Docker**
* Automate deployment using **CI/CD pipelines**

---

## 🏁 Conclusion

This project demonstrates a complete **end-to-end DevOps workflow**, including:

* Infrastructure provisioning
* Application deployment
* Networking & security
* Monitoring & observability

It reflects practical understanding of deploying and managing scalable systems on AWS.
