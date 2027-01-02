
<div align="center">

# FULLSTACK WEB DEVELOPMENT

**Academic Team Project · Ton Duc Thang University**

**Real-time Chat & Video Call Platform** (*Hệ thống Nhắn tin & Gọi điện Trực tuyến*)

![Status](https://img.shields.io/badge/Status-Planning-EAB308?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-0.0.0-2563EB?style=for-the-badge)
![Semester](https://img.shields.io/badge/Semester-HK2%202026--2027-64748B?style=for-the-badge)

[Overview](#overview) •
[Tech Stack](#tech-stack) •
[Features](#feature-levels) •
[Roadmap](#roadmap) •
[Documentation](#documentation) •
[Team](#team)

</div>

---

## Overview

An academic project developed as part of the
Fullstack Web Development course (`502093`) at Ton Duc Thang University.

The project builds an online communication platform similar to Zalo Web, Discord, or Slack,
supporting real-time text messaging, file sharing, group chat, and peer-to-peer Audio/Video calls,
with a focus on **scalability and high performance** under large concurrent user loads.

| Information | Details |
| :--- | :--- |
| University | Ton Duc Thang University |
| Faculty | Information Technology |
| Course | Fullstack Web Development (`502093` · Group `N01`) |
| Semester | HK2 2026–2027 |
| Instructor | Vũ Đình Hồng |
| Team Name | Yumo |
| Project Name (EN) | Real-time Chat & Video Call Platform |
| Project Name (VN) | Hệ thống Nhắn tin & Gọi điện Trực tuyến |
| Project Status | Planning (Topic Approved) |
| Timeline | 01/01/2027 – 12/03/2027 |

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | TBD *(ReactJS recommended)* |
| Backend | TBD *(Node.js & Express.js with Socket.io recommended; or Python & Django with Django Channels)* |
| Database | MongoDB (Message Logs) · SQL or MongoDB (Users & Relations) |
| Cache & Pub/Sub | Redis *(required for Level 4)* |
| Authentication | JWT |
| Real-time Calling | WebRTC (Peer-to-Peer) |
| Load Balancing | Nginx *(Level 4)* |
| Message Queue | RabbitMQ or Kafka *(optional, Level 4)* |
| Testing | TBD |
| Deployment | Docker & Docker Compose *(required)* |

## Project Structure

```text
.
├── .github/            # GitHub configurations
├── frontend/           # Client-side application
├── backend/            # Server-side application
├── nginx/              # Nginx reverse proxy & load balancer config
├── database/           # Database schemas and migrations
├── docs/               # Project documentation
├── tests/              # Test suites
├── scripts/            # Development utilities
├── docker-compose.yml  # Multi-service orchestration
└── README.md
```

## Feature Levels

Features are implemented progressively from Level 1 to Level 4:

### Level 1: Basic Chat (MVP)
- **Authentication:** Register and login with JWT.
- **Contacts:** Search users by email/name, send and accept friend requests.
- **1-1 Private Chat:**
  - Real-time text messaging without page reload.
  - Persistent chat history stored in the database.
  - Message status indicators (Sent, Seen).

### Level 2: Groups & Multimedia
- **Group Chat:** Create groups, add/remove members, leave group, disband group (leader only).
- **Multimedia Messaging:** Send images and file attachments with image preview before sending.
- **Presence System:** Real-time Online/Offline status and `"User is typing..."` indicator.

### Level 3: Audio/Video Call (WebRTC)
- **Signaling Server:** Handshake mechanism to connect two peers.
- **1-on-1 Video Call:** Peer-to-peer video calling with Mic toggle, Camera toggle, End Call, and incoming call ringing popup.

### Level 4: High Performance & Scalability
- **Scaling WebSocket with Redis Adapter:** Redis Pub/Sub synchronization across multiple backend server instances.
- **Load Balancing:** Nginx reverse proxy inside Docker distributing requests across backend containers.
- **Caching:** Redis caching for frequently accessed data (e.g., user profiles, friend lists).
- **Message Queue *(Optional)*:** RabbitMQ or Kafka for asynchronous heavy tasks (e.g., image compression, async chat log persistence).

## Roadmap

- [x] Initialize repository
- [x] Form team (Yumo) and register approved topic
- [x] Define project requirements (Levels 1–4)
- [ ] Research and select technologies
- [ ] Design system architecture
- [ ] Design database
- [ ] Design UI/UX
- [ ] Implement frontend
- [ ] Implement backend
- [ ] Integrate system components
- [ ] Testing and quality assurance
- [ ] Deployment
- [ ] Final report and presentation

## Getting Started

Setup instructions will be provided once the
technology stack has been finalized.
The final system must be runnable with a single `docker-compose` command.

## Deliverables

- **Source Code:** Pushed to the faculty GitLab repository (on a non-default branch kept unlocked until the deadline) with clearly separated directories (`client`/`frontend`, `server`/`backend`, `nginx`, etc.).
- **Docker Configuration:** A `docker-compose.yml` defining Backend (with support for multiple replicas for Level 4), Frontend, MongoDB, Redis, and Nginx.
- **Final Report:**
  - System architecture diagrams (Socket message flow & WebRTC connection flow).
  - Level 4 performance/scaling explanation (Nginx + Redis Pub/Sub) with proof screenshots/logs from at least 2 backend containers.
  - Database design (ERD/Schema, focusing on message log storage).

## Timeline & Rules

| Milestone | Date |
| :--- | :--- |
| Project Duration | 01/01/2027 00:00 – 12/03/2027 23:59 |
| Git Link Submission Due | 09/01/2027 10:28 *(late until 12/01/2027 23:59)* |
| Git Branch Locked | 13/03/2027 |

> **Contribution policy:** Each member must push code regularly. Failing to push for 14 consecutive days incurs a −1 point penalty per occurrence; failing to push for 28 consecutive days results in disqualification from the final exam.

## Grading Criteria

Final course project score: **Project (60%)** + **Multiple-choice Quiz (20%)** + **Online Coding (20%)**.

| Criterion | Weight |
| :--- | :--- |
| Functionality (stable through Level 2) | 30% |
| Performance & Engineering (modular code, Level 3 WebRTC / Level 4 Scaling) | 20% |
| Frontend & UX | 20% |
| Docker & Deployment | 15% |
| Report | 15% |

## Documentation

| Document | Status |
| :--- | :--- |
| Project Proposal | Pending |
| Software Requirements Specification | Pending |
| System Architecture | Pending |
| Database Design | Pending |
| API Documentation | Pending |
| UI/UX Design | Pending |
| Testing Report | Pending |
| Final Report | Pending |

## Development Workflow

| Branch | Purpose |
| :--- | :--- |
| `main` | Stable release |
| `develop` | Development integration |
| `feature/*` | New features |
| `fix/*` | Bug fixes |
| `docs/*` | Documentation |

This project follows the Conventional Commits standard.

```text
feat: implement new feature
fix: resolve existing issue
docs: update documentation
style: improve code formatting
refactor: restructure existing code
test: add test cases
chore: update project configuration
```

## Team

| Full Name | Student ID | Major | Role |
| :--- | :--- | :--- | :--- |
| Nguyễn Văn Tài | 52400157 | KTPM | TBD |
| Trần Ngọc Tấn | 52400158 | KTPM | TBD |

## Project Status

> This repository is under active planning.
> Features and technical decisions are subject to change.

---

<div align="center">

**TON DUC THANG UNIVERSITY**

Faculty of Information Technology

Fullstack Web Development · HK2 2026–2027

<sub>Designed, developed and maintained by Team Yumo.</sub>

</div>
