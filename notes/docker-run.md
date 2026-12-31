# What happens on docker run (Module 1.4)

1. docker run = pull (only if the image is missing) + create + start.
   The second time, pull is skipped because the image is already stored.
2. States: Created (docker create) -> Up / running (docker start)
   -> Exited (the program ends; Exited (0) = success).
3. Every docker run creates a NEW container, and stopped ones stay until
   deleted. Use --rm to delete the container automatically when it exits.
4. docker events order: create -> attach -> network connect -> start
   -> network disconnect -> die (exitCode=0) -> destroy (because of --rm).
   The whole life of "docker run --rm alpine echo hi" took about 0.18 seconds.
