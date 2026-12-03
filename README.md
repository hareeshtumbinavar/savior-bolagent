# SAVIOR Bolna AI Agent

## Overview

This repository contains the Bolna AI agent configuration used in the SAVIOR (Situational Analysis & Virtual Intelligent Operational Router) project.

The AI agent is responsible for:

- Receiving voice calls during testing
- Conversing with the caller
- Collecting emergency information
- Calling the backend using a Custom Function
- Sending structured emergency data to the FastAPI backend

---

## Current MVP Workflow

```text
Caller
   │
   ▼
Bolna AI Agent
   │
   ▼
Collect Emergency Information
   │
   ▼
Custom Function
   │
   ▼
FastAPI Backend
   │
   ▼
MySQL Database
```

---

## Repository Structure

```
savior-bolna/
├── 0_README.md
├── 1_prompts/
├── 2_custom-function/
├── 3_docs/
└── 4_sample_payloads/
```

---

## Current Status

- Bolna AI agent configured
- Emergency conversation flow implemented
- Custom Function configured
- FastAPI backend integration working
- Emergency information successfully stored in MySQL

---

## Note

This repository contains only the Bolna AI agent configuration and related documentation.

The FastAPI backend is maintained in a separate repository.
