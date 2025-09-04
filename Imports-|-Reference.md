<html><head></head><body><h1>Dexfile Instruction: IMPORT</h1>
<blockquote>
<p>See <a href="https://chatgpt.com/c/dexfile-reference.md">Dexfile Reference</a> for full index.</p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>The <code inline="">IMPORT</code> instruction enables modular builds by importing external stages, images, files, repositories, or contexts. It allows sharing build logic across teams, multi-source workflows, and advanced platform orchestration.</p>
<hr>
<h2>Syntax</h2>
<pre><code class="language-dexfile">IMPORT [--platform=&lt;platform&gt;] [--target=&lt;target&gt;] [--file=&lt;path&gt;] [--opt=&lt;key&gt;=&lt;value&gt;] &lt;source&gt; AS &lt;alias&gt;
</code></pre>
<ul>
<li>
<p><code inline="">&lt;source&gt;</code>: URI for resource (local, image, git, HTTP/S, etc.)</p>
</li>
<li>
<p><code inline="">AS &lt;alias&gt;</code>: Required. Unique identifier for reference.</p>
</li>
<li>
<p>Flags: See details below.</p>
</li>
</ul>
<hr>
<h2>Supported Sources</h2>

Type | Example Usage | Description
-- | -- | --
local:<path> | local:./shared-stage | Import from local folder or file
docker-image:// | docker-image://ubuntu:22.04 | Import from Docker/OCI image
oci-layout:// | oci-layout://images/app | Import from OCI image layout directory
inputs:<name> | inputs:buildctx | Named BuildKit input context
git:<url>[#ref:sub] | git:https://github.com/org/repo.git#main:docker | Git repo with branch/tag/subdir fragment
https://<url> | https://raw.githubusercontent.com/org/repo/Dexfile | Direct HTTP/S file or context import


<hr>
<h2>AS </h2>
<ul>
<li>
<p>Required and must be unique.</p>
</li>
<li>
<p>Used in <code inline="">FROM</code>, <code inline="">CTR</code>, <code inline="">COPY --from</code>, etc.</p>
</li>
<li>
<p>Conflicts cause build failure.</p>
</li>
<li>
<p>Best practice: descriptive names.</p>
</li>
</ul>
<hr>
<h2>Flags and Options</h2>
<h3>--platform</h3>
<ul>
<li>
<p>String (e.g., <code inline="">linux/amd64</code>)</p>
</li>
<li>
<p>Default: inherits build target platform</p>
</li>
<li>
<p>Use for cross-architecture builds</p>
</li>
<li>
<p>Example: <code inline="">--platform=linux/arm64</code></p>
</li>
</ul>
<h3>--target</h3>
<ul>
<li>
<p>Stage name in imported Dexfile/Dockerfile</p>
</li>
<li>
<p>Default: first stage</p>
</li>
<li>
<p>Example: <code inline="">--target=builder</code></p>
</li>
</ul>
<h3>--file</h3>
<ul>
<li>
<p>Path to build definition file</p>
</li>
<li>
<p>Default: Dexfile/Dockerfile</p>
</li>
<li>
<p>Example: <code inline="">--file=Dexfile</code></p>
</li>
</ul>
<h3>--opt</h3>
<ul>
<li>
<p>Key-value pair, repeatable</p>
</li>
<li>
<p>Pass custom options to frontend or context</p>
</li>
<li>
<p>Example: <code inline="">--opt=build-arg=VERSION=1.5.2</code></p>
</li>
</ul>
<hr>
<h2>Complete Example</h2>
<pre><code class="language-dexfile">IMPORT docker-image://ubuntu:22.04 AS baseimg
IMPORT git:https://github.com/example/project.git#main:docker --target=build --platform=linux/amd64 --opt=build-arg=VERSION=1.5.2 AS extbuilder
IMPORT local:./shared-stage AS localstage
</code></pre>
<hr>
<h2>Best Practices</h2>
<ul>
<li>
<p>Always validate source URIs.</p>
</li>
<li>
<p>Use descriptive aliases.</p>
</li>
<li>
<p>Explicitly set platform for reproducibility.</p>
</li>
<li>
<p>Pass secrets via BuildKit secure mechanisms.</p>
</li>
<li>
<p>Use <code inline="">--target</code> to reuse builder/test stages from remote sources.</p>
</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<ul>
<li>
<p>Build fails if alias conflicts.</p>
</li>
<li>
<p>Platform mismatch errors: verify source supports requested platform.</p>
</li>
<li>
<p>Target not found: check spelling/case.</p>
</li>
<li>
<p>File resolution errors: verify existence and path correctness.</p>
</li>
</ul></body></html># Dexfile Instruction: IMPORT

> See [[Dexfile Reference](https://chatgpt.com/c/dexfile-reference.md)](dexfile-reference.md) for full index.

---

## Overview

The `IMPORT` instruction enables modular builds by importing external stages, images, files, repositories, or contexts. It allows sharing build logic across teams, multi-source workflows, and advanced platform orchestration.

---

## Syntax

```dexfile
IMPORT [--platform=<platform>] [--target=<target>] [--file=<path>] [--opt=<key>=<value>] <source> AS <alias>
```

* `<source>`: URI for resource (local, image, git, HTTP/S, etc.)
* `AS <alias>`: Required. Unique identifier for reference.
* Flags: See details below.

---

## Supported Sources

| Type                  | Example Usage                                                                                            | Description                              |
| --------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `local:<path>`        | local:./shared-stage                                                                                     | Import from local folder or file         |
| `docker-image://`     | docker-image://ubuntu:22.04                                                                              | Import from Docker/OCI image             |
| `oci-layout://`       | oci-layout://images/app                                                                                  | Import from OCI image layout directory   |
| `inputs:<name>`       | inputs\:buildctx                                                                                         | Named BuildKit input context             |
| `git:<url>[#ref:sub]` | git:[https://github.com/org/repo.git#main\:docker](https://github.com/org/repo.git#main:docker)          | Git repo with branch/tag/subdir fragment |
| `https://<url>`       | [https://raw.githubusercontent.com/org/repo/Dexfile](https://raw.githubusercontent.com/org/repo/Dexfile) | Direct HTTP/S file or context import     |

---

## AS <alias>

* Required and must be unique.
* Used in `FROM`, `CTR`, `COPY --from`, etc.
* Conflicts cause build failure.
* Best practice: descriptive names.

---

## Flags and Options

### --platform

* String (e.g., `linux/amd64`)
* Default: inherits build target platform
* Use for cross-architecture builds
* Example: `--platform=linux/arm64`

### --target

* Stage name in imported Dexfile/Dockerfile
* Default: first stage
* Example: `--target=builder`

### --file

* Path to build definition file
* Default: Dexfile/Dockerfile
* Example: `--file=Dexfile`

### --opt

* Key-value pair, repeatable
* Pass custom options to frontend or context
* Example: `--opt=build-arg=VERSION=1.5.2`

---

## Complete Example

```dexfile
IMPORT docker-image://ubuntu:22.04 AS baseimg
IMPORT git:https://github.com/example/project.git#main:docker --target=build --platform=linux/amd64 --opt=build-arg=VERSION=1.5.2 AS extbuilder
IMPORT local:./shared-stage AS localstage
```

---

## Best Practices

* Always validate source URIs.
* Use descriptive aliases.
* Explicitly set platform for reproducibility.
* Pass secrets via BuildKit secure mechanisms.
* Use `--target` to reuse builder/test stages from remote sources.

---

## Troubleshooting

* Build fails if alias conflicts.
* Platform mismatch errors: verify source supports requested platform.
* Target not found: check spelling/case.
* File resolution errors: verify existence and path correctness.