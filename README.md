# links-page

My personal links page, live at **https://links.joshuaweaver.net**.

It's a single hand-written HTML page (no frameworks) with a dark maroon and gold look taken from my X banner. It runs as an `nginx:alpine` Docker container on my Proxmox homelab, managed in Portainer, with Cloudflare in front for DNS.

## Run it yourself

```bash
docker compose up -d
```

Then open http://localhost:8480.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: layout, styles and links. |
| `docker-compose.yml` | Serves the page with nginx on port 8480. |

I replaced an older LittleLink container with this page in December 2026 so I could control the design.
