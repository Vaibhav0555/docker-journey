# docker-journey 🐳

My path from zero to Docker Certified Associate (DCA) and EX188.
Practice on a MacBook Air (Apple Silicon) with Docker Desktop.

## Module 0: Linux for containers ✅

### What is a container made of?
A container is just a **normal Linux process** with 3 things added:
1. **Namespaces**: control what the process can *see*
2. **cgroups**: control how much it can *use*
3. **An image**: its own files (a folder packed as a tar)

### Namespaces (what I saw myself)
- **pid**: inside the container my process was PID 1, but the host saw it as PID 575.
- **uts**: with `unshare --uts` I changed the hostname to `mybox`, and the outside never changed.
- **user**: shared with the host by default, so root in a container = root on the host.

### cgroups (what I saw myself)
- `-m 100m` just writes `104857600` into `/sys/fs/cgroup/memory.max`.
- Over the memory limit, the kernel's OOM killer killed the process: exit code **137**, `OOMKilled: true`.
- Over the CPU limit (`--cpus 0.5`), it is only slowed down (stayed at 50%).

### Container vs VM
A VM has its **own kernel**. A container **shares the host's kernel**.
Proof: my Ubuntu container reported the kernel `6.10.14-linuxkit`, which is Docker Desktop's VM kernel.

    [ process ]   [ process ]   [ process ]
    walls+meter   walls+meter   walls+meter
    ( namespaces + cgroups + image files )
    ---------------------------------------
         [ one shared Linux kernel ]


## Projects done
- Log detective (grep, pipes) · Team server (users, permissions)
- On-call engineer (systemd, signals) · Shop website down (ports, DNS)
- Container with bare hands (unshare, chroot, cgroups)
- Linux lab box: SSH key login, sudo user, hardened sshd
