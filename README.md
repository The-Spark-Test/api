# SPARK API

## Overview

The **SPARK API** exposes RESTful endpoints and WebSocket interfaces for interacting with all SPARK modules. It enables developers and researchers to submit tasks, retrieve results, and control simulations remotely.

## Features

- REST endpoints for data submission and evaluation retrieval
- Authentication & authorization system (JWT / OAuth2)
- WebSocket support for live simulation updates
- API docs via FastAPI / Swagger UI
- Rate limiting and request throttling
- Data validation and error handling
- Real-time status monitoring
- Batch processing capabilities

## Architecture

```
api/
├── app/
│   ├── routes/             # REST and WebSocket endpoints
│   ├── services/           # Handlers for evaluation, simulation, robot control
│   ├── models/             # Pydantic schemas
│   ├── middleware/         # Authentication, CORS, rate limiting
│   ├── auth/               # Authentication and authorization logic
│   ├── utils/              # API utility functions
│   └── __init__.py
├── tests/                  # Unit and integration tests
├── config/                 # Configuration files
└── main.py                 # Application entry point
```

## Tech Stack

- **Framework:** FastAPI
- **Database:** PostgreSQL / Redis (for caching)
- **Auth:** JWT tokens, OAuth2
- **Language:** Python 3.11+
- **Validation:** Pydantic
- **Documentation:** Swagger UI, ReDoc
- **Monitoring:** Prometheus, Grafana

## Installation

```bash
# Clone the repository
git clone <repository-url>
cd spark_api

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Run database migrations
alembic upgrade head

# Start the API server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

## Usage

### Starting the API

```bash
# Development mode
uvicorn main:app --reload

# Production mode
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker

# With custom configuration
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
```

### API Documentation

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc
- **OpenAPI Schema:** http://localhost:8000/openapi.json

## API Endpoints

### Authentication

- `POST /auth/login` - User authentication
- `POST /auth/refresh` - Token refresh
- `POST /auth/logout` - User logout
- `GET /auth/me` - Get current user info

### Evaluation

- `POST /evaluation/submit` - Submit robot data for evaluation
- `GET /evaluation/{evaluation_id}` - Get evaluation results
- `GET /evaluation/history` - Get evaluation history
- `DELETE /evaluation/{evaluation_id}` - Delete evaluation

### Simulation

- `POST /simulation/start` - Start new simulation
- `GET /simulation/{simulation_id}` - Get simulation status
- `POST /simulation/{simulation_id}/stop` - Stop simulation
- `GET /simulation/{simulation_id}/results` - Get simulation results

### Robot Control

- `POST /robot/connect` - Connect to robot
- `POST /robot/disconnect` - Disconnect from robot
- `POST /robot/execute` - Execute motion sequence
- `GET /robot/status` - Get robot status
- `GET /robot/telemetry` - Get real-time telemetry

### Data Management

- `GET /data/datasets` - List available datasets
- `POST /data/upload` - Upload new dataset
- `GET /data/{dataset_id}` - Get dataset details
- `DELETE /data/{dataset_id}` - Delete dataset

## WebSocket Events

### Real-time Updates

- `simulation_update` - Simulation progress updates
- `evaluation_complete` - Evaluation completion notifications
- `robot_telemetry` - Live robot data stream
- `system_status` - System health updates

## Configuration

Configure the API through environment variables:

```bash
# Database Configuration
DATABASE_URL=postgresql://user:password@localhost/spark_db
REDIS_URL=redis://localhost:6379

# Authentication
JWT_SECRET_KEY=your-secret-key
JWT_ALGORITHM=HS256
JWT_EXPIRATION=3600

# API Settings
API_HOST=0.0.0.0
API_PORT=8000
API_WORKERS=4
RATE_LIMIT=100

# External Services
SPARK_CORE_URL=http://localhost:8001
SPARK_EVALUATION_URL=http://localhost:8002
SPARK_SIMULATOR_URL=http://localhost:8003
```

## Security

### Authentication

- JWT token-based authentication
- OAuth2 integration for external services
- Role-based access control (RBAC)
- API key authentication for external labs

### Rate Limiting

- Request rate limiting per user/IP
- Endpoint-specific rate limits
- Burst protection
- DDoS mitigation

### Data Protection

- Input validation and sanitization
- SQL injection prevention
- XSS protection
- CORS configuration

## Integration

- Interfaces directly with `core/`, `evaluation/`, and `simulator/`
- Exposes data to `dashboard/` frontend
- Supports external robotics labs via secure API keys
- Provides real-time data streaming to `robot-interface/`
- Integrates with `utils/` for data processing

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

[Add license information here]
