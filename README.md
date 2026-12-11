# switch-runner-mirror

GitHub Action that probes Ubuntu APT mirrors in parallel and configures
`/etc/apt/apt-mirrors.txt` (or APT sources) in priority order, with faster
failover settings in `/etc/apt/apt.conf.d/99switch-runner-mirror`.

## Mirror Priority

1. Azure (`azure.archive.ubuntu.com`)
2. AWS US regions (`us-east-1`, `us-east-2`, `us-west-1`, `us-west-2`)
3. Google Cloud US regions (`us-central1`, `us-east1`, `us-east4`,
   `us-east5`, `us-west1`, `us-west2`, `us-west3`, `us-west4`)
4. kernel.org (`mirrors.edge.kernel.org`, `/ubuntu/` only)
5. Ubuntu official (`archive.ubuntu.com`, `security.ubuntu.com`)

Within each tier, healthy mirrors are ordered by probe latency. Runners
using `/ubuntu-ports/` are auto-detected and configured with the matching
ports mirrors.

## Usage

```yaml
- uses: compact-orb/switch-runner-mirror@v1
```
