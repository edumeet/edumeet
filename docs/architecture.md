# Architecture overview

This page shows how the eduMEET services fit together in a Docker deployment.
It describes the default Compose setups on the current `main` branch: the
[full Docker deployment](https://github.com/edumeet/edumeet-docker#readme) and
the [minimal deployment](minimal-deployment.md) in this repository. The
diagram shows the default ports; firewall rules and addresses are documented in
each deployment's own guide.

## Components

The first diagram shows the web, signaling and management paths, the second
the audio, video and TURN paths. The proxy and the room server appear in both.

### Web, signaling and management

```mermaid
flowchart TB
    user["Browser<br/>eduMEET web app"]

    subgraph proxy["Nginx proxy"]
        sni["TLS router<br/>by requested domain"]
        web["Website<br/>MAIN_DOMAIN"]
    end
    certbot["Certbot<br/>Let's Encrypt"]

    subgraph services["Compose network"]
        client["edumeet-client<br/>web app files"]
        room["edumeet-room-server<br/>signaling, rooms, peers"]
        mgmt["edumeet-management-server<br/>tenants, rooms, accounts, login"]
        kc["Keycloak<br/>OIDC identity provider"]
        tracker["Tracker<br/>file sharing"]
        dash["edumeet-stats<br/>dashboard (optional)"]
    end

    db[("PostgreSQL<br/>internal-only network")]

    user -->|"443/TCP<br/>HTTPS, WebSocket"| sni
    user -.->|"80/TCP<br/>redirect, certificate check"| web
    sni -->|"MAIN_DOMAIN<br/>4443"| web
    certbot -.->|certificates| web

    web -->|"/ → 80"| client
    web -->|"/socket.io → 8443"| room
    web -->|"/mgmt, /auth → 3030"| mgmt
    web -->|"/kc → 8443"| kc
    web -->|"/trackerURL → 8000"| tracker
    web -.->|"/stats → 3000"| dash

    room -->|"rooms, permissions<br/>3030"| mgmt
    mgmt -->|OIDC| kc
    mgmt -->|5432| db
    dash -.->|sign-in| mgmt

    classDef fullOnly stroke-dasharray: 5 5
    class mgmt,kc,tracker,db,dash fullOnly
    style proxy fill:none
    style services fill:none
```

### Audio, video and TURN

```mermaid
flowchart TB
    user["Browser<br/>eduMEET web app"]

    subgraph proxy["Nginx proxy"]
        sni["TLS router<br/>by requested domain"]
        turntls["TURN over TLS<br/>MEDIA_DOMAIN"]
    end

    room["edumeet-room-server<br/>Compose network"]

    subgraph hostnet["Host network"]
        turn["coturn<br/>TURN relay"]
        media["edumeet-media-node<br/>mediasoup SFU"]
    end

    s3[("Sample storage, S3<br/>(optional)")]
    dash["edumeet-stats<br/>dashboard (optional)"]

    user ==>|"WebRTC audio and video<br/>40000-40249 UDP and TCP"| media
    user -->|"443/TCP<br/>TURN over TLS"| sni
    sni -->|"MEDIA_DOMAIN<br/>3479"| turntls
    turntls -->|3478/TCP| turn
    turn ==>|"relayed media<br/>from 50000-60000/UDP"| media
    room -->|"media control, TLS<br/>3000/TCP"| media

    media -.->|"statistics<br/>127.0.0.1:7070"| s3
    s3 -.->|7070| dash

    classDef fullOnly stroke-dasharray: 5 5
    class s3,dash fullOnly
    style proxy fill:none
    style hostnet fill:none
```

In both diagrams, boxes with a dashed border exist only in the full
deployment. The ports are
the defaults: only 80/TCP, 443/TCP and the media range 40000-40249 (UDP and
TCP) need to be open to the internet. The other ports are used between services
on the host or the Compose network. The coturn relay range 50000-60000/UDP is
used between coturn and the media node; see the networking guides before
restricting it. Each deployment's configuration can change the media ports, so
check the values you actually deploy.

The minimal deployment runs the proxy, Certbot, client, room server, media node and coturn,
with the same proxy routes for `/`, `/socket.io` and TURN over TLS.

## How a meeting connects

- **One public entry point.** Browsers connect to port 443. Nginx reads the
  requested domain name before decrypting: requests for `MAIN_DOMAIN` go to the
  website, and requests for `MEDIA_DOMAIN` go to coturn as TURN over TLS.
- **Signaling and media are separate.** The room server handles joining,
  permissions and signaling over a WebSocket. Audio and video go from the
  browser directly to the media node, or through coturn when a direct
  connection is not possible. Both run on the host network.
- **The room server controls the media nodes.** It connects to each media node
  over TLS and checks the node's certificate. Media nodes can also run on other
  hosts.
- **Managed rooms and login** (full deployment only). The room server asks the
  management server about rooms and permissions. The management server stores
  its data in PostgreSQL, which only it can reach, and signs users in through
  an OIDC provider: the bundled Keycloak or another provider.
- **Call quality statistics** (optional, full deployment only). The media node
  stores statistics samples, and the dashboard shows them after sign-in. See
  [call quality statistics](https://github.com/edumeet/edumeet-docker/blob/main/docs/stats.md).

[SIP room systems](https://github.com/edumeet/edumeet-sip-gateway#readme) join
through a separate gateway deployment, which is not shown here.

## More detail

- Full deployment:
  [installation and architecture](https://github.com/edumeet/edumeet-docker/blob/main/docs/installation.md#architecture),
  [networking and ports](https://github.com/edumeet/edumeet-docker/blob/main/docs/networking.md)
  and [authentication](https://github.com/edumeet/edumeet-docker/blob/main/docs/authentication.md)
- Minimal deployment: [networking](minimal-deployment.md#networking)
- Services: [edumeet-client](https://github.com/edumeet/edumeet-client),
  [edumeet-room-server](https://github.com/edumeet/edumeet-room-server),
  [edumeet-media-node](https://github.com/edumeet/edumeet-media-node) and
  [edumeet-management-server](https://github.com/edumeet/edumeet-management-server)
