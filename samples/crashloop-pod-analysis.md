# Sample analysis: crashloop-pod.log

> **Replace this file with your agent's real output.**
> Run the investigator on `crashloop-pod.log`, then paste the result here.
> Do not publish text that the agent did not actually produce.

## How to generate it

```powershell
python -m k8s_investigator.agent samples\crashloop-pod.log
```

(Adjust the command to match how your `agent.py` is started.)

## What a good result should contain

For this sample log, a good analysis should:

- Identify the pod `orders-api` as being in **CrashLoopBackOff**.
- Point to the root cause evidence: repeated `connection refused` to the database
  `orders-db:5432`, followed by `FATAL exiting with status 1`.
- Correlate it with the failing readiness probe on `orders-db-0`, which suggests the database
  pod is not ready, so the API fails on startup.
- Quote the supporting log lines with timestamps.
- Suggest next checks, such as `kubectl describe pod orders-db-0`,
  `kubectl logs orders-db-0`, and checking the `orders-db` Service endpoints.
