# Docker production example

Allow lonewolf to get the letsencrypt challenges:

```caddyfile
http://xmpp.example.com {
        reverse_proxy :5280
}
```

Make sure to change the domain from xmpp.example.com to your (sub)domain.

Build and run:

```sh
docker compose build
docker compose up -d
```

## Update

Edit the Dockerfile args CHECKSUM and VERSION

1. Go to https://github.com/lonewolf-im/lonewolf/releases/latest
2. Set the new version excluding `v` prefix to the VERSION arg
3. To get the checksum run `curl -sL https://github.com/lonewolf-im/lonewolf/archive/refs/tags/v0.4.3.tar.gz | sha256sum`, and set it to the CHECKSUM arg

## Selfhosting behind a NAT

Open ports 80, 443, 5222, 5269 on your router.

