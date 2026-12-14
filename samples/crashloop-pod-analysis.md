# Sample analysis: crashing-app (CrashLoopBackOff)

Output produced by the investigation agent on a real failing pod in a local kind cluster
(transcribed from the terminal). The failure was created as described in
[docs/06-demo-crashloopbackoff.md](../docs/06-demo-crashloopbackoff.md).

---

## Kubernetes Investigation Report: error.txt

The agent inspected `samples/error.txt` and performed a live check of the affected workload.

### What happened (in simple words)

**1. What is going wrong?**
The application container named `api` inside the pod `crashing-app` (namespace `default`) crashes within
1 second every time it starts. Because it keeps dying, Kubernetes pauses between restarts and puts the pod
in `CrashLoopBackOff` so it doesn't overload the node.

**2. Why did it fail? (root cause)**
When the app boots, its first job is to connect to a database called `orders-db` on port `5432`.
No database with that name is running in the cluster. Because the app cannot reach `orders-db:5432`, the
connection is immediately rejected (`connection refused`). The app prints a fatal error message and stops
itself with `Exit Code 1`.

**3. What is Kubernetes doing about it?**
Every time the app dies, Kubernetes restarts it. When it crashes repeatedly, Kubernetes waits longer and
longer between retries (for example 8s, 16s, 32s, up to 5 minutes). That waiting state appears in the
events as `Back-off restarting failed container api in pod crashing-app_default`.

**4. How to fix it**
- **Fix 1 (deploy the database):** if you haven't deployed the database yet, deploy a pod and service named
  `orders-db` listening on port `5432` in the `default` namespace.
- **Fix 2 (fix the address):** if the database already exists under a different name (for example
  `postgresql`) or in another namespace, update the container's connection settings to point to the
  correct address.

---

### Supporting evidence

**Evidence A: ingested events** (`samples/error.txt`)

```
Normal   Scheduled  4m59s                default-scheduler  Successfully assigned default/crashing-app to bk-cka-cluster-control-plane
Normal   Pulling    4m58s                kubelet            Pulling image "busybox:1.36"
Normal   Pulled     4m53s                kubelet            Successfully pulled image "busybox:1.36" in 5.18s
Normal   Created    108s (x6 over 4m53s) kubelet            Created container: api
Normal   Started    107s (x6 over 4m53s) kubelet            Started container api
Warning  BackOff    8s (x24 over 4m51s)  kubelet            Back-off restarting failed container api in pod crashing-app_default(...)
```

**Evidence B: live container termination state** (`kubectl describe pod crashing-app`)

```
Containers:
  api:
    Image:     busybox:1.36
    Command:
      sh -c
      echo 'INFO starting orders-api'; echo 'ERROR could not connect to database orders-db:5432: connection refused'; echo 'FATAL exiting with status 1'; exit 1
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
    Restart Count:  8
```

**Evidence C: container crash logs** (`kubectl logs crashing-app --previous`)

```
INFO starting orders-api
ERROR could not connect to database orders-db:5432: connection refused
FATAL exiting with status 1
```
