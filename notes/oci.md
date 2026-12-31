# OCI: Open Container Initiative (Module 1.2)

1. What: OCI stands for Open Container Initiative. Many companies came together
   and created common standards for images, runtimes and distribution (registries).

2. Why it matters: we build an image with Docker, store it in a registry
   (e.g. AWS ECR, private and close to our servers) and run it in Kubernetes.
   The same image works with all 3 tools, which saves time and reduces complexity.

3. Inside an image:
   - index    = which platforms it supports (amd64, arm64, ...)
   - manifest = the packing list: points to the config + layers
   - config   = settings (architecture, default command, PATH)
   - layers   = tar files with the actual Linux folders (bin/, etc/, ...)
