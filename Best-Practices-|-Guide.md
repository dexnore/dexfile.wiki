# Dexfile Best Practices

This document provides best practices, tips, and recommendations for writing maintainable, efficient, and secure Dexfiles. Following these guidelines will help ensure modularity, readability, and reproducibility across different environments.

---

## 1. Modular Build Composition

* **Use `IMPORT` liberally**: Break builds into reusable components. Share common stages across projects.
* **Stage Aliasing**: Always provide descriptive aliases when importing stages or images.
* **Separate concerns**: Keep dependency installation, compilation, testing, and packaging in distinct stages.

**Example:**

```dockerfile
IMPORT docker-image://ubuntu:22.04 AS baseimg
IMPORT git:https://github.com/example/common.git AS common

FROM baseimg
COPY --from=common /tools /tools
```

---

## 2. Reusable Functions

* **Use `FUNC` blocks** to encapsulate repeated logic.
* Avoid hardcoding environment variables; accept parameters via arguments.
* Prefer `FUNC CALL` over repeating instructions.

**Example:**

```dockerfile
FUNC setup_node --version=18
  RUN curl -fsSL https://deb.nodesource.com/setup_${version}.x | bash -
  RUN apt-get install -y nodejs
ENDFUNC

FUNC CALL setup_node --version=20
```

---

## 3. Conditional Logic

* **Use `IF/ELSE`** for platform, architecture, or environment-specific builds.
* Keep branches small and focused.
* Combine with `RUN`, `EXEC`, or `PROC` to dynamically adjust builds.

**Example:**

```dockerfile
IF RUN [ "$(uname -m)" = "x86_64" ]
  RUN apt-get install -y build-essential
ELSE
  RUN apt-get install -y gcc
ENDIF
```

---

## 4. Iterative Loops

* **Use `FOR`** when operations need to be repeated over files, dependencies, or output.
* Use `--delim` to split command output reliably.
* Avoid loops that produce unnecessary intermediate layers.

**Example:**

```dockerfile
FOR file IN RUN find src/ -name '*.py' [--delim="\n"]
  RUN pylint $file
ENDFOR
```

---

## 5. Ephemeral Containers

* **Use `CTR` and `PROC`** for testing, validation, or temporary build steps.
* Set appropriate `--timeout` to avoid hanging containers.
* Always close CTR blocks with `ENDCTR`.

**Example:**

```dockerfile
CTR --from=baseimg
  PROC python --version --timeout=30s
ENDCTR
```

---

## 6. Context Optimization

* Use `.dexnore` to exclude unnecessary files from build context.
* Minimize large files to improve build performance.
* Prefer `COPY --from=<alias>` over copying entire directories unnecessarily.

**Example `.dexnore`:**

```
node_modules/
*.log
.tmp/
```

---

## 7. Environment Variables

* Use ARG for build-time variables.
* Use ENV for runtime environment settings.
* Use variable expansion in RUN, COPY, and other instructions to avoid hardcoding.

**Example:**

```dockerfile
ARG NODE_VERSION=20
ENV PATH=/usr/local/node/bin:$PATH
RUN curl -fsSL https://deb.nodesource.com/setup_${NODE_VERSION}.x | bash -
```

---

## 8. Security Best Practices

* Avoid storing secrets in Dexfile or source code.
* Use BuildKit secrets or environment variables for sensitive data.
* Validate imported sources (HTTPS, git commits) to avoid supply chain attacks.

---

## 9. Multi-Platform Builds

* Always specify `--platform` when using IMPORT for reproducible builds.
* Combine with IF/ELSE to handle platform-specific dependencies.
* Test builds on all targeted platforms.

---

## 10. Documentation and Readability

* Comment all complex steps.
* Use descriptive aliases, function names, and variable names.
* Maintain a clear separation of stages, functions, and loops.

**Example:**

```dockerfile
# Install dependencies for Python project
FUNC setup_python --version=3.11
  RUN apt-get update && apt-get install -y python${version} python${version}-pip
ENDFUNC
```

---

*Following these best practices ensures maintainable, secure, and efficient Dexfiles.*
