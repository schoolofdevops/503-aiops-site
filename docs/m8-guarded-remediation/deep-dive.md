# Deep Dive: Remediation by Pull Request and GitOps

The lab fixed the shop with a live action: a runbook that changes the cluster, behind a gate. That is right when the fix is urgent and the state lives in the cluster. It is wrong when the cluster is built from Git. Part 2 shows the other path: the agent proposes the fix as a reviewed commit, and the normal deployment path applies it. It uses a small local Git repository as the stand-in for the team's manifests, so it needs no GitOps controller.

:::info[Where this picks up]

This page needs the `labs/aiops-lab` folder, `git`, and a working `kubectl` context for one read. It does not need your lab results. If you ran Part B of the lab, the cluster may be healthy or still on the bad release; both are fine, and the comparison in section 3 tells you which. Every command is safe to run again, and none changes the cluster.

```bash
cd 503-aiops-labs/labs/aiops-lab
```

:::

## 1 — Why a live fix leaves the repository wrong

Think of a restaurant's master recipe book. A cook fixes tonight's dish by adding salt by hand. Tomorrow another cook follows the book, and the dish is wrong again. The hand fix was real, and it was also invisible. A live runbook does the same to a cluster that a controller syncs from Git: the next sync restores what Git says, or flags the cluster as out of sync and waits for someone to notice.

So the choice between a runbook and a pull request is a choice about where the truth lives. If the cluster is the truth (a flag, a replica count during an incident, a pod restart), a gated runbook is right. If Git is the truth, the fix belongs in Git, and the runbook would only create **drift**: the cluster differs from Git, and nothing records why.

```mermaid
flowchart LR
  A[Agent: diagnoses] --> D{Where is the truth?}
  D -- the cluster --> R[Runbook through the gate]
  D -- Git --> B[Agent: branch + revert commit]
  B --> H[Person reviews and merges]
  H --> S[Sync applies the change]
  R --> V[Verify]
  S --> V
```

## 2 — A release that is a commit

Build the stand-in repository. It holds one file, the `RELEASE` setting of `product-catalog`, with two commits: release 1.30, then release 1.31, which is the bad one.

```bash
rm -rf runs/m8/gitops && mkdir -p runs/m8/gitops && cd runs/m8/gitops && git init -q -b main
printf 'RELEASE=1.30\n' > product-catalog.env && git add product-catalog.env && git -c user.name=team -c user.email=team@example.com commit -q -m "release 1.30"
printf 'RELEASE=1.31\n' > product-catalog.env && git -c user.name=team -c user.email=team@example.com commit -q -am "release 1.31 with the inventory sync job"
git log --oneline
```

[ Expected output ]
```text
6b7b67e release 1.31 with the inventory sync job
f7bc3dc release 1.30
```

The log shows two commits. This is the same history the change ledger holds for the cluster, but in the place where a reviewer and a sync controller look.

## 3 — The agent proposes, a person disposes

The fix for a bad release in Git is a **revert commit** on a new branch. An agent may create the branch and the commit. It may not merge: the merge is the approval, and it belongs to a person or a protected-branch rule. Run what the agent would run.

```bash
git switch -q -c fix/revert-release-1.31
git -c user.name=agent -c user.email=agent@example.com revert --no-edit HEAD
git diff main fix/revert-release-1.31
```

[ Expected output ]
```text
[fix/revert-release-1.31 39923b0] Revert "release 1.31 with the inventory sync job"
 Date: Fri Dec 18 19:17:45 2026 +0530
 1 file changed, 1 insertion(+), 1 deletion(-)
diff --git a/product-catalog.env b/product-catalog.env
index 186b85a..0a5ad14 100644
--- a/product-catalog.env
+++ b/product-catalog.env
@@ -1 +1 @@
-RELEASE=1.31
+RELEASE=1.30
```

The diff is the whole change, and a reviewer reads it in seconds: one line of `RELEASE` goes back. Compare this with the dry-run of the lab. Both show the exact change before approval. The pull request also leaves a commit, a reviewer and a place to discuss, which a ledger entry does not.

Now compare Git's main branch with the live Deployment. This is the drift check, and it only reads. Commit ids and dates in the earlier blocks are those of the captured run; yours differ.

```bash
git switch -q main
kubectl set env deployment/product-catalog -n shop --list | grep -E '^RELEASE=' | diff product-catalog.env - && echo "the cluster matches main"
```

[ Expected output ]
```text
1d0
< RELEASE=1.31
```

Observe: `diff` printed `1d0` and `< RELEASE=1.31`: main says the release is 1.31 and the live Deployment has no `RELEASE` setting at all, because the lab's rollback removed it. That difference is drift, and it is what a pull request avoids: the cluster was fixed by a live runbook and Git still says the bad release. If your cluster never ran `make slow-release`, or you rolled back by hand, the output can differ. On a cluster still running release 1.31 you would see `the cluster matches main`, nothing has drifted. Leave the repository where it is. Run `cd ../../..` to return to `aiops-lab`.

## 4 — Choosing between the two

A rollback runbook and a pull request are not rivals. They answer different questions, and the registry can say which one applies.

| Question | Runbook through the gate | Pull request |
| --- | --- | --- |
| Where does the desired state live? | In the cluster | In Git |
| How fast does it act? | Minutes | As fast as review and sync |
| What does it leave behind? | A ledger entry and an audit record | A commit, a review and a diff |
| What can go wrong? | Drift from Git | A slow fix during an incident |
| Who approves? | A person, bound to the parameters | A reviewer, or a branch rule |

A common design uses both: the runbook stops the damage now (a flag off, a rollback), and the agent opens a pull request that makes the same change in Git, so the next sync agrees with the cluster.

:::tip[Where you will use this]

- **A live fix is invisible to Git.** **Use it when:** your cluster syncs from a repository and an incident fix is a live action: open the matching commit the same day, or the next sync undoes the fix.
- **The agent may propose, never merge.** **Use it when:** you let an agent write to a repository: give it a branch and a pull request, protect the main branch, and keep the merge with a person.
- **A diff is the cheapest dry-run.** **Use it when:** an approver must read a change quickly: show a `git diff` or `kubectl diff`, not a paragraph about it.
- **Drift is a check, not a feeling.** **Use it when:** after any live fix, compare the live state with Git, and write down a difference you chose to keep.

:::

## Sources

- [Argo CD documentation: automated sync and self-heal](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Git documentation: git revert](https://git-scm.com/docs/git-revert)
