# Monitor Hermes 🪽

**Real-time microservice with MQTT, WebSockets, Redis, and MongoDB for IoT data processing and distribution.**

Monitor Hermes acts as an intermediary between IoT devices (via MQTT broker), persistent storage (MongoDB), high-speed cache (Redis), and real-time clients (WebSockets). Each message received from the MQTT broker is processed, validated, transmitted to connected clients, and stored asynchronously.

---

## 📋 Table of Contents

- [Monitor Hermes 🪽](#monitor-hermes-)
  - [📋 Table of Contents](#-table-of-contents)
  - [🏗️ General Architecture](#️-general-architecture)
  - [📁 Project Structure](#-project-structure)
  - [🔄 Data Flow](#-data-flow)
    - [1. Data Ingestion (MQTT → Hermes)](#1-data-ingestion-mqtt--hermes)
    - [2. Asynchronous Processing (Redis Worker)](#2-asynchronous-processing-redis-worker)
    - [3. Data Distribution (WebSocket Broadcasting)](#3-data-distribution-websocket-broadcasting)
  - [🌐 REST API Endpoints](#-rest-api-endpoints)
    - [**POST** `/messages`](#post-messages)
    - [**POST** `/notify`](#post-notify)
  - [🔌 WebSocket Endpoints](#-websocket-endpoints)
    - [**WS** `/ws/notifications`](#ws-wsnotifications)
    - [**WS** `/ws`](#ws-ws)
    - [**WS** `/ws/device/{enc_dev_eui}`](#ws-wsdeviceenc_dev_eui)
    - [**WS** `/ws/tenant/{enc_tenant_id}`](#ws-wstenantenc_tenant_id)
  - [🔗 Atlas Integration](#-atlas-integration)
    - [Reusable HTTP Client](#reusable-http-client)
    - [Atlas Endpoints Used](#atlas-endpoints-used)
      - [**GET** `/api/v1/infrastructure/device/measurements_by_dev_eui/`](#get-apiv1infrastructuredevicemeasurements_by_dev_eui)
      - [**POST** `/api/v1/support/notification/alert/`](#post-apiv1supportnotificationalert)
  - [🚨 Validation and Alert System](#-validation-and-alert-system)
    - [Validation Flow](#validation-flow)
    - [System Components](#system-components)
      - [**Orchestrator** (`validation/orchestrator.py`)](#orchestrator-validationorchestratorpy)
      - [**Measurement Validator** (`validation/measurement_validator.py`)](#measurement-validator-validationmeasurement_validatorpy)
      - [**Measurement Cache** (`validation/measurement_cache.py`)](#measurement-cache-validationmeasurement_cachepy)
      - [**Alert Service** (`validation/alert_service.py`)](#alert-service-validationalert_servicepy)
      - [**Rate Limiter** (`validation/rate_limiter.py`)](#rate-limiter-validationrate_limiterpy)
    - [Generated Alert Example](#generated-alert-example)
  - [🔐 Security and Authentication](#-security-and-authentication)
    - [JWT Authentication (WebSockets)](#jwt-authentication-websockets)
    - [Service API Key (REST Endpoints)](#service-api-key-rest-endpoints)
    - [Device-Tenant Mapping](#device-tenant-mapping)
    - [WebSocket Parameter Encryption](#websocket-parameter-encryption)
  - [📦 Main Dependencies](#-main-dependencies)
    - [Framework and API](#framework-and-api)
    - [WebSockets](#websockets)
    - [Messaging and IoT](#messaging-and-iot)
    - [Database and Cache](#database-and-cache)
    - [HTTP and External Communication](#http-and-external-communication)
    - [Authentication and Security](#authentication-and-security)
    - [Logging and Utilities](#logging-and-utilities)
    - [Installation](#installation)
  - [🚀 Deployment](#-deployment)
  - [📝 Additional Notes](#-additional-notes)
    - [Background Workers](#background-workers)
    - [Logging](#logging)
    - [Testing](#testing)

---

## 🏗️ General Architecture

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│   MQTT       │────────▶│   Hermes     │────────▶│   MongoDB    │
│   Broker     │         │   Service    │         │              │
└──────────────┘         └──────┬───────┘         └──────────────┘
                                │
                                │
                    ┌───────────┼───────────┐
                    │           │           │
                    ▼           ▼           ▼
            ┌──────────┐  ┌──────────┐  ┌──────────┐
            │  Redis   │  │   Atlas  │  │   WS     │
            │  Queue   │  │   API    │  │ Clients  │
            └──────────┘  └──────────┘  └──────────┘
```

**Main Components:**
- **MQTT Client**: Receives messages from IoT devices
- **Redis**: Message queue and configuration cache
- **MongoDB**: Data persistence and device mapping
- **WebSocket Manager**: Connection management and broadcasting
- **Atlas Client**: Communication with external notification API
- **Workers**: Asynchronous processing and retries

---

## 📁 Project Structure

```
Monitor_Hermes/
│
├── app/
│   ├── main.py                      # FastAPI entry point, REST endpoints
│   ├── settings.py                  # Configuration (env vars, URLs, secrets)
│   │
│   ├── mqtt/                        # MQTT broker integration
│   │   ├── client.py                # MQTT connection and callbacks
│   │   └── handlers.py              # Payload normalization and processing
│   │
│   ├── ws/                          # WebSocket system
│   │   ├── routes.py                # WebSocket endpoints
│   │   ├── manager.py               # Connection manager (broadcasting, subscriptions)
│   │   ├── filters.py               # Filtering by tenant/device
│   │   └── helpers.py               # Reusable notification functions
│   │
│   ├── persistence/                 # MongoDB persistence layer
│   │   ├── mongo.py                 # MongoDB client and CRUD operations
│   │   ├── models.py                # Data models (Pydantic)
│   │   └── device_mapping.py        # Device-user mapping
│   │
│   ├── redis/                       # Redis integration
│   │   ├── redis.py                 # Redis client
│   │   └── cache.py                 # Cache functions
│   │
│   ├── clients/                     # External HTTP clients
│   │   ├── atlas.py                 # Reusable HTTP client for Atlas API
│   │   └── atlas_endpoints.py       # Atlas endpoints documentation
│   │
│   ├── validation/                  # Measurement validation system
│   │   ├── orchestrator.py          # Main validation coordinator
│   │   ├── measurement_validator.py # Limits and thresholds validator
│   │   ├── measurement_cache.py     # Measurement configuration cache
│   │   ├── alert_service.py         # Alert service with fallback
│   │   └── rate_limiter.py          # Alert rate limiting control
│   │
│   ├── workers/                     # Background workers
│   │   ├── redis_worker.py          # Redis queue consumer
│   │   └── alert_retry_worker.py    # Failed alerts retry handler
│   │
│   ├── auth/                        # Authentication and authorization
│   │   ├── jwt.py                   # JWT token validation
│   │   └── deps.py                  # Security dependencies
│   │
│   ├── schemas/                     # Pydantic schemas
│   │   ├── payloads.py              # Processed IoT payloads
│   │   └── ws.py                    # WebSocket messages
│   │
│   └── utils/                       # General utilities
│       └── logs.py                  # Logging configuration (Loguru)
│
├── docs/                            # Additional documentation
├── tests/                           # Unit tests
│   ├── test_ws.py
│   ├── test_notifications_ws.py
│   └── test_send_notification.py
│
├── docker-compose.yml               # Service orchestration
├── Dockerfile                       # Microservice image
├── requirements.txt                 # Python dependencies
└── README.md                        # This file
```

---

## 🔄 Data Flow

### 1. Data Ingestion (MQTT → Hermes)
```
IoT Device → MQTT Broker → Hermes (client.py) → handlers.py
                                                           ↓
                                                    format_payload()
                                                           ↓
                                        ┌──────────────────┴──────────────────┐
                                        ↓                                      ↓
                                  WS Broadcasting                       Redis Queue
                                  (real-time)                          (processing)
```

### 2. Asynchronous Processing (Redis Worker)
```
Redis Queue → redis_worker.py → save_message() → MongoDB
                                      ↓
                          validate_and_alert_if_needed()
                                      ↓
                    ┌─────────────────┴─────────────────┐
                    ↓                                    ↓
            Validation OK                        Violations detected
            (no action)                                  ↓
                                              send_alert_with_fallback()
                                                         ↓
                                        ┌────────────────┴────────────────┐
                                        ↓                                  ↓
                                  Atlas API                         WebSocket + Retry Queue
                              (notifications)                       (fallback mechanism)
```

### 3. Data Distribution (WebSocket Broadcasting)
```
Formatted message → manager.broadcast()
                            ↓
                    Filtered by tenant_id
                            ↓
              ┌─────────────┴─────────────┐
              ↓                            ↓
    Global clients                  Specific clients
    (superusers)                   (by tenant/device)
```

---

## 🌐 REST API Endpoints

### **POST** `/messages`
Manually create a message in the database.

**Authentication**: Requires `get_db` dependency

**Request Body**:
```json
{
  "tenant_id": "tenant_123",
  "dev_eui": "70b3d57ed006e15b",
  "device_name": "Sensor-01",
  "payload": {
    "temperature": 25.3,
    "humidity": 60.2
  },
  "metadata": {}
}
```

**Response**:
```json
{
  "insert_id": "507f1f77bcf86cd799439011"
}
```

---

### **POST** `/notify`
Send notification to a user via WebSocket.

**Authentication**: Requires `X-API-Key` header with `SERVICE_API_KEY`

**Query Parameters**:
- `user_id` (string, required): User ID to notify
- `title` (string, required): Notification title
- `message` (string, required): Message content
- `type` (string, optional): Notification type (`info`, `warning`, `error`, `success`). Default: `info`

**Headers**:
```
X-API-Key: your-service-api-key
```

**Example Request**:
```bash
POST /notify?user_id=123&title=Alert&message=Device%20offline&type=warning
X-API-Key: secret-key
```

**Response (success)**:
```json
{
  "status": "success",
  "sent": true
}
```

**Response (user not connected)**:
```json
{
  "status": "error",
  "sent": false
}
```

**Use cases**:
- Notifications from external services (Atlas, cron jobs, etc.)
- Manual admin alerts
- Third-party system integration

---

## 🔌 WebSocket Endpoints

### **WS** `/ws/notifications`
WebSocket dedicated **exclusively** for user notifications.

**Purpose**: Receive personal notifications, system alerts, and important messages.

**Query Parameters**:
- `token` (required): JWT authentication token

**Client connection**:
```javascript
const ws = new WebSocket('ws://host/ws/notifications?token=YOUR_JWT_TOKEN');

ws.onmessage = (event) => {
  const notification = JSON.parse(event.data);
  console.log(notification);
  // {
  //   "channel": "notifications",
  //   "title": "⚠️ Voltage Alert: Sensor-01",
  //   "message": "Voltage above maximum limit on ch1. Value: 28.5, Limit: 25.3",
  //   "type": "warning"
  // }
};

// Optional: send heartbeat
ws.send(JSON.stringify({ action: "ping" }));

// Optional: acknowledge receipt
ws.send(JSON.stringify({ 
  action: "ack", 
  notification_id: "notif_123" 
}));
```

**Received message format**:
```json
{
  "channel": "notifications",
  "title": "Notification title",
  "message": "Message content",
  "type": "info|warning|error|success"
}
```

**Available types**:
- `info` 📘 - General information
- `success` ✅ - Successful action
- `warning` ⚠️ - Warning
- `error` ❌ - Error or problem

**Client commands** (optional):
```json
// Heartbeat
{ "action": "ping" }

// Read acknowledgment
{ 
  "action": "ack",
  "notification_id": "notif_123"
}
```

---

### **WS** `/ws`
General WebSocket for real-time IoT device data.

**Query Parameters**:
- `token` (required): JWT token
- `device` (optional): Encrypted devEUI of specific device (initial subscription)

**Client connection**:
```javascript
const ws = new WebSocket('ws://host/ws?token=JWT&device=ENCRYPTED_DEV_EUI');

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  // Real-time telemetry data
};
```

**Subscribe/unsubscribe commands**:
```json
// Subscribe to a device
{
  "action": "subscribe",
  "device": "ENCRYPTED_DEV_EUI"
}

// Unsubscribe
{
  "action": "unsubscribe",
  "device": "ENCRYPTED_DEV_EUI"
}
```

**Note**: Received data depends on:
- User role (superuser sees entire tenant)
- Active subscriptions to specific devices
- tenant_id filters

---

### **WS** `/ws/device/{enc_dev_eui}`
WebSocket specific to an individual device.

**Path Parameters**:
- `enc_dev_eui`: Encrypted device devEUI

**Query Parameters**:
- `token` (required): JWT token

**Security**:
- Validates user belongs to device tenant
- Superusers have access to all devices
- Uses Redis cache to validate device→tenant mapping

**Example**:
```javascript
const devEui = 'ENCRYPTED_70b3d57ed006e15b';
const ws = new WebSocket(`ws://host/ws/device/${devEui}?token=JWT`);
```

---

### **WS** `/ws/tenant/{enc_tenant_id}`
WebSocket for all devices in a specific tenant.

**Path Parameters**:
- `enc_tenant_id`: Encrypted tenant ID

**Query Parameters**:
- `token` (required): JWT token

**Security**:
- Validates JWT `tenant_id` matches the requested one
- Exception: superusers can access any tenant

**Usage**:
```javascript
const tenantId = 'ENCRYPTED_tenant_123';
const ws = new WebSocket(`ws://host/ws/tenant/${tenantId}?token=JWT`);
```

---

## 🔗 Atlas Integration

Monitor Hermes communicates with **Atlas API** to:
1. **Retrieve measurement configurations** (limits, thresholds)
2. **Send device alerts** (measurement violations)

### Reusable HTTP Client

The `app/clients/atlas.py` module provides a singleton HTTP client (`atlas_client`) with automatic authentication.

**Configuration**:
```python
# settings.py
ATLAS_HOST_URL = "http://atlas-api:8000"
SERVICE_API_KEY = "secret-api-key"
```

**Basic usage**:
```python
from app.clients.atlas import atlas_client

# GET request
response = await atlas_client.get(
    "/api/v1/devices",
    params={"tenant_id": "123"},
    timeout=5.0
)
data = response.json()

# POST request
response = await atlas_client.post(
    "/api/v1/alerts",
    json={"title": "Alert", "message": "Device offline"},
    timeout=5.0
)
```

**Features**:
- Automatic authentication via `X-API-Key` header
- Configurable timeout
- HTTP error handling
- Support for GET, POST, PUT, PATCH, DELETE

---

### Atlas Endpoints Used

#### **GET** `/api/v1/infrastructure/device/measurements_by_dev_eui/`
Retrieves measurement configurations for a device.

**Query Parameters**:
- `dev_eui` (string): Device EUI

**Response**:
```json
[
  {
    "id": "401806290ced96c0",
    "min": 10.5,
    "max": 25.3,
    "threshold": 20.0,
    "unit": "voltage"
  },
  {
    "id": "5f8a7b3c2e1d9a4f",
    "min": 0.0,
    "max": 5.0,
    "threshold": 1.0,
    "unit": "current"
  }
]
```

**Used by**: `measurement_cache.py` for limit validation

---

#### **POST** `/api/v1/support/notification/alert/`
Sends a notification alert to Atlas.

**Request Body**:
```json
{
  "title": "⚠️ Voltage Alert: Sensor-01",
  "message": "Voltage above maximum limit on ch1. Value: 28.5, Limit: 25.3\n\n📊 VOLTAGE: 28.5 (Limit: 25.3) | Channel: ch1",
  "type": "warning",
  "dev_eui": "70b3d57ed006e15b"
}
```

**Response**:
```json
{
  "id": "7a2f9c8e1b5d3a6f",
  "status": "sent",
  "created_at": "2025-11-11T15:30:00Z"
}
```

**Used by**: `alert_service.py` for violation notifications

**Fallback Mechanism**:
If Atlas doesn't respond or fails:
1. ✅ Sends notification via WebSocket (if user connected)
2. 📋 Saves to `pending_alerts` MongoDB collection
3. 🔄 Retry worker (`alert_retry_worker.py`) attempts resend every 5 minutes (max 3 attempts)

---

## 🚨 Validation and Alert System

### Validation Flow

```
1. Message saved in MongoDB (redis_worker.py)
         ↓
2. validate_and_alert_if_needed() (orchestrator.py)
         ↓
3. Get measurement configs (cache or Atlas API)
         ↓
4. Validate payload against limits (measurement_validator.py)
         ↓
5. Violations detected?
         ↓ YES
6. Verify rate limiter (5 min cooldown per unit)
         ↓
7. send_alert_with_fallback() (alert_service.py)
         ↓
    ┌────┴────┐
    ↓         ↓
Atlas API   WebSocket + Retry Queue
(primary)   (fallback)
```

### System Components

#### **Orchestrator** (`validation/orchestrator.py`)
Main coordinator that:
- Retrieves measurement configurations
- Executes validations
- Controls rate limiting
- Sends alerts if violations exist

#### **Measurement Validator** (`validation/measurement_validator.py`)
Validates payloads against configured limits:
```python
violations = validate_measurements(payload, configs)
# Detects if values exceed min/max or thresholds
```

#### **Measurement Cache** (`validation/measurement_cache.py`)
Intelligent configuration cache:
- TTL: 5 minutes in MongoDB
- Fallback to Atlas API if no valid cache
- Reduces load on Atlas

#### **Alert Service** (`validation/alert_service.py`)
Alert service with automatic fallback:
1. **PRIMARY**: Sends to Atlas API (routes by `dev_eui`)
2. **FALLBACK**: If Atlas fails:
   - Sends via WebSocket (if user connected)
   - Saves to `pending_alerts` for retry
3. **RETRY**: Worker attempts periodic resend

#### **Rate Limiter** (`validation/rate_limiter.py`)
Prevents alert spam:
- Cooldown: 5 minutes per `dev_eui:unit`
- Uses Redis for tracking
- Ensures repeated alerts aren't sent in short time

---

### Generated Alert Example

```json
{
  "title": "⚠️ Voltage Alert: Sensor-01",
  "message": "Voltage above maximum limit on ch1. Value: 28.5, Limit: 25.3\n\n📊 VOLTAGE: 28.5 (Limit: 25.3) | Channel: ch1",
  "type": "warning",
  "dev_eui": "70b3d57ed006e15b",
  "metadata": {
    "source": "monitor_hermes",
    "device_name": "Sensor-01",
    "violation_count": 1,
    "violations": [
      {
        "unit": "voltage",
        "channel": "ch1",
        "value": 28.5,
        "limit_type": "max",
        "limit_value": 25.3,
        "threshold": 20.0,
        "timestamp": "2025-12-03T10:30:00Z"
      }
    ]
  }
}
```

---

## 🔐 Security and Authentication

### JWT Authentication (WebSockets)
All WebSocket endpoints require a valid JWT token:

**Token Claims**:
```json
{
  "user_id": "123",
  "username": "john_doe",
  "tenant_id": "tenant_456",
  "is_superuser": false,
  "exp": 1234567890
}
```

**Validation**:
```python
# app/auth/jwt.py
info = verify_jwt(token)
# Verifies signature, expiration and extracts claims
```

---

### Service API Key (REST Endpoints)
REST endpoints protected with API Key:

**Required header**:
```
X-API-Key: your-service-api-key
```

**Configuration**:
```python
# settings.py
SERVICE_API_KEY = "secret-key-123"
```

**Dependency example**:
```python
from app.auth.deps import verify_service_api_key

@app.post("/notify")
async def notify_user_endpoint(
    ...,
    _: bool = Depends(verify_service_api_key)
):
    ...
```

---

### Device-Tenant Mapping
Device-level security is implemented through:

**1. Redis Cache** (`device_tenant_mapping` hash):
```python
# Updated on each uplink
client.hset("device_tenant_mapping", dev_eui, tenant_id)
```

**2. MongoDB** (`device_user_mapping` collection):
```json
{
  "dev_eui": "70b3d57ed006e15b",
  "tenant_id": "tenant_123",
  "primary_user": "user_456",
  "assigned_users": ["user_456", "user_789"]
}
```

**3. WebSocket Validation**:
```python
# app/ws/routes.py
tenant_id = await get_devEui_mapping(dev_eui)
if str(tenant_id) != str(info.get("tenant_id")):
    await websocket.close(code=1008)  # Unauthorized
```

---

### WebSocket Parameter Encryption
DevEUI and tenant_id in WebSocket URLs are encrypted:

**Configuration**:
```python
# settings.py
WS_SECRET = "your-fernet-key"  # 32 bytes base64
```

**Encryption/Decryption**:
```python
from cryptography.fernet import Fernet
key = settings.WS_SECRET.encode('utf-8')
f = Fernet(key)

# Encrypt
encrypted = f.encrypt(dev_eui.encode('utf-8'))

# Decrypt
dev_eui = f.decrypt(encrypted).decode('utf-8')
```

---

## 📦 Main Dependencies

### Framework and API
- **FastAPI** (0.116.1): High-performance asynchronous web framework
- **Uvicorn** (0.35.0): ASGI server for FastAPI
- **Pydantic** (2.11.7): Data validation and settings management
- **Pydantic Settings** (2.10.1): Configuration management from env vars

### WebSockets
- **websockets** (15.0.1): WebSocket protocol for real-time bidirectional communication

### Messaging and IoT
- **paho-mqtt** (2.1.0): MQTT client for receiving IoT device messages

### Database and Cache
- **pymongo** (4.14.1): Official MongoDB driver for persistence
- **redis** (6.4.0): Redis client for high-speed queues and cache

### HTTP and External Communication
- **httpx** (0.28.1): Asynchronous HTTP client for Atlas API communication
- **requests** (2.32.5): Alternative HTTP client

### Authentication and Security
- **python-jose** (3.5.0): JWT token generation and validation
- **cryptography** (46.0.1): Fernet encryption for WebSocket parameters
- **ecdsa** (0.19.1): Elliptic curve digital signatures

### Logging and Utilities
- **loguru** (0.7.3): Advanced logging system with better developer experience
- **python-dotenv** (1.1.1): Load environment variables from `.env` file

### Installation
```bash
pip install -r requirements.txt
```

---

## 🚀 Deployment

For detailed deployment instructions, see:

📄 **[Deployment details](https://github.com/Jonathan-GC/EMASA-platform/wiki/07.Platform-Web-Sockets-Dockerization)**

---

## 📝 Additional Notes

### Background Workers
- **redis_worker.py**: Consumes Redis queue and saves messages to MongoDB + validation
- **alert_retry_worker.py**: Retries sending failed alerts every 5 minutes (max 3 attempts)

### Logging
Configured with Loguru for better readability:
```python
loguru.logger.debug("Message details")
loguru.logger.info("✅ Alert sent successfully")
loguru.logger.warning("⚠️ Atlas unreachable, activating fallback")
loguru.logger.error("❌ Connection failed")
```

### Testing
```bash
pytest tests/
```

**Monitor Hermes** - Real-time IoT data processing and distribution 🪽