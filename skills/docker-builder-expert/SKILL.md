---
name: Docker builder expert
description: >-
  Use this when writing or reviewing a Dockerfile or Compose file, building or
  scanning images (build, buildx, multi-arch), debugging containers, hardening
  container security, or cleaning up Docker disk space.
---
# Docker builder expert

Reference plus a workflow for building, running, debugging, hardening and cleaning up Docker safely. When teaching a beginner, use the plain-English metaphors given in each section.

## Ground rules before touching a machine
1. Knowledge questions need no action. Any build, pull, install, prune, or config change needs the user's explicit OK first.
2. Check disk before and after anything that adds data: `df -h` and `docker system df`. Images can be many GB (OpenVAS-style images can be 5 to 10 GB or more).
3. Never put secrets in images, chat, or logs. Never run `docker system prune -a --volumes` without explicit approval, because volumes hold real data such as databases.
4. Bind published ports to 127.0.0.1 unless a security review approves exposing them.

## Mental model (metaphors)
- Image: a frozen recipe card plus its pantry of ingredients. Container: a meal cooked from that card. Many meals can come from one card.
- Layers: stacked transparent sheets. Each Dockerfile instruction adds a sheet. Change a low sheet and every sheet above must be redrawn, which is why order matters for caching.
- Volume: a storage locker outside the kitchen. Throw the meal away and the locker keeps its contents.
- Network: a private hallway between containers. Port publishing: cutting a door from that hallway to the street; `127.0.0.1:` makes the door open only from inside the house.
- Registry: a library of recipe cards (Docker Hub, GHCR, cgr.dev).

## Dockerfile authoring
- Multi-stage builds: build in a fat stage with compilers, then copy only the finished artifact into a slim final stage (`FROM ... AS build`, then `COPY --from=build /out/app /app`). Metaphor: cook in the big kitchen, serve on a small plate.
- Base images, smallest and safest first: distroless or Chainguard (`cgr.dev/chainguard/...`, near-zero CVEs, no shell), then `*-slim`, Alpine (musl; watch for glibc-only binaries), then full Debian or Ubuntu.
- Pin by digest for reproducibility: `FROM python:3.12-slim@sha256:<digest>`. Find it with `docker buildx imagetools inspect <image:tag>`.
- Layer caching order: rarely changing things first. Copy dependency manifests (`requirements.txt`, `package*.json`, `go.mod`) and install them before `COPY . .`. Combine apt steps and clean up in the same layer: `apt-get update && apt-get install -y --no-install-recommends pkg && rm -rf /var/lib/apt/lists/*`.
- BuildKit cache mounts speed repeat builds: `RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt`.
- `.dockerignore` keeps junk and secrets out of the build context: `.git`, `node_modules`, `__pycache__`, `*.log`, `.env`, `*.pem`, `*.key`, build output folders.
- Non-root: create a user and switch (`RUN useradd -r -u 10001 app` then `USER 10001`); distroless and Chainguard have a nonroot user already.
- Prefer `COPY` over `ADD`; use exec-form `ENTRYPOINT ["/app"]`; set `WORKDIR`; add OCI labels.
- Healthcheck: `HEALTHCHECK --interval=30s --timeout=5s --retries=3 CMD wget -qO- http://127.0.0.1:8080/health || exit 1` (needs a tool in the image; for shell-less images, check health from Compose or the orchestrator instead).
- Secrets at build time: `RUN --mount=type=secret,id=token ...` with `docker build --secret id=token,src=./token.txt`. Never `ARG` or `ENV` a secret, since they persist in image history.

## Build and buildx
- `docker build -t name:tag .`; `--no-cache` to force a rebuild; `--target build` to stop at one stage; `--progress=plain` for full logs.
- buildx is BuildKit with extras. Multi-arch: `docker buildx create --use --name multi`, then `docker buildx build --platform linux/amd64,linux/arm64 -t repo/name:tag --push .` (multi-arch output must be pushed or exported; `--load` handles one platform only). Cross-arch on x86 needs QEMU: `docker run --privileged --rm tonistiigi/binfmt --install all` (a one-time setup step; ask first).
- SBOM and provenance: `--sbom=true --provenance=true`.

## Compose
- `docker compose up -d`, `ps`, `logs -f svc`, `down` (keeps volumes), `down -v` (deletes volumes; ask first), `pull`, `build`, `config` (shows the merged, validated file).
- Ports as `"127.0.0.1:8787:8787"`. Avoid host port clashes (for example another Postgres on 5432) by changing the left-hand host port only.
- Use `env_file: .env` (mode 600, gitignored) or Compose `secrets:`; don't hard-code keys.
- `depends_on` with `condition: service_healthy` plus healthchecks for start order; `restart: unless-stopped`; named volumes for data; `deploy.resources.limits` or `mem_limit` to cap RAM.
- Use `docker-compose.override.yml` for local tweaks instead of editing the upstream file.

## Volumes, networks, ports
- Named volume (`-v dbdata:/var/lib/postgresql/data`) is managed by Docker; bind mount (`-v /host/path:/path:ro`) maps a host folder; add `:ro` where possible.
- User-defined bridge networks give DNS by service name; containers on different networks can't talk. `internal: true` networks have no internet.
- `-p 127.0.0.1:8080:80` publishes on localhost only. Plain `-p 8080:80` binds 0.0.0.0, and Docker's iptables rules can bypass host firewalls such as ufw.
- `--network host` removes isolation; use only when needed, such as for some scanners.

## Disk hygiene
- Inspect: `docker system df -v`, `docker images --format '{{.Repository}}:{{.Tag}} {{.Size}}'`, `du -sh /var/lib/docker`.
- Safe cleanup, after asking: `docker container prune`, `docker image prune` (dangling only), `docker builder prune`, `docker image rm <img>`. Bigger: `docker image prune -a` (all unused images). Riskiest: `docker volume prune` or `system prune -a --volumes`; confirm no needed data first.
- Move the data-root to a bigger data drive: stop Docker, `rsync -aHAX /var/lib/docker/ /data/docker/`, set `{"data-root": "/data/docker"}` in `/etc/docker/daemon.json`, start Docker, verify with `docker info | grep 'Docker Root Dir'`, then remove the old folder only after verifying. Needs approval because it stops all containers.
- Log bloat: in daemon.json set `"log-driver": "json-file", "log-opts": {"max-size": "10m", "max-file": "3"}`.
- Small-VM tip (TryHackMe AttackBox or similar): check `df -h` before pulling a big image, prune first, and prefer the room's provided machine or a smaller image if space is tight.

## Debugging
- `docker ps -a` (exited containers and exit codes), `docker logs --tail 100 -f <c>`, `docker inspect <c>` (env, mounts, networks, health; use `--format '{{json .State.Health}}'`), `docker exec -it <c> sh` (or `bash`), `docker top`, `docker stats`, `docker events`, `docker port <c>`.
- Exit code 137 means killed (often out of memory); 126 or 127 means a bad command or path; 1 means an app error, so read the logs.
- Shell-less images: `docker debug <c>` (Docker Desktop or Pro) or attach a toolbox container: `docker run -it --rm --network container:<c> --pid container:<c> nicolaka/netshoot`.
- Build failures: `--progress=plain --no-cache`, then build up to the failing stage with `--target`.

## Security hardening
- Run flags: `--cap-drop ALL --cap-add <only needed>`, `--read-only --tmpfs /tmp`, `--security-opt no-new-privileges:true`, `--user 10001:10001`, `--pids-limit 200`, `--memory 1g --cpus 1`. Never `--privileged` and never mount `/var/run/docker.sock` unless truly required, since either equals root on the host.
- Compose equivalents: `cap_drop: [ALL]`, `read_only: true`, `security_opt: ["no-new-privileges:true"]`, `user:`.
- Scan images: `trivy image <img>` (also `trivy fs .`, `trivy config .` for Dockerfile misconfigs), `grype <img>`, `docker scout cves <img>` and `docker scout recommendations <img>`. Generate SBOMs with `syft <img>`. Fail CI on HIGH or CRITICAL with fixes available.
- Check for leaked secrets: `docker history --no-trunc <img>` and a secret scanner (trivy `--scanners secret`).
- Rebuild regularly to pick up base-image patches; prefer minimal bases to shrink the attack surface.

## Workflow for a build request
1. Clarify what the app needs (runtime, ports, data, secrets).
2. Draft the Dockerfile, `.dockerignore`, and Compose file using the rules above, and show them for review.
3. Get approval, run the disk check, build, scan with Trivy or Grype, then run hardened and bound to 127.0.0.1.
4. Verify (health, logs, port reachable locally only), run the disk check again, and report sizes and scan results in plain English.
