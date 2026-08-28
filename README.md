# HomeLab DevOps

A personal HomeLab focused on hands-on learning in DevOps, containerization, infrastructure automation, observability, security, self-hosted services, and local artificial intelligence.

This repository serves as the project's technical documentation, progress log, and public portfolio. It will evolve as new technologies, services, operational practices, and architectural decisions are introduced.

## Project Overview

The project has two main areas:

1. **DevOps and multimedia infrastructure:** building a reproducible platform for self-hosted applications, media management, monitoring, backups, and automation.
2. **Local LLM platform:** deploying and operating a Large Language Model as a real workload using DevOps practices.

The goal is not merely to install tools or run services. Every component should be understood, implemented, verified, diagnosed, documented, and eventually automated.

## Objectives

The HomeLab is intended to provide practical experience in:

- Linux system administration;
- containers, images, networks, and persistent storage;
- self-hosted multimedia services;
- configuration and Infrastructure as Code;
- Git and GitHub workflows;
- CI/CD pipelines;
- metrics, logs, dashboards, and observability;
- backup and recovery strategies;
- security and secrets management;
- operational automation;
- local LLM deployment and inference;
- troubleshooting and technical documentation.

## Current Architecture

```text
Physical Computer
└── Windows 10
    └── WSL2
        └── Ubuntu 26.04 LTS
            ├── Docker Engine
            ├── Git
            └── HomeLab Repository
```

### Component Responsibilities

- **Windows 10:** host operating system.
- **WSL2:** provides an integrated Linux environment through lightweight virtualization.
- **Ubuntu 26.04 LTS:** Linux environment used to manage containers, tools, services, and configuration.
- **Docker Engine:** container runtime used to execute HomeLab workloads.
- **Git:** version control system for project files and documentation.
- **GitHub:** platform for publishing the portfolio, tracking its evolution, and supporting future CI/CD workflows.

The architecture will expand as networking, persistent storage, multimedia applications, observability, automation, and local AI services are introduced.

## Learning Methodology

The project follows an incremental learning process:

```text
Theory
   ↓
Practice
   ↓
Verification
   ↓
Analysis
   ↓
Understanding
   ↓
Automation
```

Each component is introduced by answering:

- What problem does it solve?
- How does it work?
- What alternatives exist?
- Why was this option selected?
- How does it communicate with other components?
- What result should be expected?
- How can the result be verified?
- How can failures be diagnosed?
- How can the implementation become reproducible?

This repository documents both successful results and the reasoning, verification, and troubleshooting behind them.

## Current Status

The initial environment preparation has reached the following state:

- [x] Windows 10 configured as the host operating system.
- [x] WSL2 enabled.
- [x] Ubuntu 26.04 LTS installed.
- [x] Docker Engine installed.
- [x] Local Git repository created in `~/homelab`.
- [x] Default branch configured as `main`.
- [x] Initial commit created.
- [x] GitHub CLI installed and authenticated.
- [x] Local repository verified with a clean working tree.
- [x] Decision made to publish the project as a public portfolio.
- [x] Update this README.
- [ ] Create the public GitHub repository.
- [ ] Configure the `origin` remote.
- [ ] Perform the first push.
- [ ] Verify Docker Compose.

## Project Architecture

The intended architecture will evolve progressively toward:

```text
HomeLab
│
├── Base Infrastructure
│   ├── Linux
│   ├── Docker
│   ├── Networking
│   └── Persistent Storage
│
├── Multimedia Platform
│   ├── Jellyfin
│   ├── qBittorrent
│   ├── Radarr
│   ├── Sonarr
│   ├── Prowlarr
│   └── MKV Processing Automation
│
├── Local AI Platform
│   ├── Inference Runtime
│   ├── Local LLM
│   ├── Web Interface
│   └── Model and Application Storage
│
├── Reverse Proxy
│
├── Observability
│   ├── Metrics
│   ├── Logs
│   └── Dashboards
│
├── Backups and Recovery
│
├── Security
│
└── Automation and Infrastructure as Code
```

This is a target architecture rather than a list of components to install immediately. Each element will be introduced only after its purpose, dependencies, alternatives, and operational impact are understood.

## Technology Roadmap

| Area | Technologies or practices | Status |
|---|---|---|
| Host platform | Windows 10, WSL2, Ubuntu 26.04 LTS | Operational |
| Containers | Docker Engine | Installed |
| Local orchestration | Docker Compose | Next step |
| Version control | Git and GitHub | In progress |
| Multimedia streaming | Jellyfin | Planned |
| Download management | qBittorrent | Planned |
| Media management | Radarr, Sonarr, Prowlarr | Planned |
| Media automation | Automated MKV processing | Planned |
| Local AI runtime | Ollama, llama.cpp, vLLM, or another justified option | To be evaluated |
| Local language model | Qwen, Llama, Mistral, or another suitable model | To be evaluated |
| AI user interface | Open WebUI or another justified option | Planned |
| Reverse proxy | To be evaluated | Planned |
| Infrastructure as Code | Ansible and declarative configuration | Planned |
| CI/CD | Automated validation and deployment pipelines | Planned |
| Observability | Prometheus and Grafana | Planned |
| Backups | Automated backups and restoration testing | Planned |
| Security | Secrets management, permissions, and hardening | Planned |
| Automation | Reproducible scripts and operational workflows | Planned |

# Part 1 — DevOps and Multimedia HomeLab

The original HomeLab is designed to operate real self-hosted services while developing practical DevOps skills.

Its functional goals include:

- downloading movies and TV series;
- organizing multimedia files and metadata;
- providing local media streaming;
- automating repetitive media-management tasks;
- monitoring services and infrastructure;
- securing exposed components;
- creating reproducible configurations;
- introducing CI/CD and Infrastructure as Code;
- implementing backup and recovery procedures.

## Multimedia Platform Roadmap

### Foundation

- [x] Prepare Windows 10 and WSL2.
- [x] Install Ubuntu 26.04 LTS.
- [x] Install Docker Engine.
- [x] Initialize the local Git repository.
- [x] Configure GitHub CLI.
- [ ] Publish the repository on GitHub.
- [ ] Verify Docker Compose.
- [ ] Define the initial repository structure.
- [ ] Add `.gitignore` and safe example configuration files.

### Container Platform

- [ ] Define Docker networks.
- [ ] Define persistent volumes and storage locations.
- [ ] Create reproducible Docker Compose configurations.
- [ ] Add container health checks.
- [ ] Document service dependencies.
- [ ] Verify service-to-service communication.

### Multimedia Services

- [ ] Deploy Jellyfin.
- [ ] Deploy qBittorrent.
- [ ] Deploy Radarr.
- [ ] Deploy Sonarr.
- [ ] Deploy Prowlarr.
- [ ] Integrate and verify the multimedia workflow.
- [ ] Implement automated MKV processing.
- [ ] Document operational and recovery procedures.

# Part 2 — Local LLM Platform

The second part of the project focuses on running and operating a local Large Language Model using DevOps practices.

The goal is not simply to create a local chatbot. The LLM will be treated as a real infrastructure workload involving:

- deployment;
- containers;
- networking;
- APIs;
- persistent storage;
- configuration;
- resource management;
- observability;
- security;
- automation;
- CI/CD;
- Infrastructure as Code;
- troubleshooting;
- ongoing service operation.

## Target LLM Architecture

```text
Client
   ↓
Web Interface or API
   ↓
Inference Runtime
   ↓
Local Model
   ↓
CPU or GPU
   ↓
RAM or VRAM
```

A future container-based implementation could resemble:

```text
Ubuntu Host
└── Docker Engine
    │
    ├── Inference Runtime Container
    │   ├── Model Runtime
    │   └── Access to Persisted Models
    │
    ├── Web Interface Container
    │
    ├── Internal Docker Network
    │
    └── Persistent Volumes
```

The initial runtime may be Ollama, but it will be compared with alternatives such as `llama.cpp` and vLLM before a final decision is made.

The first model may come from the Qwen, Llama, or Mistral families, depending on the available hardware and operational requirements.

## LLM Learning Goals

Concepts will be introduced progressively before they are required in practice:

- Artificial Intelligence, Machine Learning, and Deep Learning;
- Large Language Models;
- models, parameters, and weights;
- local models versus cloud-hosted models;
- training versus inference;
- model sizes such as 3B, 7B, 8B, 14B, 32B, and 70B;
- CPU versus GPU inference;
- RAM versus VRAM;
- quantization;
- tokens and context windows;
- temperature and generation parameters;
- inference runtimes;
- APIs and inference servers;
- the responsibilities of the model, runtime, and user interface.

The project will initially run pretrained models for inference. Training a model is outside the first implementation scope.

## Runtime and Model Selection Criteria

Technologies will not be selected only because they are popular. Alternatives will be compared according to:

- available CPU and GPU resources;
- system RAM and GPU VRAM;
- supported model formats;
- inference performance;
- resource consumption;
- Docker support;
- persistence requirements;
- operational complexity;
- documentation quality;
- maintenance requirements;
- security considerations;
- educational value for DevOps.

Examples of planned comparisons include:

```text
Ollama
vs
llama.cpp
vs
vLLM
```

and:

```text
Qwen
vs
Llama
vs
Mistral
```

## LLM Platform Roadmap

### Architecture and Hardware

- [ ] Understand the minimum architecture required for local inference.
- [ ] Document the complete request flow.
- [ ] Inspect the HomeLab CPU, RAM, GPU, and VRAM.
- [ ] Determine realistic model sizes for the available hardware.
- [ ] Document performance and resource constraints.

### Initial Inference

- [ ] Compare inference runtime alternatives.
- [ ] Select and document the first runtime.
- [ ] Compare candidate model families and quantizations.
- [ ] Select the first local model.
- [ ] Run a minimal inference test.
- [ ] Verify resource usage and response generation.
- [ ] Document the first benchmark and findings.

### Containerized Operation

- [ ] Deploy or manage the inference runtime with Docker.
- [ ] Persist model files outside disposable containers.
- [ ] Document what runs on the host and inside each container.
- [ ] Define ports and internal networking.
- [ ] Add health checks.
- [ ] Manage the platform with Docker Compose.
- [ ] Verify recreation without losing models or application data.

### User Interface and Access

- [ ] Evaluate Open WebUI and possible alternatives.
- [ ] Deploy the selected interface.
- [ ] Connect the interface to the inference runtime.
- [ ] Verify communication through the internal Docker network.
- [ ] Evaluate a reverse proxy.
- [ ] Secure access to the platform.

### Operations and Automation

- [ ] Collect runtime and infrastructure metrics.
- [ ] Centralize relevant logs.
- [ ] Create Grafana dashboards.
- [ ] Document troubleshooting procedures.
- [ ] Automate deployment and configuration.
- [ ] Add CI/CD validation.
- [ ] Manage the platform through Infrastructure as Code.
- [ ] Define backup and restoration procedures.

## Future HomeLab and LLM Integration

The local LLM will initially operate as an independent HomeLab service. It will only be integrated with other components after the basic platform is stable and observable.

A core design principle is:

```text
Problem with clear and deterministic rules
                 ↓
      Traditional script or automation

Problem requiring interpretation of ambiguous data
                 ↓
                 LLM
```

An LLM should not replace a deterministic solution when a normal script or rule-based process is more reliable, maintainable, and predictable.

### Possible Administrative Use Cases

- summarize the state of running services;
- help identify failed containers;
- interpret system and application logs;
- explain storage or resource alerts;
- assist with incident analysis.

### Possible Multimedia Use Cases

- interpret complex filenames;
- analyze ambiguous metadata;
- identify audio or subtitle tracks;
- query the media library using natural language;
- detect potentially missing content;
- assist with Jellyfin or FFmpeg troubleshooting.

### Possible DevOps Use Cases

```text
Docker Logs
     ↓
Local LLM
     ↓
Incident Analysis
```

```text
Prometheus Alert
       ↓
Local LLM
       ↓
Explanation and Troubleshooting Assistance
```

```text
CI/CD Pipeline Failure
          ↓
         Logs
          ↓
      Local LLM
          ↓
     Failure Analysis
```

These integrations are future experiments and will not be implemented before the local LLM platform is operational, persistent, secure, and observable.

# Shared DevOps Roadmap

## Infrastructure and Automation

- [ ] Introduce Ansible.
- [ ] Convert manual procedures into declarative configuration.
- [ ] Parameterize environment-specific values.
- [ ] Version operational scripts.
- [ ] Add automatic configuration validation.
- [ ] Implement CI/CD pipelines.

## Observability

- [ ] Deploy Prometheus.
- [ ] Deploy Grafana.
- [ ] Collect infrastructure and application metrics.
- [ ] Create HomeLab dashboards.
- [ ] Review and centralize relevant logs.
- [ ] Document diagnostic procedures.

## Resilience and Security

- [ ] Design a backup strategy.
- [ ] Automate backups.
- [ ] Test restoration procedures.
- [ ] Review permissions and service exposure.
- [ ] Improve secrets management.
- [ ] Document recovery procedures.
- [ ] Apply progressive security hardening.

## Repository Security

This project is intended to be published as a public portfolio. All committed content must therefore be treated as publicly visible.

The following must not be committed:

- passwords, tokens, or credentials;
- real `.env` files;
- private keys;
- sensitive certificates;
- secret directories;
- authentication files;
- information that provides access to the infrastructure;
- private environment-specific configuration.

The repository may contain files such as `.env.example` with variable names and safe placeholder values, but never real credentials.

```text
Reproducible configuration  → versioned
Documentation               → versioned
Safe example files          → versioned
Real credentials            → not versioned
Secrets                     → not versioned
Private environment data    → not versioned
```

> Adding a file to `.gitignore` prevents Git from tracking an untracked file. It does not remove sensitive information from previous commits. If a secret is committed, the credential must be rotated and the repository history must be reviewed.

## Portfolio Skills Demonstrated

As the HomeLab evolves, it will demonstrate practical experience in:

- Linux administration;
- containerization and Docker Compose;
- storage and networking;
- Git and GitHub;
- architecture design;
- self-hosted service operation;
- Infrastructure as Code;
- automation;
- CI/CD;
- metrics, logging, and observability;
- security and secrets management;
- backups and disaster recovery;
- local LLM deployment and inference;
- AI workload resource management;
- API and service integration;
- troubleshooting;
- technical documentation.

## Project Evolution

Every major implementation will document:

- the problem being solved;
- the relevant technical concepts;
- considered alternatives;
- the selected solution and its trade-offs;
- the implemented configuration;
- expected results;
- verification procedures;
- errors and troubleshooting;
- security implications;
- future improvements.

The final result will show not only what was built, but also how the system works, why each decision was made, and how the infrastructure can be operated and improved.
