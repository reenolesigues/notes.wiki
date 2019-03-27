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






-----------------------------------

Tutorial: https://www.tutorialspoint.com/kubernetes/index.htm

=========
PRE
=========
Delete all DOCKER_* environment variables after installing docker for windows

===========================
Remove/Create docker machine
Note: For any problem starting your VMs, connect to external network with no VPN
===========================
docker-machine stop default
docker-machine rm default
docker-machine create -d hyperv --hyperv-virtual-switch "External Virtual Switch" default


==============================
Running docker machine and list images
==============================
docker-machine ls
docker-machine start default
	docker-machine start --tls-ca-cert "C:\Program Files\Java\jdk1.8.0_172\jre\lib\security\cacerts" default
docker-machine restart default
docker-machine env
	Error checking TLS connection: Error checking and/or regenerating the certs: There was an error validating certificates for host "192.168.0.17:2376": x509: certificate is valid for 10.74.145.58, not 192.168.0.17
docker-machine regenerate-certs default
docker-machine ls
eval $(docker-machine env default)
docker images

==============
Build an image
==============
docker build -f DOckerfile -t my_tag .

============
Run an image
============
docker run -p 9090:9090 email-service
docker run -it mysql -h [MYSQL_REMOTE_HOST] -P [MYSQL_REMOTE_PORT] -u [MYSQL_REMOTE_USER] --password=[MYSQL_REMOTE_PASSWORD] [MYSQL_REMOTE_DATABASE]

=========================================
kubectl deploy/get/delete images/services
=========================================
kubectl run --image=email-service --port=9090 --image-pull-policy=Never email-service
OR
kubectl create -f demo-app.yml
kubectl port-forward <pod_name> 9090:9090
kubectl log <pod_namme>
kubectl describe po <pod_name>

kubectl get deploy (kubectl get deployments)
kubectl get po (kubectl get pods)
kubectl delete deploy hello

===================================================
Import a certificate to connect to external services
===================================================
import it into the Docker image from which you run your container.
Importing it into the container would only create a temporary writable data layer, which will be discarded when you restart your container.
Something like this answer:
USER root
COPY ldap.cer $JAVA_HOME/jre/lib/security
RUN \
    cd $JAVA_HOME/jre/lib/security \
    && keytool -keystore cacerts -storepass changeit -noprompt -trustcacerts -importcert -alias ldapcert -file ldap.cer
-----------------------------------