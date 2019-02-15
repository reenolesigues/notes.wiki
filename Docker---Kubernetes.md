# Docker
## List docker VMs
docker-machine ls
## Run docker VM (Hyper-V)
docker-machine start default
## Stop docker VM
docker-machine stop default

## Generate docker image using the Dockerfile
docker build -f /path/to/a/Dockerfile -t <app_tag> .
## Run docker image Dockerfile
docker run <image_name>
> FROM openjdk:8-jdk-alpine
VOLUME /tmp
ARG DEPENDENCY=target/dependency
COPY ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY ${DEPENDENCY}/META-INF /app/META-INF
COPY ${DEPENDENCY}/BOOT-INF/classes /app
ENTRYPOINT ["java","-cp","app:app/lib/*","org.wry.services.dockerkube.DockerKubeDemoRunner"]
## Run docker image via docker compose (docker-compose.yml) - for multiple services
docker-compose up
> version: '0.0.1-SNAPSHOT'
services:
  web:
    build: .
    ports:
     - "8083:8083"
  <other_web_service>



# Kubernetes [Minikube]
## Start minikube
minikube start --vm-driver=virtualbox --bootstrapper kubeadm --v=6 --logtostderr
## View current minikube configuration
minikube docker-env
## Set environment variables
eval $(minikube docker-env)
## Deploy docker image to kubernetes
kubectl run <any_service_name> --image=<docker_image> --port=<service_port> --image-pull-policy=Never
## Get all deployed services list
kubectl get deployments
## Get all running services in pods list
kubectl get pods
## View cluster information
kubectl cluster-info
## View minikube dashboard for deployed/running services
minikube dashboard