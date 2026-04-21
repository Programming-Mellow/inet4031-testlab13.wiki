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

### Step 5b: Confirm Everything Is Running

After 60-90 seconds, all three pods should show `Running`:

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