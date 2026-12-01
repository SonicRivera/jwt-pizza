# Curiosity Report: Docker Health Checks and Automated Container Recovery

## 1. Topic and motivation

I use Docker to run services in my homelab, and I wanted to explore what happens when a container is still running but the application inside it stops working correctly. A container appearing in `docker ps` does not necessarily mean that users can access its service. This is especially important for services that are expected to run without constant supervision.

My main question was whether Docker health checks and restart policies could work together to recover an application automatically, or whether an additional monitoring mechanism was necessary. This relates to QA through controlled failure testing and to DevOps through monitoring, availability, and automated recovery. Rather than focusing on how to deploy a container, I focused on how to detect and recover from failures after deployment.

## 2. Research

The technical references for this investigation were Docker's documentation on [HEALTHCHECK][1], [restart policies][2], and [container inspection][3], along with Kubernetes documentation on [container probes][4]. These explain several distinct mechanisms:

- A Docker health check executes a command inside a container periodically. Exit code 0 indicates success and exit code 1 indicates failure. Consecutive failures can change the container's health status to `unhealthy`.
- The health status is separate from whether the container's main process is running.
- The `unless-stopped` restart policy can restart a container when its main process exits, but an unhealthy status alone does not trigger that policy.
- Docker inspection exposes health check results, restart counts, and process start timestamps, which can be used to investigate failures.

Based on these mechanisms, I designed an experiment that would distinguish an application-level failure from a process-level failure. I used a Python HTTP server that could intentionally return HTTP 503 while remaining alive, or deliberately exit when instructed. I also tested a small external watchdog that polls Docker's health status and restarts the container when necessary.

## 3. Current state of the art

Standalone Docker provides health checks and restart policies, but they serve different purposes. A health check supplies information about application health; a restart policy manages container exits. Docker Compose can also use health checks to coordinate dependency startup, such as waiting for a database to become healthy before starting an application. This is not the same as continuously recovering unhealthy containers ([Compose service reference][5]).

Container orchestration platforms such as Kubernetes provide more integrated recovery mechanisms. Kubernetes distinguishes startup, readiness, and liveness probes. A startup probe allows an application time to initialize, a readiness probe determines whether it should receive traffic, and a liveness probe can trigger a container restart when repeated checks fail. This separation helps avoid treating every temporary dependency failure as a reason to restart an application.

For a small single-host Docker deployment, an external watchdog is a simpler alternative, although it lacks the redundancy and traffic management of an orchestrator. Production recovery systems should also include alerting, restart limits, and backoff to avoid repeated restarts when a failure cannot be fixed by restarting.

## 4. Experiments and reproduction instructions

### Environment

The experiment was performed on November 30, 2026, using:

- CachyOS, Linux kernel `7.3.5-2-cachyos`
- Docker `29.10.0`, build `fdd4b8e5da`
- Python 3.13 Alpine container image
- Bash and curl on the host
- Local HTTP port 18080 mapped to container port 8080

The image used in the experiment had digest `sha256:9ef1a599f863231c3d91e941389bfdc4a2d6070557243d54df1a4e57015b960e`. The reproduction uses the same image tag, which may resolve to a newer image in the future.

### Reproduction

On a Linux machine with Docker running, Bash, and curl installed, create a separate directory:

```bash
mkdir -p ~/docker-health-lab
cd ~/docker-health-lab
nano experiment.sh
```

Save the following script as `experiment.sh`. It creates the Python application and Dockerfile, builds the image, runs all three experiments, and removes the test container upon successful completion. Make sure port 18080 and the container name are not already in use.

```bash
#!/usr/bin/env bash
set -euo pipefail

CONTAINER="cs329-health-lab"
PORT=18080

status() {
    date -Iseconds
    docker inspect --format \
        'Running={{.State.Running}} Health={{.State.Health.Status}} Restarts={{.RestartCount}} Started={{.State.StartedAt}}' \
        "$CONTAINER"
    curl -s --max-time 3 -o /dev/null \
        -w 'HTTP Status: %{http_code}\n' "http://localhost:$PORT" || true
}

wait_healthy() {
    for ((i=0; i<30; i++)); do
        if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CONTAINER")" = "healthy" ]; then
            return 0
        fi
        sleep 2
    done
    echo "Timed out waiting for healthy container"
    return 1
}

echo "=== Environment ==="
date
uname -sr
docker --version

cat > server.py <<'PYTHON'
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path

failure = Path("/tmp/failure")
failure.unlink(missing_ok=True)

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        failed = failure.exists()
        self.send_response(503 if failed else 200)
        self.end_headers()
        self.wfile.write(
            b"Service unavailable" if failed else b"Healthy"
        )

crash = Path("/tmp/crash")
crash.unlink(missing_ok=True)

server = HTTPServer(("0.0.0.0", 8080), Handler)
server.timeout = 1

while True:
    if crash.exists():
        raise SystemExit(1)
    server.handle_request()
PYTHON

cat > Dockerfile <<'DOCKER'
FROM python:3.13-alpine
WORKDIR /app
COPY server.py .
EXPOSE 8080
HEALTHCHECK --interval=5s --timeout=3s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080', timeout=2)" || exit 1
CMD ["python", "server.py"]
DOCKER

docker build -t cs329-health-lab .
docker run -d --name "$CONTAINER" --restart unless-stopped \
    -p "127.0.0.1:$PORT:8080" cs329-health-lab

echo "=== Experiment 1: Healthy baseline ==="
wait_healthy
sleep 10
status

echo "=== Injecting application failure ==="
docker exec "$CONTAINER" touch /tmp/failure
sleep 20
status

echo "=== Health check logs ==="
docker inspect --format '{{json .State.Health}}' "$CONTAINER"

echo "=== Experiment 2: Native restart policy ==="
echo "Waiting 30 additional seconds..."
sleep 30
status

echo "=== Simulating application process crash ==="
docker exec "$CONTAINER" touch /tmp/crash
sleep 10
wait_healthy
status

echo "=== Experiment 3: Automated recovery ==="
docker exec "$CONTAINER" touch /tmp/failure
START=$(date +%s)
RECOVERED=0

for ((i=0; i<30; i++)); do
    HEALTH=$(docker inspect -f '{{.State.Health.Status}}' "$CONTAINER")
    echo "$(date -Iseconds) Health: $HEALTH"
    if [ "$HEALTH" = "unhealthy" ]; then
        echo "Watchdog detected failure. Restarting..."
        docker restart "$CONTAINER"
        wait_healthy
        END=$(date +%s)
        echo "Recovery time: $((END - START)) seconds"
        RECOVERED=1
        break
    fi
    sleep 2
done

if [ "$RECOVERED" -ne 1 ]; then
    echo "Automated recovery failed"
    exit 1
fi

status
echo "=== Experiment complete ==="
docker rm -f "$CONTAINER"
```

Run the script and capture the output:

```bash
chmod +x experiment.sh
sudo bash experiment.sh 2>&1 | tee results.txt
```

If Docker is accessible without sudo, omit it. If a previous failed run left the lab container behind, remove only that test container before repeating the experiment:

```bash
sudo docker rm -f cs329-health-lab
```

### Experiment 1: Detecting application failures

**Hypothesis:** Docker can identify a failed HTTP service even when its main process remains running.

The health check runs every five seconds, has a three-second timeout, and requires three consecutive failures before marking the container unhealthy. The Python application returns HTTP 200 normally and HTTP 503 when `/tmp/failure` exists. After establishing a healthy baseline, I created the failure marker and waited 20 seconds before inspecting the container.

Observed output (local time, MST):

```text
18:50:32 Running=true Health=healthy Restarts=0
HTTP Status: 200
18:50:52 Running=true Health=unhealthy Restarts=0
HTTP Status: 503
```

The health check log showed four consecutive failed checks with exit code 1 and HTTP 503 errors. The third failed check finished at approximately 18:50:46.8. The container's start timestamp remained unchanged. This supported the hypothesis: the process was alive, but the service was not functioning correctly.

### Experiment 2: Native restart policies

**Hypothesis:** Docker's `unless-stopped` policy will recover a process crash but will not automatically recover a container solely because its health check fails.

I waited an additional 30 seconds without intervening. The application was still unhealthy approximately 50 seconds after the original failure injection. I then created `/tmp/crash`, causing the Python application to exit with status code 1. The server clears both marker files when it starts, making the simulated failure recoverable by a restart.

```text
18:51:22 Running=true Health=unhealthy Restarts=0
HTTP Status: 503
18:51:32 Running=true Health=healthy Restarts=1
HTTP Status: 200
```

The start timestamp changed from `2026-12-01T01:50:16.135569073Z` to `2026-12-01T01:51:23.713965312Z`. These UTC timestamps and the local timestamps describe the same run. The restart count increased to one and the HTTP service recovered. The results supported both parts of the hypothesis.

An earlier attempt to simulate a crash using `kill -KILL 1` from inside the container did not produce a healthy recovery before the script timed out. PID 1 has special signal-handling behavior on Linux, which may explain this result, although I did not independently establish the cause. I revised the experiment to have the application exit deliberately, which made the crash simulation successful. I also encountered a Docker socket permission error on the first attempt and resolved it by running the script with sudo.

### Experiment 3: External watchdog recovery

**Hypothesis:** A watchdog that checks Docker health status and explicitly restarts unhealthy containers can recover an application failure without waiting for the main process to crash.

I injected the HTTP failure again and started a watchdog loop that inspected health status every two seconds. Once the status became unhealthy, the watchdog ran `docker restart` and waited for the health check to pass.

```text
18:51:32 Health: healthy
18:51:34 Health: healthy
18:51:36 Health: healthy
18:51:38 Health: healthy
18:51:40 Health: healthy
18:51:42 Health: healthy
18:51:44 Health: unhealthy
Watchdog detected failure. Restarting...
Recovery time: 29 seconds
18:52:01 Running=true Health=healthy Restarts=0
HTTP Status: 200
```

The watchdog observed the unhealthy state approximately 12 seconds after failure injection. Restarting and verifying health took approximately 17 more seconds, for a measured total of 29 seconds. This includes the time required to confirm health and is not an exact measurement of HTTP downtime. The new container start timestamp was `2026-12-01T01:51:54.917706151Z`. The restart count returned to zero after the explicit restart in this run, so the changed timestamp and successful HTTP response were important evidence of recovery.

### Results summary

| Test | Running | Health | HTTP status | Restart count |
| --- | --- | --- | --- | --- |
| Healthy baseline | true | healthy | 200 | 0 |
| Application failure | true | unhealthy | 503 | 0 |
| After additional 30 seconds | true | unhealthy | 503 | 0 |
| After process crash | true | healthy | 200 | 1 |
| After watchdog recovery | true | healthy | 200 | 0 |

The results demonstrate the difference between detecting a failure and recovering from it. However, this was a single successful run on one host with a deliberately recoverable failure. The watchdog is a one-shot demonstration, not a production monitoring service. A persistent configuration error, failed database, or host outage might not be resolved by restarting the container. Recovery times would also vary with the application and health check configuration.

## 5. What I learned

The biggest takeaway from this experiment is that a running container is not necessarily a working application. Before this experiment, it would have been easy to assume that enabling a restart policy was enough to keep a service available. The results showed that Docker can recognize an unhealthy application without taking action to recover it.

I also learned that health check settings affect how quickly a failure is detected. Shorter intervals can reduce detection time, but aggressive checks can cause unnecessary restarts if an application is temporarily slow. The restart counter also does not tell the entire story, as demonstrated when the explicit restart reset it to zero in my test.

This experiment is applicable to my homelab because I run multiple Docker services that I would like to remain available without manually checking them all the time. I could apply this approach by adding meaningful application health checks, monitoring failures, and using carefully limited automated recovery where appropriate. For JWT Pizza, a similar check could verify that the service responds correctly rather than simply checking whether the container is running. I would avoid automatically restarting services for every dependency failure and would add alerts and restart limits before using a watchdog in production.

A useful next experiment would compare several health check intervals over repeated trials and measure both recovery time and unnecessary restart frequency. This would help determine a reasonable balance between fast recovery and stability.

## References

1. Docker. [Dockerfile reference: HEALTHCHECK][1].
2. Docker. [Start containers automatically][2].
3. Docker. [docker inspect][3].
4. Kubernetes. [Liveness, Readiness, and Startup Probes][4].
5. Docker. [Compose file reference: Services][5].

[1]: https://docs.docker.com/reference/dockerfile/#healthcheck
[2]: https://docs.docker.com/engine/containers/start-containers-automatically/
[3]: https://docs.docker.com/reference/cli/docker/inspect/
[4]: https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/
[5]: https://docs.docker.com/reference/compose-file/services/
