# Apple Container + Compose HOWTO

*Replacing Docker/Docker Compose with Apple's native container tool on macOS 26+ "Tahoe"*

## Key Differences from Docker
- **Micro-VMs per container** (not one large VM like Docker Desktop)
- **Zero overhead when stopped** - no background processes consuming resources
- **Uses standard OCI images** - compatible with Docker Hub and other registries
- **No built-in compose** - requires separate `container-compose` tool

## Installation

### 1. Install Apple's Container CLI
```bash
# Download installer from: https://github.com/apple/container
# Run installer, then:
container system start
```
*Only needed once per boot - like Docker daemon*

### 2. Verify Installation
```bash
container --version
container pull docker.io/library/alpine:3.18    # Test pull
container images                                 # List images
```

### 3. Install container-compose
```bash
brew tap noghartt/container-compose https://github.com/noghartt/container-compose.git
brew install noghartt/container-compose/container-compose
container-compose --help    # Verify installation
```

## Usage

### Create compose.yaml
*Uses standard Docker Compose v3 syntax:*

```yaml
version: '3.9'

services:
  postgres:
    image: postgres:17-alpine
    environment:
      - POSTGRES_USER=devuser
      - POSTGRES_PASSWORD=devpass
      - POSTGRES_DB=app_dev
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redisdata:/data

  vault:
    image: vault:1.13.2
    environment:
      - VAULT_DEV_ROOT_TOKEN_ID=root
    command: vault server -dev -dev-root-token-id=root
    ports:
      - "8200:8200"

  app:
    build: ./app
    depends_on:
      - postgres
      - redis
      - vault
    environment:
      - DATABASE_URL=postgres://devuser:devpass@postgres:5432/app_dev
      - REDIS_URL=redis://redis:6379/0
      - VAULT_ADDR=http://vault:8200
    ports:
      - "3000:3000"
    stdin_open: true
    tty: true

volumes:
  pgdata: {}
  redisdata: {}
```

### Basic Commands
```bash
# Bring up services (with build if needed)
container-compose up --build

# Run in background (detached)
container-compose up -d

# View logs (all services, attached mode)
container-compose up    # Shows combined logs

# View logs (specific container)
container logs <container-name>

# Follow/tail logs (specific container)
container logs --follow <container-name>

# Bring down services
container-compose down

# Remove volumes too
container-compose down -v
```

### Cleanup & Teardown
```bash
# Stop and remove all containers for this project
container-compose down    # Preserves named volumes

# Stop all containers manually
container stop --all

# Remove all stopped containers
container rm --all

# Stop the container system daemon (optional)
container system stop

# Restart container system
container system start
```

### Image Management
```bash
# List all images
container images list

# Remove specific image
container images remove <image-name>

# Clean up dangling images
container images prune

# Remove unused images more aggressively
container images prune --all    # If available
```

### Individual Container Management
```bash
# List running containers
container list    # Shows all running containers with names/IDs

# List images
container images    # See built and pulled images

# Inspect container details
container inspect <container-name>    # Runtime info, IP addresses, etc.

# Execute into running container (interactive shell)
container exec -it <container-name> /bin/bash    # or /bin/sh for Alpine

# Run one-off commands in container
container exec <container-name> <command>
# Examples:
container exec bankcore bin/rails db:migrate
container exec postgres psql -U devuser banking_dev

# Stop specific container
container stop <container-name>

# Remove container
container rm <container-name>

# Remove image
container rmi <image-name>
```

### Verification & Testing
```bash
# Test service discovery (from inside a container)
container exec -it <container-name> ping postgres

# Access services from host
curl http://localhost:3000    # App service
curl http://localhost:8200    # Vault UI/API

# Check all containers are running
container list
```

## Notes
- **Service discovery**: Containers can reach each other by service name (e.g., `postgres`, `redis`)
- **Volume persistence**: Named volumes persist data between container restarts
- **Port mapping**: `host:container` format for exposing services to macOS
- **Build context**: `build: ./path` works same as Docker Compose
- **Environment variables**: Standard Docker Compose environment syntax
- **Resource usage**: Idle containers use negligible CPU; memory similar to Docker
- **macOS integration**: Containers visible in Activity Monitor as separate VMs
- **Container naming**: Services named after their service definition for easy reference
- **Volume cleanup**: `container-compose down` preserves named volumes by default (like Docker)
- **System daemon**: Can be stopped when not in use, unlike Docker Desktop's always-running approach
- **Image storage**: Images persist after containers are removed, similar to Docker behavior

## Migration from Docker Compose
1. Replace `docker-compose` commands with `container-compose`
2. Ensure `container system start` is running
3. Your existing `docker-compose.yml` files should work as-is
4. Images will be pulled fresh (no Docker image reuse)

*Container-compose currently supports essential `up`/`down` commands with ongoing development for full Docker Compose compatibility.*

## Adapting to New Projects

**Template Approach:**
1. **Write compose.yaml** with your services, images/build contexts, environment variables, volumes, and port mappings
2. **Keep service names consistent** for hostname-based internal communication
3. **Use standard Docker Compose syntax** - container-compose provides compatibility
4. **Run with** `container-compose up` (or future native Apple compose support)
5. **Manage with** `container` commands for daily operations (logs, exec, list, stop)

**Key Benefits Achieved:**
- ✅ **Zero resource consumption** when containers stopped (vs Docker Desktop's heavy VM)
- ✅ **Native macOS integration** with Activity Monitor and Console app
- ✅ **Standard OCI compatibility** with existing Docker images and registries
- ✅ **Familiar workflow** with minimal learning curve from Docker Compose

## Future Considerations

**Apple Container Evolution:**
- **Open source and rapidly improving** - networking much better in macOS 26 vs 15
- **Built-in compose support** may come in future releases
- **Third-party ecosystem** growing (e.g., Crane GUI)

**Stay Updated:**
- **Apple Container**: https://github.com/apple/container
- **container-compose**: https://github.com/noghartt/container-compose
- **WWDC Sessions**: "Meet Containerization" for deeper technical details
- **Community resources** for latest features and GUI tooling

*This approach provides the same functional result as Docker Compose while leveraging Apple's optimized, first-party container runtime with significant resource efficiency improvements.*

## Sources & References

**Primary Tools:**
- **Apple's Container Tool**: https://github.com/apple/container - "A tool for creating and running Linux containers using lightweight virtual machines on a Mac"
- **Container-compose**: https://github.com/noghartt/container-compose - Third-party CLI providing Docker Compose-like functionality for Apple containers

**Documentation & Guides:**
- **Apple Container README**: Installation and usage documentation
- **Apple Container CLI Reference**: Command examples and syntax
- **WWDC Session**: "Meet Containerization" - Deep technical details

**Community Resources:**
- Stéphane Paquet: "How to Set Up Apple Containerization on macOS 26" - Rails + Postgres example
- Addo Zhang: "Deep Dive into Apple Container" - Architecture overview (client-server, virtualization, networking)
- Ralf Krause: Notes on compose support - Confirms official CLI lacks native compose (necessitating container-compose tool)

**Installation Sources:**
- Apple Container: Download from GitHub releases
- Container-compose: `brew tap noghartt/container-compose` and `brew install`