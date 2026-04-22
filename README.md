# Demo for an Helm tutorial

This repository contains code and resources for a tutorial on deploying applications on Kubernetes using Helm.

Summary of the tutorial:
1. Create and test a Spring Boot application (the code is in this repository)
2. Build and test the application as a Docker image: `docker build -t helm-demo .`, `docker run -p 8080:8080 helm-demo`, `docker ps`, `curl localhost:8080/hello`
3. Package the application as a Helm chart: `helm package helm-demo`
4. Deploy the application to Kubernetes using Helm: `helm install helm-demo helm-demo-0.1.0.tgz`
5. Expose the application using Kubernetes services: `kubectl expose deployment helm-demo --type=LoadBalancer --port=8080`
6. Access the application via a browser or curl: `curl http://<load_balancer_ip>:8080/hello`

