# UPF Plugin Registry

Core service for plugin discovery, health monitoring, and manifest management in the Unified Plugin Framework.

## Overview

The Plugin Registry is a core UPF service that:

- **Manages plugin manifests** - Stores and validates plugin manifests
- **Provides service discovery** - Resolves plugin endpoints for gRPC communication
- **Monitors health** - Tracks plugin health status and availability
- **Resolves dependencies** - Ensures plugin dependencies are satisfied
- **Publishes events** - Notifies subscribers of plugin lifecycle events

## Architecture

```mermaid
flowchart TB
    subgraph Registry["Plugin Registry Service"]
        API[gRPC API]
        STORE[Manifest Store]
        RESOLVER[Dependency Resolver]
        HEALTH[Health Aggregator]
        EVENTS[Event Publisher]
    end

    subgraph Consumers["Registry Consumers"]
        GW[API Gateway]
        PLUGINS[Plugins]
        UI[UI Shell]
        CLI[CLI Tools]
    end

    API --> STORE
    API --> RESOLVER
    API --> HEALTH
    API --> EVENTS

    GW --> |GetRoutes| API
    PLUGINS --> |Register/Discover| API
    UI --> |GetManifests| API
    CLI --> |Manage| API
```

## Quick Start

### Using Docker

```bash
docker run -d \
  --name upf-registry \
  -p 50052:50052 \
  -e DATABASE_URL=postgres://user:pass@db:5432/registry \
  ghcr.io/unified-plugin-framework/plugin-registry:latest
```

### Using Docker Compose

```yaml
services:
  registry:
    image: ghcr.io/unified-plugin-framework/plugin-registry:latest
    ports:
      - "50052:50052"
    environment:
      DATABASE_URL: postgres://user:pass@db:5432/registry
      LOG_LEVEL: info
    depends_on:
      - db
```

## API

The Registry exposes a gRPC API:

```protobuf
service PluginRegistry {
  // Plugin registration
  rpc Register(RegisterRequest) returns (RegisterResponse);
  rpc Unregister(UnregisterRequest) returns (UnregisterResponse);

  // Discovery
  rpc GetPlugin(GetPluginRequest) returns (PluginInfo);
  rpc ListPlugins(ListPluginsRequest) returns (ListPluginsResponse);
  rpc ResolveEndpoint(ResolveEndpointRequest) returns (EndpointResponse);

  // Health
  rpc GetHealth(GetHealthRequest) returns (HealthResponse);
  rpc GetAllHealth(GetAllHealthRequest) returns (AllHealthResponse);

  // Streaming
  rpc WatchPlugins(WatchRequest) returns (stream PluginEvent);
  rpc WatchHealth(WatchHealthRequest) returns (stream HealthEvent);

  // Dependency resolution
  rpc ResolveDependencies(ResolveDepsRequest) returns (ResolveDepsResponse);
}
```

## Configuration

| Environment Variable | Description | Default |
|---------------------|-------------|----------|
| `GRPC_PORT` | gRPC server port | `50052` |
| `DATABASE_URL` | Database connection string | Required |
| `HEALTH_CHECK_INTERVAL` | Interval between health checks | `10s` |
| `LOG_LEVEL` | Logging level | `info` |

## Development

```bash
# Clone the repository
git clone https://github.com/Unified-Plugin-Framework/plugin-registry.git
cd plugin-registry

# Install dependencies
bun install

# Run in development mode
bun run dev

# Run tests
bun test

# Build Docker image
docker build -t plugin-registry .
```

## Documentation

See the [Plugin System documentation](https://unified-plugin-framework.github.io/docs/architecture/plugin-system) for complete details.

## License

MIT
