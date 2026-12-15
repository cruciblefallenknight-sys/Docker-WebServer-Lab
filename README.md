# Docker WebServer Lab

## Project Overview

A hands-on system administration project focused on deploying and managing a containerized Nginx web server.

## Technologies

- Ubuntu Linux
- Docker Engine
- Docker Compose
- Nginx Alpine
- HTML
- VMware Workstation

## Implemented Features

- Docker installation and configuration
- Container lifecycle management
- Nginx web server deployment
- Port mapping (8080:80)
- Read-only bind mounts
- Custom HTML website
- Docker Compose automation
- Container restart policy

## Infrastructure

```mermaid
graph LR
    A[Browser] --> B[Ubuntu Port 8080]
    B --> C[Docker Container]
    C --> D[Nginx Port 80]
    D --> E[HTML Website]
```

## Deployment

```bash
sudo docker compose up -d
```

Open http://localhost:8080 in your browser.

## Testing Results

- [x] Docker installation
- [x] Hello World container
- [x] Nginx deployment
- [x] Custom HTML response
- [x] Docker Compose startup
- [ ] Final HTTP verification after Compose deployment
- [ ] Resource usage and log analysis

## Skills Demonstrated

Linux Administration, Containerization, Networking, Web Server Management and Infrastructure Automation.

## Project Status

Core deployment completed. Final validation pending.
