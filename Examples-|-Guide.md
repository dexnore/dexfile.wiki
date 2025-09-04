# Dexfile Examples

This document provides a series of practical, real-world examples demonstrating the use of Dexfile instructions. It includes multi-stage builds, conditional logic, loops, functions, ephemeral containers, and external resource imports.

---

## Table of Contents

* [[Multi-Stage Build](https://chatgpt.com/c/68b95b14-3bd4-8329-8f84-8da4453a8aea#multi-stage-build)](#multi-stage-build)
* [[Conditional Logic](https://chatgpt.com/c/68b95b14-3bd4-8329-8f84-8da4453a8aea#conditional-logic)](#conditional-logic)
* [[Loops](https://chatgpt.com/c/68b95b14-3bd4-8329-8f84-8da4453a8aea#loops)](#loops)
* [[Reusable Functions](https://chatgpt.com/c/68b95b14-3bd4-8329-8f84-8da4453a8aea#reusable-functions)](#reusable-functions)
* [[Ephemeral Containers](https://chatgpt.com/c/68b95b14-3bd4-8329-8f84-8da4453a8aea#ephemeral-containers)](#ephemeral-containers)
* [[External Resource Imports](https://chatgpt.com/c/68b95b14-3bd4-8329-8f84-8da4453a8aea#external-resource-imports)](#external-resource-imports)
* [[Complex Workflow Example](https://chatgpt.com/c/68b95b14-3bd4-8329-8f84-8da4453a8aea#complex-workflow-example)](#complex-workflow-example)

---

## Multi-Stage Build

```dockerfile
# syntax=docker.io/dexnore/dexfile:latest

IMPORT docker-image://ubuntu:22.04 AS base

# Build stage
FROM base AS builder
RUN apt-get update && apt-get install -y build-essential
COPY src/ /app
RUN make -C /app

# Final stage
FROM base AS final
COPY --from=builder /app/bin /app/bin
CMD ["/app/bin/myapp"]
```

**Explanation:**

* Uses `IMPORT` to bring in a base Ubuntu image.
* Multi-stage build separates build environment and runtime image.
* Ensures final image is lightweight.

---

## Conditional Logic

```dockerfile
IF RUN [ "$(uname -m)" = "x86_64" ]
  RUN echo "x86_64 platform detected"
ELSE
  RUN echo "Other platform"
ENDIF
```

**Explanation:**

* Conditional execution based on system architecture.
* Supports `RUN`, `EXEC`, or `PROC` commands.

---

## Loops

```dockerfile
FOR file IN RUN find src/ -name '*.c' [--delim="\n"]
  RUN gcc $file -o bin/${file%.c}
ENDFOR
```

**Explanation:**

* Iterates over all `.c` files and compiles them.
* Supports custom delimiters and timeout options.

---

## Reusable Functions

```dockerfile
FUNC setup_python --version=3.11
  RUN apt-get update && apt-get install -y python${version} python${version}-pip
ENDFUNC

FUNC CALL setup_python --version=3.10
```

**Explanation:**

* Defines a reusable function with parameterized arguments.
* Calls function with different version argument.

---

## Ephemeral Containers

```dockerfile
IMPORT docker-image://ubuntu:22.04 AS base

CTR --from=base
  PROC echo "Running tests inside ephemeral container"
ENDCTR
```

**Explanation:**

* `CTR` block creates an isolated ephemeral container.
* `PROC` executes commands inside the container.
* Useful for validation or temporary operations.

---

## External Resource Imports

```dockerfile
IMPORT git:https://github.com/example/project.git#main:docker --target=builder AS extbuilder
COPY --from=extbuilder /app /app
```

**Explanation:**

* Imports a specific stage from a remote git repository.
* Enables modular and shared build logic.

---

## Complex Workflow Example

```dockerfile
# Multi-stage, conditional, loop, function, and ephemeral container combined

IMPORT docker-image://ubuntu:22.04 AS base

FUNC setup_env
  RUN apt-get update && apt-get install -y python3 python3-pip
ENDFUNC

FUNC CALL setup_env

IF RUN test -f requirements.txt
  RUN pip install -r requirements.txt
ENDIF

FOR file IN RUN find scripts/ -name '*.sh'
  RUN bash $file
ENDFOR

CTR --from=base
  PROC echo "Validating installation"
ENDCTR
```

**Explanation:**

* Combines multiple Dexfile features in a single workflow.
* Demonstrates modularity, conditional execution, loops, functions, and ephemeral container usage.

---

*These examples provide a starting point for building complex, modular, and reproducible container images using Dexfile.*