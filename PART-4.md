## Part 4: Write Your Kubernetes Manifests

This is the core of the lab. You will complete three YAML files in your `k8s/` directory — one for each service in your application. Open each file in VSCode, read it fully, then fill in the blanks marked with `# FILL IN`.

Before writing anything, discuss these questions with your group:

- What is the difference between a Pod and a Deployment? Why would you never run a bare Pod in production?
- How does a Kubernetes Service know which Pods to send traffic to? What field connects them?
- In your `docker-compose.yml`, Flask connected to MariaDB using the hostname `db`. How does that same hostname work inside Kubernetes?

---

### 4a: MariaDB — `k8s/db-deployment.yaml`

MariaDB needs three resources in this file: a **PersistentVolumeClaim** (requests storage so your database survives pod restarts), a **Deployment** (manages the running pod), and a **Service** (gives other pods a stable hostname to connect to).

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-pvc
  namespace: ticket-app
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: ___          # FILL IN: 1Gi

---

apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
  namespace: ticket-app
spec:
  replicas: ___             # FILL IN: 1
  selector:
    matchLabels:
      app: ___              # FILL IN: db
  template:
    metadata:
      labels:
        app: ___            # FILL IN: db  (must match matchLabels above)
    spec:
      containers:
        - name: db
          image: mariadb:11
          ports:
            - containerPort: ___ # FILL IN: 3306
          envFrom:
            - secretRef:
                name: ___   # FILL IN: db-credentials
          volumeMounts:
            - name: db-storage
              mountPath: ___ # FILL IN: /var/lib/mysql
      volumes:
        - name: db-storage
          persistentVolumeClaim:
            claimName: ___  # FILL IN: db-pvc

---

apiVersion: v1
kind: Service
metadata:
  name: db
  namespace: ticket-app
spec:
  selector:
    app: ___                # FILL IN: db
  ports:
    - port: ___             # FILL IN: 3306
      targetPort: ___       # FILL IN: 3306
```

**Why is the Service named `db`?** In Lab 12, your `.env` file set `DB_HOST=db`. Flask uses that hostname to connect to the database. Inside Kubernetes, Service names register as DNS entries. When Flask tries to reach `db`, Kubernetes DNS resolves it to the `db` Service, which forwards traffic to the MariaDB pod. The hostname you already had works exactly the same way, no changes needed in your Flask application code.

**Why is there a `db-init-configmap.yaml`?** In Lab 12, Docker Compose automatically mounted your `init.sql` into the MariaDB container at `/docker-entrypoint-initdb.d/`, which MariaDB runs on first startup to create the database schema and seed data. Kubernetes has no equivalent of this automatic mounting, you have to declare it explicitly. The ConfigMap packages `init.sql` as a Kubernetes resource, and the `db-deployment.yaml` mounts it into the same `/docker-entrypoint-initdb.d/` path so MariaDB behaves identically to Lab 12.

---

### 4b: Flask Application — `k8s/app-deployment.yaml`

Flask needs a Deployment and a Service. It does not need persistent storage, it is stateless.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: ticket-app
spec:
  replicas: ___             # FILL IN: 1
  selector:
    matchLabels:
      app: ___              # FILL IN: app
  template:
    metadata:
      labels:
        app: ___            # FILL IN: app  (must match matchLabels above)
    spec:
      containers:
        - name: app
          image: ___        # FILL IN: YOUR_DOCKERHUB_USERNAME/flask-app:latest
          ports:
            - containerPort: ___ # FILL IN: 5000
          envFrom:
            - secretRef:
                name: ___   # FILL IN: db-credentials

---

apiVersion: v1
kind: Service
metadata:
  name: app
  namespace: ticket-app
spec:
  selector:
    app: ___                # FILL IN: app
  ports:
    - port: ___             # FILL IN: 5000
      targetPort: ___       # FILL IN: 5000
```

This Service uses the default type `ClusterIP`, meaning it is only reachable from inside the cluster. Flask should never be directly exposed to outside traffic, Apache is the only public-facing component.

---

### 4c: Apache Web Frontend — `k8s/web-deployment.yaml`

Apache is your public-facing component. Its Service uses `type: NodePort`, which opens a port directly on your VM so external traffic can reach it.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: ticket-app
spec:
  replicas: ___             # FILL IN: 1
  selector:
    matchLabels:
      app: ___              # FILL IN: web
  template:
    metadata:
      labels:
        app: ___            # FILL IN: web  (must match matchLabels above)
    spec:
      containers:
        - name: web
          image: ___        # FILL IN: YOUR_DOCKERHUB_USERNAME/apache-web:latest
          ports:
            - containerPort: ___ # FILL IN: 80

---

apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: ticket-app
spec:
  type: NodePort
  selector:
    app: ___                # FILL IN: web
  ports:
    - port: ___             # FILL IN: 80
      targetPort: ___       # FILL IN: 80
      nodePort: 30080       # External port on your VM — http://<VM-IP>:30080

---

apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: ticket-app
spec:
  type: NodePort
  selector:
    app: ___                # FILL IN: web
  ports:
    - port: ___             # FILL IN: 80
      targetPort: ___       # FILL IN: 80
      nodePort: 30080       # External port on your VM — http://<VM-IP>:30080
```

**Why port 30080 and not port 80?** Kubernetes NodePort must use a port in the range 30000–32767. This is intentional. Ports below 1024 are privileged, and Kubernetes enforces a boundary between cluster services and the host system. In production, an ingress controller like Traefik (which k3s installed for you) would sit in front and handle port 80 cleanly. For this lab, NodePort gives you a direct, transparent view of what is happening.