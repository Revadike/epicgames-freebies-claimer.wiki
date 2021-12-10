# Intro

## Package links

* [DockerHub](https://hub.docker.com/r/jackblk/epicgames-freebies-claimer)
* [GithubPackage](https://github.com/jackblk/epicgames-freebies-claimer/pkgs/container/epicgames-freebies-claimer)

## Example / Quickstart

![Use EFC via Docker image](https://user-images.githubusercontent.com/12843654/144696574-68e406b3-2971-4a38-a4dd-2c6a17c6ebf5.png)

# Prerequisites

## Export your EpicGames secrets

* Download [DeviceAuthGenerator](https://github.com/jackblk/DeviceAuthGenerator/releases) for EpicGames. Currently only Windows binary is supported. For Mac/Linux user, follow the guide in README.
* Follow the [User Guide](https://github.com/jackblk/DeviceAuthGenerator)
* After exporting, you should have a file `device_auths.json`.

# Install Docker

Install [Docker Desktop](https://www.docker.com/products/docker-desktop) on your PC. Make sure Docker is running.

Install [Docker Engine](https://docs.docker.com/engine/install/) if you're using non-PC system.

Docker version should be >= 20.10.7.

# Run EFC via Docker

> For V1.5.3 and below, refer [Run with V1.5.3 and below chapter](#run-with-v153-and-below)

* Create a folder `data`
* Put `device_auths.json` & `config.json` into `data` folder.

Content of `config.json` can be copied from [config.example.json](https://raw.githubusercontent.com/Revadike/epicgames-freebies-claimer/master/data/config.example.json). It should look like this:
```bash
.  # <-------- your terminal should be here
└── data
    ├── device_auths.json
    └── config.json
```

Open CMD/Powerbash/Terminal and make sure it is currently in the folder that has `data` folder.

For specific version, replace `latest` with the version tag that is supported in [EFC GithubPackage](https://github.com/users/jackblk/packages/container/package/epicgames-freebies-claimer)


## Windows

> **These commands are for CMD, if you use Powershell, replace `%cd%` with `${PWD}`**

```cmd
docker run --rm --pull always -it --volume "%cd%/data:/app/data" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

## Mac/Linux

Run this command:
```bash
docker run --rm --pull always -it --volume "$(pwd)/data:/app/data" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

## docker-compose

Directory structure:

```bash
.  # <-------- your terminal should be here
├── docker-compose.yml
└── data
    ├── device_auths.json
    └── config.json
```

Content of `docker-compose.yml`:

```yaml
version: "3.2"
  services:
    epic_free:
      image: ghcr.io/jackblk/epicgames-freebies-claimer:latest
      container_name: 'epic_free'
      volumes:
        - ./data:/app/data
      stdin_open: true # docker run -i
      tty: true        # docker run -t
```

Run it with:
`docker-compose run epic_free`

# Notification with Apprise

EFC supports sending notification with [Apprise](https://github.com/caronc/apprise) to multiple platform: Discord, Telegram, emails...

To use this feature, you need to configure `config.json` file in your `data` folder. Check out [Notification with Apprise Guide](https://github.com/Revadike/epicgames-freebies-claimer/wiki/Notification-with-Apprise).



--------------

# Run with V1.5.3 and below

<details>

## Change in V1.5.4
In V1.5.4, `config.json` `history.json` and `device_auths.json` have been moved to data folder in order to isolate config files with code. So while upgrading from V1.5.3 and below to V1.5.4, you need to change your `docker run` command to mount config files to data folder.


## Windows

> **These commands are for CMD, if you use Powershell, replace `%cd%` with `${PWD}`**

Run this command:
```cmd
docker run --rm --pull always -it --volume "%cd%/device_auths.json:/app/device_auths.json" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

Using your local `history.json`:
```cmd
docker run --rm --pull always -it --volume "%cd%/device_auths.json:/app/device_auths.json" --volume "%cd%/history.json:/app/history.json" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

## Mac/Linux

Run this command:
```bash
docker run --rm --pull always -it --volume "$(pwd)/device_auths.json:/app/device_auths.json" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

Using your local `history.json`:
```bash
docker run --rm --pull always -it --volume "$(pwd)/device_auths.json:/app/device_auths.json" --volume "$(pwd)/history.json:/app/history.json" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

## docker-compose

Make a `docker-compose.yml` file as follows in the directory that contains `device_auths.json`:

```yaml
version: "3.2"
  services:
    epic_free:
      image: ghcr.io/jackblk/epicgames-freebies-claimer:latest
      container_name: 'epic_free'
      volumes:
        - ./device_auths.json:/app/device_auths.json
      stdin_open: true # docker run -i
      tty: true        # docker run -t
```

Run it with:
`docker-compose run epic_free`

</details>

--------------

# Developer Guide 🚀

This guide is for Mac/Linux, but it is nearly the same for Windows. Alter it a bit if you're using Windows 😄.

## Build & Test locally

> Note: This will only build for 1 platform on your system. To build for other architectures (ARM-based), read chapter "Pushing images".

To build and test the image locally, use:

```bash
docker build --rm -t epicgames-freebies-claimer .
```

Test locally:

```bash
docker run --rm -it \
    --volume "$(pwd)/data:/app/data" \
    epicgames-freebies-claimer

# Debug via shell
docker run --rm -it epicgames-freebies-claimer sh
```

## Authenticate to DockerHub/GithubPackage

* [Github Package Guide](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-to-the-container-registry)
* Docker Hub: `docker login`. More info here: [docker login](https://docs.docker.com/engine/reference/commandline/login/)

## Push images

> MAKE SURE YOUR LOCAL IMAGE WORKS before using below commands. It it build and push to the registries.

Notes:

* Available architectures are inherited from [Node Base Image supported architectures](https://hub.docker.com/_/node?tab=tags&page=1&ordering=last_updated).
* Only `linux/amd64` image is tested.

```bash
docker buildx build --rm \
    --platform linux/amd64,linux/arm64,linux/ppc64le,linux/s390x,linux/arm/v7,linux/arm/v6 \
    --push \
    -t ghcr.io/jackblk/epicgames-freebies-claimer:latest \
    -t ghcr.io/jackblk/epicgames-freebies-claimer:1.5.6 \
    -t jackblk/epicgames-freebies-claimer:latest \
    -t jackblk/epicgames-freebies-claimer:1.5.6 \
    .
```

Currently I'm using [EFC Builder](https://github.com/jackblk/EFC-Docker-Image) to do the build and push.