# Task 5 walkthrough (built on a reconstructed Task 3 baseline)

You skipped Task 3, so this repo already contains the parts Task 5 needs from it:
the `webapp-stack` chart (Secret, ConfigMap, PV, PVC, `mysql-write`, `mysql-read`,
`webapp-api`, NetworkPolicy, Ingress) with all Task 5 changes already applied
(probes, rolling update, preStop, PDB), laid out as the `webapp-gitops` repository.
What Task 3 had that we do NOT need here: the `dev-user` certificate/RBAC work
(Task 5 runs everything as admin) and the `task2` images.

Environment: WSL + VS Code, prompt `abeer@DESKTOP-113RCT2:~/kubernetes-course$`.
I assume `~/kubernetes-course` is your working folder and the course repo is
cloned inside it at `~/kubernetes-course/Kubernetes-Course-Tasks` (with
`task-session-3/` and `task-session-5/`), and this `webapp-gitops` folder sits
at `~/kubernetes-course/webapp-gitops`. Adjust the two paths if yours differ.
Your cluster is ready: 3-node minikube with Calico and the Ingress Controller.

---

## 0. One-time setup of this repo

```bash
cd ~/kubernetes-course/webapp-gitops
# edit argocd/application.yaml: replace <you> with your GitHub username

git init -b main
git add . && git commit -m "webapp-stack chart, dev on task3"
# create an EMPTY PUBLIC repo named webapp-gitops on GitHub first, then:
git remote add origin https://github.com/<you>/webapp-gitops.git
git push -u origin main
```

Never commit real passwords; the chart uses the course test passwords.

## 1. Build and load the images (from the course repo)

Keep the `task3` images: the first release goes task3 -> task5, and the
rollback (Step 12) goes back to task3.

```bash
cd ~/kubernetes-course/Kubernetes-Course-Tasks
docker build -t webapp-api:task3 ./task-session-3/webapp
docker build -t webapp-mysql:task3 ./task-session-3/mysql
docker build -t webapp-api:task5 ./task-session-5/webapp
minikube image load webapp-api:task3
minikube image load webapp-mysql:task3
minikube image load webapp-api:task5
minikube image ls | grep webapp    # check: task3 + task5 app images, task3 mysql image
```

## 2. Check the chart renders

```bash
cd ~/kubernetes-course/webapp-gitops
helm lint charts/webapp-stack
helm template webapp charts/webapp-stack -n webapp-stack \
  -f environments/dev/values.yaml | grep -E "kind:|Probe|preStop|maxSurge|minAvailable"
```

## 3. Install Argo CD (pinned chart version)

```bash
minikube start
kubectl config use-context minikube
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm search repo argo/argo-cd --versions | head -5     # pick a CHART VERSION, e.g. 8.1.2
helm install argocd argo/argo-cd -n argocd --create-namespace --version <chart-version>
kubectl get pods -n argocd -w                          # Ctrl+C when all Running
```

UI (second terminal):

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl port-forward svc/argocd-server -n argocd 8443:443
# open https://localhost:8443 (user admin) -> screenshot for the README
```

## 4. Let Argo CD deploy the app

There is no Task 3 Helm release to remove (you never installed one), and the
PV's hostPath folder is created on first use, so go straight to the Application.

```bash
kubectl apply -f argocd/application.yaml        # the LAST kubectl apply for the app
kubectl get application webapp -n argocd -w     # Ctrl+C at Synced / Healthy
kubectl get pods -n webapp-stack
# wait until 2/2 webapp-api, 1/1 mysql-write, 2/2 mysql-read

kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80   # second terminal
curl -s http://localhost:8080/api/info          # "version": "task3"
```

`helm list -n webapp-stack` shows nothing: Argo CD renders with
`helm template` and owns the objects now.

## 5. Release task5 through Git, with zero downtime

Second terminal, keep calling the app every half second:

```bash
while true; do curl -s -m 2 http://localhost:8080/api/info | grep -o '"version": *"[^"]*"' || echo FAILED; sleep 0.5; done
```

Edit `environments/dev/values.yaml`: `tag: task5` and `readinessPath: /ready`.

```bash
git add environments/dev/values.yaml
git commit -m "release task5"
git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
kubectl get pods -n webapp-stack -l app=webapp-api -w     # one new Pod at a time; Ctrl+C
```

Loop terminal: `task3` lines, a few mixed, then only `task5`, and NO `FAILED`.
Screenshot the loop -> README. (Argo CD checks Git every ~3 min; the annotate
asks it to refresh now.)

## 6. Self-heal

```bash
kubectl scale deploy webapp-api -n webapp-stack --replicas=5
kubectl get deploy webapp-api -n webapp-stack -w   # 5, then back to 2; Ctrl+C
```

Screenshot -> README. With `selfHeal: true`, change Git, not the cluster.

## 7. Roll back with git revert, then release again

```bash
git revert --no-edit HEAD && git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
curl -s http://localhost:8080/api/info             # "version": "task3" again
git log --oneline                                  # release + revert commits

# release task5 again for the rest of the task:
git revert --no-edit HEAD && git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
```

## 8. Drain a node without downtime

Keep the Step 5 loop running. Find a node with a `webapp-api` Pod that is NOT
`minikube-m02` (the MySQL data is pinned there):

```bash
kubectl get pods -n webapp-stack -o wide
kubectl get pdb webapp-api -n webapp-stack          # ALLOWED DISRUPTIONS 1
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl get pods -n webapp-stack -l app=webapp-api -o wide   # both Pods elsewhere
kubectl uncordon <node>
```

Screenshot the drain -> README. If the Ingress Controller Pod was on that
node, restart the port-forward after it moves.

## 9. Verify (the task's checklist)

| # | Check | Expected |
|---|-------|----------|
| 1 | `kubectl get pods -n argocd` | all Running |
| 2 | `kubectl get application webapp -n argocd` | Synced, Healthy |
| 3 | `helm list -n webapp-stack` | empty |
| 4 | app readiness/liveness paths | `/ready /health` |
| 5 | `kubectl describe deploy mysql-read -n webapp-stack \| grep -E "Liveness\|Readiness\|Startup"` | three probes, exec |
| 6 | rollingUpdate | maxSurge 1, maxUnavailable 0 |
| 7 | preStop command | `["sleep","5"]` |
| 8 | exec into Pod, GET localhost:8000/ready | `{"status":"ready"}` |
| 9 | `curl http://localhost:8080/api/info` | version task5 |
| 10 | loop during release | no FAILED |
| 11 | self-heal | back to 2/2 |
| 12 | `git log --oneline` | release + revert commits |
| 13 | `kubectl get pdb webapp-api -n webapp-stack` | MIN AVAILABLE 1, ALLOWED DISRUPTIONS 1 |
| 14 | `kubectl get nodes` | all Ready, none SchedulingDisabled |
| 15 | `curl http://localhost:8080/api/messages` | the default guestbook messages (you have no Task 3 messages, so these are the seeded ones) |

For check 8:

```bash
kubectl exec -n webapp-stack deploy/webapp-api -- python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8000/ready').read())"
```

## 10. Submission

In your `Kubernetes Course Tasks` repo, create `Task-5/` with:
- a link to your `webapp-gitops` repository,
- the chart files you changed (the whole `charts/webapp-stack` is safest),
- a `README.md` with screenshots: Argo CD UI (Synced/Healthy), the loop during
  the release, the self-heal, the drain.

## Notes / gotchas

- First deploy takes a few minutes: MySQL write creates the database (startup
  probe allows up to 3 min), replicas then copy from it and may restart once.
- `kubectl drain` evicts; the PDB makes it wait for the last ready Pod.
- Pods do not move back after `uncordon`; that is fine.
- If a replica Pod is stuck NotReady, check `kubectl logs deploy/mysql-read
  -n webapp-stack` for replication messages.
