# tinyagentos-images

Build artifacts for the [tinyagentos](https://github.com/jaylfc/tinyagentos) project.

This repo hosts **pre-built LXC base images** that the taOS deployer pulls when
provisioning new agent containers. They are not user-facing releases — they are
infrastructure consumed by taOS itself.

The real project lives at **https://github.com/jaylfc/tinyagentos**.

## Assets

Published under the `rolling-images` tag:

- `taos-openclaw-base-linux-arm64.tar.gz`
- `taos-openclaw-base-linux-x64.tar.gz`

Rebuilt automatically by the
[build-agent-images](https://github.com/jaylfc/tinyagentos/actions/workflows/build-agent-images.yml)
workflow in the main repo whenever the openclaw upstream or base-image Dockerfile changes.
