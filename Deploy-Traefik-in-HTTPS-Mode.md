
Environment Variables Required for HTTPS Mode:

- EMAIL
- DOMAIN
- PROTOCOL

Deploy the Traefik Stack:

```
$ EMAIL=me@mydomain.com DOMAIN=mydomain.com PROTOCOL=http bash deploy.sh
Username for Traefik UI: ruan
Password for Traefik UI: deploying traefik stack in http mode
Creating network public
Creating config proxy_traefik_htpasswd
Creating service proxy_traefik
Traefik UI is available at:
- https://traefik.mydomain.com
```

Verify that the Traefik service is running:

```
$ docker service ls
ID                  NAME                MODE                REPLICAS            IMAGE               PORTS
0wga71zbx1pe        proxy_traefik       replicated          1/1                 traefik:1.7.14      *:80->80/tcp
```

Navigating to the Traefik Dashboard, after providing your username and password, you should see the Traefik UI:

![](![image](https://user-images.githubusercontent.com/50801771/64283759-56b0a680-cf58-11e9-9f85-6721ab3b1500.png))