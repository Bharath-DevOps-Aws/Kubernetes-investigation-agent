# Demo: investigating a CrashLoopBackOff pod

This walkthrough shows the full loop: create a real failure in a local Kubernetes cluster, give the
evidence to the agent, and review its analysis.

## 1. Environment

- Local cluster created with **kind** (Kubernetes in Docker) on Windows
- `kubectl` pointed at a throwaway practice cluster (check with `kubectl config current-context`)
- Investigation agent started from the project folder with the Antigravity CLI (`agy`)

## 2. Create the failure

A pod whose container prints an error and exits with a failure code, so Kubernetes keeps restarting it:

```bash
cat <<'YAML' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: crashing-app
  labels:
    app: crashing-app
spec:
  containers:
  - name: api
    image: busybox:1.36
    command: ["sh", "-c", "echo 'INFO starting orders-api'; echo 'ERROR could not connect to database orders-db:5432: connection refused'; echo 'FATAL exiting with status 1'; exit 1"]
YAML

kubectl get pods -w
```

After a minute the pod shows `Error` and then `CrashLoopBackOff` with a rising restart count.

> ImagePullBackOff and CrashLoopBackOff are different failures. ImagePullBackOff means the image can't be
> downloaded, so the container never starts. CrashLoopBackOff means the container starts but keeps exiting.

## 3. Capture the evidence

```bash
mkdir -p samples
kubectl get events --sort-by=.lastTimestamp > samples/error.txt
kubectl describe pod crashing-app >> samples/error.txt
kubectl logs crashing-app --previous >> samples/error.txt
```

## 4. Ask the agent to investigate

Prompt used with `agy`:

> Investigate `samples/error.txt`. Explain what is going wrong, the root cause, and how to fix it,
> with supporting evidence.

The agent read the file and also ran read-only `kubectl` commands (`describe pod`, `logs --previous`)
against the cluster to confirm the evidence. Each command was reviewed before approval.

## 5. Result

The agent identified:

| Finding | Evidence |
|---------|----------|
| Pod `crashing-app` is in **CrashLoopBackOff** | `State: Waiting, Reason: CrashLoopBackOff`, `Restart Count: 8` |
| The container exits immediately with **Exit Code 1** | `Last State: Terminated, Reason: Error, Exit Code: 1` |
| **Root cause:** cannot connect to database `orders-db:5432` | Log line `ERROR could not connect to database orders-db:5432: connection refused` |
| Kubernetes is applying restart back-off | Event `Back-off restarting failed container api` (x24 over 4m51s) |

It also proposed two fixes: deploy a database service named `orders-db` on port 5432, or correct the
connection address if the database exists under another name or namespace.

Full output: [samples/crashloop-pod-analysis.md](../samples/crashloop-pod-analysis.md)

## 6. Clean up

```bash
kubectl delete pod crashing-app --ignore-not-found
```

## Notes

- Use a local or throwaway cluster only. Don't point the agent at a cluster with real workloads.
- Keep permission prompts on so you can review each command the agent wants to run.
- The failure here is intentional, so the "root cause" matches how the pod was built. A good next step is
  to test with failures the agent has not seen (for example OOMKilled, ImagePullBackOff, failing probes).
