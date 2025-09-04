# Dexfile Instruction: BUILD

> See [[Dexfile Reference](https://chatgpt.com/c/dexfile-reference.md)](dexfile-reference.md) for the full index.

---

## Overview

The `BUILD` instruction orchestrates advanced, buildpack-style multi-stage builds using external binaries or scripts. It allows modular, reproducible, and parameterized builds across stages, platforms, and environments.

---

## Syntax

```dexfile
BUILD [--from=<source>] [--target=<target>] [--binary=<path>] [--opt=<key>=<value>] AS <alias>
```

* `<source>`: Optional. URI or alias of the source stage/image.
* `<target>`: Optional. Name of the stage inside the source.
* `<binary>`: Optional. Path to a build binary to execute.
* `--opt=<key>=<value>`: Optional. Key-value pairs passed to the build frontend.
* `AS <alias>`: Required. Name to reference the resulting build stage.

---

## Flags and Arguments

### `--from=<source>`

* **Type:** String (alias or URI)
* **Purpose:** Specify source image/stage for the build.
* **Default:** Inherits from previous stage if omitted.
* **Example:** `--from=builder_stage`
* **Best Practices:** Use descriptive aliases; avoid ambiguous sources.

### `--target=<target>`

* **Type:** String
* **Purpose:** Specify a particular stage in the source to build.
* **Default:** First stage in the source.
* **Edge Cases:** Target must exist; mismatch triggers build failure.
* **Example:** `--target=compile`

### `--binary=<path>`

* **Type:** String (path to executable)
* **Purpose:** Run a build binary for complex workflows.
* **Scope:** Binary executes in isolated BuildKit environment.
* **Example:** `--binary=./build_tool`
* **Best Practices:** Ensure binaries are reproducible and tested.

### `--opt=<key>=<value>`

* **Type:** Key-value pair, repeatable
* **Purpose:** Pass frontend-specific options.
* **Supported Keys:** `build-arg`, `platform`, `cache`, `inline-cache`, custom keys
* **Example:** `--opt=build-arg=VERSION=1.0.0`
* **Security:** Use BuildKit secrets for sensitive options.
* **Performance:** Inline cache and platform optimizations affect build time.

### `AS <alias>`

* **Required.** Must be unique within Dexfile.
* **Usage:** Reference in `FROM`, `CTR`, or `COPY --from` later.
* **Validation:** Conflicting aliases cause build failure.
* **Best Practice:** Name builds after purpose or output.

---

## Use Cases

* Orchestrate multi-stage, buildpack-like builds
* Run compiled build binaries in isolated environments
* Share build stages across teams and CI/CD pipelines
* Modular builds for multi-platform deployment

---

## Complete Example

```dexfile
# syntax=docker.io/dexnore/dexfile:latest

IMPORT docker-image://ubuntu:22.04 AS base
IMPORT git:https://github.com/example/build-scripts.git#main:docker AS scripts

BUILD --from=scripts --target=builder --binary=./compile_tool --opt=build-arg=VERSION=1.5.0 AS compiled_app

FROM base
COPY --from=compiled_app /app /app
```

* Here, `BUILD` runs an external binary in the `scripts` stage targeting `builder` and outputs `compiled_app`.
* The final stage copies the result into a base image.

---

## Best Practices

* Always specify `AS <alias>` for clarity.
* Use `--opt` to pass configurable parameters instead of hardcoding.
* Prefer `--target` when importing multi-stage Dexfiles.
* Ensure binaries are verified and reproducible.
* Combine with `IMPORT` for modular, composable builds.

---

## Troubleshooting

* **Target not found:** Check spelling and exported stage names.
* **Binary not executable:** Ensure executable permissions and correct path.
* **Option parsing errors:** Validate keys/values with frontend documentation.
* **Build failure:** Use `--opt=verbose=true` if supported to debug.

---

*BUILD: Enables modular, reproducible, and orchestrated multi-stage container builds.*