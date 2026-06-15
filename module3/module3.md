# 🐳 Interview Ready Docker – Module 3  
## Dockerfile & Building Images

## Learning outcomes

By the end of Module 3, you should be able to:

- Explain **what a Dockerfile is** and how `docker build` works  
- Use the **core Dockerfile instructions** (`FROM`, `RUN`, `COPY`, `ADD`, `WORKDIR`, `ENV`, `EXPOSE`, `ARG`, `USER`, `VOLUME`, `LABEL`) correctly  
- Clearly answer the **CMD vs ENTRYPOINT** interview question with examples  
- Use **build cache and layer ordering** to speed up builds  
- Create **multi‑stage Dockerfiles** to separate build and runtime images  
- Apply **image size optimization** techniques and **best practices** for production Dockerfiles 

---

## 3.1 What is a Dockerfile

### Definition

- A **Dockerfile** is a simple text file that contains **step‑by‑step instructions** for building a Docker image.  
- When you run `docker build`, Docker reads the Dockerfile, executes each instruction, and creates a layered image. 

### Build context

- The **build context** is the set of files/folders sent to the Docker daemon when you run `docker build .`.  
- If the context is large (e.g., includes node_modules, logs, `.git`), builds become slow and images may accidentally include unwanted files. 

### `.dockerignore`

- `.dockerignore` tells Docker which files/folders to **exclude** from the build context.  
- Typical entries:
  - `node_modules/`  
  - `.git/`  
  - `logs/`  
  - `*.tmp`  

> **Interview takeaway:**  
> “A Dockerfile is a text file with instructions that tell Docker how to build an image.  
> `docker build` sends the build context (minus `.dockerignore`) to the daemon, which executes the Dockerfile and creates a layered image.” 

---

## 3.2 Core Dockerfile Instructions

The main instructions you should know and be able to explain:

### `FROM`

- Sets the **base image** for your image.  
- Example: `FROM node:20-alpine`  
- Choice of base image affects size, security, and available tools. 

### `WORKDIR`

- Sets the **working directory** inside the image.  
- All following relative paths are based on this directory.  
- Example: `WORKDIR /app` 

### `COPY`

- Copies files/folders from build context into the image.  
- Example:
  ```dockerfile
  COPY package*.json ./
  COPY . .
  ``` 

### `ADD`

- Similar to `COPY`, **but** can:
  - automatically **extract local tar files**,  
  - and fetch files from **remote URLs**.  
- Best practice: use `COPY` by default; use `ADD` only when you actually need these extra features. 

> **COPY vs ADD (interview):**  
> “COPY is for straightforward file copying and should be the default.  
> ADD has extra features like auto‑untar and remote URLs, which can be surprising,  
> so we only use ADD when we really need those behaviours.” 

### `RUN`

- Executes a command **during image build** and creates a new layer.  
- Commonly used to install packages / dependencies.  
- Example:
  ```dockerfile
  RUN npm install
  ``` 

### `ENV`

- Sets **environment variables** in the image (available at runtime).  
- Example:
  ```dockerfile
  ENV NODE_ENV=production
  ``` 

### `EXPOSE`

- Documents which **port** the container will listen on.  
- Does **not** actually publish the port on the host; you still need `-p` in `docker run`.  
- Example: `EXPOSE 3000` 

### `ARG`

- Defines **build‑time variables** (used only when building).  
- Example:
  ```dockerfile
  ARG NODE_VERSION=20
  ``` 

### `USER`

- Switches to a **non‑root user** for better security.  
- Example: `USER node` 

### `VOLUME`

- Declares a mount point where a volume can be attached at runtime. 

### `LABEL`

- Adds metadata (e.g., maintainer, version). 

> **Interview takeaway:**  
> “Core Dockerfile instructions include `FROM`, `WORKDIR`, `COPY`/`ADD`, `RUN`, `ENV`, `EXPOSE`, `ARG`, `USER`, `VOLUME`, and `LABEL`.  
> Together they define the base image, copy files, install dependencies, configure the environment, and set permissions.” 

---

## 3.3 CMD vs ENTRYPOINT – The Classic Interview Question

### `CMD`

- Defines the **default command** to run when the container starts.  
- Can be easily **overridden** by providing a command to `docker run`.  
- Example:
  ```dockerfile
  CMD ["npm", "start"]
  ``` 

### `ENTRYPOINT`

- Defines the **main executable** that will always run.  
- Typically combined with CMD to provide default arguments.  
- Example:
  ```dockerfile
  ENTRYPOINT ["npm"]
  CMD ["start"]
  ```
  - Default: `npm start`  
  - If you run `docker run image test`, it becomes `npm test`. 

### When to use what

- **CMD only**: when you just need a default command and want users to override it completely.  
- **ENTRYPOINT + CMD**: when you have a fixed main program (ENTRYPOINT) and CMD provides default arguments. 

> **Interview takeaway:**  
> “CMD provides the default command and is fully overridden by specifying a new command in `docker run`.  
> ENTRYPOINT specifies the main executable that always runs.  
> A common pattern is to use ENTRYPOINT for the program and CMD for default arguments, like `ENTRYPOINT ["node"]` and `CMD ["server.js"]`.” 

---

## 3.4 Build Cache & Layer Ordering

### How cache works

- Each Dockerfile instruction produces a layer.  
- If the instruction and its inputs are unchanged, Docker can **reuse** the cached layer instead of rebuilding it. 

### Why ordering matters

Example for a Node app:

```dockerfile
FROM node:20-alpine
WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

CMD ["npm", "start"]
```

- Dependencies (`npm install`) happen **before** copying the rest of the source code.  
- If you change only app code, the `npm install` layer is reused from cache → faster builds. 

If you instead do:

```dockerfile
COPY . .
RUN npm install
```

- Any code change breaks the cache for `npm install`, making builds slower.

> **Interview takeaway:**  
> “Docker caches layers per instruction.  
> To benefit from cache, we put less frequently changing steps (like installing dependencies) early in the Dockerfile and frequently changing steps (like copying source code) later.” 

---

## 3.5 Multi‑Stage Builds

### Problem: bloated images

- Single‑stage Dockerfiles often include:
  - compilers  
  - build tools  
  - dev dependencies  
- All of these end up in the final image → large size and bigger attack surface. 

### Solution: multi‑stage builds

- Break Dockerfile into **two or more stages**:
  1. **Builder stage** – install tools, compile/build the app.  
  2. **Runtime stage** – only copy the built artefacts and necessary runtime deps. 

Example (simplified):

```dockerfile
# Stage 1: Builder
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Runtime
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY package*.json ./
RUN npm install --only=production

CMD ["node", "dist/index.js"]
```

Result:

- Smaller, cleaner runtime image.  
- Build tools and dev dependencies stay in the builder stage only. 

> **Interview takeaway:**  
> “Multi‑stage builds let us use one image for building (with full toolchain) and another minimal image for running.  
> We copy only the build artefacts to the final image, which reduces size and improves security.” 

---

## 3.6 Image Size Optimization

### Techniques

1. **Choose minimal base images**

- Use `alpine` or `debian-slim` instead of heavy `ubuntu` when possible (and tested). 

2. **Combine `RUN` instructions**

Bad:

```dockerfile
RUN apk update
RUN apk add curl
```

Better:

```dockerfile
RUN apk update && apk add curl && rm -rf /var/cache/apk/*
``` 

3. **Clean up in the same layer**

- Temporary files, package caches must be removed in the same `RUN` instruction that created them, so they don’t remain in previous layers.

4. **Use `.dockerignore`**

- Avoid sending unnecessary files like `.git`, logs, node_modules in the build context. 

5. **Use multi‑stage builds**

- Keep compilers and build tools in the builder stage only. 

> **Interview takeaway:**  
> “To optimise image size, we pick small base images, combine and clean `RUN` steps, ignore unneeded files with `.dockerignore`, and use multi‑stage builds so build tools don’t end up in the final image.” 

---

## 3.7 Dockerfile Best Practices

Key practices to mention in interviews:

1. **One main process per container**

- Each container should focus on a single responsibility (e.g., web server, not web server + database together). 

2. **Never bake secrets into images**

- Do not put passwords, tokens, or keys in Dockerfile or image.  
- Secrets end up in image layers and can be extracted. 

3. **Pin image versions**

- Avoid `FROM node:latest`.  
- Use explicit versions like `FROM node:20-alpine` for reproducible builds. 

4. **Run as non‑root**

- Use `USER` to drop privileges.  
- Reduces impact if the container is compromised. 

5. **Efficient layer ordering**

- Put stable steps (base, system deps, language deps) at the top, frequently changing steps (source code) at the bottom. 

6. **Use `.dockerignore`**

- Keep build context small and images clean. 

> **Interview takeaway:**  
> “Good Dockerfiles use one main process per container, avoid secrets in the image, pin base versions instead of `latest`, run as non‑root, use `.dockerignore`, and order instructions to make the most of Docker’s build cache.” 

---

## Hands-on Lab (Module 3)

1. Write a basic Dockerfile for a simple app (e.g., Node or Python).  
2. Build and run the image: `docker build -t my-app:1.0 .` → `docker run my-app:1.0`.  
3. Reorder instructions to take advantage of cache; measure build speed differences.  
4. Convert the Dockerfile to a **multi‑stage build** and compare image sizes.  
5. Apply best practices: non‑root user, `.dockerignore`, pinned base image. 

---

## Suggested Interview Questions for Module 3

1. What is a Dockerfile and how does `docker build` work?  
2. What is the **build context**, and why do we need `.dockerignore`?  
3. Explain the difference between **COPY and ADD** and when to use each.  
4. Explain **CMD vs ENTRYPOINT** with examples.  
5. How does Docker’s build cache work?  
6. Why does the order of Dockerfile instructions matter?  
7. What is a **multi‑stage build** and why would you use it?  
8. How can you reduce Docker image size?  
9. What are some Dockerfile best practices for production? 

---

## Next Module

**Module 4 – Container Lifecycle, Processes & Resource Control**  
- PID 1 and process model  
- Restart policies  
- CPU and memory limits  
- Health checks 
