# HW-3 Answers

**Emre Şurğun - 230212034**

**1. What is the difference between a readiness and a liveness probe?**

A readiness probe checks whether a container is ready to receive traffic. If it fails, Kubernetes stops sending traffic to that Pod through its Service, but the container keeps running.

A liveness probe checks whether the application is still working. If it fails repeatedly, Kubernetes restarts the container.

**2. Why is a Secret not the same as encryption?**

Kubernetes Secrets store sensitive information separately from ConfigMaps and application code. However, Secret values are Base64-encoded, not necessarily encrypted. Base64 is only an encoding method. Encryption at rest must be configured separately in Kubernetes.

**3. What happens when a container crosses its memory limit?**

If a container exceeds its memory limit, it can be terminated by the system due to an Out Of Memory (OOM) error. Kubernetes reports this as `OOMKilled` and may restart the container, depending on its restart policy.

**Bonus: What happens when you remove the readiness endpoint?**

If the readiness endpoint is removed, the readiness probe fails. Kubernetes marks the Pod as not ready and removes it from the Service endpoints. However, the container continues running unless the liveness probe also fails.

