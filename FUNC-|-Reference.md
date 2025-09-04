# Dexfile Instruction: FUNC / ENDFUNC / FUNC CALL

> See [[Dexfile Reference](https://chatgpt.com/c/dexfile-reference.md)](dexfile-reference.md) for the full index.

---

## Overview

The `FUNC` instruction defines a reusable, parameterized block of instructions that can be invoked multiple times within the same Dexfile or across imported Dexfiles. Functions help modularize builds, reduce repetition, and enable conditional and dynamic workflows.

`FUNC CALL` is used to invoke a defined function, optionally overriding argument values.

`ENDFUNC` marks the end of a function definition.

---

## Syntax

### Function Definition

```dexfile
FUNC <function_name> [--<arg-key>=<arg-value> ...]
    <instructions>...
ENDFUNC
```

* `<function_name>`: Unique identifier for the function.
* `--<arg-key>=<arg-value>`: Optional default arguments for the function.
* `<instructions>`: Any valid Dexfile instructions, including Dockerfile commands and other Dexfile-specific instructions.

### Function Invocation

```dexfile
FUNC CALL <function_name> [--<arg-key>=<arg-value> ...]
```

* Calls a previously defined function.
* Overrides default argument values if provided.

---

## Arguments and Scope

* Arguments defined in `FUNC` are scoped to that function.
* Arguments can have default values.
* Override arguments using `FUNC CALL`.
* Functions cannot modify global ARGs unless explicitly exported.
* Nested functions are supported but must be invoked explicitly.

**Example:**

```dexfile
FUNC setup_env --lang=python --version=3.11
    IF RUN [ "$lang" = "python" ]
        RUN apt-get update && apt-get install -y python${version} python${version}-pip
    ELSE
        RUN apt-get update && apt-get install -y ruby
    ENDIF
ENDFUNC

FUNC CALL setup_env --version=3.10
```

---

## Use Cases

* Installing language runtimes with configurable versions.
* Setting up environment variables and build dependencies.
* Encapsulating repetitive build steps like copying files, setting permissions, or configuring tools.
* Modularizing multi-stage builds for shared logic.

---

## Best Practices

* Use descriptive function names.
* Keep functions focused on a single purpose.
* Document default arguments and expected overrides.
* Avoid side-effects outside the function scope.
* Test functions independently with `FUNC CALL`.

---

## Examples

### Python Environment Setup

```dexfile
FUNC setup_python --version=3.11
    RUN apt-get update && apt-get install -y python${version} python${version}-pip
ENDFUNC

FUNC CALL setup_python --version=3.10
```

### Conditional Function Logic

```dexfile
FUNC configure_db --db=mysql
    IF RUN [ "$db" = "mysql" ]
        RUN apt-get install -y mysql-client
    ELSE IF RUN [ "$db" = "postgres" ]
        RUN apt-get install -y postgresql-client
    ELSE
        RUN echo "Unsupported database"
    ENDIF
ENDFUNC

FUNC CALL configure_db --db=postgres
```

### Nested Function Calls

```dexfile
FUNC setup_app
    FUNC CALL setup_python --version=3.9
    RUN pip install -r requirements.txt
ENDFUNC

FUNC CALL setup_app
```

---

## Troubleshooting

* **Function not found**: Ensure the function is defined before the call.
* **Argument mismatch**: Verify argument names and casing; Dexfile arguments are case-sensitive.
* **Nested calls fail**: Make sure nested functions are defined in scope and imported if needed.
* **Side effects unexpected**: Review function scope; use environment variables carefully.

---

## Related Instructions

* [[IF / ELSE IF / ELSE / ENDIF](https://chatgpt.com/c/if.md)](if.md)
* [[FOR / ENDFOR](https://chatgpt.com/c/for.md)](for.md)
* [[PROC](https://chatgpt.com/c/proc.md)](proc.md)
* [[IMPORT](https://chatgpt.com/c/import.md)](import.md)