# CA1: Activity 2 — Docker Containerization and CI/CD

## Assessment Report

**Student Name:** Govind Madhav  
**Registration Number:** 25MCAR0213  
**Repository:** [azure-cloud-portfolio-project](https://github.com/kartikaa-natarajan/azure-cloud-portfolio-project)  
**Activity:** Docker containerization, orchestration, and CI/CD automation

---

## 1. Introduction

Activity 2 focuses on packaging portfolio applications into Docker containers and
automating their validation and image publishing process. The implementation
supports multiple student portfolios in a single GitHub repository while keeping
each application isolated through its own Docker build context, container, and
network configuration.

The main technologies used are:

- Docker and Docker Compose
- Nginx reverse proxy
- GitHub Actions
- GitHub Container Registry (GHCR)
- Node.js, Next.js, React, Python Flask, and static web applications

---

## 2. Objectives

The implementation was designed to:

1. Package applications and their dependencies into reproducible images.
2. Use separate build contexts for individual portfolios.
3. Run multiple portfolios together using Docker Compose.
4. Route requests through a central Nginx reverse proxy.
5. Validate changed portfolio images automatically in pull requests.
6. Publish production images to GHCR after changes reach `main`.
7. Simplify onboarding when new portfolios are added.

---

## 3. Docker Containerization

### 3.1 Govind Madhav Portfolio Dockerfile

The personal portfolio uses a multi-stage Docker build:

1. **Dependencies stage** installs system build tools, Node.js dependencies,
   and Prisma dependencies.
2. **Builder stage** generates Prisma Client and creates the optimized Next.js
   standalone build.
3. **Runner stage** copies only the production files into a smaller runtime
   image.

The production container:

- Uses Node.js 20 Alpine.
- Runs as a non-root `nextjs` user.
- Exposes port `3000`.
- Disables unnecessary Next.js telemetry.
- Starts the standalone server with `node server.js`.

This design reduces the runtime image contents and avoids running the web
application with root privileges.

### 3.2 Portfolio Isolation

Each portfolio is built with its own directory as the Docker context:

```bash
docker build -t portfolio-govind-madhav:latest ./portfolio-govind-madhav
```

This prevents unrelated source files and dependencies from being copied into an
image. Portfolio-specific `.dockerignore` files further reduce the build
context by excluding items such as `node_modules`, build output, and local
environment files.

Different application stacks use suitable runtime images:

- Next.js applications use Node.js runtime images.
- Vite and static applications use Nginx.
- Flask applications use Python with Gunicorn.
- Express applications use Node.js runtime images.

---

## 4. Docker Compose Orchestration

The root `docker-compose.yml` coordinates the local multi-portfolio
environment. It defines:

- A central `proxy` service.
- Individual portfolio services.
- Dedicated host-port mappings.
- A shared `portfolio-network` bridge network.
- Restart policies for long-running services.

The Govind Madhav portfolio is exposed internally on port `3000` and mapped to
host port `8010`:

```yaml
govind-madhav-portfolio:
  build:
    context: ./portfolio-govind-madhav
    dockerfile: Dockerfile
  ports:
    - "8010:3000"
```

The reverse proxy exposes the dashboard and routes portfolio requests using
subdomains. Example local URLs include:

```text
http://localhost:8080/
http://govind-madhav.localhost:8080/
```

### Compose Commands

Start the proxy and the reference portfolio:

```bash
docker compose up -d proxy govind-madhav-portfolio
```

Start all configured portfolios:

```bash
docker compose up -d
```

Check service status:

```bash
docker compose ps
```

Stop the environment:

```bash
docker compose down
```

---

## 5. GitHub Actions CI/CD

The workflow `.github/workflows/docker-ci.yml` automates Docker image
validation and publishing.

### 5.1 Change Detection

The workflow compares the current changes with the target branch and identifies
the portfolio directories that contain Dockerfiles. Only affected portfolios
are included in the build matrix, which avoids rebuilding unrelated images.

Manual workflow execution also supports:

- Building one selected portfolio.
- Building all detected portfolios.

### 5.2 Pull Request Validation

For pull requests targeting `main`, GitHub Actions:

1. Checks out the repository.
2. Detects changed portfolio directories.
3. Configures Docker Buildx.
4. Builds each affected Docker image.
5. Does not publish images to the registry.

This provides an automated build gate before a pull request is merged.

### 5.3 Production Image Publishing

When changes are pushed to `main`, the workflow logs in to GHCR and publishes
images using two tags:

```text
ghcr.io/<owner>/<portfolio>:latest
ghcr.io/<owner>/<portfolio>:<commit-sha>
```

The `latest` tag provides a convenient current image reference, while the
commit-SHA tag provides an immutable version for rollback and traceability.

---

## 6. Automated Portfolio Provisioning

The repository includes `scripts/generate_docker_setup.py` to simplify adding
new portfolios. The script can:

1. Discover portfolio directories.
2. Identify the application technology.
3. Generate an appropriate Dockerfile and `.dockerignore`.
4. Add reverse-proxy routing.
5. Update the portfolio dashboard.

This reduces manual configuration and creates a consistent onboarding process
for future contributors.

---

## 7. Verification Procedure

The following checks can be used to verify the implementation:

```bash
# Build the personal portfolio image
docker build -t portfolio-govind-madhav:latest ./portfolio-govind-madhav

# Validate the Compose file
docker compose config

# Start the application
docker compose up -d proxy govind-madhav-portfolio

# Confirm running containers
docker compose ps

# Check the application endpoint
curl http://localhost:8010

# Stop the environment
docker compose down
```

The GitHub Actions workflow provides an additional remote verification by
building changed portfolio images on Ubuntu runners for pull requests.

---

## 8. Results

The Docker implementation provides:

- Reproducible application builds.
- Smaller production images through multi-stage builds.
- Non-root execution for the Next.js runtime.
- Independent portfolio containers.
- Centralized routing through Nginx.
- Local orchestration through Docker Compose.
- Selective CI builds based on changed directories.
- Automated GHCR image publishing on `main`.
- A repeatable onboarding process for new portfolios.

---

## 9. Conclusion

Activity 2 successfully applies containerization and CI/CD practices to the
Azure Cloud Portfolio Project. Docker standardizes how the applications are
built and run, Docker Compose coordinates multiple services, and GitHub Actions
automates build validation and image publishing. The resulting structure is
scalable because new portfolios can be added without changing the existing
application source code or rebuilding unrelated services.

### Supporting Files

- [`Dockerfile`](../Dockerfile)
- [`docker-compose.yml`](../../docker-compose.yml)
- [`docker-ci.yml`](../../.github/workflows/docker-ci.yml)
- [`CONTAINER_AND_CI_GUIDE.md`](../../CONTAINER_AND_CI_GUIDE.md)
- [`DEPLOYMENT.md`](../DEPLOYMENT.md)
