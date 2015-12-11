Install Docker (instructions for linux):
https://docs.docker.com/linux/started

Build Docker image (in golem source root).
```
docker build -t gnr .
```

Run GNR container.
```
docker run gnr
```

Dy default the container's IP address is 172.17.0.X starting from 172.17.0.1.
To check IP addresses type
```
docker network inspect bridge
```