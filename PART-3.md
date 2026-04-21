## Part 3: Create Your Namespace and Secret

### Step 3a: Create a Namespace

A **namespace** is a logical boundary inside Kubernetes that groups related resources together. All of your application resources - Deployments, Services, storage - will live in one namespace, making them easy to manage and clean up together.

```bash
kubectl create namespace ticket-app
```

Verify it exists:

```bash
kubectl get namespaces
```

From this point on, every `kubectl` command that touches your application will include `-n ticket-app` at the end.

**Take a screenshot showing that both bash commands were able to run successfully. Add it into your group document.**

### Step 3b: Create a Secret

In Lab 12, your database credentials lived in a `.env` file that you kept out of version control with `.gitignore`. Kubernetes has a native resource type for sensitive data: a **Secret**.

A Secret stores key-value pairs that can be injected into pods as environment variables. Instead of running a long one-line terminal command, a script has been included in your repository to make this easier.

Open `create-secret.sh` in VSCode. You will see a variables section at the top. Fill in the values using your Lab 12 `.env` file as reference:

| `create-secret.sh` variable | Your Lab 12 `.env` variable | What to put |
|---|---|---|
| `MARIADB_ROOT_PASSWORD` | `DB_ROOT_PASSWORD` | Your root password from Lab 12 |
| `MARIADB_PASSWORD` | `DB_PASSWORD` | Your Flask user password from Lab 12 |
| `DB_PASSWORD` | `DB_PASSWORD` | Your Flask user password from Lab 12 |

> **Note:** `MARIADB_DATABASE`, `MARIADB_USER`, `DB_NAME`, `DB_USER`, and `DB_HOST` are already hardcoded in the script. Do not change them, they must stay consistent with what your Flask app expects.

Save the file, then navigate into your .gitignore that you copied over from your last lab and add a new line `create-secret.sh` to it. You do not want to expose your secrets to the world. Afterwards, run the script with the following command in your CLI:

```bash
bash create-secret.sh
```

Verify the Secret was created:

```bash
kubectl get secret db-credentials -n ticket-app
kubectl describe secret db-credentials -n ticket-app
```

Notice that `describe` shows the keys but not the values. Kubernetes does not expose Secret values in plain text through standard commands.

**Take a screenshot of your `kubectl describe` command showing that it ran successfully and shows the proper output. Upload it into your group's document.**

**Answer the following question and record it into your group's document.**
> **Research question:** A Kubernetes Secret stores values in base64 encoding, not encryption. What does that mean for how secure they actually are? What additional tool or practice would a production team use to protect cluster secrets?