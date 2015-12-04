Build Docker image (in golem source root).
```
docker build -t gnr .
```

Run GNR container.
```
docker run -P gnr
```

Dy default the container's IP address is 172.17.0.X starting from 172.17.0.1.