# 🥊 Project Mayhem

This repository is part of **Project Mayhem**, a microservices-based task, issue, and event management platform inspired by real-time coordination systems like GitHub Projects and Jira, extended for **hackathons, events, and large on-ground teams**.

---

## 🚀 Project Vision

Project Mayhem aims to help organizers, leads, and volunteers:
- Track **who is doing what**
- Understand **work progress in real time**
- Make informed decisions about **task assignment**
- Coordinate efficiently during high-pressure events

The system is designed with **scalability, modularity, and independent service ownership** in mind.

---

## 🧠 Architecture Overview

We follow a **microservices-based architecture**, where:
- Each service owns a specific business capability
- Each service has its **own database**
- Services can be **developed, deployed, and scaled independently**
- The frontend communicates **only via an API Gateway**

---

## 📌 Current Focus: Phase 1 (MVP)

We are currently working on **Phase 1**, which represents our **Minimum Viable Product (MVP)**.

### 🎯 Phase 1 Goal
Deliver a **fully functional, end-to-end backend system** that supports:
- Authentication & authorization
- Issue / task management
- User dashboards & basic analytics
- Centralized API access via a gateway

This phase is intentionally **scope-limited** to ensure:
- Stability
- Clear service boundaries
- Production-ready foundations

> **No additional features or services will be added until Phase 1 is complete end-to-end.**

---

## 🧩 Phase 1 Services

The following backend services are included in Phase 1:

### 1️⃣ Auth Service
Responsible for:
- User registration & login
- JWT-based authentication
- Role-based access control (Head / Lead / Volunteer)

---

### 2️⃣ Issue Service
Core business logic of the platform:
- Create, update, and assign issues (tasks)
- Subtasks and basic comments
- Status tracking (To-Do, In Progress, Done)

---

### 3️⃣ Profile Service
User-centric data and dashboards:
- Assigned and completed tasks
- Basic productivity metrics
- Read-only aggregation from Issue Service

---

### 4️⃣ API Gateway
Single entry point for all client requests:
- JWT validation
- Request routing to backend services
- Centralized access control

---

## 🗂️ Repository Structure (Phase 1)

```text
backend/
├── api-gateway/
├── auth-service/
├── issue-service/
├── profile-service/
