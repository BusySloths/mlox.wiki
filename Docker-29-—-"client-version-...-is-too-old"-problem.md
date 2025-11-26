# Docker 29 — "client version ... is too old" problem

### Update
As of 26.11.2026 MLOX will install the patch autom. for new Ubuntu servers (for localhost mac OSX you still need to apply the path manually).

Summary
- After upgrading Docker Engine to version 29, some services (notably Traefik) report an error like:
  "Error response from daemon: client version 1.24 is too old. Minimum supported API version is 1.44, please upgrade your client..."
  This prevents those services from talking to the Docker daemon even though the daemon is running.

Symptoms
- Traefik logs show errors such as:
  "Failed to retrieve information of the docker client and server host error=\"Error response from daemon: client version 1.24 is too old...\""
- Other Docker-client-based services may fail to start or repeatedly retry with similar API-version errors.
- Docker daemon itself is running; docker CLI operations that use the current client work, but older embedded clients (in third-party binaries/containers) fail.
- Observed after upgrading Docker Engine to version 29.*

Environment
- Affects Docker Engine v29 (Docker Desktop on macOS and Docker Engine on Linux).
- Notable affected service: Traefik (see issue traefik/traefik#12253), but any software that embeds an older Docker client API may be impacted.
- Host examples:
  - macOS: Docker Desktop (macOS builds that include Docker Engine v29)
  - Ubuntu: tested on Ubuntu 24.04 (other distros/versions not tested here)

Root cause
- Docker Engine v29 enforces a newer minimum API version by default. Older embedded/linked clients (or services using older Docker SDKs) present older API versions (e.g., "1.24"), which the new daemon rejects. The daemon exposes a configuration option to lower the minimum accepted client API version; adjusting that setting restores compatibility for older clients.

Solution / Workarounds

A) macOS — Docker Desktop (Docker Engine v29)
1. Open Docker Desktop → Settings / Preferences.
2. Navigate to "Docker Engine".
3. Edit the JSON to include the min-api-version key. Example minimal snippet you can merge into the existing JSON:
   {
     "builder": {
       "gc": {
         "defaultKeepStorage": "20GB",
         "enabled": true
       }
     },
     "experimental": false,
     "min-api-version": "1.24"
   }
   - The important line is: "min-api-version": "1.24"
4. Click "Apply & Restart" in Docker Desktop.
5. Confirm affected services (Traefik, etc.) can now connect to the Docker daemon.

Notes:
- Keep the rest of your daemon.json as-is — only add or update the "min-api-version" field.
- Restarting Docker Desktop applies the change.

Source: https://www.docker.com/blog/docker-engine-version-29/

B) Ubuntu 24.04 — systemd Docker package (example)
(Adapted from discussion in the Traefik issue: https://github.com/traefik/traefik/issues/12253#issuecomment-3515555316)

1. Create a systemd override for the docker.service unit:
   sudo systemctl edit docker.service

2. In the editor that opens, add the following in the right place:
   [Service]
   Environment=DOCKER_MIN_API_VERSION=1.24

   (Save and close the editor.)

3. Reload systemd and restart Docker:
   sudo systemctl restart docker

4. Restart the affected services (e.g., Traefik) so they reconnect.

Notes:
- The override sets the DOCKER_MIN_API_VERSION environment variable for the docker daemon process. Changing this affects how the daemon negotiates/accepts client API versions.
- Example sequence used/tested on Ubuntu 24.04. Other distros or how Docker is packaged may require adapting these steps.

Verification
- Traefik logs no longer show the "client version ... is too old" error.
- Services that previously failed with API-version errors can successfully connect and operate.
- Optionally check Docker daemon info to confirm configured min API (where available) and test an older client if you have one:
  - Observe service logs, restart logs, or run a test client that previously failed.

Caveats and recommendations
- Lowering the server's min API version increases compatibility with older clients but may expose the daemon to older client behavior. Prefer upgrading the client/service to use a supported newer Docker API when feasible.

Related
- Traefik issue: https://github.com/traefik/traefik/issues/12253
- Docker Engine v29 blog/post: https://www.docker.com/blog/docker-engine-version-29/
- Comment with Ubuntu systemd override example: https://github.com/traefik/traefik/issues/12253#issuecomment-3515555316

Date: 2025-11-26
Author: @nicococo
Status: workaround