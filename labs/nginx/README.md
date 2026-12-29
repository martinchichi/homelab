# Lab 01 — Nginx with Docker Compose

## Objective

Deploy and manage a simple web server using Docker Compose
to understand declarative configuration, container networking,
HTTP verification, logging, and container lifecycle operations.

## Technologies

- Ubuntu 26.04 LTS on WSL2
- Docker Engine
- Docker Compose
- Nginx (stable-alpine)
- curl

## Architecture

Docker Compose manages the infrastructure defined in `compose.yaml`
through Docker Engine.

```text
compose.yaml
     |
     | docker compose up -d
     v
Docker Engine (Ubuntu / WSL2)
     |
     +-- Network: nginx_default
     |
     +-- Container: nginx-web-1
           |
           +-- Service: web (Nginx, port 80)
```

HTTP requests follow this path:

```text
HTTP client (WSL2)
       |
       v
127.0.0.1:8080
       |
       v
Nginx container (port 80)
```

## Configuration

The `compose.yaml` file defines:

- A service named `web`.
- The `nginx:stable-alpine` image.
- Port mapping from 127.0.0.1:8080 to container port 80.
- An automatically managed Docker network.

The service is bound to the Linux host's loopback interface
instead of being published on all network interfaces.

## Validation and Testing

The following operations were performed successfully:

1. Validate the Compose configuration.
2. Pull the Nginx image and start the service.
3. Verify the container is running.
4. Send an HTTP HEAD request using curl.
5. Confirm an HTTP 200 OK response.
6. Inspect application logs.
7. Stop and restart the existing container.
8. Remove the container and network using Compose.

## Results

- Docker Compose configuration: valid.
- Nginx HTTP response: 200 OK.
- Application logs: verified.
- Stop/start lifecycle: verified.
- Container and network cleanup: successful.

## Key Concepts Learned

- Declarative infrastructure with Docker Compose.
- Docker images and containers.
- Port publishing and network isolation.
- HTTP requests and response codes.
- Container logs and basic troubleshooting.
- Differences between `up`, `stop`, `start`, and `down`.

## Security and Limitations

- No credentials or secrets are stored in this laboratory.
- HTTP access is bound to 127.0.0.1.
- No persistent volumes are configured.
- The image tag is not pinned to an immutable digest.
- This is a learning environment, not a production deployment.

## Status

Completed. Laboratory resources were removed after testing.
The Compose configuration is preserved in compose.yaml for future reproducibility.
