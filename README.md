# swift-docker-wasm

Docker images with the Swift toolchain, the WebAssembly SDKs and general development tools, published as `tayloraswift/swiftwasm`. The `runner` image adds the GitHub Actions runner: a container registers itself, takes one job, and exits, so every job starts from a clean image. `Scripts/runner-start.sh` runs that loop on a host with Docker.

## Image stages

`Ubuntu.24.04.Dockerfile` has three stages. The `base` stage contains the Swift toolchain, the WebAssembly SDK and general development tools. The `runner` stage adds the GitHub Actions runner on top of it, and is published as `tayloraswift/swiftwasm:runner`. The final `workstation` stage instead adds AI harnesses (Claude Code, Qwen Code, Pi and the Antigravity CLI), and is published as `tayloraswift/swiftwasm:master`, the image agents and humans work in. Tools that CI needs belong in `base`; tools only interactive users need belong in `workstation`.

The harnesses don’t update themselves; they update when the image is rebuilt. To pin one, pass `--build-arg CLAUDE_CODE_VERSION=…`, `--build-arg QWEN_CODE_VERSION=…` or `--build-arg PI_VERSION=…`. Claude Code settings that everyone should share go in `Config/claude-code/managed-settings.json`, which is installed outside the home directory so that it reaches existing containers when they’re updated.

## Updating the toolchain

To update the Swift version or SDK:

1. Edit `Ubuntu.24.04.Dockerfile` in this repository (`Ubuntu.Latest.Dockerfile` is a symlink to it).
2. Push to `master`.
3. The `Deploy.yml` workflow will automatically rebuild `tayloraswift/swiftwasm:master` and `tayloraswift/swiftwasm:runner`.
4. Runners pull the new image before their next job.
