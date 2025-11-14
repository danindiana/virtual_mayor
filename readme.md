<div align="center">
  <img src="https://github.com/user-attachments/assets/57216a45-7939-44f6-96f5-18fff5623f92" alt="Virtual Mayor" width="400"/>
</div>

# Virtual Mayor: AI-Powered Emergency Response System

Co-located virtual Mayor / 9-11 call-center automated dispatch containerized ISO with solar and fiber connectivity, cognitive microwave packet broadcast, and tropospheric scatter communication.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/docker-ready-brightgreen.svg)](https://www.docker.com/)
[![CUDA](https://img.shields.io/badge/CUDA-12.2-76B900.svg)](https://developer.nvidia.com/cuda-toolkit)

## Table of Contents

- [Overview](#overview)
- [Architecture Diagrams](#architecture-diagrams)
  - [Repository Structure](#repository-structure)
  - [Component Architecture](#component-architecture)
  - [Data Flow](#data-flow-diagram)
  - [API Integration Flow](#api-integration-flow)
  - [Deployment Architecture](#deployment-architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Docker Deployment](#docker-deployment)
- [Hardware Specifications](#hardware-specifications)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The Virtual Mayor project is an AI-powered emergency response system designed to operate autonomously in a containerized environment. It combines advanced natural language processing, real-time disaster monitoring via FEMA integration, and automated dispatch capabilities to provide comprehensive emergency management services.

This system is designed to be deployed in a ruggedized ISO container with redundant power, connectivity, and cooling systems, making it suitable for disaster zones and remote locations.

---

## Architecture Diagrams

### Repository Structure

This diagram shows the organization of files and directories in the repository:

```mermaid
graph TB
    subgraph "Virtual Mayor Repository"
        ROOT["/virtual_mayor"]

        ROOT --> README["readme.md<br/>Main Documentation"]
        ROOT --> LICENSE["LICENSE<br/>MIT License"]

        ROOT --> API_DIR["API/<br/>Backend Services"]
        ROOT --> DOCKER_DIR["docker/<br/>Containerization"]

        API_DIR --> API_README["readme.md<br/>API Documentation"]
        API_DIR --> APP["app.py<br/>Flask REST API"]
        API_DIR --> FEMA_INT["openfema_integration.py<br/>FEMA Data Integration"]
        API_DIR --> TEST["test_fema.py<br/>Integration Tests"]
        API_DIR --> FEMA_DOC1["open_fema.md<br/>API Guide"]
        API_DIR --> FEMA_DOC2["fema_integrators.md<br/>Integration Options"]

        DOCKER_DIR --> DOCKER_README["readme.md<br/>Docker Guide"]
        DOCKER_DIR --> GPU_DOC["gpu_integrator.md<br/>NVIDIA GPU Setup"]
    end

    style ROOT fill:#e1f5ff
    style API_DIR fill:#fff3e0
    style DOCKER_DIR fill:#f3e5f5
    style APP fill:#c8e6c9
    style FEMA_INT fill:#c8e6c9
```

### Component Architecture

This diagram illustrates the high-level system components and their relationships:

```mermaid
graph TD
    subgraph "External Services"
        FEMA[OpenFEMA API<br/>Disaster Data]
        VOIP[VoIP Services<br/>Call Handling]
    end

    subgraph "Virtual Mayor Container"
        subgraph "Application Layer"
            API[Flask REST API<br/>app.py]
            INT[FEMA Integration<br/>openfema_integration.py]
            LLM[Large Language Models<br/>NLP Processing]
            DISPATCH[Automated Dispatch<br/>Call Center Logic]
        end

        subgraph "Infrastructure Layer"
            DOCKER[Docker Runtime<br/>Container Orchestration]
            K8S[Kubernetes<br/>Optional Scaling]
            GPU[NVIDIA CUDA<br/>GPU Acceleration]
        end

        subgraph "Data Layer"
            CACHE[Redis Cache<br/>API Response Cache]
            DB[(Database<br/>Incident Storage)]
            BACKUP[Backup System<br/>Disaster Recovery]
        end
    end

    subgraph "Client Interfaces"
        WEB[Web Dashboard<br/>Monitoring & Control]
        MOBILE[Mobile App<br/>Field Responders]
        VOICE[Voice Interface<br/>9-11 Integration]
    end

    FEMA -->|Disaster Data| INT
    INT -->|Processed Data| API
    API -->|Emergency Info| LLM
    LLM -->|AI Decisions| DISPATCH
    VOIP -->|Incoming Calls| DISPATCH

    API --> CACHE
    API --> DB
    DB --> BACKUP

    DOCKER --> GPU
    K8S --> DOCKER

    API -->|JSON Response| WEB
    API -->|JSON Response| MOBILE
    DISPATCH -->|Call Routing| VOICE

    style FEMA fill:#ffcdd2
    style API fill:#c8e6c9
    style INT fill:#c8e6c9
    style LLM fill:#b3e5fc
    style DOCKER fill:#d1c4e9
    style GPU fill:#76B900
```

### Data Flow Diagram

This diagram shows how data flows through the system from external sources to end users:

```mermaid
sequenceDiagram
    participant FEMA as OpenFEMA API
    participant INT as FEMA Integration
    participant CACHE as Redis Cache
    participant API as Flask API
    participant LLM as AI/LLM Engine
    participant DB as Database
    participant CLIENT as Web/Mobile Client

    CLIENT->>API: GET /api/disasters
    API->>CACHE: Check cached data

    alt Cache Miss
        CACHE-->>API: No cached data
        API->>INT: get_active_disasters(days=30)
        INT->>FEMA: HTTP GET /DisasterDeclarationsSummaries
        FEMA-->>INT: JSON disaster data
        INT->>INT: format_for_virtual_mayor()
        INT-->>API: Formatted disaster list
        API->>CACHE: Store with TTL
        API->>DB: Log request
    else Cache Hit
        CACHE-->>API: Return cached data
    end

    API->>LLM: Enrich with AI context
    LLM-->>API: Enhanced response
    API-->>CLIENT: JSON response

    Note over CLIENT,FEMA: Typical response time: 100-500ms
```

### API Integration Flow

This diagram details the FEMA API integration workflow:

```mermaid
flowchart TD
    START([API Request Received]) --> CHECK_CACHE{Cache<br/>Available?}

    CHECK_CACHE -->|Yes| RETURN_CACHE[Return Cached Data]
    CHECK_CACHE -->|No| INIT[Initialize FEMAIntegration]

    INIT --> BUILD_FILTER[Build Date Filters<br/>declarationDate >= today]
    BUILD_FILTER --> BUILD_PARAMS[Build Query Params<br/>$top, $filter, $orderby]
    BUILD_PARAMS --> API_CALL[HTTP GET to<br/>fema.gov/api/open/v1]

    API_CALL --> CHECK_RESPONSE{Response<br/>Status?}

    CHECK_RESPONSE -->|200 OK| PARSE[Parse JSON Response]
    CHECK_RESPONSE -->|Error| LOG_ERROR[Log Error]
    LOG_ERROR --> RETURN_ERROR[Return Error Response]

    PARSE --> TRANSFORM[Transform Data Loop]

    subgraph "Data Transformation"
        TRANSFORM --> EXTRACT[Extract Fields:<br/>- disasterNumber<br/>- incidentType<br/>- state<br/>- declarationDate]
        EXTRACT --> FORMAT[Format Output:<br/>- id<br/>- title<br/>- date<br/>- description<br/>- severity]
    end

    FORMAT --> CACHE_STORE[Store in Cache<br/>TTL: 15 minutes]
    CACHE_STORE --> RETURN_DATA[Return Formatted Data]

    RETURN_CACHE --> END([Send Response to Client])
    RETURN_DATA --> END
    RETURN_ERROR --> END

    style START fill:#c8e6c9
    style END fill:#ffcdd2
    style API_CALL fill:#b3e5fc
    style TRANSFORM fill:#fff9c4
    style CACHE_STORE fill:#f8bbd0
```

### Deployment Architecture

This diagram shows the physical deployment architecture with redundancy:

```mermaid
graph TB
    subgraph "ISO Container - Physical Infrastructure"
        subgraph "Power Systems"
            SOLAR[Solar Panels<br/>Primary Power]
            BATTERY[Battery Storage<br/>48-72h Capacity]
            GENERATOR[Diesel Generator<br/>Backup Power]
            UPS[UPS System<br/>Instant Failover]
        end

        subgraph "Connectivity"
            FIBER[Fiber Optic<br/>Primary: 1Gbps+]
            MICROWAVE[Cognitive Microwave<br/>Redundant: 100Mbps]
            SCATTER[Tropospheric Scatter<br/>Emergency: 10Mbps]
            ROUTER[Redundant Routers<br/>Auto Failover]
        end

        subgraph "Computing Infrastructure"
            SERVER1[Server Node 1<br/>NVIDIA GPU]
            SERVER2[Server Node 2<br/>NVIDIA GPU]
            STORAGE[NVMe SSD Array<br/>RAID 10]
            COOLING[Water Cooling System<br/>Heat Exchange]
        end

        subgraph "Software Stack"
            K8S_MASTER[Kubernetes Master<br/>Orchestration]
            POD1[Virtual Mayor Pod<br/>Docker Container]
            POD2[API Service Pod<br/>Docker Container]
            POD3[FEMA Integration Pod<br/>Docker Container]
        end
    end

    subgraph "External Connections"
        INTERNET[Internet<br/>Global Network]
        FEMA_API[FEMA API<br/>Disaster Data]
        EMERGENCY[Emergency Services<br/>9-11 Integration]
    end

    SOLAR --> BATTERY
    BATTERY --> UPS
    GENERATOR --> UPS
    UPS --> SERVER1
    UPS --> SERVER2

    FIBER --> ROUTER
    MICROWAVE --> ROUTER
    SCATTER --> ROUTER

    ROUTER --> INTERNET
    INTERNET --> FEMA_API
    INTERNET --> EMERGENCY

    SERVER1 --> K8S_MASTER
    SERVER2 --> K8S_MASTER
    STORAGE --> SERVER1
    STORAGE --> SERVER2

    K8S_MASTER --> POD1
    K8S_MASTER --> POD2
    K8S_MASTER --> POD3

    COOLING -.-> SERVER1
    COOLING -.-> SERVER2

    POD3 --> FEMA_API
    POD1 --> EMERGENCY

    style SOLAR fill:#ffeb3b
    style FIBER fill:#4caf50
    style SERVER1 fill:#76B900
    style SERVER2 fill:#76B900
    style K8S_MASTER fill:#326ce5
    style POD1 fill:#81c784
    style POD2 fill:#81c784
    style POD3 fill:#81c784
```

---

## Features

### Core Capabilities
- **AI-Powered Virtual Mayor**: Natural language processing for citizen interaction
- **Automated 9-11 Dispatch**: Real-time call routing and incident management
- **FEMA Integration**: Live disaster monitoring and response coordination
- **Multi-Modal Communication**: VoIP, web, mobile, and voice interfaces
- **GPU Acceleration**: NVIDIA CUDA support for ML/AI workloads
- **Redundant Architecture**: Multiple failover systems for 99.9% uptime

### Infrastructure Highlights
- **Containerized Deployment**: Docker with Kubernetes orchestration
- **Triple-Redundant Connectivity**: Fiber, microwave, and tropospheric scatter
- **Solar-Powered**: Sustainable operation with 48-72h battery backup
- **Water-Cooled**: Efficient thermal management for high-performance computing
- **Ruggedized**: ISO container design for extreme environments

---

## Prerequisites

### Hardware Requirements
- **CPU**: Multi-core processor (8+ cores recommended)
- **RAM**: 32GB minimum (64GB recommended)
- **GPU**: NVIDIA GPU with CUDA 12.2+ support
- **Storage**: 500GB+ NVMe SSD
- **Network**: Gigabit Ethernet

### Software Requirements
- **OS**: Ubuntu 22.04 LTS
- **Docker**: 20.10+
- **NVIDIA Drivers**: 530+
- **NVIDIA Container Toolkit**: Latest
- **Python**: 3.8+

---

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/danindiana/virtual_mayor.git
cd virtual_mayor
```

### 2. Install Dependencies
```bash
# Install system packages
sudo apt-get update
sudo apt-get install -y python3 python3-pip git

# Install Python dependencies
pip3 install -r API/requirements.txt
```

### 3. Test FEMA Integration
```bash
cd API
python3 test_fema.py
```

### 4. Run the API Server
```bash
cd API
python3 app.py
```

### 5. Access the API
```bash
curl http://localhost:5000/api/disasters
```

---

## Project Structure

```
virtual_mayor/
├── readme.md                      # Main documentation (this file)
├── LICENSE                        # MIT License
│
├── API/                           # Backend services
│   ├── app.py                     # Flask REST API server
│   ├── openfema_integration.py    # FEMA API integration module
│   ├── test_fema.py               # Integration tests
│   ├── readme.md                  # API documentation
│   ├── open_fema.md               # FEMA API usage guide
│   ├── fema_integrators.md        # Integration options (R, Python, JS)
│   └── requirements.txt           # Python dependencies
│
└── docker/                        # Containerization
    ├── readme.md                  # Docker deployment guide
    ├── gpu_integrator.md          # NVIDIA GPU setup instructions
    └── Dockerfile                 # Container build configuration
```

---

## API Documentation

### Endpoints

#### GET `/api/disasters`
Retrieves recent disaster declarations from FEMA.

**Query Parameters:**
- `days` (optional): Number of days to look back (default: 30)

**Response:**
```json
{
  "disasters": [
    {
      "id": "DR-4750",
      "title": "Hurricane in Florida",
      "date": "2023-09-28",
      "description": "FEMA Declaration DR-4750",
      "severity": "high"
    }
  ]
}
```

### FEMA Integration Module

The `openfema_integration.py` module provides a Python interface to the OpenFEMA API:

```python
from openfema_integration import FEMAIntegration

# Initialize
fema = FEMAIntegration()

# Fetch active disasters
disasters = fema.get_active_disasters(days=7)

# Format for virtual mayor
formatted = fema.format_for_virtual_mayor(disasters)
```

**Key Methods:**
- `fetch_data(filters, limit)`: Generic API fetch with filters
- `get_active_disasters(days)`: Get recent disasters
- `format_for_virtual_mayor(raw_data)`: Transform FEMA data to app format

---

## Docker Deployment

### Build the Container

```bash
cd docker
docker build -t virtual-mayor:latest .
```

### Run with GPU Support

```bash
docker run --gpus all \
  -p 5000:5000 \
  -e FEMA_CACHE_TTL=900 \
  --name virtual-mayor \
  virtual-mayor:latest
```

### Docker Compose (Recommended)

```yaml
version: '3.8'
services:
  virtual-mayor:
    build: ./docker
    ports:
      - "5000:5000"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    environment:
      - FEMA_CACHE_TTL=900
      - LOG_LEVEL=INFO
    restart: unless-stopped
```

---

## Hardware Specifications

### Containerized ISO Structure

**Dimensions**: Standard 20ft or 40ft ISO shipping container

**Power Supply**:
- **Primary**: Solar panels (10kW) with battery storage (48-72h)
- **Backup**: Diesel generator (15kW)
- **UPS**: Instant failover (5kW, 15min runtime)

**Connectivity**:
- **Fiber Optic**: 1Gbps+ primary connection
- **Cognitive Microwave**: 100Mbps redundant link
- **Tropospheric Scatter**: 10Mbps emergency fallback

**Cooling System**:
- Water-cooled heat exchange system
- Ambient temperature range: -20°C to +50°C
- Redundant pumps and radiators

**Computing**:
- 2x High-performance servers (dual Xeon/EPYC CPUs)
- 2x NVIDIA A100 or H100 GPUs
- 4TB NVMe SSD storage (RAID 10)
- 256GB RAM per server

**Security**:
- Hardware firewall
- Intrusion detection/prevention systems
- Encrypted communication (AES-256)
- Secure VPN for remote management

---

## System Requirements

### Software Stack

**Operating System**: Ubuntu 22.04 LTS

**Virtualization**:
- Docker for containerization
- Kubernetes for orchestration

**Communication Tools**:
- VoIP for voice communications
- WebRTC for real-time browser communication
- Real-time data processing and dispatch software

**AI and NLP**:
- Large Language Models (LLMs) for virtual mayor
- NLP tools for natural language understanding
- GPU-accelerated inference

**Security**:
- Firewall and intrusion detection/prevention systems
- Encrypted communication channels (TLS 1.3)
- Regular security audits and updates

---

## Backup and Recovery

**Automated Data Backup**:
- Continuous replication to off-site storage
- Hourly incremental backups
- Daily full backups retained for 30 days

**Disaster Recovery Plan**:
- RPO (Recovery Point Objective): 1 hour
- RTO (Recovery Time Objective): 4 hours
- Regular DR drills (quarterly)
- Documented failover procedures

---

## Contributing

We welcome contributions! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/virtual_mayor.git
cd virtual_mayor

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install development dependencies
pip install -r API/requirements-dev.txt

# Run tests
cd API
pytest test_fema.py -v
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Support

For issues, questions, or contributions:
- **Issues**: [GitHub Issues](https://github.com/danindiana/virtual_mayor/issues)
- **Discussions**: [GitHub Discussions](https://github.com/danindiana/virtual_mayor/discussions)
- **Email**: support@virtualmayorproject.org

---

## Acknowledgments

- **FEMA** for providing the OpenFEMA API
- **NVIDIA** for GPU computing support
- **Ubuntu** and the open-source community
- All contributors and testers

---

<div align="center">
  <strong>Built with ❤️ for Emergency Response and Disaster Management</strong>
</div>
