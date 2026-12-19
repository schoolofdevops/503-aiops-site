# Prerequisites

Before you start **AIOps for Enterprises**, make sure both you and your machine are ready. This page covers what you should already know, what hardware you need, and where the labs live. The next page, [Environment](environment.md), installs and checks every tool.

## What you should already know

This course is written for tech team leads, software engineers, AIOps engineers and DevOps engineers, at all levels. You should be comfortable with:

- The Linux or macOS command line.
- Basic Kubernetes: pods, deployments and services, and the commands `kubectl get`, `kubectl describe` and `kubectl logs`. M1 also uses `kubectl rollout restart` and `kubectl rollout status`, and each one is explained where it first appears.
- Reading a short Python script and a SQL query.

You do not need a machine learning background, and you do not need experience of being on call. This is an operations course: M1 explains what an incident is, what on-call means and what an SRE (site reliability engineer) does, before it asks you to fix one.

## System requirements

Every lab runs on your own machine unless a module says otherwise.

| Requirement | Minimum | Recommended |
|---|---|---|
| RAM | 8 GB, with the container VM set to at least 4 GiB (5 GiB recommended) | 16 GB |
| CPU | 4 cores, with 2 given to the container VM | 8 cores, with 4 given to the VM |
| Free disk | 15 GB | 40 GB |
| OS | macOS 13 or newer, Windows 10 or 11 with WSL2, or a recent Linux (Ubuntu 22.04 or newer, Fedora 39 or newer) | |

The container VM is the small Linux machine that runs your containers. The shop and the cluster used about 2.1 GiB of it under load in module 1, and the full stack of modules 10 to 12 peaked at about 3.6 GiB, so set it to 5 GiB if your machine allows. A busy laptop with a 2-CPU VM works, but the shop answers slowly, and 4 CPUs is noticeably better.

Apple Silicon (arm64) and Intel or AMD (amd64) are both supported. On Windows, labs run inside WSL2. A PowerShell prompt is not a supported lab shell.

## Get the course repo

All labs live in one repository. Clone it under your home directory.

```
git clone https://github.com/schoolofdevops/503-aiops-labs.git
cd 503-aiops-labs/labs/aiops-lab
```

:::warning[Labs run from labs/aiops-lab]

The commands in the M1 lab, and in every lab after it, run from the `labs/aiops-lab` folder of the clone. That is the folder with the `Makefile` and the `bin/` scripts. From the top of the repository, `make` will answer `No rule to make target`, so run `cd labs/aiops-lab` first. Each lab page opens with that `cd`.

:::

:::warning[Clone under your home directory]

If your container engine runs in a light VM (Colima, Docker Desktop, WSL2), only some folders of your computer are shared into it. Your home directory almost always is, and `/tmp` and system paths often are not. A repository outside the shared folders can make cluster creation fail with a timeout, because a mounted file silently becomes an empty folder inside the VM.

:::

## What is in the repo

```text
503-aiops-labs/
└── labs/
    ├── aiops-lab/        the project you grow, module by module
    │   ├── Makefile      short names for the commands: make cluster, make prep, make check-tools
    │   ├── bin/          small scripts: try-checkout, fault, baseline, restart-on-errors
    │   ├── shop/         the cluster file, the chart and the load profile for the shop
    │   ├── telemetry/    the collector and observability settings, used from M2
    │   ├── runs/         recorded agent runs, and logs from your own runs
    │   └── evals/        your measurements, such as the manual baseline you record in M1
    ├── m1/               the checks for module 1
    └── skills/           the practices the agent follows, from the later modules
```

Later modules add files to `aiops-lab/`, and each lab says when it does.

## Next step

Go to [Environment](environment.md) to install the toolchain, create the cluster and run the checks. Do not start Module 1 until `make check-tools` passes.
