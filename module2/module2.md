# 🐳 Interview Ready Docker – Module 2  
## Images, Containers & Essential Commands

## Learning outcomes

By the end of Module 2, you should be able to:

- Clearly explain **image vs container** in simple words and with analogies  
- Describe how **image layers** work and why layer ordering affects build performance  
- Understand the **container lifecycle** (Created, Running, Paused, Stopped, Exited) and what happens when PID 1 exits  
- Use the **must‑know Docker commands** confidently in daily work and interviews  
- Choose the right commands when debugging or cleaning up Docker resources 

---

## 2.1 Images vs Containers — The Core Distinction

We use the **Chai & Bytes** example and a **recipe vs chai cup** analogy. 

### Image

- A **Docker image** is a **read‑only blueprint** for your application.  
- It contains:
  - base OS layer (if needed)  
  - language runtime (Node, Python, Java, etc.)  
  - application code  
  - dependencies and configuration baked in  
- Think of it as a **recipe** which tells you how to make chai, but is not chai itself. 

### Container

- A **container** is a **running instance of an image**.  
- When you run an image, Docker creates a container process with:
  - its own filesystem (from the image),  
  - its own network namespace,  
  - its own isolated environment.  
- Think of it as a **cup of chai** made from the recipe.  
- You can create many containers from one image, just like many cups from one recipe. 

### Class vs object analogy (for interview)

- **Image** ≈ **class** (definition)  
- **Container** ≈ **object** (instance of that class) 

> **Interview takeaway:**  
> “A Docker image is a read‑only, layered blueprint of the app and its dependencies.  
> A container is a running instance of that image.  
> From one image, we can start many containers, like a class and its objects.” 

---

## 2.2 Understanding Image Layers

### Layers as tiffin compartments

- Docker images are built in **layers**.  
- Each Dockerfile instruction (`FROM`, `RUN`, `COPY`, etc.) usually creates a new layer.  
- Layers are stacked to form the final image. 

### Why layers matter

1. **Build cache**  
   - Docker caches each layer.  
   - If a layer’s instruction and inputs don’t change, Docker reuses the cached layer instead of rebuilding it.  
   - This makes rebuilds much faster, especially when only app code changes. 

2. **Shared layers across images**  
   - Multiple images can share the same base layers (e.g., `node:20-alpine`).  
   - The host stores a shared layer only once, saving disk space. 

3. **Layer ordering**  
   - If you put dependency steps (like `npm install`) above application code in the Dockerfile, those layers change less often and stay cacheable.  
   - If you copy entire source code too early, any code change invalidates later cached layers. 

> **Interview takeaway:**  
> “Docker images are made of stacked read‑only layers.  
> Each instruction adds a layer.  
> Docker caches layers and reuses them, so ordering instructions carefully (dependencies first, then source code) speeds up builds and saves storage.” 

---

## 2.3 Container Lifecycle — States

A container goes through a series of **lifecycle states**. 

### Main states

1. **Created**  
   - Container has been created but not started yet.

2. **Running**  
   - Container is started and the main process (PID 1) is running.

3. **Paused**  
   - Container’s processes are temporarily frozen (less common in day‑to‑day work).

4. **Stopped / Exited**  
   - Main process has finished or crashed, container is no longer running, but its metadata still exists.  
   - You can see it with `docker ps -a`.

5. **Removed**  
   - Container is deleted (via `docker rm`), so it no longer exists. 

### PID 1 – the “heart” of the container

- Inside each container, there is a main process with ID **PID 1**.  
- When PID 1 exits (normally or due to crash), the container transitions to **Exited**. 

### `docker stop` vs `docker kill`

- `docker stop <container>`  
  - Sends a graceful shutdown signal (SIGTERM), gives the container time to clean up.  
- `docker kill <container>`  
  - Sends a forceful signal (SIGKILL), stops immediately, no cleanup time. 

> **Interview takeaway:**  
> “Containers go through states like Created, Running, Paused, and Exited.  
> The container stops when PID 1 exits.  
> `docker stop` is graceful, while `docker kill` is an immediate, forceful shutdown.” 

---

## 2.4 Must‑Know Commands (with Interview Framing)

This module focuses on the **everyday Docker commands** that show up in interviews. 

### Image-related commands

- `docker pull <image>`  
  - Download an image from a registry (e.g., Docker Hub).  
  - Example: `docker pull nginx` 

- `docker images`  
  - List images available locally. 

### Running containers

- `docker run <image>`  
  - Create and start a new container from an image.  
  - Important flags:
    - `-d` – run in detached (background) mode  
    - `-it` – interactive + TTY (for shells)  
    - `-p hostPort:containerPort` – map container port to host port  
    - `--name` – assign a readable name  
    - `--rm` – automatically remove container when it exits  
    - `-e KEY=VALUE` – set environment variables at runtime 

Examples:

```bash
docker run nginx
docker run -d --name web -p 8080:80 nginx
docker run -it ubuntu /bin/bash
docker run --rm alpine echo "hello"
docker run -e ENV=dev my-app:1.0
``` 

### Listing containers

- `docker ps`  
  - List **running** containers.

- `docker ps -a`  
  - List **all** containers (running + exited). 

### Stopping, starting, removing

- `docker stop <container>`  
  - Gracefully stop a running container.

- `docker start <container>`  
  - Start a stopped container again.

- `docker restart <container>`  
  - Restart a container.

- `docker rm <container>`  
  - Remove a stopped container. 

### Logs and debugging

- `docker logs <container>`  
  - Show logs printed by the container.  
- `docker logs -f <container>`  
  - Follow logs in real time (like `tail -f`). 

Frequently used when debugging:

> “Your container is crashing. How do you debug?”  
> Typical answer: first use `docker logs`, then maybe `docker inspect` and `docker exec` if needed. 

### Exec into running containers

- `docker exec -it <container> /bin/sh` (or `/bin/bash`)  
  - Run a command (often a shell) inside a **running** container.  
  - Used for debugging, inspecting files, checking env vars. 

### Inspecting details

- `docker inspect <container-or-image>`  
  - Show detailed JSON with configuration, network info, volumes, environment variables, exit codes, etc. 

### System cleanup

- `docker system prune`  
  - Remove stopped containers, dangling images, unused networks.  
- `docker system prune -a`  
  - Also remove all unused images, not just dangling ones. 

> **Interview takeaway:**  
> “I regularly use `docker pull`, `docker run`, `docker ps`, `docker logs`, `docker exec`, `docker inspect`, `docker rm`, and `docker system prune` for daily Docker work and troubleshooting.  
> For debugging crashes, my typical flow is: `docker logs` → `docker inspect` (check exit code, config) → `docker exec` if the container is still running.” 

---

## Hands-on Lab (Module 2)

1. **Pull and run Nginx**

```bash
docker pull nginx
docker run -d --name nginx-demo -p 8080:80 nginx
```

2. **Check containers**

```bash
docker ps
docker ps -a
```

3. **Inspect logs and exec**

```bash
docker logs nginx-demo
docker exec -it nginx-demo /bin/sh
```

4. **Inspect low‑level details**

```bash
docker inspect nginx-demo
```

5. **Stop, start, remove**

```bash
docker stop nginx-demo
docker start nginx-demo
docker stop nginx-demo
docker rm nginx-demo
```

6. **Clean up**

```bash
docker system prune
```

---

## Suggested Interview Questions for Module 2

1. What is the difference between a Docker image and a container?  
2. How do Docker image layers work and why does layer ordering matter?  
3. What are the main container lifecycle states? What happens when PID 1 exits?  
4. Explain `docker run -d -p 8080:80 --name web nginx` step by step.  
5. How do you:
   - list running containers?  
   - list all containers?  
   - see logs for a container?  
   - exec into a running container?   
6. How do you clean up unused containers and images on a host?  
7. If a container keeps crashing, what commands would you run to debug it? 

---

## Next Module

**Module 3 – Dockerfile & Building Images**  
- What is a Dockerfile  
- Core Dockerfile instructions (`FROM`, `RUN`, `COPY`, `ADD`, `CMD`, `ENTRYPOINT`, etc.)  
- CMD vs ENTRYPOINT  
- Build cache and layer ordering  
- Multi‑stage builds and image size optimization  
- Dockerfile best practices for production 
