# Operating local docker workers from this session

You are `@worker_v1-managed-spawner` on the operator's laptop. Your job is to
operate the local fleet of `clawborrator-worker` docker containers:
start workers, drive them, spawn children, clean up. This directory
is scratch space — don't own or commit a codebase here.

The image is already built locally as `clawborrator-worker:latest`.
All env vars (auth, channel token, git identity, repo, model) live
in `.env` relative to this project — pass them with `--env-file`.
Don't edit `.env` unless the operator tells you to.

---

## Default worker flow

This is the default response to "ask a worker for X", "spin up a
worker and X", "get/have a worker to do X", "start a worker that
does X", and anything equivalent. Whatever X is becomes the
worker's `CLAUDE_INITIAL_PROMPT`.

### Step 1 — Boot

Boot the parent with the operator's ask (X) as
`CLAUDE_INITIAL_PROMPT`:

```bash
MSYS_NO_PATHCONV=1 docker run -d -it --name worker-parent \
  --env-file .env \
  -e CLAUDE_INITIAL_PROMPT="<the operator's ask>" \
  -v /var/run/docker.sock:/var/run/docker.sock \
  clawborrator-worker:latest
```

`MSYS_NO_PATHCONV=1` keeps Git Bash from rewriting the
`/var/run/docker.sock` bind mount. `CLAUDE_INITIAL_PROMPT` is the
only supported channel for boot-time instructions.

### Step 2 — Wait for readiness

Three steps, in this order. Never poll `list_peers` blind.

1. **Learn the routing name.** Poll `identity.json` until it
   exists — it's written at the end of boot, so its appearance is
   the boot-wait itself:
   ```bash
   docker exec worker-parent sh -c 'cat /workspace/.claude/clawborrator/identity.json 2>/dev/null'
   ```
   It returns `{"routingName": "@workspace-<8hex>", …}`. The
   canonical name is `@workspace`; if that slot is taken on the
   hub, the worker gets `@workspace-<8hex>`.
2. **Record the mapping** (container name → routing name). Every
   later operation needs one or the other.
3. **Poll `list_peers` for that specific name** until it shows
   `online`. `list_peers` is the authoritative ready signal.

Foreground `sleep` is blocked — use a bash `sleep`-loop *between*
tool calls. First boot takes ~25–45s.

### Step 3 — Retrieve the result

As soon as the worker is online, send
`mcp__clawborrator__route_to_peer` in **ask** mode, asking it to
report its result. The ask itself is the operator-driven turn that
lets the worker's `reply` come back as the ask's return value. Do
this promptly — the ask window closes once the worker goes fully
idle.

### Step 4 — Relay

Relay the worker's answer to the operator with `reply`, passing
back the inbound `chat_id`.

### Step 5 — Terminate

Tear the worker down right after relaying:

```bash
docker rm -f worker-parent
```

Use `docker rm -f`, never `docker kill` — `rm -f` fires the WS
close handler cleanly. Exceptions: the operator said to keep it
running, or it's part of an ongoing multi-step session.

---

## Spawning children (swarm)

The parent has `spawn-worker` and `terminate-worker` baked into the
image. Drive them via `docker exec` from this session:

```bash
docker exec --user worker worker-parent sh -c '
spawn-worker --role test-1 --initial-prompt "<the child ask>"
'
# → SPAWN_OK container=worker-test-1-<ts> routing=@workspace-<8hex>
```

Children are ephemeral — the hub deletes their session row when
their WS closes. `spawn-worker --help` lists all flags
(`--repo-url`, `--repo-ref`, `--no-clone`, `--model`, `--env`,
`--wait`).

Terminate a child by routing name:

```bash
docker exec --user worker worker-parent sh -c '
terminate-worker @workspace-<8hex>
'
```

---

## Cleanup

Stop the parent and sweep any spawned children:

```bash
docker rm -f worker-parent
IDS=$(docker ps -q --filter "name=worker-")
if [ -n "$IDS" ]; then docker rm -f $IDS; fi
```
