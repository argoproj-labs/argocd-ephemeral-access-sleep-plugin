# Argo CD EphemeralAccess Sleep Plugin

A reference implementation of an [Argo CD Ephemeral Access][1] plugin that demonstrates how to build custom access control plugins for temporary elevated permissions in Argo CD applications. This plugin serves as both a testing tool and an educational reference for developers building their own access request handlers.

## What is Argo CD Ephemeral Access?

[Argo CD Ephemeral Access][1] is a feature that enables temporary, elevated permissions for Argo CD applications. Instead of granting permanent admin access, users can request time-limited elevated permissions that are automatically revoked after a specified duration. This plugin system allows organizations to integrate their own authorization logic, approval workflows, and security policies.

## About This Plugin

The Sleep Plugin implements the [AccessRequester][2] interface and demonstrates:

- **Plugin Architecture**: Uses HashiCorp's go-plugin framework for gRPC-based plugin communication
- **State Management**: Tracks access requests in memory with timestamps
- **Init Container Pattern**: Deploys as an init container that installs itself into the Argo CD application controller
- **Access Request Lifecycle**: Implements both `GrantAccess` and `RevokeAccess` methods
- **Custom Response Messages**: Returns formatted messages with markdown and HTML support

## How It Works

The plugin implements a time-based decision workflow:

### Access Request Flow

1. **Initial Request**: When a user first requests elevated access, the plugin stores the request timestamp and returns a `Pending` status
2. **Waiting Period**: For 15 seconds after the initial request, subsequent checks continue to return `Pending`
3. **Decision**: After 15 seconds, the plugin evaluates:
   - If the current minute is an **even number** → Access is **Granted** ✅
   - If the current minute is an **odd number** → Access is **Denied** ❌
4. **Revocation**: When access is revoked (manually or automatically), the plugin cleans up the request from its internal state

### Implementation Details

The plugin maintains an in-memory map (`sleepByAccessRequest`) that tracks when each access request was first received. This demonstrates how plugins can maintain state across multiple invocations:

```go
type SomePlugin struct {
    Logger               hclog.Logger
    sleepByAccessRequest map[string]time.Time
}
```

The decision logic uses the current minute to determine approval:

```go
func isMinuteEven() bool {
    currentTime := time.Now().Format(time.TimeOnly)
    parts := strings.Split(currentTime, ":")
    min, _ := strconv.Atoi(parts[1])
    return min%2 == 0
}
```

## Architecture

This plugin demonstrates several key architectural patterns:

- **gRPC Communication**: Uses HashiCorp's go-plugin for process isolation and gRPC-based IPC
- **Docker Multi-stage Build**: Compiles the Go binary in one stage and packages it in a minimal runtime image
- **Non-root Execution**: Runs as user 65532 (nonroot) for security best practices
- **Kustomize Deployment**: Uses Kustomize overlays to patch the Argo CD application controller

## Using It

### Prerequisites

- Kubernetes cluster
- `kubectl` configured to access your cluster
- `docker` or compatible container runtime
- `kustomize` (or `kubectl` with built-in kustomize support)

### Deployment Steps

1. **Build the Plugin Image**

   ```bash
   docker build -t argocd-sleep-plugin:latest .
   ```

   This creates a container image with:
   - The compiled Go plugin binary
   - The base argocd-ephemeral-access-plugin runtime
   - Proper permissions and entrypoint configuration

2. **Deploy to Kubernetes**

   ```bash
   kustomize build ./manifests | kubectl apply -f -
   ```

   This applies manifests that:
   - Patch the Argo CD application controller deployment
   - Add the plugin as an init container
   - Configure volume mounts for plugin discovery
   - Set up necessary environment variables

3. **Verify Installation**

   Check that the application controller pods are running:

   ```bash
   kubectl get pods -n argocd -l app.kubernetes.io/component=application-controller
   ```

   Check plugin logs:

   ```bash
   kubectl logs -n argocd <application-controller-pod> -c plugin-init
   ```

## Development

### Building

```bash
go build -o plugin ./cmd/main.go
```

### Dependencies

- Go 1.22.5 or later
- [argocd-ephemeral-access](https://github.com/argoproj-labs/argocd-ephemeral-access) v0.1.5+
- [HashiCorp go-plugin](https://github.com/hashicorp/go-plugin) v1.6.1+

### Project Structure

```
.
├── cmd/
│   └── main.go              # Plugin implementation
├── manifests/
│   ├── kustomization.yaml   # Main kustomize configuration
│   └── plugin/
│       ├── controller-patch.yaml  # Argo CD controller patches
│       └── kustomization.yaml     # Plugin-specific kustomize config
├── Dockerfile               # Multi-stage Docker build
├── go.mod                   # Go module definition
└── README.md               # This file
```

### Creating Your Own Plugin

To build a custom plugin based on this reference:

1. Implement the `AccessRequester` interface with your custom logic
2. Replace the time-based decision logic with your authorization system (e.g., ServiceNow, PagerDuty, Slack approval)
3. Update the Docker image name and manifests
4. Deploy to your cluster using the same init-container pattern

## Limitations

⚠️ **This is a demonstration plugin** - it includes intentional limitations:

- **In-memory State**: Access request state is stored in memory and will be lost on controller restarts
- **No Persistence**: There's no database or persistent storage
- **Arbitrary Logic**: The even/odd minute decision is purely for demonstration purposes
- **Single Instance**: Not designed for high-availability or multi-replica deployments

For production use, implement:
- Persistent state storage
- Integration with real authorization systems
- Proper error handling and retry logic
- Monitoring and metrics
- Multi-instance coordination

## References

- [Argo CD Ephemeral Access Documentation][1]
- [AccessRequester Interface Definition][2]
- [HashiCorp go-plugin Framework](https://github.com/hashicorp/go-plugin)

[1]: https://github.com/argoproj-labs/argocd-ephemeral-access/tree/main
[2]: https://github.com/argoproj-labs/argocd-ephemeral-access/blob/532ff45b5a6824d941101c21c59433b7a37ec9d8/pkg/plugin/rpc.go#L44-L48
