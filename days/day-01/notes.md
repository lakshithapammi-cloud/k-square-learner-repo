# Day 1 – Docker and ClaimDesk

## 1. Objective

The main objective was to understand Docker, optimize the ClaimDesk application image, improve its security and push it to a Docker registry.

ClaimDesk is a claims management application. Instead of running it directly on a machine, we use Docker to package and run it in a consistent environment.

## 2. What I Learned About Docker

Docker packages an application along with its dependencies so that it can run consistently across different environments.

- **Dockerfile:** A file containing instructions to build a Docker image.
- **Docker Image:** A packaged version of the application and its dependencies.
- **Docker Container:** A running instance of a Docker image.
- **Docker Registry:** A place where Docker images are stored and shared.
- **Docker Hub:** A platform for storing and distributing Docker images.

An image is like a blueprint, while a container is an instance created from that blueprint.

## 3. Building the Initial Image

First, we build the existing Dockerfile to understand the original image size.

```bash
docker build -t claimdesk:before .
docker images
```

The purpose is to compare the original image with the optimized image.

## 4. Optimizing the Dockerfile

We improve the Dockerfile using the following concepts:

### Slim Base Image

We use `python:3.12-slim` instead of a larger Python image because it contains fewer unnecessary packages and helps reduce the image size.

### Multi-Stage Build

We divide the Dockerfile into two stages:

- Build stage: Installs the required Python dependencies.
- Runtime stage: Copies the installed dependencies and application files needed to run the application.

This helps keep unnecessary build-stage files out of the final image.

### Non-Root User

Running an application as root can increase security risks. We create a separate user called `appuser` and run the application with limited permissions.

### Health Check

A health check allows Docker to check whether the application is responding properly.

We use Python to send a request to the `/health` endpoint because the slim image does not include curl by default.

### Port

The ClaimDesk application runs on port `8000`.

The `EXPOSE` instruction documents the container port, but it does not automatically make the port accessible from outside the container.

## 5. Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| FROM | Specifies the base image. |
| WORKDIR | Sets the working directory. |
| COPY | Copies files into the image. |
| RUN | Executes commands during the build. |
| ENV | Sets environment variables. |
| USER | Specifies which user runs the application. |
| EXPOSE | Documents the application port. |
| HEALTHCHECK | Checks application health. |
| CMD | Specifies the default startup command. |

## 6. .dockerignore

The `.dockerignore` file excludes unnecessary files from the Docker build context.

Example:

```text
.git
tests/
k8s/
__pycache__/
*.pyc
.env
.venv/
```

This reduces unnecessary file transfers during the build, prevents unwanted files from being copied and helps avoid including sensitive information.

It works similarly to `.gitignore`, but applies to Docker builds instead of Git.

## 7. Building the Optimized Image

```bash
docker build -t claimdesk:day1 .
docker images
```

The optimized image can now be compared with the original image to understand the impact of our changes.

To verify the container user:

```bash
docker run --rm claimdesk:day1 whoami
```

The expected output is `appuser` rather than `root`.

The `--rm` option automatically removes the container after the command finishes.

## 8. Pushing the Image to Docker Hub

First, log in to Docker Hub:

```bash
docker login
```

Tag the image with the Docker Hub repository name:

```bash
docker tag claimdesk:day1 USERNAME/claimdesk:day1
```

Push the image:

```bash
docker push USERNAME/claimdesk:day1
```

Tagging gives the existing image another name. Pushing uploads the image to the registry so it can be downloaded and used on another machine.

## 9. Important Docker Commands

| Command | Purpose |
|---|---|
| docker build | Builds an image. |
| docker images | Lists available images. |
| docker run | Creates and starts a container. |
| docker ps | Lists running containers. |
| docker login | Authenticates with a registry. |
| docker tag | Assigns another name or tag to an image. |
| docker push | Uploads an image. |
| docker pull | Downloads an image. |

## 10. Observations

- Original image size: [Enter actual size]
- Optimized image size: [Enter actual size]
- Container user: [Enter actual whoami output]
- Docker image push status: [Enter actual status]

## 11. Key Takeaways

I understood how Docker packages applications, how multi-stage builds help optimize images, why applications should run as non-root users and how health checks monitor application health.

I also learned how to build, tag and push Docker images to a registry.

The current scope covers Docker image preparation and pushing. Kubernetes deployment and pod failure testing are not covered in these notes.
