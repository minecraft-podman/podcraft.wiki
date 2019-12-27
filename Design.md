podcraft is podman-based tooling for container-based Minecraft servers. It's based on [podman](https://podman.io/)

Components
==========

These are the core components of a pod:

* `podcraft`: Management script to setup and manipulate the pod and containers. Installed to the host, interacts deeply with podman
* server container: The actual minecraft server ([`docker-server`](https://github.com/minecraft-podman/docker-server))
* management container: A sidecar container exposing an admin API and handles management tasks. Extremely pluggable. (Receives a podman varlink socket so that it may execute additional job containers.)

Additionally, these are some suggested components:

* User server: Hosts maps produced by an overviewer job, provides user signup and other web-based user management.

Management interface
--------------------

Mostly plug-in based. By default, ships with plugins:

* rcon: Exposes an HTTP endpoint for interacting with rcon
* snapshot: Periodically makes safe snapshots of the world data (doing the save-off/save-all/save-on dance) and then runs jobs using that data (such as upload to cloud, run overviewer, etc)
* access: Manipulate the whitelist, banlist, and oplist

podcraft options
================

podcraft applies some opinions about its core, but here are some ways you can extend it:
* Define additional volumes
* Add containers
* Override the image used for core containers
* (Eventually) Secrets

As well as the obvious defining of the server itself, including:
* Vanilla/modded, including modpack stuff
* Many of the values in `server.properties`