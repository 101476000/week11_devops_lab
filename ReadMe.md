# Lab 11 – Containerization

This project contains a simple Flask app running in a Docker container.

## Build Docker image
docker build --tag=hellodocker .

## List images
docker image ls

## Run the container
docker run -p 4000:80 hellodocker

## Test
curl http://localhost:4000

## Stop container
docker container ls
docker container stop <id>