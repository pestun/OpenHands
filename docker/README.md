# Building Agent Canvas on openSUSE Leap 16.0

The `opensuse` branches in `software-agent-sdk` and Agent Canvas provide a
reproducible way to build the Agent Server and this all-in-one Agent Canvas
image on openSUSE Leap 16.0.

Agent Canvas already accepts an `AGENT_SERVER_IMAGE` build argument, so no
changes to its dependency pins are required. This branch uses:

- Agent Server SDK `1.72.0`
- Automation `1.42.0`
- Agent Canvas `1.54.0`

These versions are intentional: Automation `1.42.0` requires the `1.72.0` SDK.
Do not substitute a newer Agent Server image without also selecting a
compatible Automation release and TypeScript client.

## 1. Build the openSUSE Agent Server

Clone the SDK branch and build its full `binary` target:

```bash
git clone git@github.com:pestun/software-agent-sdk.git
cd software-agent-sdk
git switch opensuse
uv sync --frozen

SDK_REF=refs/tags/v1.72.0 uv run \
  ./openhands-agent-server/openhands/agent_server/docker/build.py \
  --load \
  --target binary \
  --base-image opensuse-python-node-runtime \
  --image openhands-opensuse-agent-server \
  --custom-tags python \
  --versioned-tag
```

The required local base image is now:

```text
openhands-opensuse-agent-server:1.72.0-python
```

See the
[SDK openSUSE guide](https://github.com/pestun/software-agent-sdk/blob/opensuse/openhands-agent-server/openhands/agent_server/docker/README.md)
for its implementation details and standalone verification commands.

## 2. Build Agent Canvas

Clone this branch in a separate terminal or after returning to your source
directory:

```bash
git clone git@github.com:pestun/OpenHands.git
cd OpenHands
git switch opensuse
```

Build Agent Canvas on top of the local openSUSE Agent Server:

```bash
node scripts/docker-build.mjs --tag agent-canvas:opensuse -- \
  --build-arg AGENT_SERVER_IMAGE=openhands-opensuse-agent-server:1.72.0-python
```

The helper still reads `AGENT_SERVER_VERSION`, `AUTOMATION_VERSION`, and the
Canvas base path from `config/defaults.json`. The additional build argument
only replaces the base image. The output tag is:

```text
agent-canvas:opensuse
```

## 3. Smoke-test the combined image

Run the repository smoke test on an otherwise unused host port:

```bash
EXPECTED_AGENT_SERVER_VERSION=1.72.0 \
  docker/smoke-test.sh agent-canvas:opensuse 18080
```

The test checks that the unified ingress becomes and stays healthy. With
`EXPECTED_AGENT_SERVER_VERSION` set, it also verifies the served Agent Server
version, the system-Python package version, and `pip check`.

To include a real browser check of the Canvas page, install Playwright and
Chromium, make `playwright` available through `NODE_PATH`, and run:

```bash
EXPECTED_AGENT_SERVER_VERSION=1.72.0 \
SMOKE_CANVAS_BASE_PATH=/canvas \
  docker/smoke-test.sh agent-canvas:opensuse 18080
```

## 4. Run Agent Canvas

Prepare a projects directory and start the image with persistent state:

```bash
export PROJECTS_PATH="$HOME/projects"
mkdir -p "$PROJECTS_PATH"

docker run -it --rm \
  -p 127.0.0.1:8000:8000 \
  -e AGENT_CANVAS_ALLOW_LAN_SESSION_KEY=true \
  -v openhands-state:/home/openhands/.openhands \
  -v "${PROJECTS_PATH}:/projects" \
  agent-canvas:opensuse
```

Open <http://localhost:8000/canvas> after the logs report that all services
started. Reuse `openhands-state` to retain settings, secrets, conversations,
and the automation database.

On Linux, uid `10001` inside the container must be able to read and write the
projects directory and any host state directory you bind-mount. See the main
[README](../README.md#option-2-with-a-docker-sandbox) for permission and
security guidance.

## Validation scope

The openSUSE Agent Server and combined Agent Canvas images were built on
linux/amd64. The Agent Canvas smoke test passed, including ingress health and
stability, served and system-Python Agent Server version `1.72.0`, and
`pip check`. This branch does not change frontend code or release automation.
Arm64, authenticated ACP conversations, and Docker-in-Docker daemon operation
require separate validation.
