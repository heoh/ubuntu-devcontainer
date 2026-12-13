# Ubuntu Devcontainer

A personal Ubuntu 26.04 development environment that runs in Docker and is used like a remote machine: connect over SSH or with VS Code, and keep your home directory between rebuilds.

## What's inside

| Component | Details |
|---|---|
| OS | Ubuntu 26.04 (`mcr.microsoft.com/devcontainers/base:ubuntu26.04`) with `build-essential` |
| User | An account with your host username and `sudo` access |
| SSH server | Port `2222`, public-key authentication only |
| Docker | Docker-in-Docker: a separate Docker daemon inside the container |
| NVIDIA CUDA | The GPU is used when the host has one; the container also starts without a GPU |
| Git | Latest |
| Java | Latest JDK (via SDKMAN) |
| Node.js | Latest LTS (via nvm) |

The container restarts automatically after a Docker or host restart, unless you stopped it yourself.

## Requirements

On the host:

- Docker
- Either the [Dev Container CLI](https://github.com/devcontainers/cli) (`devcontainer`) or Node.js (`npx`). The scripts use `devcontainer` if it is installed and fall back to `npx @devcontainers/cli` otherwise.
- For GPU support: an NVIDIA driver and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). On Windows, WSL 2 with Docker Desktop or Docker Engine and GPU support enabled.

## Quick start

```sh
git clone https://github.com/heoh/ubuntu-devcontainer.git
cd ubuntu-devcontainer

# Add your public key so you can log in over SSH
cat ~/.ssh/id_ed25519.pub >> user/.ssh/authorized_keys
chmod 700 user/.ssh
chmod 600 user/.ssh/authorized_keys

./start.sh
```

Then connect:

```sh
ssh -p 2222 $USER@localhost
```

From another machine on the network, replace `localhost` with the host's address.

## Scripts

Run these from the repository root on the host.

| Script | What it does |
|---|---|
| `./start.sh` | Creates and starts the container, building the image if needed. If the container already exists, starts it. |
| `./stop.sh` | Stops the container. It does not restart until you run `./start.sh`. |
| `./down.sh` | Removes the container. Your home directory and the inner Docker data are kept. |
| `./build.sh` | Builds the image without starting a container. |

## Your home directory

The `user/` folder in this repository is mounted as your home directory, `/home/<username>`, inside the container. Everything in it survives `./down.sh` and rebuilds: dotfiles, SSH keys, projects, caches, and tools installed under your home (for example with `pip install --user`).

Everything outside your home directory is reset when the container is recreated. This includes packages installed with `apt` and changes to `/etc`. If you need a system package permanently, add it to the image (see [CONTRIBUTING.md](CONTRIBUTING.md)).

Images, containers and volumes of the inner Docker are stored in a Docker volume, so they also survive `./down.sh`.

`user/.ssh/` is ignored by Git, so your keys are never committed.

## Accounts and passwords

- Your username, UID and GID are taken from the host user that runs `./start.sh`, so files in `user/` keep the right owner on the host.
- The initial password is the same as your username. It is only needed for `sudo`, because SSH accepts public keys only.
- You can change it with `passwd`, but the change is lost when the container is recreated.

## Connecting with VS Code

Either of these works:

- **Remote - SSH**: add a host entry and connect like any remote server.

  ```
  Host devcontainer
      HostName localhost
      Port 2222
      User <your-username>
  ```

- **Dev Containers**: once the container is running, use *Dev Containers: Attach to Running Container...*.

## Using the GPU

Check that the GPU is visible:

```sh
nvidia-smi
```

The CUDA toolkit is installed in `/usr/local/cuda`, but its `bin` folder is not on `PATH`. To use `nvcc` and the other tools, add this to `~/.bashrc` or `~/.zshrc`:

```sh
export PATH=/usr/local/cuda/bin:$PATH
```

If the host has no NVIDIA GPU, the container still starts; only GPU features are unavailable.

## Applying configuration changes

After you pull changes or edit anything in `.devcontainer/`, recreate the container:

```sh
./down.sh
./start.sh
```

Your home directory is kept.

## Troubleshooting

**`ssh: connect to host localhost port 2222: Connection refused`**
Check that the container is running (`docker ps`) and that no other program on the host uses port 2222.

**`Permission denied (publickey)`**
Make sure your public key is in `user/.ssh/authorized_keys`. The SSH server also refuses keys when the folder or file can be written by other users, which is the default after `git clone`:

```sh
chmod 700 user/.ssh
chmod 600 user/.ssh/authorized_keys
```

**`nvidia-smi: command not found` or no GPU is listed**
Check that `nvidia-smi` works on the host and that the NVIDIA Container Toolkit is installed, then recreate the container.

**Files in your home directory are owned by the wrong user**
The container user's UID must match your host UID. This happens automatically when you use `./start.sh`, but not when you open the folder with *Reopen in Container* in VS Code. Recreate the container with `./down.sh` and `./start.sh`. See [CONTRIBUTING.md](CONTRIBUTING.md#user-and-uid-mapping) for details.
