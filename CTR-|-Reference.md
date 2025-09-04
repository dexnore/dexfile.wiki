# Dexfile Instruction: CTR / ENDCTR

> See [[Dexfile Reference](https://chatgpt.com/c/dexfile-reference.md)](dexfile-reference.md) for full index.

---

## Overview

The `CTR` instruction allows you to create ephemeral containers from an imported image or stage and run a block of instructions inside it. The container is automatically destroyed after the block completes, making it ideal for sandboxed tasks, validation, or intermediate processing.

`ENDCTR` marks the end of the CTR block.

---

## Syntax

```dexfile
CTR --from=<image_alias> [--name=<container_name>] [--platform=<platform>] [--env=<key>=<value> ...] [--workdir=<path>] [--timeout=<duration>]
  <instructions>...
ENDCTR
```

* `--from=<image_alias>`: **Required.** Must match a previously `IMPORT`ed alias.
* `--name=<container_name>`: Optional friendly container name.
* `--platform=<platform>`: Optional platform override (e.g., `linux/amd64`).
* `--env=<key>=<value>`: Optional environment variables, repeatable.
* `--workdir=<path>`: Optional working directory inside container.
* `--timeout=<duration>`: Maximum duration for the container; defaults to `10m`.

---

## Usage

### Basic CTR Block

```dexfile
IMPORT docker-image://ubuntu:22.04 AS baseimg

CTR --from=baseimg
  RUN apt-get update && apt-get install -y curl
ENDCTR
```

* Runs `RUN` instructions in an isolated ephemeral container based on `baseimg`.
* Container is automatically cleaned up after execution.

### With Environment Variables and Workdir

```dexfile
CTR --from=baseimg --env=NODE_ENV=production --workdir=/app
  COPY . .
  RUN npm install
ENDCTR
```

* Sets `/app` as working directory.
* Provides environment variable inside container.

### Multi-Platform CTR

```dexfile
CTR --from=baseimg --platform=linux/arm64
  RUN uname -m
ENDCTR
```

* Overrides platform for container execution.

---

## Supported Instructions Inside CTR

Inside a CTR block, you can use:

* `RUN`: Standard Dockerfile build command.
* `PROC`: Container-internal ephemeral process.
* `COPY`, `ADD`: Standard file copy commands.
* `ENV`, `WORKDIR`, `USER`: Scoped to CTR block.
* `IF / ELSE / ENDIF`, `FOR / ENDFOR`: Conditional and iterative logic.

> **Note:** `EXEC` inside CTR can run sub-ephemeral containers for advanced workflows.

---

## Best Practices

* Use descriptive `--name` for easier debugging.
* Keep CTR blocks focused and short for faster execution and cleanup.
* Use `--timeout` to prevent hanging ephemeral containers.
* Prefer `PROC` inside CTR for short-lived tasks.
* Reuse imported images/stages for modularity.

---

## Troubleshooting

* **Container not found**: Ensure `--from` alias exists from an `IMPORT`.
* **Timeout errors**: Increase `--timeout` or check command execution time.
* **Environment not set**: Verify `--env` syntax and repeatability.
* **Workdir issues**: Confirm path exists or is created within CTR.
* **Nested CTR failure**: CTR blocks cannot be nested; use `EXEC` for sub-ephemeral tasks.

---

## Complete Example

```dexfile
IMPORT docker-image://python:3.11 AS pybase

CTR --from=pybase --env=APP_ENV=production --workdir=/app
  COPY src/ .
  RUN pip install -r requirements.txt
  [PROC](https://chatgpt.com/c/proc.md) python manage.py check --timeout=5m
ENDCTR
```

* Creates ephemeral Python container.
* Copies source code, installs dependencies.
* Runs Django check command inside container.
* Cleans up container after completion.

---

*See also: [PROC](proc.md), [[EXEC](https://chatgpt.com/c/exec.md)](exec.md), [[IMPORT](https://chatgpt.com/c/import.md)](import.md) for related modular workflows.*