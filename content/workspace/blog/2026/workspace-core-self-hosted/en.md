# Workspace Core: a self-hosted work platform in your infrastructure

![Workspace Core connects applications, modules, integrations and data](https://raw.githubusercontent.com/Osauhing-X/public/www/content/workspace/blog/2026/workspace-core-self-hosted/cover.png)

Workspace Core is a self-hosted package platform for organisations that want to run work tools and retain persistent data on their own computer, NAS or server. Core is installed with Docker, and its administration interface brings applications, modules, integrations, background work and settings into one place.

<div class="css _radius _padding grid gap" style="margin-block: 1.5rem;">
  <div class="flex _wrap _space gap _2"><span class="css _color _dark">WORKSPACE CORE</span><strong>One local runtime, your choice of packages</strong></div>
  <p>Core manages package installation and execution. The actual business capabilities come from separate applications, modules and integrations selected for the workflow.</p>
</div>

## What does self-hosted mean here?

Core runs in a Docker-capable environment and keeps settings and package data in the persistent `core-data` volume. The administration interface opens on local port 3000 by default. A public domain, open firewall port or reverse proxy is not required to get started locally.

This does not mean that every installed application automatically receives a separate container. Node applications run as Core-managed processes, while static applications use Core’s managed file server. Installing unknown code does not make it safe—use only sources you trust.

## Application, module and integration

The Workspace package model separates three responsibilities:

| Package | What does it own? | Example |
| --- | --- | --- |
| **Application** | An independent managed Node application or static website | Website or a custom HTML application |
| **Module** | A focused tool that may attach to a compatible application | Calendar, Customers CRM or Routes |
| **Integration** | A server-side connection to an external system | GitHub, Resend, Stripe or Cloudflare |

This distinction keeps each tool’s role understandable. A module does not automatically become a public website, and an integration does not grant permissions that its manifest and environment have not declared.

## Packages from your source or the official catalogue

Packages can be connected from a local or NAS folder, a GitHub repository or the licensed official catalogue. Core validates the manifest, copies the selected package into its persistent data space and keeps different sources in isolated environment groups.

Official catalogue access is bound to Core’s immutable installation ID, administrator email and Workspace token. Entitlement can be activated as monthly access or for a selected duration. Core never receives an OUX, Extaas or GitHub private credential: the catalogue service verifies access on the server and returns the permitted official branch.

## Administration, jobs and automations

Core navigation is grouped by purpose:

- **Portal** provides the installation overview;
- **Library** contains sources, integrations, modules and applications;
- **Work** contains schedules, automations and active or failed jobs;
- **System** contains settings, environment groups and runtime events.

In full execution mode, Core can manage persistent application processes and background schedules. In constrained `request-only` mode, package cron work and application processes remain disabled. The interface displays the active limitation so the hosting environment is not presented as more capable than it is.

The Automations view can run saved workflows, but installed package trigger declarations do not yet connect every provider event automatically. Do not rely on an unattended event-driven process until its specific event source and delivery path are implemented and tested.

## Updates remain under administrator control

Refreshing a source may reveal a new package version, but it does not install the update automatically. An administrator can review the change before applying it. Updating the Core container retains the persistent `core-data` volume; deliberately deleting the volume also removes local data.

This controlled model suits an organisation that wants to avoid invisible automatic changes and align updates with testing, backups and maintenance windows.

## Who is Workspace Core for?

Workspace Core is a practical fit when:

- the organisation has a Docker-capable computer, NAS or server;
- tools should be added as modules and integrations;
- local administration and controlled package updates matter;
- the team is prepared to manage HTTPS, backups and trusted package selection.

Core does not replace sound deployment practice. Authentication for a public application, domain setup, TLS, backups and external service accounts must still be configured for the real use case.

## Start with a controlled installation

Install Core with the official Docker Compose file, create the local administrator password on first launch and connect only the package source you need. Before using real data, test recovery, access control, logs and the complete customer journey end to end.

- [Workspace Core installation guide](/en/docs/getting-started)
- [Workspace Core overview](/en/docs/workspace-core)
- [Connect package sources](/en/docs/connect-packages)
- [View the Workspace Core offer](https://extaas.com/en/store)
