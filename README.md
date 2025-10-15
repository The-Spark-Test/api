# SPARK API

## Overview

The **SPARK API** exposes RESTful endpoints and WebSocket interfaces for interacting with all SPARK modules.  
It enables developers and researchers to submit tasks, retrieve results, and control simulations remotely.

## Features

- REST endpoints for data submission and evaluation retrieval
- Authentication & authorization system (JWT / OAuth2)
- WebSocket support for live simulation updates
- API docs via FastAPI / Swagger UI

## Architecture

api/
├── app/
│ ├── routes/ # REST and WebSocket endpoints
│ ├── services/ # Handlers for evaluation, simulation, robot control
│ ├── models/ # Pydantic schemas
│ └── init.py
├── tests/
└── main.py

## Tech Stack

- **Framework:** FastAPI
- **Database:** PostgreSQL / Redis (for caching)
- **Auth:** JWT tokens
- **Language:** Python 3.11+

## Integration

- Interfaces directly with `core/`, `evaluation/`, and `simulator/`
- Exposes data to `dashboard/` frontend
- Supports external robotics labs via secure API keys
