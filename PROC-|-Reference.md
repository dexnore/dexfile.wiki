# Dexfile Instruction: PROC

> See [[Dexfile Reference](https://chatgpt.com/c/dexfile-reference.md)](dexfile-reference.md) for the full index.

---

## Overview

The `PROC` instruction runs a process or command inside a `CTR` ephemeral container block. It is designed for executing container-internal processes that are isolated from the host environment and the final image. `PROC` is only valid within an active `CTR` block.

* Allows running isolated commands.
* Supports timeouts and environment variable expansion.
* Returns exit codes and logs for conditional logic.

---

## Syntax

```dexfile
PROC <command> [arg1 arg2 ...] [--timeout=<duration>] [--env=<KEY>=<VALUE> ...]
```

* `<command>`: The executable or shell command to run.
* `[arg1 arg2 ...]`: Optional command-line arguments.
* `--timeout=<duration>`: Optional, maximum runtime for the command (default 10m).
* `--env=<KEY>=<VALUE>`: Optional, set environment variables for the process.

---

## Usage Rules

* Must be invoked inside a `CTR` block.
* Supports any executable available in the container image.
* Output and exit codes can be used in `IF` or `FOR` instructions.
* Automatically cleaned up after execution.

---

## Examples

### Basic Command Execution

```dexfile
CTR --from=baseimg
  PROC echo "Hello from ephemeral container"
ENDCTR
```

### With Arguments

```dexfile
CTR --from=ubuntu:22.04
  PROC ls -la /app
ENDCTR
```

### With Timeout

```dexfile
CTR --from=baseimg
  PROC ./long_running_task.sh --timeout=5m
ENDCTR
```

### With Environment Variables

```dexfile
CTR --from=python:3.11
  PROC python3 script.py --env=API_KEY=${API_KEY} --env=DEBUG=true
ENDCTR
```

---

## Best Practices

* Always specify `--timeout` for long-running processes.
* Use descriptive commands and arguments for clarity.
* Leverage `--env` for ephemeral configuration, avoiding hard-coded secrets.
* Combine with `IF` to conditionally run processes based on results.
* Keep `PROC` blocks minimal to avoid unnecessary resource consumption.

---

## Troubleshooting

* **Command not found**: Verify that the executable exists in the container.
* **Timeout exceeded**: Increase `--timeout` or optimize the process.
* **Environment variable not set**: Ensure variables are passed via `--env` or are defined in the container.
* **Exit code handling**: `PROC` returns the process exit code for conditional branching. Use `IF PROC` to handle failures.

---

## See Also

* [[CTR / ENDCTR](https://chatgpt.com/c/ctr.md)](ctr.md) – Ephemeral container context.
* [[IF / ELSE IF / ENDIF](https://chatgpt.com/c/if.md)](if.md) – Conditional logic based on exit codes.
* [[FOR / ENDFOR](https://chatgpt.com/c/for.md)](for.md) – Looping over process output.
* [[EXEC](https://chatgpt.com/c/exec.md)](exec.md) – Alternative ephemeral execution outside CTR.

---

*Dexfile PROC Instruction: Isolated container process execution.*