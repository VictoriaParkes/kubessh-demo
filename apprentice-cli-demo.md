# CLI Demo: AWS and KubeSSH

Hands-on walkthrough for new team members. All commands are read-only and safe to run.

Prerequisites: [apprentice-cli-prereqs.md](apprentice-cli-prereqs.md).

---

## Our AWS accounts

| Environment | Account | Notes |
|---|---|---|
| Preprod | `963777256527` | Integration apps, ParcelBright. Separate account from account separation work. |
| Prod | `084350212784` | Production environment. MPA-enabled (needs Shoehorn/CAZ approval to get creds). |

`ada` sets credentials for the whole shell. You can only be in one account at a time.

---

## 1. AWS credentials and account switching

### Check what you have now

```bash
aws sts get-caller-identity
```

If you have active creds you'll see something like:

```
{
    "UserId": "AROA6AZMZ3RH2EGFLKMLR:vparkes@MIDWAY.AMAZON.COM",
    "Account": "963777256527",
    "Arn": "arn:aws:sts::963777256527:assumed-role/IibsAdminAccess-DO-NOT-DELETE/vparkes@MIDWAY.AMAZON.COM"
}
```

This tells you: which account you're in (`Account`), which role (`IibsAdminAccess-DO-NOT-DELETE`), and who you are (`vparkes`). If it errors, you have no active creds yet.

### Connect to the preprod account

```bash
ada credentials update --account 963777256527 --provider=conduit --role IibsAdminAccess-DO-NOT-DELETE --once
```

Expected:

```
Successfully refreshed aws credentials for default
```

Verify:

```bash
aws sts get-caller-identity
```

You should see `963777256527` in the Account field. Now try a read-only command:

```bash
aws eks list-clusters --region us-east-1
```

Expected:

```
{
    "clusters": [
        "veeqo-preprod-use1"
    ]
}
```

That's our preprod EKS cluster. Press `q` if it opens in a pager.

### Now try the prod account (CAZ/Shoehorn demo)

This account has MPA (Multi-Party Authorization) enabled via Shoehorn/CAZ. Watch what happens:

```bash
ada credentials update --account 084350212784 --provider=conduit --role IibsAdminAccess-DO-NOT-DELETE --once
```

It will give you a URL to open in a browser. This is the Shoehorn approval flow:
1. Open the URL
2. Enter a justification (e.g. "demo walkthrough with new apprentice")
3. Someone on the team needs to approve it (2PR - two person rule)

This is CAZ (Contingent Authorization) in action. Production accounts require a second person to approve access, so no one can get in without oversight.

Once approved:

```bash
aws sts get-caller-identity
```

You should see `084350212784` now. Same commands work, different account:

```bash
aws eks list-clusters --region us-east-1
```

### Switch back to preprod

```bash
ada credentials update --account 963777256527 --provider=conduit --role IibsAdminAccess-DO-NOT-DELETE --once
```

```bash
aws sts get-caller-identity
```

Back to `963777256527`. `ada` overwrites credentials for the whole shell - always check `aws sts get-caller-identity` before doing anything important so you know which account you're in.

### Try some more read-only commands (preprod)

```bash
aws secretsmanager list-secrets --region us-east-1 --query 'SecretList[].Name' --output table
```

Expected (trimmed):

```
+---------------------------------------+
|              ListSecrets              |
+---------------------------------------+
|  /preprod/common-values               |
|  /preprod/web                         |
|  /preprod/integrations/etsy           |
|  /preprod/integrations/magento        |
|  /preprod/integrations/walmart        |
|  /preprod/parcelbright/common-values  |
|  ...                                  |
+---------------------------------------+
```

These are the app secrets in AWS Secrets Manager. Each app has its own secret containing database credentials, API keys, etc. We set these up during the account separation migration.

---

## 2. Connect to the Kubernetes cluster

The cluster is in a private VPC, so you need a SOCKS tunnel through a jump server first.

A few Kubernetes terms you'll see:

- **Namespace** - a way to organise and group related things in the cluster (like folders). Each app or team gets its own.
- **Pod** - the smallest running unit. One or more containers that run together and share the same network and storage. Usually just one container, but some pods have sidecars (helper containers that do supporting tasks like exporting metrics or cleaning up). The READY column shows this: `1/1` means one container running, `2/2` means two.
- **Deployment** - tells Kubernetes "keep N copies of this pod running." It handles restarts, rolling updates, scaling.
- **Ingress** - routing rules that map external URLs (like `etsy-integration.preprod.veeqo.org`) to pods inside the cluster.
- **Service** - internal networking. Lets pods find each other by name instead of IP address.

### Open the tunnel

Skip this if RelayBar is running and green for preprod.

```bash
ssh -D 8003 -N jump.preprod.veeqo.org &
```

If it asks about a host key, type `yes`. If it hangs or errors, check your VPN and SSH key.

Verify the tunnel is listening:

```bash
lsof -i :8003
```

You should see an `ssh` process on port 8003.

### Point kubectl at the cluster

Only needed once (or if your kubeconfig gets wiped):

```bash
aws eks --region us-east-1 update-kubeconfig --name veeqo-preprod-use1 --proxy-url socks5://localhost:8003
```

Then set the context:

```bash
kubectl config use-context arn:aws:eks:us-east-1:963777256527:cluster/veeqo-preprod-use1
```

### Check it works

```bash
kubectl get namespaces
```

Expected (trimmed):

```
NAME              STATUS   AGE
databases         Active   82d
integrations      Active   82d
kubessh           Active   82d
monitoring        Active   82d
parcelbright      Active   41d
preprod-web       Active   82d
workers           Active   78d
...
```

Each namespace is a group of related things. The ones we'll look at: `integrations` (the apps we migrated), `kubessh` (the SSH console service), `monitoring` (Grafana/Prometheus).

### List pods

```bash
kubectl -n integrations get pods
```

Expected (trimmed):

```
NAME                                                   READY   STATUS      RESTARTS   AGE
etsy-integration-redis-master-0                        2/2     Running     0          12d
etsy-integration-web-7bdc9cf87f-j4vp2                  1/1     Running     0          27h
hookapp-integration-web-7455ffc854-2cmsn               1/1     Running     0          6d1h
magento-integration-web-789f8c4498-dv77v               1/1     Running     0          5d22h
walmart-integration-web-85d9f969f8-4zx2c               1/1     Running     0          5d20h
...
```

Each row is a running pod. The columns:
- **READY** - containers running / containers expected. `1/1` = healthy. `2/2` = two containers both healthy (main + sidecar).
- **STATUS** - `Running` = active, `Completed` = finished (like a migration job).
- **RESTARTS** - how many times it crashed and restarted. `0` is good.
- **AGE** - how long since this pod was created.

### List deployments

```bash
kubectl -n integrations get deployments
```

Expected (trimmed):

```
NAME                                READY   UP-TO-DATE   AVAILABLE   AGE
etsy-integration-web                1/1     1            1           40d
hookapp-integration-web             1/1     1            1           26d
magento-integration-web             1/1     1            1           29d
walmart-integration-web             1/1     1            1           13d
...
```

Deployments manage the pods. `READY 1/1` means 1 pod requested, 1 running. Some show `0/0` - scaled to zero (not running but the definition exists).

### List ingress rules

```bash
kubectl -n integrations get ingress
```

Expected (trimmed):

```
NAME                       HOSTS                                      PORTS   AGE
etsy-integration-web       etsy-integration.preprod.veeqo.org         80      40d
magento-integration-web    magento-integration.preprod.veeqo.org      80      29d
walmart-integration-web    walmart-integration.preprod.veeqo.org      80      13d
...
```

Each row maps a public URL to a pod inside the cluster. The HOSTS column is the URL that reaches that app from outside.

### Look at the kubessh namespace

```bash
kubectl -n kubessh get pods
```

Expected:

```
NAME                      READY   STATUS    RESTARTS   AGE
kubessh-b774dddf9-r4sdk   2/2     Running   0          7d21h
ssh-adis-2dio             1/1     Running   0          7d14h
```

The first pod is the KubeSSH server itself (2/2 = server + cleanup sidecar). The `ssh-` pods are active user sessions - you can see who's currently connected. Here Adis has an active session.

### Look inside a pod

Pick any pod name from the `get pods` output above and describe it. Pod names change on every deploy, so copy a current one:

```bash
kubectl -n integrations get pods | grep etsy-integration-web
```

Then use that name:

```bash
kubectl -n integrations describe pod <paste-pod-name-here> | head -40
```

Expected (trimmed):

```
Name:          etsy-integration-web-7bdc9cf87f-j4vp2
Namespace:     integrations
Node:          ip-10-45-48-149.ec2.internal/10.45.48.149
Status:        Running
Containers:
  integration:
    Image:     084350212784.dkr.ecr.us-east-1.amazonaws.com/veeqo/etsy-integration:b97ad40e...
    Args:      bundle exec puma -C config/puma.rb
    State:     Running
    Ready:     True
    Restart Count: 0
    Limits:    cpu: 100m, memory: 256Mi
Controlled By: ReplicaSet/etsy-integration-web-7bdc9cf87f
```

What to look at:
- **Image** - the Docker image from ECR, tagged with a git commit SHA. You can trace exactly which code is running.
- **Args** - the command the container runs (e.g. `bundle exec puma` - Puma is a Ruby web server).
- **State / Ready / Restart Count** - is it healthy? `Running`, `Ready: True`, `Restart Count: 0` means all good.
- **Limits** - resource constraints. `cpu: 100m` = 0.1 CPU core, `memory: 256Mi` = 256MB RAM. Kubernetes kills the pod if it exceeds these.
- **Node** - the actual EC2 instance running this pod.
- **Controlled By: ReplicaSet** - this pod is managed by a deployment, not created manually.

---

## 3. KubeSSH and console access

KubeSSH is an SSH server running inside the cluster. When you connect, it:

1. Authenticates you (checks your SSH key against GitHub team membership, or your Midway certificate)
2. Spawns a personal Kubernetes pod just for you (named `ssh-yourusername`)
3. Gives you a bash shell inside that pod
4. When you disconnect, the pod hangs around for a few minutes (in case you reconnect), then gets deleted

From inside that pod you can reach the database, Redis, Rails console, etc.

Authentication is moving from GitHub SSH keys to Midway certificates. Right now both work (dual mode). With Midway, your Amazon alias comes from the `mwinit` certificate and access updates automatically via LDAP groups.

### Watch the pod appear (Terminal 1)

Before connecting, start watching the `kubessh` namespace so you can see your pod spin up live:

```bash
kubectl -n kubessh get pods -w
```

You should see the KubeSSH server pod already running. Leave this terminal open.

### Connect (Terminal 2)

In a second terminal:

```bash
ssh -J jump.preprod.veeqo.org elmakah@console-internal.preprod.veeqo.org -p 22222
```

The username is your Amazon alias (not your GitHub username). This works because we're using Midway certificate auth (dual mode). `-J` means "jump through this server."

Now look back at Terminal 1. You should see a new pod appear:

```
NAME                      READY   STATUS              RESTARTS   AGE
kubessh-b774dddf9-r4sdk   2/2     Running             0          7d22h
ssh-elmakah            0/1     Pending             0          0s
ssh-elmakah            0/1     ContainerCreating   0          0s
ssh-elmakah            1/1     Running             0          3s
```

That's your personal pod going through `Pending` -> `ContainerCreating` -> `Running` in a few seconds.

### Look around inside

```bash
env | grep -i app_name
```

Expected: `APP_NAME=veeqo-preprod`

```bash
hostname
```

Shows the pod name (should be `ssh-elmakah`).

```bash
whoami
```

Expected: `root` (the console pod runs as root).

### Disconnect and watch the cleanup

Type `exit` to disconnect. Watch Terminal 1 again:

```
ssh-elmakah    1/1     Terminating   0          2m57s
```

After a few minutes, the pod gets deleted. If you reconnect within that window, it reuses the same pod instead of creating a new one.

Press `Ctrl+C` in Terminal 1 to stop watching.

---

## Troubleshooting

**Auth error?** Wrong account. Check and re-run ada:
```bash
aws sts get-caller-identity
```

**Tunnel dead?** Check and restart:
```bash
lsof -i :8003
ssh -D 8003 -N jump.preprod.veeqo.org &
```

**"REMOTE HOST IDENTIFICATION HAS CHANGED"?** Jump server was rebuilt:
```bash
ssh-keygen -R jump.preprod.veeqo.org
```

**Which kubectl context am I on?**
```bash
kubectl config current-context
```

**RelayBar port conflict?** If you started a manual tunnel while RelayBar is running, they'll fight over the port. Kill the manual one:
```bash
lsof -i :8003
kill <PID>
```

Then let RelayBar manage it.

---

## Quick reference

| Task | Command |
|---|---|
| Get preprod creds | `ada credentials update --account 963777256527 --provider=conduit --role IibsAdminAccess-DO-NOT-DELETE --once` |
| Check creds | `aws sts get-caller-identity` |
| Open tunnel | `ssh -D 8003 -N jump.preprod.veeqo.org &` |
| Check tunnel | `lsof -i :8003` |
| Set context | `kubectl config use-context arn:aws:eks:us-east-1:963777256527:cluster/veeqo-preprod-use1` |
| List pods | `kubectl -n integrations get pods` |
| Describe pod | `kubectl -n integrations describe pod <name-from-get-pods> \| head -40` |
| Console SSH | `ssh -J jump.preprod.veeqo.org elmakah@console-internal.preprod.veeqo.org -p 22222` |
| Check env | `env \| grep -i app_name` |
| Refresh Midway | `mwinit -o` |
