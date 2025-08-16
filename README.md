# Overemployed Project

This repository contains three separate projects organized as git submodules:

## Project Structure

### 🌐 Frontend
- **Path**: `frontend/`
- **Repository**: [overemployed-frontend](https://github.com/Mathijs995/overemployed-frontend.git)
- **Description**: Frontend application built with Next.js

### 🤖 Agent Starter Python
- **Path**: `agent-starter-python/`
- **Repository**: [overemployed-agent](https://github.com/Mathijs995/overemployed-agent.git)
- **Description**: Python-based agent implementation

### ✨ Glow Prompt Nexus
- **Path**: `glow-prompt-nexus/`
- **Repository**: [glow-prompt-nexus](https://github.com/jakelumeo/glow-prompt-nexus.git)
- **Description**: Prompt management and visualization interface

## Getting Started

### Clone with Submodules

To clone this repository with all submodules:

```bash
git clone --recursive git@github.com:Mathijs995/overemployed.git
```

### Initialize Submodules (if already cloned)

If you've already cloned the repository without submodules:

```bash
git submodule init
git submodule update
```

### Update All Submodules

To update all submodules to their latest commits:

```bash
git submodule update --remote
```

### Working with Individual Projects

Each submodule is a separate git repository. To work on a specific project:

```bash
cd frontend/  # or agent-starter-python/ or glow-prompt-nexus/
# Make your changes
git add .
git commit -m "Your commit message"
git push origin main
```

Then update the main repository to point to the new commit:

```bash
cd ..  # Back to main repository
git add frontend/  # or the submodule you updated
git commit -m "Update frontend submodule"
git push origin main
```

## Development

Each project has its own development setup and requirements. Please refer to the individual README files in each submodule directory for specific setup instructions.
