# My configuration for frontend development and backend development

As a frontend developer, I use the following primary tools:

- [Zed](https://zed.dev/) as my primary code editor.
- [Node.js](https://nodejs.org/) for running JavaScript applications.
- [nvm](https://github.com/nvm-sh/nvm) for managing nodejs versions.
- [Yarn](https://yarnpkg.com/) for managing JavaScript packages.
- [Git](https://git-scm.com/) for version control.
- [GitHub](https://github.com/) for hosting my code.
- [Docker](https://www.docker.com/) for containerizing my applications.
- [SonarQube](https://www.sonarqube.org/) for continuous code quality and security analysis.
- [Tailscale](https://tailscale.com/) for secure remote access and networking.

And some bonus :

- autodeploy your frontend to [Surge.sh](https://surge.sh/)
- configure your IA with AGENTS.md file

For :

- home development
- remote development, Tailscale will ease remote access and networking.

**This setup can run entirely locally without any cloud requirements.**

## Zed

> Zed is a next-generation code editor designed for high-performance collaboration with humans and AI.

Integrated IA from Zed provider or from your local AI Server.

I choose Zed over other editors because of its responsiveness.

## Installation

- Docker
- Docker MCP
- Zed

## IA home server

### Building an Arch Linux AI Server with Ollama in Docker

For local AI capabilities, I run Ollama in a Docker container based on Arch Linux. This provides a lightweight, customizable environment for serving language models.

#### Prerequisites

- Docker installed and running
- At least 8GB of RAM (16GB+ recommended for larger models)
- 10GB+ of free disk space

#### Step 1: Create the Dockerfile

Create a new directory for your AI server and add this `Dockerfile`:

```dockerfile
FROM archlinux:latest

# Update system and install dependencies
RUN pacman -Syu --noconfirm && \
    pacman -S --noconfirm \
    curl \
    git \
    base-devel \
    python \
    python-pip

# Install Ollama
RUN curl -fsSL https://ollama.com/install.sh | sh

# Expose Ollama's default port
EXPOSE 11434

# Create volume for model storage
VOLUME ["/root/.ollama"]

# Set environment variables
ENV OLLAMA_HOST=0.0.0.0

# Start Ollama server
CMD ["ollama", "serve"]
```

#### Step 2: Build the Docker Image

```bash
docker build -t archlinux-ollama .
```

#### Step 3: Run the Ollama Container

```bash
docker run -d \
  --name ollama-server \
  -p 11434:11434 \
  -v ollama_data:/root/.ollama \
  --restart unless-stopped \
  archlinux-ollama
```

#### Step 4: Pull and Test Models

Once the container is running, pull your desired models:

```bash
# Pull a model (e.g., llama2, codellama, mistral)
docker exec -it ollama-server ollama pull llama2

# Test the model
docker exec -it ollama-server ollama run llama2 "Hello, how are you?"
```

#### Step 5: Configure Zed to Use Local Ollama

In Zed's settings, configure the assistant to use your local Ollama instance:

```json
{
  "assistant": {
    "version": "2",
    "provider": {
      "name": "ollama",
      "api_url": "http://localhost:11434",
      "model": "llama2"
    }
  }
}
```

#### Managing the AI Server

Common Docker commands for managing your Ollama server:

```bash
# View logs
docker logs -f ollama-server

# List available models
docker exec ollama-server ollama list

# Stop the server
docker stop ollama-server

# Start the server
docker start ollama-server

# Remove a model to save space
docker exec ollama-server ollama rm model_name
```

With this setup, you have a fully functional local AI server that integrates seamlessly with Zed, providing AI assistance without relying on cloud services.

#### Step 6: Advanced Zed Configuration for Ollama

To fully leverage your local AI server in Zed, here are additional configuration options:

**Complete Zed settings.json for Ollama integration:**

```json
{
  "assistant": {
    "version": "2",
    "provider": {
      "name": "ollama",
      "api_url": "http://localhost:11434",
      "model": "llama2",
      "max_tokens": 4096,
      "temperature": 0.7
    },
    "enabled": true,
    "button": true,
    "inline_alternatives": true
  },
  "features": {
    "inline_completion_provider": "ollama"
  },
  "ollama": {
    "api_url": "http://localhost:11434",
    "low_speed_timeout": 30,
    "models": {
      "llama2": {
        "max_tokens": 4096,
        "keep_alive": "5m"
      },
      "codellama": {
        "max_tokens": 8192,
        "keep_alive": "10m"
      }
    }
  }
}
```

#### Step 7: Using Multiple Models for Different Tasks

Configure Zed to use different models for specific tasks:

```json
{
  "languages": {
    "JavaScript": {
      "assistant": {
        "model": "codellama:13b-code"
      }
    },
    "Python": {
      "assistant": {
        "model": "codellama:python"
      }
    },
    "Markdown": {
      "assistant": {
        "model": "llama2:7b"
      }
    }
  }
}
```

#### Step 8: Remote Access via Tailscale

To access your Ollama server from Zed on other devices through Tailscale:

1. Install Tailscale on your AI server:

```bash
docker exec -it ollama-server pacman -S --noconfirm tailscale
docker exec -it ollama-server systemctl enable --now tailscaled
docker exec -it ollama-server tailscale up
```

2. Get your Tailscale IP:

```bash
docker exec -it ollama-server tailscale ip -4
```

3. Update Zed configuration on remote machines to use the Tailscale IP:

```json
{
  "assistant": {
    "provider": {
      "api_url": "http://100.x.x.x:11434"
    }
  }
}
```

#### Step 9: Performance Optimization

For optimal performance with Zed and Ollama:

```json
{
  "assistant": {
    "provider": {
      "name": "ollama",
      "api_url": "http://localhost:11434",
      "model": "llama2",
      "options": {
        "num_predict": 256,
        "num_ctx": 2048,
        "num_batch": 512,
        "num_gpu": 1,
        "main_gpu": 0,
        "low_vram": false
      }
    }
  }
}
```

#### Step 10: Custom Keybindings for AI Features

Add these keybindings to your Zed configuration for quick AI access in the keymap file:

```json
{
  "bindings": {
    "alt-shift-a": "agent::NewThread",
    "alt-shift-i": "assistant::InlineAssist"
  }
}
```

## Zed Configuration

### Setting up Docker MCP with Zed

Docker MCP (Model Context Protocol) allows Zed to interact with Docker containers directly from the editor. Follow these steps to configure the integration:

#### Step 1: Install Docker MCP Server

First, ensure Docker is running on your system, then install the Docker MCP server with docker desktop.

<img src="./docker-mcp.png" alt="docker-mcp" width="400"/>

#### Step 2: Configure MCP in Zed Settings

Open Zed's settings by pressing `Cmd+,` (Mac) or `Ctrl+,` (Linux/Windows) and add the MCP configuration:

```json
{
  "context_servers": {
    "MCP_DOCKER": {
      "source": "custom",
      "enabled": true,
      "command": "docker",
      "args": ["mcp", "gateway", "run"]
    }
  }
}
```

Add any custom context servers with Docker, tools will be automatically discovered and added to the context menu.

#### Step 3: Verify MCP Connection

Open the Assistant panel in Zed and check that the Docker MCP server is connected.

#### Step 4: Test Docker Integration

You can now use natural language to interact with Docker. Try these commands in the Assistant panel:

- "List all running containers"
- "Show Docker images"
- "Create a new container from nginx:latest"

With this setup, you'll have seamless Docker integration in Zed, allowing you to manage containers, images, and Docker resources directly from your editor.

### Tailscale Setup on Development Machine

To enable secure remote access to your development environment and AI server, install Tailscale on your main development machine:

#### Installation

**On Arch Linux:**

```bash
sudo pacman -S tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
```

#### Configuration

1. Authenticate with Tailscale:

```bash
sudo tailscale up
```

2. Get your machine's Tailscale IP:

```bash
tailscale ip -4
```

3. Enable MagicDNS for easier access (optional):

```bash
sudo tailscale up --accept-dns=true
```

#### Accessing Your Development Environment Remotely

Once Tailscale is installed on both your development machine and any remote devices:

1. **Direct SSH access:**

```bash
ssh username@your-tailscale-ip
```

2. **Access local development servers:**
   - Your local dev servers (e.g., on port 3000) are accessible at `http://your-tailscale-ip:3000`
   - No port forwarding or firewall configuration needed

3. **Zed Remote Development:**
   Configure Zed to connect to your development machine via Tailscale IP for remote coding sessions.

#### Security Benefits

- End-to-end encrypted connections
- No exposed ports to the public internet
- Access control through Tailscale admin console
- Works behind NAT and firewalls

## SonarQube Setup on Server

### Installing SonarQube with Docker

SonarQube provides continuous code quality and security analysis for your projects. Here's how to set it up on your development server:

#### Prerequisites

- Docker and Docker Compose installed
- At least 4GB of RAM (8GB recommended)
- PostgreSQL database (we'll use Docker for this too)

#### Step 1: Create Docker Compose Configuration

Create a directory for SonarQube and add this `docker-compose.yml`:

```yaml
version: "3"

services:
  sonarqube:
    image: sonarqube:community
    depends_on:
      - db
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
    ports:
      - "9000:9000"
    restart: unless-stopped

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
      POSTGRES_DB: sonar
    volumes:
      - postgresql:/var/lib/postgresql
      - postgresql_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
  postgresql:
  postgresql_data:
```

#### Step 2: System Requirements

Before starting SonarQube, configure system limits:

```bash
# Increase virtual memory
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072

# Make changes persistent
echo "vm.max_map_count=524288" | sudo tee -a /etc/sysctl.conf
echo "fs.file-max=131072" | sudo tee -a /etc/sysctl.conf
```

#### Step 3: Start SonarQube

```bash
# Start the services
docker-compose up -d

# Check logs
docker-compose logs -f sonarqube
```

SonarQube will be available at `http://your-tailscale-ip:9000` after startup (takes 1-2 minutes).

#### Step 4: Initial Configuration

1. Access SonarQube at `http://your-tailscale-ip:9000`
2. Login with default credentials: `admin` / `admin`
3. Change the admin password immediately
4. Generate a token for your projects:
   - Go to User > My Account > Security
   - Generate a new token and save it

#### Step 5: Configure Projects

**For JavaScript/TypeScript projects:**
See Husky configuration below.

#### Step 6: Remote Access via Tailscale

To access SonarQube from remote locations through Tailscale:

1. Get your Tailscale IP:

```bash
tailscale ip -4
```

2. Access SonarQube remotely at:

```
http://YOUR_TAILSCALE_IP:9000
```

With this setup, you'll have continuous code quality monitoring integrated into your development workflow, accessible both locally and remotely through Tailscale.

In SonarQube, you can configure your projects to use the generated token for authentication. This ensures that your projects are properly integrated with SonarQube.

## Project configuration

### Setting up Husky for Git Hooks

Husky is an essential tool for enforcing code quality standards through Git hooks. It ensures that all team members follow the same pre-commit and pre-push rules.

#### Installation

**For new projects:**

1. Initialize Husky in your project:

```bash
npx husky-init && npm install
```

This command will:

- Add `husky` to devDependencies
- Create a `.husky` directory
- Add a prepare script to `package.json`
- Create a sample pre-commit hook

**For existing projects:**

1. Install Husky as a dev dependency:

```bash
npm install --save-dev husky
```

2. Enable Git hooks:

```bash
npx husky install
```

3. Add the prepare script to `package.json`:

```json
{
  "scripts": {
    "prepare": "husky || true"
  }
}
```

#### Configure Git Hooks

**TODO** : add IA message to commit message and push to remote repository

**Pre-commit hook for building:**

Create a file named `pre-commit` inside the `.husky` directory with the following content:

```
echo "==== running pre commit ===="
yarn run build
```

Thanks to Husky, we ensure that every change is checked before being committed.

**Post-commit hook for verifying:**

Create a file named `post-commit` inside the `.husky` directory with the following content:

```
echo "==== running post commit ===="
echo '{ "version" : "'$(git rev-parse --short HEAD): [ $(date +%Y-%m-%d) ]'" }' > VERSION.json
git add VERSION.json
HUSKY=0 git commit --amend --no-edit --no-verify
yarn run build
surge ./dist --domain $(git branch --show-current).your-surge-domain.surge.sh
docker run \
--rm \
--network="host" \
-e SONAR_HOST_URL="http://your-tailscale-ip:9000"  \
-e SONAR_SCANNER_OPTS="-Dsonar.projectKey=collision" \
-e SONAR_TOKEN="sqp_token" \
-v "${PWD}:/usr/src" \
sonarsource/sonar-scanner-cli
```

This will :
- get the current version and write it to `VERSION.json` which you can import to your project to follow the versioning in user feedback or bug reports
- rebuild the project to add the new version to the `VERSION.json` file without retriggering the commit hook
- deploy the current branch to surge
- run sonarqube analysis

See the line
```
surge ./dist --domain $(git branch --show-current).your-surge-domain.surge.sh
```

you can :
- change the domain to your own surge domain
- change the subdomain with the git chekout number (```git rev-parse HEAD```)

#### Bypass Hooks (when necessary)

In emergency situations, you can bypass hooks:

```bash
git commit --no-verify -m "Emergency fix"
```

**Note:** Use this sparingly and ensure code quality is maintained.

#### Remove surge subdomain

```
surge list
surge teardown subdomain.your-surge-domain.surge.sh
```

## Code quality

Your code is analyzed by SonarQube, so open it at [http://your-tailscale-ip:9000](http://your-tailscale-ip:9000) to view your project's code analysis results.
Correct your code and recommit. Repeat, rinse. SonarQube will update automatically the issues.


## Conclusion

With this setup, you can ensure that your code is built, tested, and deployed seamlessly. Additionally, you can monitor your code quality using SonarQube, which provides valuable insights into your code's health and helps you identify potential issues early on.

And without using any cloud services besides Surge and Github.

## Optional

### IA chatbot

Add a frontend for IA to your server :
```
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main

```

<img src="./demo-openwebui.gif" alt="drawing" width="400"/>

You can access it with Talescale :).

### Local Agents file

With this configuration, the agent will not write automatically but show the results and ask for feedback before writing.
Create a file called AGENTS.md :

```
# base rules
add all agents call to a file in a folder named "agents", with date, summary of action, files modified, git branch name, git commit hash, git username
always do dry run and show results (3 max samples), ask user for feedback, if user is ok to continue and do that action
after all agents call, show a commit message

# actions
<!-- add some actions here with description here, call with agent 'do action' -->
```
