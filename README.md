# Infrastructure Skills Lab (ISL)

### Learn • Practice • Troubleshoot • Master

![Version](https://img.shields.io/badge/Version-3.0.0-blue)
![Status](https://img.shields.io/badge/Status-Production-success)
![Tests](https://img.shields.io/badge/Tests-544%20Passed-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Linux-orange)
![Node.js](https://img.shields.io/badge/Node.js-Backend-green)
![Development](https://img.shields.io/badge/Development-AI%20Assisted-purple)

## Overview

Infrastructure Skills Lab (ISL) is a self-hosted, interactive technical training platform designed to bridge the gap between theoretical knowledge and practical infrastructure skills.

Originally developed as a personal networking study application, ISL evolved into a comprehensive four-course learning environment featuring technical lessons, guided labs, simulated troubleshooting incidents, interactive terminals, assessments and interview preparation.

## Why I Built ISL

As an aspiring Linux and infrastructure professional, I wanted to move beyond theoretical learning and develop practical technical skills.

While exploring career opportunities in networking, structured cabling, low-voltage systems and data center operations, I recognized areas where I needed to strengthen my knowledge.

Instead of relying exclusively on videos and textbooks, I decided to create my own structured learning environment where I could study, practice, troubleshoot and build confidence.

This project also gave me practical exposure to infrastructure management, release engineering, Git version control, backup strategies and production operations.

## Training Courses

| Course | Modules | Lessons | Guided Labs | Tickets |
|---|---:|---:|---:|---:|
| Enterprise Networking | 9 | 35 | 9 | 11 |
| Structured Cabling Technician | 10 | 25 | 5 | 3 |
| Low-Voltage Systems Technician | 16 | 36 | 6 | 5 |
| Data Center Technician | 16 | 47 | 9 | 7 |

Each course includes its own learning path, progress tracking, practice assessments, interview preparation and final examination.

## Platform in Numbers

| Feature | Unique Total |
|---|---:|
| Training Courses | 4 |
| Modules | 42 |
| Technical Lessons | 118 |
| Question Types | 348 |
| Guided Labs | 28 |
| Troubleshooting Tickets | 24 |
| Interview Cards | 50 |
| Passing Automated Tests | 544 |

Shared learning resources are counted once in these totals.

## Key Features

## Platform Showcase

### Four-Course Learning Directory

All four infrastructure training courses available through one unified platform.

![Learning Tracks](./isl-learning-tracks.png)

### Student Learning Dashboard

Course-specific learning paths, progress tracking and topic mastery.

![Learning Dashboard](./isl-learning-dashboard.png.jpg)

### Interactive Technical Lessons

Technical diagrams, interactive glossary definitions and worked examples.

![Interactive Lesson](./isl-interactive-lesson.png)

### Network Troubleshooting Terminal

Simulated incident management, Linux commands and packet-capture analysis.

![Terminal Troubleshooting](./isl-terminal-troubleshooting.png)

### Guided Practical Labs

Scenario-based exercises featuring realistic work orders, safety procedures and technical decision-making.

![Guided Fibre Lab](./isl-guided-fibre-lab.png)

---
## Technology Stack

| Technology | Purpose |
|---|---|
| Linux | Hosting and infrastructure operations |
| Node.js | Application backend and APIs |
| JavaScript | Application logic and interactive learning |
| HTML and CSS | User interface |
| Bash | Operational scripts and automation |
| Docker | Optional practical lab environment |
| JSON | Persistent learner-data storage |
| Git | Version control and release management |

## Application Architecture

```mermaid
flowchart TD
    A[Student Browser] --> B[ISL Web Application]
    B --> C[Node.js Backend]
    C --> D[Course Registry]
    C --> E[Learning and Assessment Engine]
    C --> F[Local Learner Data]
    D --> G[Enterprise Networking]
    D --> H[Structured Cabling]
    D --> I[Low-Voltage Systems]
    D --> J[Data Center Technician]
    E --> K[Simulated Labs and Tickets]
    E --> L[Optional Linux VM Lab]
    F --> M[Backup and Recovery]
```

## Development and Release Engineering

The project followed a controlled development lifecycle with isolated environments and approval checkpoints.

```mermaid
flowchart LR
    A[Development] --> B[Automated Verification]
    B --> C[Staging]
    C --> D[Frozen Preview]
    D --> E[Release Approval]
    E --> F[Production]
    F --> G[Infrastructure Cleanup]
```

Key operational practices included:

- Feature branches and isolated Git worktrees
- Automated regression testing
- Compatibility verification
- Checksummed backups
- Staging deployment rehearsals
- Targeted browser acceptance testing
- Controlled production deployment
- Post-deployment infrastructure cleanup

## Engineering Challenges

### Preserving Learner Data

Expanding from one course to four required careful handling of existing learner progress, question identities and historical assessments.

Compatibility checks were used to verify that existing learner records remained intact.

### Safe Rollback Protection

Older application versions cannot necessarily interpret questions introduced in newer releases.

A rollback guard was implemented to test the target version against isolated copies of learner data before allowing a rollback.

Both safe and incompatible rollback paths were successfully rehearsed.

### Backup Reliability

A backup filename collision was discovered during deployment rehearsal.

The maintenance correction introduced unique archive names, overwrite prevention and automated regression coverage.

## Production Release Results

- Version 3.0.0 deployed on December 10, 2026
- All four courses operational
- 544 automated tests passing after maintenance
- Approximately three seconds of deployment downtime
- Existing learner records preserved
- Safe and incompatible rollback paths verified
- Development and preview environments retired
- Recovery assets and archived learner records retained

## Skills Developed Through This Project

- Linux system administration
- Infrastructure management
- Git and version control
- Development, staging and production workflows
- Backup and disaster recovery
- Release engineering
- Technical troubleshooting
- Quality assurance
- Technical documentation
- AI-assisted software engineering

## My Role and AI-Assisted Development

I directed the project vision, defined requirements, established development priorities, approved implementation phases, reviewed verification evidence and performed targeted browser acceptance testing.

Claude Code provided AI-assisted implementation, including application code, curriculum drafts, automated tests and operational scripts.

The project reflects my commitment to learning how technical systems are designed, verified, deployed and maintained through a structured engineering workflow.

## Future Vision

Potential future extensions include:

- ISL Portable Edition
- Private infrastructure learning community
- Multi-student training environments
- Instructor dashboards and student progress management

These capabilities are future possibilities and are not part of the current release.

## Project Status and Limitations

ISL v3.0.0 is operational as a personal, single-learner training platform.

Most practical exercises are simulated, with an optional real Linux VM exercise. The curriculum received AI-assisted technical review but has not undergone independent professional accreditation. Some manual and accessibility checks remain outstanding.

ISL is a personal learning tool, not a professional certification program.

This repository is a public project showcase. The application source code, full curriculum, learner records and private infrastructure configuration are not included.

---

## About the Creator

**Eddie Coleman**

Aspiring Linux and Infrastructure Professional

Passionate about Linux, networking, infrastructure operations, automation and continuous technical learning.

**My philosophy:**

Build. Verify. Deploy. Learn. Improve.

---

*Infrastructure Skills Lab — Turning curiosity into practical technical experience.*
