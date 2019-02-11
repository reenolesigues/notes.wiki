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
> asd
## Run docker image via docker compose (docker-compose.yml) - for multiple services
docker-compose up
> asd