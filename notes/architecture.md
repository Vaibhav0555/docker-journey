# Docker architecture (Module 1.3)

1. The chain: docker client -> docker.sock -> dockerd -> containerd -> shim -> runc.
   containerd pulls images and tracks all containers. It starts a shim for each
   container. The shim calls runc. runc creates the container and exits.
   The shim stays as the container's parent.
2. docker.sock is the file the client uses to talk to the daemon.
   Anyone who can use it can run containers as root, so access = root access.
3. Docker Desktop on a Mac (no Linux kernel, so it adds a hidden Linux VM).
   Docker Engine on an Ubuntu server (Linux already has the kernel features).
4. To upgrade Docker without stopping containers: set "live-restore": true
   in /etc/docker/daemon.json. The shim (the container's parent) makes it possible.
