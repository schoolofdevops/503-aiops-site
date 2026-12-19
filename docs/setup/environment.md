# Environment

This page takes you from a bare machine to a working lab: the tools installed, a container VM that is big enough, a `kind` cluster named `aiops` with the shop's images already pulled, and, if you want it, a coding agent that answers. When `make check-tools` says every line passes, you are lab-ready.

**Time:** about 30 minutes of your own work, once. The image pull in Step 4 adds about 13 minutes of waiting on a cold cache, and you can do other things while it runs.

## Which tools, and which versions

You need nine tools. The minimum is the version this course was validated on. Older versions may work, but we did not test them, so we do not promise them. Later modules may need newer tools, and each module says so when it does.

| Tool | What it is for | Probe | Minimum | Validated on |
|---|---|---|---|---|
| docker | runs containers, and so the cluster | `docker version --format '{{.Server.Version}}'` | any, running | 29.5.2 |
| kind | makes a Kubernetes cluster out of containers | `kind version` | 0.31.0 | 0.31.0 |
| kubectl | talks to the cluster | `kubectl version --client` | 1.30.1 | 1.30.1 |
| helm | installs the shop onto the cluster | `helm version --short` | 3.18.3 | 3.18.3 |
| uv | runs the Python tools of the course | `uv --version` | 0.6.14 | 0.6.14 |
| python | comes through uv | `uv run python --version` | 3.12 | 3.12.11 |
| jq | reads JSON on the command line | `jq --version` | 1.7 | 1.7.1 |
| duckdb | runs SQL on files, from M2 | `duckdb --version` | 2.0.1 | 2.0.1 |
| claude or codex | the coding agent, optional | `claude --version \|\| codex --version` | none | 2.1.332 or 0.174.0 |

The coding agent is optional. Without one, you follow the course on recorded runs, which is called the **replay-only** path. Everything you measure by hand still works.

Your machine also has to give the container VM enough room: 5 GiB of memory and 4 CPUs is what we recommend, and 4 GiB with 2 CPUs is the minimum. We measured the M1 stack, the shop plus the cluster, at about 2.1 GiB under load. From module 10 on, with Alertmanager, the alert receiver and an agent run all at once, the stack peaked at about 3.6 GiB, which is tight in a 4 GiB VM.

## Step 1: Install the tools

Pick your system. Run the commands in a terminal, one block at a time.

### macOS

You need [Homebrew](https://brew.sh), and `make`, which comes with the Xcode command line tools (`xcode-select --install`). Colima is the lightest way to get a Docker engine on a Mac, so this page shows it first.

```
brew install colima docker kind kubectl helm uv jq duckdb
colima start --cpu 4 --memory 5 --disk 40
```

If you prefer Docker Desktop, install it instead of Colima, then open Settings, then Resources, and set Memory to 5 GiB (4 GiB at the least) and CPUs to 4 (2 at the least).

```
brew install --cask docker
```

Next, a Python through uv, and one coding agent. Install Claude Code or Codex, not both, unless you want both.

```
uv python install 3.12
brew install --cask claude-code
brew install --cask codex
```

### Linux (Ubuntu or Debian)

Docker Engine first. The script is Docker's own installer. The last two commands let your user run `docker` without `sudo`.

```
sudo apt-get update && sudo apt-get install -y curl git make jq
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker "$USER" && newgrp docker
```

Then kind, kubectl and helm. `ARCH` is `amd64` on an Intel or AMD machine and `arm64` on an ARM machine, and the first line sets it for you.

```
ARCH=$(dpkg --print-architecture)
curl -Lo kind "https://kind.sigs.k8s.io/dl/v0.31.0/kind-linux-$ARCH"
sudo install -m 0755 kind /usr/local/bin/kind
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/$ARCH/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Then uv, Python, DuckDB and one coding agent. The DuckDB installer puts the program in `~/.duckdb/cli/latest`, so the second line adds that folder to your `PATH`.

```
curl -LsSf https://astral.sh/uv/install.sh | sh
curl https://install.duckdb.org | sh
echo 'export PATH="$HOME/.duckdb/cli/latest:$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
uv python install 3.12
curl -fsSL https://claude.ai/install.sh | bash
```

For Codex instead of Claude Code, use `npm install -g @openai/codex`, which needs Node.js.

The container VM is your Linux machine itself, so there is nothing to size. Check that it has 5 GiB of free memory and 4 CPUs (4 GiB and 2 CPUs at the least).

### Windows, through WSL2

Labs run inside WSL2. A PowerShell prompt is not a supported lab shell. In PowerShell, as administrator:

```
wsl --install -d Ubuntu
```

Restart when it asks, then open the Ubuntu app and create your user. Give WSL2 enough room by creating the file `C:\Users\<you>\.wslconfig` with these lines, then run `wsl --shutdown` in PowerShell and open Ubuntu again.

```
[wsl2]
memory=4GB
processors=4
```

Now follow the **Linux** commands above, inside Ubuntu. Docker Engine runs inside Ubuntu, so you do not need Docker Desktop. Keep the repository in your Ubuntu home folder (`~`), not under `/mnt/c`, because files on the Windows drive are slow and break file watching.

## Step 2: Get the labs and check the tools

Clone the labs repository under your home directory, and move into the lab folder. Every lab command in this course starts from here.

```
git clone https://github.com/schoolofdevops/503-aiops-labs.git
cd 503-aiops-labs/labs/aiops-lab
```

Now run the check. It prints each tool, the version it found, the minimum, and `PASS` or `FAIL`. It also checks the size of the container VM.

```
make check-tools
```

[ Expected output ]

```
tool           found        minimum      result
docker         29.5.2       any          PASS
kind           0.31.0       0.31.0       PASS
kubectl        1.30.1       1.30.1       PASS
helm           3.18.3       3.18.3       PASS
uv             0.6.14       0.6.14       PASS
python         3.12.11      3.12         PASS
jq             1.7.1        1.7          PASS
duckdb         2.0.1        2.0.1        PASS
claude         2.1.332      optional     PASS
codex          0.174.0      optional     PASS
VM memory      3904 MiB     >= 3.5 GiB   PASS
VM CPUs        2            >= 2         PASS
all required tools pass
```

Your versions can be newer, and that is fine. A line that says `FAIL` names what to do. If you have neither `claude` nor `codex`, the line reads `replay-only` and the check still passes. Fix every `FAIL`, then run the check again.

If you prefer to look at each tool by hand, these are the probes the check is built on. Each one must print a version and no error.

```
docker version --format '{{.Server.Version}}'
kind version
kubectl version --client
helm version --short
uv --version
uv run python --version
jq --version
duckdb --version
claude --version || codex --version
```

Module 9 installs one more download the first time it needs it: a headless Chromium browser, about 190 MB on disk and about 80 seconds to fetch, through `make browser-setup`. Nothing to do now.

## Step 3: Create the cluster

`make cluster` runs `kind create cluster --config shop/kind.yaml`. It makes a one-node Kubernetes cluster named `aiops` out of a container. It does nothing if the cluster is already there.

```
make cluster
```

On a new machine it prints kind's progress, ending with `Set kubectl context to "kind-aiops"`, and takes about a minute. If the cluster is already there, it prints this instead:

```
cluster aiops already exists
```

Check that kubectl talks to it.

```
kubectl get nodes
```

[ Expected output ]

```
NAME                  STATUS   ROLES           AGE    VERSION
aiops-control-plane   Ready    control-plane   155m   v1.35.0
```

Observe: one node, `aiops-control-plane`, with status `Ready`. The age on your screen will be small.

## Step 4: Pull the images once

`make prep` installs the shop onto the cluster and waits until all 14 pods are ready. That pulls every image onto the node, so the labs start fast. On a cold cache it takes about 13 minutes, mostly downloads. Run it and let it work.

```
make prep
```

Observe: `helm` prints a long block that includes `STATUS: deployed`, then a banner and a list of addresses. The banner is normal, and `STATUS: deployed` is in the middle, not at the end. The command ends with `kubectl get pods`, which lists 14 pods, each `Running` and `1/1` (flagd shows `2/2`).

If it stops with a timeout, run `make prep` again. It carries on from the images already pulled.

## Step 5: Check the agent, or choose replay-only

`make check-agent` makes one short call to `claude` (or to `codex`) and expects a valid JSON answer. It uses one tiny prompt, so the cost is a fraction of a cent on a metered key.

```
make check-agent
```

[ Expected output ]

```
asking claude for one small JSON reply (up to 90 s)...
PASS  claude answered with valid JSON: {"ok": true}
```

If you have neither tool, it prints this and exits cleanly:

```
replay-only: no claude or codex found. The labs that call an agent will use recorded runs.
```

If it prints `FAIL`, the agent is installed but not signed in. Run `claude` (or `codex`) once by hand, sign in, and try again. Or stay on replay-only. Nothing in M1 needs a live agent.

## You are ready when

- `make check-tools` ends with `all required tools pass`.
- `kubectl get pods -n shop` shows 14 pods `Running`.
- `make check-agent` prints `PASS` or `replay-only`.

Do not start Module 1 before all three are true.

## Troubleshooting

These are the failures learners actually hit. Check here before asking for help.

:::warning[Cannot connect to the Docker daemon]

If `docker` says it cannot connect, the container engine is not running. On a Mac start it with `colima start --cpu 4 --memory 5`, or open Docker Desktop. On Linux run `sudo systemctl start docker`. Wait until `docker version` prints a server version, then run the check again. If two engines are installed, quit the one this course does not use.

:::

:::warning[Cluster creation fails or times out: check where you cloned]

If your engine runs in a light VM (Colima, Docker Desktop, WSL2), only some host folders are shared into it. Your home directory almost always is, and `/tmp` often is not. Clone under your home directory and run `make cluster` again.

:::

:::warning[A stale binary hides the one you installed]

An older copy in `/usr/local/bin` can come first on your `PATH`. Check with `which -a kind`. If the new one is not first, put its folder first (on Apple Silicon, `export PATH="/opt/homebrew/bin:$PATH"`) and add that line to your shell file.

:::

:::warning[Pods stay Pending, or the shop is very slow]

The container VM is too small. Run `make check-tools` and read the two VM lines. On a Mac, `colima stop` and then `colima start --cpu 4 --memory 5`. On Docker Desktop, raise Memory and CPUs in Settings, then Resources.

:::

:::warning[Linux and WSL2: too many open files]

File-watching tools can run out of inotify watches (`ENOSPC: System limit for number of file watchers reached`). Raise the limit:

```
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

:::

## Summary

You installed the toolchain, checked it against the minimums, created the `aiops` cluster, pulled the shop's images, and decided between a live agent and replay-only. Module 1 starts from exactly this state.
