# Monitor Atlas API 🌎

**Monitor Atlas** is the main backend API for the Monitor platform, a Django Rest Framework service that enables administrative and infrastructural management of a multi-tenant IoT system.

## Table of Contents

- [Monitor Atlas API 🌎](#monitor-atlas-api-)
  - [Table of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Key Features](#key-features)
  - [Architecture Overview](#architecture-overview)
    - [Infrastructure App](#infrastructure-app)
    - [Chirpstack App](#chirpstack-app)
    - [Organizations App](#organizations-app)
    - [Roles App](#roles-app)
    - [Users App](#users-app)
    - [Support App](#support-app)
  - [Technology Stack](#technology-stack)
    - [Core Framework](#core-framework)
    - [Authentication \& Authorization](#authentication--authorization)
    - [Database \& ORM](#database--orm)
    - [Security \& Cryptography](#security--cryptography)
    - [External Integrations](#external-integrations)
    - [Development \& Testing](#development--testing)
    - [Configuration \& Utilities](#configuration--utilities)
    - [Validation \& Schemas](#validation--schemas)
  - [Deployment](#deployment)
  - [API Documentation](#api-documentation)
    - [Swagger UI](#swagger-ui)
    - [ReDoc](#redoc)
    - [Apidog Documentation](#apidog-documentation)
  - [Authentication](#authentication)
    - [Login](#login)
    - [Token Refresh](#token-refresh)
    - [Using Access Tokens](#using-access-tokens)
  - [Seed Data](#seed-data)
  - [Management Commands](#management-commands)
    - [sync\_chirpstack](#sync_chirpstack)
    - [global\_permissions](#global_permissions)

---

## Introduction

Monitor Atlas is the core backend service for the Monitor platform, built with Django Rest Framework. It provides a comprehensive API for managing IoT infrastructure in a multi-tenant environment, with a primary focus on device management, configuration, and real-time monitoring through ChirpStack integration.

The platform is designed to handle complex permission systems, workspace isolation, role-based access control, and real-time notifications, making it suitable for enterprise IoT deployments where multiple organizations (tenants) need isolated yet manageable environments.

---

## Key Features

- **Multi-tenant Architecture**: Complete isolation between tenants with workspace-based organization
- **IoT Device Management**: Full lifecycle management of IoT devices, gateways, and measurements
- **ChirpStack Integration**: Seamless synchronization and control of ChirpStack v4 configurations
- **Advanced Permission System**: Fine-grained role-based access control using Django Guardian
- **Real-time Notifications**: WebSocket integration with Monitor Hermes for live updates
- **JWT Authentication**: Secure token-based authentication with blacklist and refresh token rotation
- **Google OAuth**: Social authentication support
- **Support System**: Ticket management with both authenticated and anonymous (guest) users
- **Email Integration**: Mailgun API integration for transactional emails

---

## Architecture Overview

Monitor Atlas consists of six main Django apps, each handling specific aspects of the platform:

### Infrastructure App

Manages the physical and logical infrastructure that may or may not be related to ChirpStack:

- **Devices**: IoT devices that perform measurements and send data
- **Measurements**: Configuration of parameters for alerts and monitoring
- **Gateways**: Network gateways that connect devices to the platform
- **Machines**: Logical grouping of devices (user-manageable)
- **Applications**: ChirpStack applications (admin-only for security and stability)
- **Locations**: Geographic organization of infrastructure
- **Types**: Device type classifications

Regular users can manage Machines but not Applications, ensuring ChirpStack configuration stability.

### Chirpstack App

Handles all ChirpStack v4 communication and synchronization:

- **Device Profiles**: ChirpStack device profile management
- **API Integration**: Complete REST API communication with ChirpStack (`chirpstack_api.py`)
- **Synchronization**: Bidirectional sync between Atlas and ChirpStack

The goal is to enable full ChirpStack configuration control from Atlas, abstracting the complexity for end users.

### Organizations App

Manages the multi-tenant administrative structure:

- **Tenants**: Organizations/clients with isolated environments
- **Workspaces**: Subdivisions within tenants for team organization
- **Subscriptions**: Tenant subscription plans that define available features
- **Global Tenant**: "Monitor Tenant" with administrative control over other tenants

Each tenant operates independently with its own workspaces, users, and infrastructure.

### Roles App

Implements the advanced permission system using Django Guardian:

- **Role Management**: Roles linked to Django auth.groups
- **Permission Assignment**: Bulk permission assignment with `bulk_assign`
- **Assignable Permissions**: Users can only assign permissions they possess (`get_assignable_permissions`)
- **Default Roles**: Each tenant starts with a default workspace, an Admin role, and a "No Role" role
- **Admin Privileges**: Pre-configured permissions for basic operations (user management, role management, workspace management)

The "No Role" role cannot have any permissions assigned. Admin role includes default permissions for essential tenant management tasks.

### Users App

Manages user authentication and account operations:

- **Email Management**: User registration, verification, and notifications
- **Authentication**: JWT token handling with blacklist and refresh rotation
- **Password Reset**: Secure password recovery flows
- **CSRF Protection**: Token-based security for state-changing operations
- **Google OAuth**: Social login integration

### Support App

Provides support ticket and notification systems:

- **Tickets**: Support requests from both authenticated users and anonymous guests
- **Notifications**: Real-time notification delivery
- **Hermes Integration**: WebSocket communication with Monitor Hermes for live user notifications
- **Attachments**: File upload support for support tickets

See `models.py` and `views.py` in the support app for detailed implementation.

---

## Technology Stack

Monitor Atlas leverages several key technologies and libraries:

### Core Framework
- **Django 5.2.4**: Web framework foundation
- **Django REST Framework 3.16.0**: RESTful API development
- **drf-spectacular 0.28.0**: OpenAPI 3 schema generation

### Authentication & Authorization
- **djangorestframework-simplejwt 5.5.1**: JWT authentication with token blacklist
- **PyJWT 2.10.1**: JSON Web Token implementation
- **django-guardian 3.2.0**: Object-level permissions
- **google-auth 2.40.3**: Google OAuth integration

### Database & ORM
- **psycopg2-binary 2.9.10**: PostgreSQL adapter
- **django-db-prefix 1.0.5**: Database table prefixing for multi-tenancy

### Security & Cryptography
- **cryptography 46.0.1**: Cryptographic operations
- **django-cors-headers 4.7.0**: CORS handling

### External Integrations
- **requests 2.32.5**: HTTP library for external API calls
- **loguru 0.7.3**: Enhanced logging

### Development & Testing
- **pytest 8.4.1**: Testing framework
- **pytest-django 4.11.1**: Django integration for pytest

### Configuration & Utilities
- **django-environ 0.12.0**: Environment variable management
- **python-decouple 3.8**: Settings separation
- **PyYAML 6.0.2**: YAML parsing

### Validation & Schemas
- **jsonschema 4.25.0**: JSON schema validation
- **uritemplate 4.2.0**: URI template processing

See `requirements.txt` for the complete dependency list with versions.

---

## Deployment

For detailed deployment instructions, environment configuration, and infrastructure setup, please refer to:

**[Monitor Deployment Guide](https://github.com/Jonathan-GC/EMASA-platform/wiki/06.-Platform-Backend-Dockerization)**

---

## API Documentation

Monitor Atlas provides comprehensive API documentation through multiple interfaces:

### Swagger UI

Interactive API documentation with request/response examples and the ability to test endpoints directly in the browser.

**Access:** `/api/schema/swagger-ui/`

Powered by `drf-spectacular` for automatic schema generation.

### ReDoc

Clean, responsive API documentation with a three-panel design for easy navigation.

**Access:** `/api/schema/redoc/`

Also powered by `drf-spectacular` with the same OpenAPI schema.

### Apidog Documentation

For detailed API collections, environment configurations, and team collaboration:

**[Monitor Atlas - Apidog Documentation](https://share.apidog.com/4697f71d-c4dd-4ae5-818e-654cb433d1ad)**

---

## Authentication

Monitor Atlas uses JWT (JSON Web Token) authentication with token blacklisting and refresh token rotation. Access tokens expire after 20 minutes, and refresh tokens are stored as HTTP-only cookies for security.

### Login

**Endpoint:** `POST /api/auth/login/`

Send a POST request with your credentials:

```json
{
    "username": "your_username",
    "password": "your_password"
}
```

**Response:**
```json
{
    "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

The refresh token is also set as an HTTP-only cookie. Store the access token in session/local storage.

### Token Refresh

**Endpoint:** `POST /api/auth/refresh/`

When your access token expires (after 20 minutes), use the refresh token to obtain a new pair:

```json
{
    "refresh": "your_refresh_token"
}
```

**Response:**
```json
{
    "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

Due to token blacklisting, you'll receive both a new access token and a new refresh token. The old refresh token becomes invalid.

### Using Access Tokens

Include the access token in the `Authorization` header of all authenticated requests:

```
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGc...
```

**Example with curl:**
```bash
curl -H "Authorization: Bearer your_access_token" \
     https://api.example.com/api/devices/
```

**Example with Apidog/Postman:**
1. Go to the request's "Auth" tab
2. Set Type to "Bearer Token"
3. Paste your access token in the "Token" field
4. Make sure the token is valid and not expired

The API will return different data based on the user's permissions and role.

---

## Seed Data

The fixtures under the `fixtures/` folder provide development seed data used by the project. The table below lists the user accounts included in the current fixtures.

**Default password for all seeded users:** `estrellita123`

All accounts belong to the organization "Monitor" and the main workspace "Principal".

| Username              | Password      | Organization | Role       | Workspace |
| --------------------- | ------------- | ------------ | ---------- | --------- |
| monitor.administrador | estrellita123 | Monitor      | Admin      | Principal |
| monitor.gerente_1     | estrellita123 | Monitor      | Manager    | Principal |
| monitor.technician_1  | estrellita123 | Monitor      | Technician | Principal |
| monitor.viewer_1      | estrellita123 | Monitor      | Viewer     | Principal |
| support.manager       | estrellita123 | Monitor      | Support    | Principal |
| support_agent_1       | estrellita123 | Monitor      | Support    | Principal |
| support_agent_2       | estrellita123 | Monitor      | Support    | Principal |
| support_technician_1  | estrellita123 | Monitor      | Support    | Principal |
| support_technician_2  | estrellita123 | Monitor      | Support    | Principal |

**Loading fixtures:**
```bash
python manage.py loaddata fixtures/*.json
```

---

## Management Commands

Monitor Atlas includes custom Django management commands for maintenance and synchronization:

### sync_chirpstack

Re-executes synchronization with ChirpStack to ensure data consistency between Atlas and ChirpStack.

```bash
python manage.py sync_chirpstack
```

Use this command when:
- ChirpStack data has been modified outside of Atlas
- After ChirpStack restoration or migration
- To resolve synchronization inconsistencies

### global_permissions

Resets the permission mapping for the Global Tenant (Monitor Tenant) in case of inconsistencies.

```bash
python manage.py global_permissions
```

Use this command when:
- Permission assignments appear incorrect for the Global Tenant
- After significant role or permission structure changes
- To restore default Global Tenant permissions