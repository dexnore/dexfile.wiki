<html><head></head><body><h1>Dexfile Instruction: IF / ELSE IF / ELSE / ENDIF</h1>
<blockquote>
<p>See <a href="https://chatgpt.com/c/dexfile-reference.md">Dexfile Reference</a> for the full index.</p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>The <code inline="">IF</code> instruction in Dexfile provides conditional execution of build steps based on command results, environment variables, or ephemeral container outputs. It allows fine-grained control over complex workflows, enabling platform-specific, language-specific, or environment-dependent builds.</p>
<p>Dexfile supports multiple branching with <code inline="">ELSE IF</code> and <code inline="">ELSE</code>, and each block is terminated with <code inline="">ENDIF</code>.</p>
<hr>
<h2>Syntax</h2>
<pre><code class="language-dexfile">IF [RUN | EXEC | PROC] &lt;condition-command&gt; [--timeout=&lt;duration&gt;]
    &lt;instructions&gt;...
[ELSE IF ...]
    &lt;instructions&gt;...
[ELSE]
    &lt;instructions&gt;...
ENDIF
</code></pre>
<ul>
<li>
<p><code inline="">[RUN | EXEC | PROC]</code>: Choose execution context.</p>
</li>
<li>
<p><code inline="">&lt;condition-command&gt;</code>: Command evaluated for success (exit code 0) or failure.</p>
</li>
<li>
<p><code inline="">--timeout</code>: Optional; maximum duration before aborting the block.</p>
</li>
</ul>
<hr>
<h2>Execution Contexts</h2>

Context | Description
-- | --
RUN | Executes in the current build stage.
EXEC | Executes in ephemeral BuildKit container; outputs must be BuildKit protobuf state.
PROC | Executes inside CTR block; inherits ephemeral container environment.


<p><strong>Operator Tip:</strong> Choose <code inline="">RUN</code> for standard stages, <code inline="">EXEC</code> for BuildKit state orchestration, and <code inline="">PROC</code> when working inside CTR containers.</p>
<hr>
<h2>Flags and Arguments</h2>
<h3><code inline="">--timeout=&lt;duration&gt;</code></h3>
<ul>
<li>
<p>Type: Duration string (e.g., <code inline="">10s</code>, <code inline="">5m</code>, <code inline="">2h</code>).</p>
</li>
<li>
<p>Default: 10 minutes.</p>
</li>
<li>
<p>Purpose: Ensure long-running or hanging commands are terminated.</p>
</li>
<li>
<p>Best Practice: Set conservative timeouts for network-dependent commands.</p>
</li>
<li>
<p>Troubleshooting: If timeout triggers unexpectedly, verify command behavior and network reliability.</p>
</li>
</ul>
<h3>Condition Command</h3>
<ul>
<li>
<p>Must exit with code <code inline="">0</code> for <code inline="">IF</code> branch to execute.</p>
</li>
<li>
<p>Non-zero exit triggers next <code inline="">ELSE IF</code> or <code inline="">ELSE</code> block.</p>
</li>
<li>
<p>Complex conditions can use shell constructs: <code inline="">&amp;&amp;</code>, <code inline="">||</code>, <code inline="">test</code>, <code inline="">[ ]</code>, <code inline="">[[ ]]</code>.</p>
</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-dexfile">IF RUN test -f requirements.txt
    RUN pip install -r requirements.txt
ELSE
    RUN apt-get update &amp;&amp; apt-get install -y curl
ENDIF
</code></pre>
<hr>
<h2>Branching Rules</h2>
<ul>
<li>
<p>Multiple <code inline="">ELSE IF</code> blocks allowed.</p>
</li>
<li>
<p>Only one <code inline="">IF</code>/<code inline="">ELSE IF</code>/<code inline="">ELSE</code> branch executes.</p>
</li>
<li>
<p>Nested <code inline="">IF</code> statements are supported.</p>
</li>
<li>
<p>Misaligned <code inline="">ENDIF</code> causes build failure.</p>
</li>
</ul>
<p><strong>Example with multiple branches:</strong></p>
<pre><code class="language-dexfile">IF RUN [ "$(uname -s)" = "Linux" ]
    RUN apt-get update
ELSE IF RUN [ "$(uname -s)" = "Darwin" ]
    RUN brew update
ELSE
    RUN echo "Unsupported OS"
ENDIF
</code></pre>
<hr>
<h2>Use Cases</h2>
<ol>
<li>
<p><strong>Platform Detection</strong>: Install OS-specific dependencies.</p>
</li>
<li>
<p><strong>Language Detection</strong>: Conditionally install language runtimes.</p>
</li>
<li>
<p><strong>Feature Flags</strong>: Enable experimental build steps.</p>
</li>
<li>
<p><strong>Conditional Imports</strong>: Decide whether to import certain stages based on environment.</p>
</li>
</ol>
<hr>
<h2>Nested IF Example</h2>
<pre><code class="language-dexfile">IF RUN [ -f config.yml ]
    IMPORT local:./config AS cfg
    IF RUN [ "$(cat config.yml | grep use_special)" ]
        RUN echo "Special mode enabled"
    ELSE
        RUN echo "Standard mode"
    ENDIF
ELSE
    RUN echo "No config found"
ENDIF
</code></pre>
<hr>
<h2>Best Practices</h2>
<ul>
<li>
<p>Keep condition commands simple and predictable.</p>
</li>
<li>
<p>Use environment variables or predefined files for reliable branching.</p>
</li>
<li>
<p>Prefer <code inline="">EXEC</code> for ephemeral testing or cross-stage checks.</p>
</li>
<li>
<p>Avoid long-running commands inside <code inline="">IF</code> without <code inline="">--timeout</code>.</p>
</li>
<li>
<p>Document all possible branches for maintainability.</p>
</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<ul>
<li>
<p><code inline="">ENDIF</code> missing: Build fails with parsing error.</p>
</li>
<li>
<p>Incorrect context (<code inline="">RUN</code> vs <code inline="">EXEC</code> vs <code inline="">PROC</code>): Command may not see expected files or environment.</p>
</li>
<li>
<p>Timeout: Command exceeded <code inline="">--timeout</code>; increase or optimize command.</p>
</li>
<li>
<p>Nested IF errors: Ensure each <code inline="">IF</code> has a matching <code inline="">ENDIF</code>.</p>
</li>
</ul>
<hr>
<h2>See Also</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/for.md">FOR / ENDFOR</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/func.md">FUNC / FUNC CALL</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/import.md">IMPORT</a></p>
</li>
<li>
<p>[CTR / PROC / EXEC](ctr.md, proc.md, exec.md)</p>
</li>
</ul></body></html># Dexfile Instruction: IF / ELSE IF / ELSE / ENDIF

> See [[Dexfile Reference](https://chatgpt.com/c/dexfile-reference.md)](dexfile-reference.md) for the full index.

---

## Overview

The `IF` instruction in Dexfile provides conditional execution of build steps based on command results, environment variables, or ephemeral container outputs. It allows fine-grained control over complex workflows, enabling platform-specific, language-specific, or environment-dependent builds.

Dexfile supports multiple branching with `ELSE IF` and `ELSE`, and each block is terminated with `ENDIF`.

---

## Syntax

```dexfile
IF [RUN | EXEC | PROC] <condition-command> [--timeout=<duration>]
    <instructions>...
[ELSE IF ...]
    <instructions>...
[ELSE]
    <instructions>...
ENDIF
```

* `[RUN | EXEC | PROC]`: Choose execution context.
* `<condition-command>`: Command evaluated for success (exit code 0) or failure.
* `--timeout`: Optional; maximum duration before aborting the block.

---

## Execution Contexts

| Context | Description                                                                        |
| ------- | ---------------------------------------------------------------------------------- |
| RUN     | Executes in the current build stage.                                               |
| EXEC    | Executes in ephemeral BuildKit container; outputs must be BuildKit protobuf state. |
| PROC    | Executes inside CTR block; inherits ephemeral container environment.               |

**Operator Tip:** Choose `RUN` for standard stages, `EXEC` for BuildKit state orchestration, and `PROC` when working inside CTR containers.

---

## Flags and Arguments

### `--timeout=<duration>`

* Type: Duration string (e.g., `10s`, `5m`, `2h`).
* Default: 10 minutes.
* Purpose: Ensure long-running or hanging commands are terminated.
* Best Practice: Set conservative timeouts for network-dependent commands.
* Troubleshooting: If timeout triggers unexpectedly, verify command behavior and network reliability.

### Condition Command

* Must exit with code `0` for `IF` branch to execute.
* Non-zero exit triggers next `ELSE IF` or `ELSE` block.
* Complex conditions can use shell constructs: `&&`, `||`, `test`, `[ ]`, `[[ ]]`.

**Example:**

```dexfile
IF RUN test -f requirements.txt
    RUN pip install -r requirements.txt
ELSE
    RUN apt-get update && apt-get install -y curl
ENDIF
```

---

## Branching Rules

* Multiple `ELSE IF` blocks allowed.
* Only one `IF`/`ELSE IF`/`ELSE` branch executes.
* Nested `IF` statements are supported.
* Misaligned `ENDIF` causes build failure.

**Example with multiple branches:**

```dexfile
IF RUN [ "$(uname -s)" = "Linux" ]
    RUN apt-get update
ELSE IF RUN [ "$(uname -s)" = "Darwin" ]
    RUN brew update
ELSE
    RUN echo "Unsupported OS"
ENDIF
```

---

## Use Cases

1. **Platform Detection**: Install OS-specific dependencies.
2. **Language Detection**: Conditionally install language runtimes.
3. **Feature Flags**: Enable experimental build steps.
4. **Conditional Imports**: Decide whether to import certain stages based on environment.

---

## Nested IF Example

```dexfile
IF RUN [ -f config.yml ]
    IMPORT local:./config AS cfg
    IF RUN [ "$(cat config.yml | grep use_special)" ]
        RUN echo "Special mode enabled"
    ELSE
        RUN echo "Standard mode"
    ENDIF
ELSE
    RUN echo "No config found"
ENDIF
```

---

## Best Practices

* Keep condition commands simple and predictable.
* Use environment variables or predefined files for reliable branching.
* Prefer `EXEC` for ephemeral testing or cross-stage checks.
* Avoid long-running commands inside `IF` without `--timeout`.
* Document all possible branches for maintainability.

---

## Troubleshooting

* `ENDIF` missing: Build fails with parsing error.
* Incorrect context (`RUN` vs `EXEC` vs `PROC`): Command may not see expected files or environment.
* Timeout: Command exceeded `--timeout`; increase or optimize command.
* Nested IF errors: Ensure each `IF` has a matching `ENDIF`.

---

## See Also

* [[FOR / ENDFOR](https://chatgpt.com/c/for.md)](for.md)
* [[FUNC / FUNC CALL](https://chatgpt.com/c/func.md)](func.md)
* [[IMPORT](https://chatgpt.com/c/import.md)](import.md)
* \[CTR / PROC / EXEC]\(ctr.md, proc.md, exec.md)