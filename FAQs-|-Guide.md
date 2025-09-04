# Dexfile FAQ

This document provides answers to frequently asked questions about Dexfile usage, features, and best practices.

---

## General Questions

**Q: What is Dexfile?**
A: Dexfile is a BuildKit frontend and superset of Dockerfile syntax that allows programmable, modular, and advanced container build workflows.

**Q: How is Dexfile different from Dockerfile?**
A: Dexfile supports all Dockerfile instructions but adds advanced features such as IMPORT, CTR, PROC, EXEC, IF/ELSE logic, FOR loops, FUNC blocks, and BUILD orchestration.

**Q: Do I need Docker to use Dexfile?**
A: Yes, Dexfile works with BuildKit and Docker, but you can also use BuildKit standalone.

---

## Import and Modularization

**Q: What sources can I IMPORT?**
A: Supported sources: `local:`, `docker-image://`, `oci-layout://`, `inputs:`, `git:`, and `https://` URLs.

**Q: Can I import a specific stage from a Dexfile or Dockerfile?**
A: Yes, use the `--target=<stage>` flag in IMPORT.

**Q: Can I pass arguments to an imported resource?**
A: Yes, use `--opt=<key>=<value>` to pass build args, cache options, or other frontend-specific options.

---

## CTR / PROC / EXEC

**Q: When should I use CTR vs EXEC?**
A: CTR creates ephemeral containers for block execution. PROC is used inside CTR blocks. EXEC runs ephemeral commands outside CTR blocks and outputs BuildKit state.

**Q: How do I handle timeouts?**
A: Use `--timeout=<duration>` with CTR, PROC, or EXEC to automatically terminate long-running commands.

**Q: Can I run multiple commands in a single CTR or EXEC?**
A: Yes, separate instructions line by line or chain commands with shell syntax.

---

## Conditional Logic (IF/ELSE) and Loops (FOR)

**Q: Can I use IF/ELSE with RUN commands?**
A: Yes, IF supports RUN, EXEC, or PROC commands for conditional branching.

**Q: How does FOR loop splitting work?**
A: Use `--delim=<regex>` to specify how the command output is split into loop values (default: newline).

**Q: Can I nest IF and FOR blocks?**
A: Yes, nesting is supported, but ensure proper ENDIF/ENDFOR closure.

---

## Functions (FUNC)

**Q: Can FUNC blocks take arguments?**
A: Yes, arguments can be defined with `--<arg-key>=<arg-value>` and overridden during FUNC CALL.

**Q: Can functions call other functions?**
A: Yes, FUNC CALL can invoke other functions, enabling modular reusable blocks.

---

## Environment and Context

**Q: How do I ignore files in the build context?**
A: Use a `.dexnore` file at the context root, similar to `.dockerignore`.

**Q: Can I expand environment variables in Dexfile?**
A: Yes, `$VAR` or `${VAR}` is supported with Dockerfile-style modifiers.

---

## Migration

**Q: How do I migrate from Dockerfile?**
A: Rename `Dockerfile` to `Dexfile`, add the syntax directive `# syntax=docker.io/dexnore/dexfile:latest`, and optionally introduce Dexfile-specific instructions.

**Q: Are all Dockerfile features supported?**
A: Dexfile supports all standard Dockerfile instructions; some rare advanced Docker features may have limited support.

---

## Best Practices

* Always start with the syntax directive.
* Use descriptive aliases for IMPORT.
* Modularize repeated logic with FUNC blocks.
* Use CTR/PROC/EXEC for isolated or ephemeral execution.
* Optimize build context with `.dexnore`.
* Document custom options and targets when importing external resources.

---

*For more details, see the full Dexfile Reference and Examples.*
