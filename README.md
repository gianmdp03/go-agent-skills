# Go Agent Skills

![Agent Skills](https://img.shields.io/badge/Agent_Skills-Compatible-111827?style=flat-square)
![Go](https://img.shields.io/badge/Go-1.27.1-00ADD8?style=flat-square&logo=go&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PowerShell](https://img.shields.io/badge/Installers-PowerShell_%26_Bash-5391FE?style=flat-square)

> Two reusable **Agent Skills** compatible with Google Antigravity and any agent supporting the [Agent Skills specification](https://agentskills.io/specification) — focused on idiomatic **Go** backend engineering and safe **Spring Boot → Go** migrations.

## Included Skills

- **`go-backend`** — Design, implement, review, and harden idiomatic **Go 1.27.1** HTTP APIs and backend services. Emphasizes minimal justified architecture (no "Java disguised as Go"), safe PostgreSQL usage, security, concurrency, testing, and production readiness.
- **`spring-to-go`** — Structured **Spring Boot 4.1.1 → Go 1.27.1** migration workflow aimed at drop-in replacement with identical HTTP contracts, preserved business logic, and bidirectional PostgreSQL compatibility without altering existing schemas or migrating data. Runs across **four fixed phases**: Audit, Design, Incremental Migration, and Verification.

> `spring-to-go` explicitly depends on `go-backend`. Because the Agent Skills standard does not enforce automatic cross-skill dependencies, always install both folders together as siblings.

## Installation

### Windows (PowerShell)

```powershell
# Global (all projects)
.\install.ps1 -Scope Global

# Single workspace
.\install.ps1 -Scope Workspace -WorkspacePath 'C:\path\to\your-backend'
```

### Linux / macOS / WSL

```bash
./install.sh global
# or
./install.sh workspace /path/to/your-backend
```

Manual installation: copy both `go-backend` and `spring-to-go` into `%USERPROFILE%\.gemini\config\skills\` (global) or `<project>\.agents\skills\` (workspace). The installer never overwrites existing copies.

## Usage Prompts

**New Go backend:**
> Use the **go-backend** skill to build this Go 1.27.1 service with minimal domain-appropriate architecture, tests, and verification checks.

**Spring Boot to Go migration:**
> Use **spring-to-go** and its dependency **go-backend** to migrate this Spring Boot 4.1.1 service to Go 1.27.1 across its four mandatory phases while preserving HTTP contracts, auth, jobs, and existing PostgreSQL schema/data compatibility.

## Repository Structure

```text
go-agent-skills/
├── go-backend/      # Idiomatic Go backend engineering skill & scripts
├── spring-to-go/    # Four-phase Spring Boot -> Go migration skill
├── tests/           # Skill verification tests
├── install.ps1      # Windows installer
└── install.sh       # Unix installer
```
