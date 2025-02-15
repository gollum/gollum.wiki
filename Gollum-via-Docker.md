# Running Gollum via Docker

**Note**: we do not use the `latest` tag to avoid confusion that can occur when using this tag name. Please use the versioned tags, or the `master` tag for an image that includes the latest features and bugfixes.

A Gollum wiki can be run inside a Docker container on Windows, Mac, or Linux. The official Docker image on Dockerhub for Gollum is [gollumwiki/gollum](https://hub.docker.com/r/gollumwiki/gollum/tags).

## Pulling

For example:

* `docker pull gollumwiki/gollum:master` (latest commit to `master` branch) 
* `docker pull gollumwiki/gollum:6.1.0` (specific version)
* `docker pull gollumwiki/gollum:6.1` (will pull the latest version from the 6.1 range, e.g. 6.1.1 -- uses [semantic versioning](https://semver.org/))

The image tagged `master` is based on [the github `master` branch](https://github.com/gollum/gollum), and is deployed to DockerHub whenever an update to that branch passes the build.

## Running

After pulling, the following will allow you to access your wiki at http://127.0.0.1:4567/ on the host machine:

* `docker run --rm -p 4567:4567 -v $(pwd):/wiki gollumwiki/gollum`
  * `-v $(pwd):/wiki` tells Docker to use the current working directory as the git repository you want to serve your wiki from
  * alternatively e.g. `-v /path/to/my/git/repo:/wiki`
  * add the `-d` flag to the command **before** the image name (`gollumwiki/gollum:tagname`) to run Gollum in the background

Any flags **after** the image name (`gollumwiki/gollum:tagname`) will be passed to the `gollum` command, so you can use all of [Gollum's command line options](https://github.com/gollum/gollum#configuration). For example:

`docker run --rm -p 4567:4567 -v $(pwd):/wiki gollumwiki/gollum:master --mathjax --h1-title`

### Using Docker Compose

An example approach to using Gollum with `docker-compose` can be found [[here|https://github.com/gollum/gollum/wiki/Gollum-via-docker-compose]].

## Troubleshooting

### Adjust permissions to mapped host volume

Starting with version 6.0, the container will run with a non-root user by default. To ensure no permission failures during writes to the mapped working directory either:

*  set the host directory ownership to a host user with UID/GID 1000/1000, using for example `chown 1000:1000 /path/to/my/git/repo`,
*  or using the `-u=<UID>` option run the container with a host user that has the same UID/GID as the host directory to be mapped to the gollum container. For example:
   `docker run --name gollum-test --rm -u=1001 -p 4568:4567 -v $(pwd):/wiki gollumwiki/gollum:master`

If the host directory is not writable, you will see a warning in the container logs: `Warning: /wiki directory does not exist or is not writable. Adjust permissions to mapped host volume.`

# Building your own Docker image

The following guide is aimed at those who want to create their own image, and assumes a minimal working knowledge of Docker. Note that there are also some ready-to-use 3rd Party Docker images at docker Hub. See [below](#3rd-party-docker-images-at-docker-hub).

## Prerequisite: Docker
If you don't have Docker already installed, Docker Toolbox is a convenient package of the Docker binary, VirtualBox (which is used to house containers) and a GUI called Kitematic. Download the version for your operating system here: [https://www.docker.com/docker-toolbox](https://www.docker.com/docker-toolbox)

After Docker installs, choose to launch the **Docker Quickstart Terminal** which will automatically setup Docker and VirtualBox for the first time.

_Be sure to note the IP of the docker virtual machine, if running through VirtualBox!_
```
                        ##         .
                  ## ## ##        ==
               ## ## ## ## ##    ===
           /"""""""""""""""""\___/ ===
      ~~~ {~~ ~~~~ ~~~ ~~~~ ~~~ ~ /  ===- ~~~
           \______ o           __/
             \    \         __/
              \____\_______/


docker is configured to use the default machine with IP 123.456.78.90
For help getting started, check out the docs at https://docs.docker.com
```

## Preparing the Gollum Workspace
* Create a new folder on your machine to house your Wiki. This guide will assume `~/my-gollum-wiki`
* Navigate to the workspace folder and create a new, local Git repository. This is what Gollum will use to save commits.
```
cd ~/my-gollum-wiki
git init
```

## Run the latest docker hub container
[Docker Location](https://hub.docker.com/r/gollumwiki/gollum)

* If you are not in the `~/my-gollum-wiki` location, then go there first

```
docker run --rm --name gollum -d -v $(pwd):/wiki -p 4567:4567 gollumwiki/gollum:master
```
The docker image will be pulled down if necessary, then will go into the background.

*Note* When running on Windows, the host path may need to be prepended with an extra slash as shown below:
Special thanks to (https://github.com/dduportal-dockerfiles/docker-compose/issues/1) for highlighting this issue.

This will bind our current folder as a symlink to the container's `/wiki` folder. Note: if Docker is running _inside_ VirtualBox (e.g. on Windows or Mac) then this is the IP of VirtualBox as noted above, not localhost of the OS. See the following discussion on setting up automatic VirtualBox forwarding to localhost: [https://forums.docker.com/t/using-localhost-for-to-access-running-container/3148/3](https://forums.docker.com/t/using-localhost-for-to-access-running-container/3148/3)

## Accessing the Gollum GUI
* Access the GUI using the web browser [http://127.0.0.1:4567](http://127.0.0.1:4567) or the IP:4567 of the VirtualBox host.

# 3rd Party Docker images at Docker Hub

There are a couple of [ready-to-use Gollum Docker Images to be found at Docker Hub](https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=gollum&starCount=0). A quick overview

* [suttang/gollum](https://hub.docker.com/r/suttang/gollum/): Plain gollum; ubuntu:14.04; Most stars
* [winkapp/docker-gollum](https://hub.docker.com/r/winkapp/docker-gollum/): Plain gollum, forked from suttang/gollum, newer. Most pulls.
* [genebarker/gollum](https://hub.docker.com/r/genebarker/gollum/): Gollum & Apache; Debian 8 (Jessie) with support for HTTP and strict HTTPS (HSTS)
* [justbuchanan/gollum-docker](https://hub.docker.com/r/justbuchanan/gollum-docker/): Gollum with Rugged Adapter; Archlinux;
* [l3iggs/gollum](https://hub.docker.com/r/l3iggs/gollum/): Gollum & thin, HTTPS; Archlinux
* [pjeby/gollum-portable](https://hub.docker.com/r/pjeby/gollum-portable/): Gollum's git author can be configured
* [silviof/docker-gollum-wuki](https://hub.docker.com/r/silviof/docker-gollum-wuki/): Gollum with yaml config
* [heichblatt/gollum](https://hub.docker.com/r/heichblatt/gollum/): Gollum & Apache
* [cloudogu/smeagol](https://github.com/cloudogu/smeagol): Gollum in JRuby, CAS, SCMManager, Support for Multiple Repos
* [schnatterer/gollum-galore](https://hub.docker.com/r/schnatterer/gollum-galore/): Gollum & Caddy (Other Options: NGINX, Traefik); Alpine; HTTPS, HTTP2, GZIP, BasicAuth, etc. ; Openshift v3 Example;
* [adtac/gollum-alpine](https://hub.docker.com/r/adtac/gollum-alpine/): Gollum in a simple alpine-based Docker image with nothing extra.

# Podman

With [rootless Podman](https://github.com/containers/podman?tab=readme-ov-file#rootless) on a SELinux-enabled system (e.g. Fedora):

- use `--userns=keep-id:uid=1000,gid=1000` to map the [non-root user (www-data) in the container](https://github.com/gollum/gollum/pull/1894) to your user,
- mount volumes with `:z` or similar to relabel the host dir and allow the container to read/write in it.

See podman-run(1) for more information.

```sh
podman pull gollumwiki/gollum:master
podman run --name gollum --rm --userns=keep-id:uid=1000,gid=1000 -v ~/my-gollum-wiki:/wiki:z -p 4567:4567 gollumwiki/gollum:master
```

# Unraid

Gollum is available in the [Community Apps](https://unraid.net/community/apps) store on Unraid. After [installing the Community Apps plugin](https://forums.unraid.net/topic/38582-plug-in-community-applications/) on your Unraid machine, simply search for "gollum" and select the resulting app (provided by grtgbln's repository). Follow the on-screen instructions to set up the container, including mapping the Web UI port and (optionally) changing the directory to store Gollum data on your system. Out of the box, this does not provide customization; you can manually edit this app template to pass in a `config.rb` file (see [Docker Compose for example](https://github.com/gollum/gollum/wiki/Gollum-via-docker-compose))