# Example

![Download & Use EFC](https://user-images.githubusercontent.com/12843654/121718867-f6776d00-cb0c-11eb-97f1-bd9adceeaacc.png)

# Prerequisites

## Export your EpicGames secrets

* Download [DeviceAuthGenerator](https://github.com/xMistt/DeviceAuthGenerator/releases) for EpicGames. Currently only Windows binary is supported. For Mac/Linux user, follow the guide in README.
* Follow the [User Guide](https://github.com/xMistt/DeviceAuthGenerator)
* After exporting, you should have a file `device_auths.json`.

# Install Docker

Install [Docker Desktop](https://www.docker.com/products/docker-desktop) on your PC. Make sure Docker is running.

# Run EFC via Docker

Open CMD/Powershell/Terminal and make sure it is currently in the folder that has `device_auths.json`.

For specific version, replace `latest` with the version tag that is supported in [EFC GithubPackage](https://github.com/users/jackblk/packages/container/package/epicgames-freebies-claimer)

## Windows

Run this command:
```cmd
docker run --rm -it --volume "%cd%/device_auths.json:/app/device_auths.json" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

Using your local `history.json`:
```cmd
docker run --rm -it --volume "%cd%/device_auths.json:/app/device_auths.json" --volume "%cd%/history.json:/app/history.json" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

## Mac/Linux

Run this command:
```shell
docker run --rm -it --volume "$(pwd)/device_auths.json:/app/device_auths.json" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

Using your local `history.json`:
```shell
docker run --rm -it --volume "$(pwd)/device_auths.json:/app/device_auths.json" --volume "$(pwd)/history.json:/app/history.json" ghcr.io/jackblk/epicgames-freebies-claimer:latest
```

--------------

# Developer Guide 🚀

This guide is for Mac/Linux, but it is nearly the same for Windows. Alter it a bit if you're using Windows 😄.

## Build & Tag image

You can build an tag it with multiple `name:tag`. Below example is building & tagging for Github Package and Dockerhub, assuming we are building for the latest version.

```shell
docker build --rm \
    -t ghcr.io/jackblk/epicgames-freebies-claimer:latest \
    -t ghcr.io/jackblk/epicgames-freebies-claimer:1.5.3 \
    -t jackblk/epicgames-freebies-claimer:latest \
    -t jackblk/epicgames-freebies-claimer:1.5.3 \
    .
```

## Authenticate to Dockerhub/GithubPackage

* [Github Package Guide](https://docs.github.com/en/packages/working-with-a-github-packages-registry/migrating-to-the-container-registry-from-the-docker-registry#authenticating-to-the-container-registry)
* Docker Hub: `docker login`. More info here: [docker login](https://docs.docker.com/engine/reference/commandline/login/)

## Push the image

Push the image with `name:tag` that you built earlier.

```shell
# Pushing the latest version to Github Package
docker push ghcr.io/jackblk/epicgames-freebies-claimer:1.5.3
docker push ghcr.io/jackblk/epicgames-freebies-claimer:latest

# Pushing the latest version to Docker Hub
docker push jackblk/epicgames-freebies-claimer:1.5.3
docker push jackblk/epicgames-freebies-claimer:latest
```