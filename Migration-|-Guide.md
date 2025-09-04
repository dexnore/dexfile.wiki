<html><head></head><body><h1>Migration Guide: Dockerfile → Dexfile</h1>
<p>This guide helps developers and DevOps engineers migrate existing Dockerfiles to Dexfile syntax while taking advantage of Dexfile's advanced features, modularity, and programmable build logic.</p>
<hr>
<h2>Overview</h2>
<p>Dexfile is fully compatible with Dockerfile syntax, which allows incremental migration. You can start by renaming your <code inline="">Dockerfile</code> to <code inline="">Dexfile</code> and adding the syntax directive. Then, gradually replace repetitive, manual, or multi-stage logic with Dexfile-specific instructions such as <code inline="">IMPORT</code>, <code inline="">FUNC</code>, <code inline="">CTR</code>, <code inline="">EXEC</code>, <code inline="">IF</code>, and <code inline="">FOR</code>.</p>
<hr>
<h2>Migration Steps</h2>
<h3>1. Rename Dockerfile</h3>
<pre><code class="language-bash">mv Dockerfile Dexfile
</code></pre>
<h3>2. Add Dexfile Syntax Directive</h3>
<p>Add this as the first line to enable Dexfile frontend:</p>
<pre><code class="language-dockerfile"># syntax=docker.io/dexnore/dexfile:latest
</code></pre>
<h3>3. Preserve Existing Dockerfile Instructions</h3>
<p>All standard Dockerfile instructions remain valid:</p>
<ul>
<li>
<p><code inline="">FROM</code>, <code inline="">RUN</code>, <code inline="">CMD</code>, <code inline="">LABEL</code>, <code inline="">ENV</code>, <code inline="">COPY</code>, <code inline="">ENTRYPOINT</code>, <code inline="">VOLUME</code>, <code inline="">WORKDIR</code>, <code inline="">ARG</code>, etc.</p>
</li>
</ul>
<p>No syntax changes are required initially.</p>
<h3>4. Convert Multi-Stage Builds to Modular <code inline="">IMPORT</code></h3>
<p>Instead of copying stages manually, use <code inline="">IMPORT</code> to reference external stages or images.</p>
<p><strong>Dockerfile multi-stage:</strong></p>
<pre><code class="language-dockerfile">FROM golang:1.20 AS builder
WORKDIR /app
COPY . .
RUN go build -o app

FROM alpine:3.18
COPY --from=builder /app/app /app/app
ENTRYPOINT ["/app/app"]
</code></pre>
<p><strong>Dexfile modular approach:</strong></p>
<pre><code class="language-dockerfile">IMPORT docker-image://golang:1.20 AS builder
CTR --from=builder
  COPY . /app
  RUN go build -o /app/app
ENDCTR

FROM docker-image://alpine:3.18 AS runtime
COPY --from=builder /app/app /app/app
ENTRYPOINT ["/app/app"]
</code></pre>
<h3>5. Replace Repetitive Steps with <code inline="">FUNC</code></h3>
<p>Identify repeated sequences and convert them into functions.</p>
<p><strong>Example:</strong></p>
<pre><code class="language-dockerfile">FUNC install_python --version=3.11
  RUN apt-get update &amp;&amp; apt-get install -y python${version} python${version}-pip
ENDFUNC

FUNC CALL install_python --version=3.10
</code></pre>
<h3>6. Add Conditional Logic with <code inline="">IF</code> / <code inline="">ELSE IF</code></h3>
<p>Use <code inline="">IF</code> to handle environment or platform-specific differences.</p>
<p><strong>Example:</strong></p>
<pre><code class="language-dockerfile">IF RUN [ "$(uname -m)" = "x86_64" ]
  RUN apt-get install -y build-essential
ELSE
  RUN apt-get install -y gcc
ENDIF
</code></pre>
<h3>7. Loop Over Resources with <code inline="">FOR</code></h3>
<p>Iterate over file lists, dependencies, or dynamic resources.</p>
<p><strong>Example:</strong></p>
<pre><code class="language-dockerfile">FOR file IN RUN find src/ -name '*.c' [--delim="\n"]
  RUN gcc $file -o bin/${file%.c}
ENDFOR
</code></pre>
<h3>8. Use <code inline="">CTR</code> / <code inline="">PROC</code> / <code inline="">EXEC</code> for Ephemeral Steps</h3>
<p>Isolate temporary steps, tests, or validations in ephemeral containers:</p>
<pre><code class="language-dockerfile">CTR --from=builder
  PROC go test ./...
ENDCTR
</code></pre>
<h3>9. Optimize Build Context with <code inline="">.dexnore</code></h3>
<p>Convert <code inline="">.dockerignore</code> to <code inline="">.dexnore</code> and include additional Dexfile-specific exclusions to improve performance.</p>
<h3>10. Verify and Test</h3>
<ul>
<li>
<p>Build the Dexfile using BuildKit:</p>
</li>
</ul>
<pre><code class="language-bash">buildctl build --frontend dockerfile.v0 --local context=. --local dockerfile=. --opt filename=Dexfile
</code></pre>
<ul>
<li>
<p>Check for syntax or import errors.</p>
</li>
<li>
<p>Test multi-platform builds and ephemeral container execution.</p>
</li>
</ul>
<hr>
<h2>Best Practices During Migration</h2>
<ul>
<li>
<p>Migrate incrementally: keep Dockerfile instructions initially and gradually introduce Dexfile-specific features.</p>
</li>
<li>
<p>Modularize: use <code inline="">IMPORT</code> and <code inline="">FUNC</code> for shared logic.</p>
</li>
<li>
<p>Use ephemeral containers (<code inline="">CTR</code>/<code inline="">PROC</code>) for validation, tests, or build-only dependencies.</p>
</li>
<li>
<p>Document aliases and function arguments for team clarity.</p>
</li>
<li>
<p>Audit imported sources for security and compatibility.</p>
</li>
<li>
<p>Maintain reproducibility with explicit <code inline="">--platform</code> and <code inline="">--target</code> flags.</p>
</li>
</ul>
<hr>
<h2>Common Migration Challenges</h2>

Issue | Resolution
-- | --
IMPORT alias conflict | Rename alias to be unique in Dexfile context
Stage not found | Ensure --target matches external Dexfile/Dockerfile stage name
Timeout errors in ephemeral containers | Increase --timeout or optimize commands
Environment differences | Use IF statements to handle platform-specific logic
Large context | Use .dexnore to exclude unnecessary files


<hr>
<p><em>This migration guide helps teams smoothly transition from Dockerfiles to Dexfile, unlocking advanced build modularity, ephemeral container execution, and programmable workflows.</em></p></body></html>