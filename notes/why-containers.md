# Why containers? (Module 1.1)

## 1. The problem: "it works on my machine"
My app used Python's `match` (needs Python 3.10+).
- On my laptop (Python 3.12) it worked.
- On the server (Python 3.8) it crashed with `SyntaxError`.
- Upgrading Python on the server could break the other apps already running there (dependency hell).

## 2. The fix: ship the environment, not just the code
Pack the app together with its runtime (Python 3.12 + libraries) into an image.
The same image runs the same way on my laptop, the test server and production.

## 3. Container vs VM (my measurements)

| | Container | VM |
|---|---|---|
| Start time | 0.298 s (`time docker run --rm alpine echo hi`) | 30-60 s boot |
| Size | alpine 13.5 MB, python:3.12-alpine 79 MB | 3-10 GB |
| Kernel | Shares the host kernel | Has its own kernel |
| Isolation | Good (namespaces + cgroups) | Stronger (separate kernel) |

## 4. Image vs container
- Image = cookie cutter (read-only template). Container = a cookie made from it.
- Container c1 wrote `/note.txt` (`docker diff` showed `A /note.txt`).
- A new container from the same image had no file: they are two different containers,
  each with its own writable layer, and the image never changes.
- Immutable: never fix a running container by hand. Change the image, rebuild, redeploy.

## Bonus: DevSecOps
`python:3.8-alpine` was created 2 years ago and is end-of-life (no security fixes).
Containers make it easy to scan images and replace old ones.
