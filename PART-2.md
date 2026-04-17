## Part 2: Prepare Your Images

In Docker Compose, the `build:` directive built your Flask and Apache images locally and stored them in Docker's image cache on your VM. k3s uses a separate container runtime called **containerd**. It cannot see Docker's image cache.

To make your images available to k3s, you will push them to Docker Hub and reference them by name in your manifests. This is the same workflow used in real Kubernetes deployments.

Before you do, make sure you navigate into [Docker Hub](https://hub.docker.com/) and create an account. After confirming your account, you should then navigate into your inet4031-testlab13 that you have cloned over.

### Step 2a: Build and Tag Your Images

Replace `YOUR_USERNAME` with your actual Docker Hub username.

```bash
docker build -t YOUR_USERNAME/flask-app:latest ./app
docker build -t YOUR_USERNAME/apache-web:latest ./apache
```

Verify both images exist:

```bash
docker images | grep -E "flask-app|apache-web"
```

### Step 2b: Log In to Docker Hub

```bash
docker login
```

Enter your Docker Hub username and password when prompted.

### Step 2c: Push Your Images

```bash
docker push YOUR_USERNAME/flask-app:latest
docker push YOUR_USERNAME/apache-web:latest
```

Watch the output. Docker uploads each layer separately. Layers already uploaded from a previous push are skipped automatically.

****Take a screenshot of your successful image pushes and upload it into your group document.****
