# TP25 - Architecture Microservices

## Description

Application distribuée basée sur une architecture microservices pour la gestion de clients et de voitures avec Spring Boot, Spring Cloud et Docker.

## Architecture

### Microservices
- **Gateway Service** (port 8888) - Point d'entrée unifié
- **Client Service** (port 8088) - Gestion des clients
- **Voiture Service** (port 8089) - Gestion des voitures

### Infrastructure
- **MySQL** (port 3307) - Base de données
- **Consul** (port 8500) - Service discovery
- **phpMyAdmin** (port 8081) - Interface de gestion BD

## Technologies

- Java & Spring Boot
- Spring Cloud (Gateway, Consul Discovery)
- MySQL & Maven
- Docker & Docker Compose

## Installation

```bash
# Lancer tous les services
docker-compose up --build

# Arrêter les services
docker-compose down
```

## Accès aux Services

| Service | URL | Description |
|---------|-----|-------------|
| Gateway | http://localhost:8888 | API Gateway principal |
| Client Service | http://localhost:8088 | Gestion des clients |
| Voiture Service | http://localhost:8089 | Gestion des voitures |
| Consul UI | http://localhost:8500 | Monitoring des services |
| phpMyAdmin | http://localhost:8081 | Gestion base de données |

**Identifiants MySQL :** root / root

## Captures d'Écran

### Architecture Consul
<img width="1611" height="910" alt="Consul Service Discovery" src="https://github.com/user-attachments/assets/1e6f979a-c79b-4ff9-82e1-807790be976a" />

### Gateway Service
<img width="1804" height="788" alt="Gateway Service" src="https://github.com/user-attachments/assets/ad95c33d-512a-40a9-91d0-33edce50356f" />

### Client Service
<img width="1804" height="320" alt="Client Service" src="https://github.com/user-attachments/assets/22d3f4f8-ab88-4f95-985d-5f32e22382a8" />

### Voiture Service
<img width="1804" height="293" alt="Voiture Service" src="https://github.com/user-attachments/assets/06c1eeb6-8c43-495c-9d7f-c1e86f83a97e" />

### Base de données
<img width="1804" height="289" alt="Database phpMyAdmin" src="https://github.com/user-attachments/assets/baeea4a3-172d-47f8-bca1-115e7a4746a9" />


