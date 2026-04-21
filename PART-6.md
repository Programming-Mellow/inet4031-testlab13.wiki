## Part 6: Self-Healing and Submission

### Step 6a: Observe Self-Healing

This is what Kubernetes does that Docker Compose cannot.

Get the name of your Flask pod:

```bash
kubectl get pods -n ticket-app
```

Delete it:

```bash
kubectl delete pod <your-app-pod-name> -n ticket-app
```

Then immediately watch what happens:

```bash
kubectl get pods -n ticket-app -w
```

You will see the deleted pod enter `Terminating` and may display the status `Error` multiple times. Within seconds, Kubernetes creates a replacement. If the output appears frozen after 30-60 seconds, press `Ctrl+C` and rerun the same command, the new pod may already be running.

You did not run any command to restart it. The Deployment declared that one Flask replica should exist, and the cluster enforced that automatically.

**Take a screenshot showing the old pod terminating and the new pod starting. Add it to your group document along with a written answer to this question below it:**
> - **Who decided to create a new pod? Walk through what happened inside Kubernetes from the moment you ran `kubectl delete pod`.**

### Step 6b: Run the Check Script

```bash
chmod +x check-lab13.sh
./check-lab13.sh
```

The script checks that k3s is installed and your node is Ready, your namespace and Secret exist, all three Deployments and pods are present and running, your PVC is Bound, your `k8s/` directory contains all three manifest files, and that your Flask health endpoint responds correctly at port 30080.

If a check fails, the script will print the specific failure and a hint. Fix the issue and re-run before moving on.

**Take a screenshot of the full passing output and add it to your group document.**

### Step 6c: Update Your README and Push

You copied your Lab 12 README into this repository earlier. Keep everything already in it — it tells the story of where this application started. Below the existing Lab 12 content, add a new section for Lab 13 that covers:

- A brief description of what changed — your application is now running in Kubernetes instead of Docker Compose
- The commands to deploy (`kubectl apply -f k8s/`)
- The URL to access the dashboard (`http://<VM-IP>:30080`)
- And **optional**, any feedback that you'd love to provide us so we can work towards providing a better experience!

Then commit and push your completed work:

```bash
git add k8s/
git add README.md
git commit -m "Lab 13: Add Kubernetes manifests for k3s deployment"
git push
```

Paste your repository link into your group document.