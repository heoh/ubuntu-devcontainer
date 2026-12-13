# Contributing

This guide is for people changing the devcontainer itself. To use it, see [README.md](README.md).

## Repository layout

```
.devcontainer/
  devcontainer.json        Container configuration: build args, mounts, ports, features
  Dockerfile               Base image and user setup
  devcontainer-lock.json   Pinned versions of the features
user/                      Mounted as the user's home directory inside the container
  .ssh/.gitignore          Keeps keys out of Git
build.sh start.sh          Wrappers around the Dev Container CLI; pass the host UID/GID
stop.sh down.sh            Wrappers around docker stop / docker rm
```

## How it fits together

### Image (`Dockerfile`)

1. Starts from `mcr.microsoft.com/devcontainers/base:${VARIANT}` and installs `build-essential`.
2. Turns off SSH password authentication in `/etc/ssh/sshd_config.d/99-devcontainer.conf`.
3. Moves the base image's `vscode` user to `VSCODE_UID`/`VSCODE_GID` (2000), so UID 1000 is free for the real user.
4. Creates the user `USERNAME` with `USER_UID`/`USER_GID`, sets the password to the username, and grants `sudo` with a password.

### Container (`devcontainer.json`)

| Setting | Why |
|---|---|
| `build.args.USERNAME` = `${localEnv:USER}` | The container user has the same name as the host user. |
| `containerUser: root`, `remoteUser: ${localEnv:USER}` | Feature entrypoints (dockerd, sshd) run as root; shells and tools run as the user. |
| `privileged: true` | Required by Docker-in-Docker. |
| `workspaceMount`: `user/` → `/home/${localEnv:USER}` | The home directory lives on the host and survives rebuilds. The repository itself is not mounted. |
| `appPort: 2222:2222` | Publishes the SSH server on the host. |
| `runArgs: --restart=unless-stopped` | Restarts the container after a Docker or host restart. |
| `hostRequirements.gpu: optional` | Uses the GPU when present and starts without one otherwise. |

### Features

| Feature | Options | Notes |
|---|---|---|
| `git:1` | | |
| `sshd:1` | `gatewayPorts: yes` | Listens on port 2222. |
| `nvidia-cuda:2` | | Toolkit goes to `/usr/local/cuda`; `bin` is not added to `PATH`. |
| `docker-in-docker:4` | `moby: false` | Installs Docker CE instead of Moby. Docker data is kept in a named volume (`dind-var-lib-docker-<id>`). |
| `java:1` | `version: latest` | Installed through SDKMAN. |
| `node:2` | `version: lts` | Installed through nvm. |

### Scripts

All scripts use `set -euo pipefail` and resolve paths relative to their own location, so they work from any working directory.

- `build.sh` and `start.sh` export `HOST_UID` and `HOST_GID` (see [User and UID mapping](#user-and-uid-mapping)), then call `devcontainer build` and `devcontainer up`. They use the `devcontainer` command if it is installed and fall back to `npx --yes @devcontainers/cli@latest`.
- `stop.sh` and `down.sh` find the container by the label `devcontainer.local_folder=<repository path>`, which the Dev Container CLI sets. Moving or renaming the repository folder therefore makes them lose track of an existing container; remove it with `docker rm -f` in that case.

## User and UID mapping

The user's UID and GID must match the host user's, or files in `user/` end up owned by someone else on the host.

`build.sh` and `start.sh` export the host user's IDs, and `devcontainer.json` passes them to the `Dockerfile`:

```sh
export HOST_UID="$(id -u)"
export HOST_GID="$(id -g)"
```

```json
"USER_UID": "${localEnv:HOST_UID:1000}",
"USER_GID": "${localEnv:HOST_GID:1000}",
```

Things to know:

- When the container is built without the scripts, for example with *Dev Containers: Reopen in Container* in VS Code or by calling `devcontainer up` directly, `HOST_UID` and `HOST_GID` are unset and both fall back to `1000`. Export them yourself in that case.
- Bash's own `UID` variable cannot be used here: it is a shell variable, not an environment variable, so `localEnv:UID` is always empty.
- The `Dockerfile` frees UID and GID 1000 by moving the `vscode` user to 2000. Any other host UID or GID that already exists in the base image makes `groupadd` or `useradd` fail; this mostly affects hosts whose primary group is a low system GID, such as `staff` (20) on macOS.

## Making changes

### Add a system package

Add it to the `apt-get install` line in the `Dockerfile`. Prefer a feature from [containers.dev/features](https://containers.dev/features) when one exists, because features also handle `PATH`, users and updates.

### Add or update a feature

1. Add or change the entry under `features` in `devcontainer.json`.
2. Update the lock file:

   ```sh
   npx @devcontainers/cli upgrade --workspace-folder .
   ```

3. Commit `devcontainer.json` and `devcontainer-lock.json` together.

Running the `upgrade` command without other changes bumps every feature to the latest version allowed by its major version tag.

### Change files in `user/`

Files in `user/` become the defaults for everyone who clones the repository. Commit only generic dotfiles; never commit keys, tokens, shell history or tool caches. Note that `user/` is also the live home directory of anyone running the container from this clone, so check `git status` before committing.

## Testing a change

Run these on the host. If you are connected to the container you are changing, `down.sh` ends your session.

```sh
./build.sh            # catches Dockerfile and feature errors without touching the running container
./down.sh
./start.sh
```

Then check inside the container:

```sh
id                                              # expected username and UID
sudo -v                                         # password is the username
git --version
node --version && npm --version
java -version
docker run --rm hello-world                     # Docker-in-Docker
nvidia-smi                                      # on hosts with a GPU
/usr/local/cuda/bin/nvcc --version              # on hosts with a GPU
```

From the host:

```sh
ssh -p 2222 $USER@localhost                     # key login works
ssh -p 2222 -o PubkeyAuthentication=no $USER@localhost   # must be refused
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' <container-id>   # unless-stopped
```

If you can, also start the container on a host without a GPU to confirm that `hostRequirements.gpu: optional` still lets it start.

## Commits and pull requests

- Work on a branch and open a pull request against `master`.
- Write short commit messages in the imperative mood, for example `add runArgs to ensure container restarts unless stopped`.
- In the pull request, say which hosts you tested on (Linux, WSL, with or without a GPU).
