# EMASA Platform

Welcome to the EMASA Platform wiki — documentation and quick start guidance for the EMASA Internet-of-Things platform.

Badges: (add CI / license / build badges here)

---

## Overview

EMASA is an IoT platform designed to collect, process and visualize environmental and agricultural sensor data. This repository contains the platform software, deployment instructions, and supporting resources for hardware and software components.

Goals:
- Easy-to-deploy edge and cloud components
- Support for multiple sensor types (soil moisture, temperature, humidity, light, etc.)
- Simple data ingestion and visualization
- Extensible modules for analysis and alerts

---

## Features

- Edge data collectors (Raspberry Pi / microcontroller compatible)
- Secure data transport to backend (MQTT/HTTP)
- Backend services for storage, processing and dashboarding
- Web UI with charts, device management and alerts
- Example integrations: Grafana, InfluxDB, MQTT brokers

---

## Quick start

1. Clone the repository:
   - git clone https://github.com/Jonathan-GC/EMASA-platform.git
2. Review the repository structure:
   - /edge — edge collectors and device scripts
   - /backend — server services and APIs
   - /deploy — Docker compose / Kubernetes manifests
   - /docs — additional design and integration notes
3. For a local development environment, see the "Local development" section below.

---

## Local development

- Prerequisites
  - Docker & Docker Compose (or Kubernetes)
  - Node.js (for frontend)
  - Python 3.8+ (for some edge scripts)
- Start services with Docker Compose:
  - cd deploy && docker-compose up --build
- Access the web UI on http://localhost:5173 (default port — check compose files)

---

## Hardware & Sensors

- Supported devices:
  - Raspberry Pi (3/4)
  - ESP32 (firmware examples in /edge/firmware)
- Typical sensors:
  - DHT22 (temperature & humidity)
  - Capacitive soil moisture sensors
  - Light (LDR or digital light sensors)
- Wiring examples and pinouts are available in /docs/hardware

---

## Configuration

- Environment variables:
  - BACKEND_URL — URL of the backend API
  - MQTT_BROKER — MQTT broker URL
  - DB_CONNECTION — database connection string
- Example configuration files:
  - deploy/.env.example
  - edge/config.example.json

---

## Contributing

We appreciate contributions. To contribute:
1. Fork the repository
2. Create a feature branch
3. Open a pull request with a clear description of changes
4. Follow code style and testing guidelines in /CONTRIBUTING.md

Please add issues for new features or bugs before large changes.

---

## Troubleshooting & FAQ

- Data not showing in UI?
  - Check that edge devices are publishing to MQTT or the configured ingestion endpoint.
  - Confirm backend services are running and the database is reachable.
- Device won’t connect:
  - Verify network access, broker address, and credentials.

Add more troubleshooting steps to /docs/troubleshooting.md as needed. or at the [Troubleshots](https://github.com/Jonathan-GC/EMASA-platform/wiki/12-Troubleshooting) page.
