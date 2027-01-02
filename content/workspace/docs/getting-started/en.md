# Install Workspace Core and try one workflow

Start where someone does the same work twice. If the office copies online orders into a warehouse spreadsheet, for example, you do not have to replace the shop or spreadsheet just to try Workspace. Install Core, add one trusted package and test it with a sample order.

**You need:** Docker with Compose, persistent disk space and access to the machine that will run Core. You do not need a public domain or an OUX account for local setup. You choose the machine and manage the installation, updates and backups.

## 1. Choose where Core will run

| If you want to… | Start here |
| --- | --- |
| Try it on your own computer | Use Docker Desktop on Windows or macOS, or Docker Engine with Compose on Linux. Start by opening Core from the same machine. |
| Keep Core running continuously | Use a Docker-capable server or NAS with enough disk space. On Proxmox, Docker can run in a Linux virtual machine, for example. |
| Use Coolify or another container manager | Use the published Core image, map the appropriate port and mount persistent storage at `/data` inside the container. A separate Compose file is not required if the manager provides equivalent configuration. |

## 2. Start with Docker Compose

1. Save [docker-compose.yml](https://raw.githubusercontent.com/Osauhing-X/public/www/assets/downloads/workspace/docker-compose.yml) in its own folder. It uses `ghcr.io/osauhing-x/workspace-core:latest` and mounts the named `core-data` volume at `/data` inside the container.
2. For a test confined to the Docker host, change the port mapping from `"3000:3000"` to `"127.0.0.1:3000:3000"`. To test from another device, use the Docker host’s LAN address and restrict access to a trusted network. Do not expose Core administration directly to the internet.
3. Open a terminal in that folder and run:

```sh
docker compose pull
docker compose up -d
docker compose ps
```

On the same machine, open `http://localhost:3000`. If Docker is on another machine, `localhost` means your own device, not the server. Use the Docker host’s LAN address and mapped port instead.

## 3. Create the local owner account

On first visit, choose **Create the owner account** and enter an email address and a password of at least 12 characters. You can set up authenticator-based two-factor authentication now or later. This account is local to your Core installation; it is not an OUX Self-service account.

If the page does not open, first check whether `docker compose ps` shows the service running, then run `docker compose logs --tail=80 core`. If host port 3000 is already in use, change the left-hand port in the mapping and use that port in the browser. The port inside the container remains 3000.

## 4. Try one package and verify the outcome

1. Open **Library → Packages**. Add a suitable source, such as a GitHub repository or ZIP, and read the package description and requirements. A paid catalogue is not required to run Core.
2. Install the package. If it needs a connection or environment value, follow its own instructions. Keep real customer information and production secrets out of the first test.
3. Open the installed package under its type in Library. Run one end-to-end test: for example, enter a sample order and check that it appears in the right work view.
4. If something stalls, check **System → Logs** first, then the package’s own logs. Older versions may show **Work → Jobs** or **System → Processes** instead. A green process status alone does not establish that the data arrived correctly.

## Before using it for daily work

Back up `/data` and the deployment configuration, and try restoring them in a separate test installation. Do not casually change the Compose project name or volume in a working setup: Core may start with a new empty volume. **Do not use `docker compose down -v` to update**: it removes the named Compose volumes.

## Updating an existing installation

After backing up and checking active work, run these commands from the existing Compose folder:

```sh
docker compose pull
docker compose up -d --timeout 45
docker compose ps
```

Open Core again, verify one important workflow and check scheduled jobs and applications. Keep the previous image digest and the pre-update backup: replacing the image alone may not undo data changes made by an update.

Continue with [settings, backups and updates](/en/docs/settings) · [connecting services](/en/docs/integrations-guide) · [publishing only the application you need](/en/docs/landing-page).

[Back: Workspace Core overview](/en/docs/workspace-core)
