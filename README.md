# Problemwithdocker
We will be listing few problems associated with Docker and how to overcome them.

1. Data Persistence
By default, container data is lost when the container stops or is removed.
Ways to overcome-
 Use Volumes (`docker volume create mydata`) for persistent storage.
 Use Bind Mount

2. Security Concerns

As Containers share the same kernel, a compromised container can affect the host.
Ways to overcome-
Run containers as non-root users
Keep images updated and use minimal base images (Alpine, Distroless).
Use IAM roles for tasks instead of embedding secrets.

3. Large Image Sizes
 Big images = slow builds, pushes, and deployments.
Ways to overcome-
Use multi-stage builds to separate build & runtime.
Use Distroless images instead of Ubuntu.


