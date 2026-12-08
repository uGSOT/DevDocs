# Docker Cheat Sheet

Quick reference for common Docker commands to build images, run containers, and inspect logs.

## 1. Building Images

Build an image from a `Dockerfile` in the current directory and tag it:

```bash
docker build -t my-app:latest .
```

List downloaded and locally built images:

```bash
docker images
```

Remove an unused image:

```bash
docker rmi my-app:latest
```

## 2. Running Containers

Start a container in detached mode and publish port `3000`:

```bash
docker run -d -p 3000:3000 --name my-app-container my-app:latest
```

Pass environment variables at startup:

```bash
docker run -d -e NODE_ENV=production -p 3000:3000 my-app:latest
```

## 3. Managing Running Containers

List currently running containers (add `-a` to include stopped ones):

```bash
docker ps
docker ps -a
```

Stop and remove a container:

```bash
docker stop my-app-container
docker rm my-app-container
```

## 4. Inspecting and Debugging

View container logs (add `-f` to follow output live):

```bash
docker logs -f my-app-container
```

Open an interactive shell inside a running container:

```bash
docker exec -it my-app-container sh
```

## 5. Docker Compose

Start multi-container services defined in `compose.yaml` or `docker-compose.yml`:

```bash
docker compose up -d
docker compose down
```

## Learn More

Official Docker CLI reference: https://docs.docker.com/reference/cli/docker/
