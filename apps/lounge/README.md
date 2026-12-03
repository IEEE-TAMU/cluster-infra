# Lounge

Web UI for the IEEE TAMU officer lounge. It authenticates through the portal's
OpenID Connect provider and proxies playback controls to the `lounge-music`
agent, print jobs to the `print-agent`, and 3D print jobs to the
`bambu-printer-agent` on `ieee-tamu-5B`.

- Host: `lounge.ieeetamu.org`
- Image: `ghcr.io/ieee-tamu/lounge:0.1.6`
- Portal client: `oidc__Pe6cCksIt9m5wJX` (managed in `/admin/oidc-clients`)
- Music agent: `http://192.168.1.10:8787`
- Print agent: `http://192.168.1.10:8788`
- 3D printer agent: `http://192.168.1.10:8789`

The pod needs egress to the lounge host on TCP 8787, 8788, and 8789 and to
`portal.ieeetamu.org` on TCP 443. Only Traefik is allowed to reach the app on
TCP 3000.

The 3D print page uses an upload → map → start flow. It uploads the
`.gcode.3mf` to the Bambu agent, shows the sliced materials alongside the live
AMS/external filaments, and requires an explicit selection for every sliced
material before it submits the job. There is no automatic matching.

The 2D print page supports manual whole-stack virtual duplex. The page shows the
same reload animation for long-edge and short-edge binding; the print agent
rotates the back pages in software. Virtual duplex is PDF-only and one copy per
job. After the front sides finish, the queue card shows the reload prompt and a
Continue button.

Access is officer-only: the portal callback rejects non-officers, and every page
and API route requires the `officer` or `admin` role.

`lounge-secrets` contains `PORTAL_OIDC_CLIENT_SECRET` and `SESSION_SECRET`.
`PRINT_AGENT_TOKEN` and `BAMBU_AGENT_TOKEN` can be added there to match the
agents' `tokenFile` settings. The matching OIDC client secret and signing key
live in `secrets/portal.yaml`.
