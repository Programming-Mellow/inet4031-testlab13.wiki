## Part 5: Deploy and Verify

### Step 5a: Apply Your Manifests

Once your three files are filled in, apply the entire `k8s/` directory at once:

```bash
kubectl apply -f k8s/
```

You should see output confirming each resource was created: the PVC, three Deployments, and three Services.

**Take a screenshot to show that each resource was created successfully. Upload it into your group's document.**

### Step 5b: Watch Your Pods Start

```bash
kubectl get pods -n ticket-app -w
```

The `-w` flag watches for changes in real time. Keep this running and observe what happens over the next 60–90 seconds.

---

### What You Will See and Why It Is Not a Problem

Your output will likely look something like this at first:

```
NAME                   READY   STATUS             RESTARTS   AGE
db-7d8f9b-xxxxx        1/1     Running            0          30s
app-6c5d4f-xxxxx       0/1     CrashLoopBackOff   2          30s
web-9a3b2c-xxxxx       1/1     Running            0          30s
```

**Your Flask pod is crash-looping. This is expected. Do not change your manifests.**

Here is what is happening: all three pods start at the same time. Flask immediately tries to connect to MariaDB. MariaDB is still initializing. The pod is running, but the database engine is not yet ready to accept connections. Flask fails, exits, and Kubernetes restarts it. Flask tries again. Eventually MariaDB finishes starting up, Flask connects successfully, and the restart cycle stops.

This is the answer to question 2 from Part 1. Kubernetes does not gate startup, it just restarts failures until the world matches what you declared. In Lab 12, `service_healthy` hid this process from you entirely. Here, you are watching it happen in real time.

Check Flask's logs while it is crash-looping to confirm this is exactly the cause:

```bash
kubectl logs -n ticket-app deployment/app
```

You will see connection refused errors, then eventually a successful startup message once MariaDB is ready.

**Research the following question and write your answer into your group's document.**
> - `CrashLoopBackOff` looks alarming at first. How would you tell the difference between "expected startup crash-looping" and "something is actually broken and will never recover"? What would you look for?

---

### Step 5c: Confirm Everything Is Running

Once the crash-loop resolves, usually within two to three minutes, all three pods should show `Running`:

```bash
kubectl get pods -n ticket-app
```

Check your other resources:

```bash
kubectl get services -n ticket-app
kubectl get pvc -n ticket-app
```

Your PVC should show `Bound`. This means k3s's local-path provisioner automatically created storage on your VM and bound it to your claim — no manual volume setup required.

### Step 5d: Access the Dashboard

Open a browser and navigate to `http://<YOUR-VM-IP>:30080`. Your ticket dashboard should appear, the same application from Lab 12, now running inside Kubernetes.

Verify the health endpoint:

```bash
curl http://localhost:30080/health
```

Expected response:

```json
{"database": "connected", "status": "healthy"}
```

Verify the tickets API:

```bash
curl http://localhost:30080/api/tickets
```

**Take a screenshot of `kubectl get pods -n ticket-app` showing all three pods Running and add it to your group document.**