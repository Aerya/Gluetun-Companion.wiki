# Operation

## Sidecar mode

For each tested server, Companion creates a `gluetun-companion-test` container configured for the target server, then attaches `gluetun-companion-sidecar` to its network namespace. Ookla, librespeed, iperf3, DNS, jitter and packet-loss measurements run inside the test tunnel. The main Gluetun is not restarted during the benchmark.

## HTTP proxy mode

Proxy mode sends HTTP checks through Gluetun’s exposed proxy. It is faster and does not interrupt the tunnel, but it cannot provide UDP measurements and some network metrics.

## Selection and switching

The score combines current throughput, history, latency, jitter, packet loss, stability and usage profile. Switch policies include random, round-robin and best historical throughput. Pools can apply an independent policy and schedule.

## Dependent containers

Containers using `network_mode: service:gluetun` can be detected and recreated after a switch. Containers to stop or restart are configurable and their order is preserved.

## History

Results are stored by server, provider, profile and test type. The history view exposes hourly patterns, confidence and score components.
