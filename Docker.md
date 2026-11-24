The NextDNS CLI is provided as pre-built docker images on DockerHub. Replace `c2ke6y` in the examples below with your profile ID.

## Run with Docker port translation:

```
docker run -d -p 53:53/tcp -p 53:53/udp nextdns/nextdns run -listen=:53 -profile=c2ke6y
```

With this method, LAN clients will be seen by the CLI via their internal Docker NATed IPs instead of their actual LAN IP. Host detection won't work either.

## Run with Docker host network:

```
docker run -d —-network-host nextdns/nextdns run -listen=:53 -profile=c2ke6y
```

In this mode, LAN clients will be seen with their own IP.

You need to handle the launch of the Docker on system startup.