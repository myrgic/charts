# charts

**Experimental Kubernetes and Docker Compose setups for [CogOS](https://github.com/myrgic/cogos).**

CogOS is meant to run directly on your own computer, and that is the way to try it
first. These charts are a starting point for running the kernel in a container.

**Neither way below works with the current kernel.** Two things need mending first:

- The `Dockerfile` in `cogos` doesn't build. It uses Go 1.24 where the kernel needs 1.25,
  and it downloads modules before copying in the kernel's own packages.
- The kernel listens on `127.0.0.1` unless told otherwise, and neither the compose file
  nor the chart passes `--bind`, so nothing outside the container reaches it.

No container images are published, and the charts haven't been tested in a real cluster.
The steps are here for whoever picks this up.

## Docker Compose

This builds the kernel from a `cogos` checkout next to this one:

```sh
git clone https://github.com/myrgic/cogos.git
git clone https://github.com/myrgic/charts.git
cd charts
docker compose build
docker compose up
curl -s http://localhost:6931/health
```

`COGOS_WORKSPACE` sets the folder it works on (`./workspace` if you don't), and
`COGOS_PORT` the port on your machine.

## Kubernetes

Build an image, push it somewhere your cluster can pull from, and name it:

```sh
docker build -t your-registry/cogos:dev ../cogos
docker push your-registry/cogos:dev

helm dependency build charts/cogos-node
helm install my-node charts/cogos-node \
  --set cogos-kernel.image.repository=your-registry/cogos \
  --set cogos-kernel.image.tag=dev
```

The `ghcr.io/myrgic/*` addresses in the values files are placeholders. An install that
leaves them as they are fails to pull.

| Chart | What it deploys |
|---|---|
| `cogos-node` | A whole node: the kernel, and optionally the voice server. Start here. |
| `cogos-kernel` | The kernel alone |
| `cogos-mod3` | The voice server alone, [mod3](https://github.com/myrgic/mod3). It has no Dockerfile yet, so this chart needs an image of your own making. |

In `cogos-node`, settings for a part go under its name, for example
`--set cogos-kernel.workspace.size=50Gi`.

On a Mac, run mod3 directly on the machine, because a container can't reach its speakers
or microphone.

## License

[MIT](LICENSE)
