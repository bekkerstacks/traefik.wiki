
Environment Variables Required for HTTP Mode:

- DOMAIN
- PROTOCOL

Deploy the Traefik Stack:

```
$ DOMAIN=localhost PROTOCOL=http bash deploy.sh
Username for Traefik UI: ruan
Password for Traefik UI: deploying traefik stack in http mode
Creating network public
Creating config proxy_traefik_htpasswd
Creating service proxy_traefik
Traefik UI is available at:
- http://traefik.localhost
```

Navigating to the Traefik Dashboard, after providing your username and password, you should see the Traefik UI:

![](![image](https://user-images.githubusercontent.com/50801771/64283759-56b0a680-cf58-11e9-9f85-6721ab3b1500.png))