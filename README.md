# Layerset Node Pnpm Build

A Kaptain layerset for a project whose image holds something built from
JavaScript with pnpm.

It composes:

| Layer                                                                                | What it brings                                                        |
|--------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [layer-github-flow-strict](https://github.com/kube-kaptain/layer-github-flow-strict) | Strict GitHub flow quality checks                                     |
| [layer-node-pnpm-build](https://github.com/kube-kaptain/layer-node-pnpm-build)       | The package built with pnpm, natively, ahead of the Docker build      |

It names no kind, so it works for any kind of project that builds its image
from a Dockerfile:

- `docker-build-dockerfile`
- `kubernetes-app-docker-dockerfile`
- `kubernetes-bundle-docker-dockerfile`


## Usage

The project states its own kind. An image that only holds a packed package,
for example:

```yaml
apiVersion: kaptain.org/1.39
kind: docker-build-dockerfile # Or kubernetes-app-docker-dockerfile or kubernetes-bundle-docker-dockerfile

spec:
  layers:
    - layerset-node-pnpm-build:[1.1]

user-data:
  node-pnpm-build:
    pack: true
```

See [layer-node-pnpm-build](https://github.com/kube-kaptain/layer-node-pnpm-build)
for what your project provides and what can be set.
