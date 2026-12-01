# Workspace v2: one Core, your choice of tools

Workspace v2 is a self-hosted package platform. Run Core on a Docker-capable computer, NAS or server. Core manages installations, settings, application processes and background work; business features belong to installed packages.

<<<<<<< HEAD
## Package types

| Component | Purpose | Example |
| --- | --- | --- |
| Application | An independent managed Node application or static HTML website | Website, a custom HTML site |
| Module | A focused business tool installed and opened independently | Routes, Calendar, Customers CRM |
| Integration | A server-side connection with declared actions and credentials | GitHub, Resend, Stripe, Cloudflare |
| Service | A managed background process without a standalone web interface | A scheduled worker |

Install modules in Discovery and open them from Library → Modules. An application can list connected modules and open their own pages.
=======
## The building blocks

| Component | Purpose | Example |
| --- | --- | --- |
| Application | An independent managed Node application or static HTML website | A custom Node application or HTML site |
| Module | A focused business tool installed and opened independently | Calendar, Customers CRM |
| Integration | A server-side connection with declared actions and credentials | GitHub, Resend, Stripe, Cloudflare |
| Service | A package explicitly declared to run background work without its own application UI | A custom background worker |

Install modules through **Packages → Discovery** and open them from **Library → Modules**. An application can list connected modules and link to their own pages.

## Header and navigation

The grid button at the top left opens **Collection**, with the Workspace, Library, Work and System destinations available to your account. Groups flow into columns according to screen width. **Starred** is in the Workspace group inside Collection.

The navigation beneath the top bar stays at the top when scrolling. At widths up to 1000 px, **Preferences**, **Notifications**, **Account** and **Menu** move to the bottom bar. Accessibility preferences are saved only in the current browser; they do not change server permissions or preferences on another device. Close a popover with its close button or Escape.

Website Application, Contact Form, Forms Surveys and Routes were removed from the infrastructure bundle catalogue on 9 November 2026. They are no longer installable examples from that bundle. Core still supports custom applications; a suitable website implementation must be supplied separately.
>>>>>>> eb468bb28b8c8228c95ffbe665daed2eed3fc80e

## Where to start

1. [Install Core](/en/docs/getting-started).
<<<<<<< HEAD
2. Add your package source under **Library → Packages → Source**.
3. Find a package under **Discovery** and review its requirements before installing.
=======
2. Add your package source in **Packages → Source**.
3. Configure required integrations, then install the application or module.
>>>>>>> eb468bb28b8c8228c95ffbe665daed2eed3fc80e
4. Verify its readiness, actual content and error handling.
5. Publish only after checking authentication, HTTPS and backups.

Core administration is private. A public application has its own authentication responsibilities; adding a domain does not implement user accounts.

## Your installation and account

<<<<<<< HEAD
In an account-linking deployment, open **Integrations → Extaas Connect → Configuration** and choose **Connect account**. Compare the confirmation code in [OUX Self-service](https://iseteenindus.oux.ee/en/account) before approving. Your invoices are also available in Self-service.
=======
When account linking is enabled on your installation, open **Integrations → Extaas Connect → Configuration** and choose **Connect account**. Compare the confirmation code in [OUX Self-service](https://iseteenindus.oux.ee/en/account) before approving. Your invoices are available in Self-service.

Account linking and paid access are separate checks. Linking alone does not grant paid access. New billing was verified in Stripe test mode on 27 October 2026: a paid ecosystem subscription through the browser, partial/full refunds, renewal and cancellation. Reactivating the same subscription before its period ends was also verified without a new joining fee. The production purchase flow, production access issuance and the new RTSP to ONVIF client are not finished. Tested components are not an available production sales service; existing paid periods must survive the migration.
>>>>>>> eb468bb28b8c8228c95ffbe665daed2eed3fc80e

An installed copy survives source removal. Reconnect its source before requesting updates. Removing the installation or its persistent data is a separate action.

## Current execution boundary

Node applications run as managed processes in the Core container; static applications use Core's managed file server without receiving environment secrets or an Application token. Neither mode creates a separate Docker container per application. Package actions use constrained child processes. These controls are not a guarantee that untrusted code is safe. Only install code you trust.

The navigation is grouped by purpose:

- **Portal** (`/portal`): installation overview.
- **Library** (`/library/package`, `/library/applications`, `/library/modules`, `/library/integrations`, `/library/services`): sources and packages.
- **Work** (`/work/cron`, `/work/automations`, `/work/jobs`): schedules, workflow editing and active or failed work.
- **System** (`/system/settings`, `/system/environments`, `/system/logs`): administration, environment groups and runtime events.

Jobs shows running and waiting work and retains errors; successful work disappears after completion. Automations currently runs saved workflows explicitly. Installed package trigger definitions do not yet connect provider events automatically. Do not rely on an unattended event workflow until its source and delivery path are implemented and tested.
<<<<<<< HEAD
=======

In a Core version with event-draft support, open the workflow start step and use **Start this workflow** to choose a manual start or an installed package event. Event choices and configuration fields come from the package, not arbitrary user-written code. Changing the start preserves its connected branches. For example, Resend 1.1.9 declares email-open, failure and contact-change events.

**Event draft · inactive** means an inactive draft. Saving does not register a webhook, grant credentials or activate automatic execution. The draft pins the selected package version; recheck the selection after disabling or updating that package. Select **Manually — press Run** for explicit testing. Production automatic execution still requires a separately verified event ingress and a confirmed workflow subscription.
>>>>>>> eb468bb28b8c8228c95ffbe665daed2eed3fc80e

Workspace is actively developed. Validate your own workflow before production use; package installation is not evidence that every feature has been tested.

## Automation block status — checked 27 October 2026

A definition, an implemented handler and a live installation are separate things. A catalogue update does not update installed copies automatically. This describes tested source code, not readiness on every customer's installation.

- Booking 0.1.8: a pending-request threshold, open/pause intake, new/cancelled request event definitions and a request-details action. The details action resolves one opaque reference against that module’s own bookings; it does not guess the latest request or send an email.
- Rent 0.1.6: counts by status, a pending-request threshold, open/pause intake and new/declined/completed/cancelled request event choices.
- Resend 1.1.10: daily/monthly remaining allowance and a low-allowance condition. Measurements include account sending and receiving. Missing or uncapped measurements stop the step; no free-plan quota is guessed.

Conditions and actions are tested for explicitly started workflows. Booking/Rent event projectors are tested, but Core automatic state-change delivery is not connected. A trigger definition is not active automation. Resend webhook-verification preparation does not register a provider webhook.

Newer Core source includes paused event-subscription preparation. It does not run workflows or register webhooks; live UI acceptance and event-ingress wiring are unfinished. Do not build an unattended customer service on these unfinished parts.

## Package pages and earlier-step values

The updated source removes the Service connections form from Application configuration. Existing saved connections and permission checks remain in place. Application and Integration tabs use SVG icons; technical source/runtime settings are collapsed under Advanced. These changes were checked in a local browser fixture at desktop and mobile widths, not across every installed package or live deployment.

Installed automation blocks can declare the values they return. In text settings, **Add a value from an earlier step** inserts a reference such as `{{customer_email}}`. Values remain available down the branch; a later value with the same name replaces the earlier one. Missing values stop the step. There is no arbitrary code evaluation or automatic access to environment secrets. This is a flat value model, not a separate historical snapshot of every step.

Booking-to-email, payment-to-email and request-to-Kanban are intended workflows, but their complete sending/storage adapters and automatic event delivery are not yet verified. Declared outputs and a working details action alone do not complete those workflows.

## Orders and environment organization — source update, 28 October 2026

The latest Self-service source combines Services and Workspace under **Orders**. It shows service periods, subscriptions and connected installations together. Ended orders are available through a history filter; unknown periods and payments requiring attention remain visible for review. The filter is a display feature, not an access grant. This view was checked with synthetic data in desktop and mobile browsers; production rollout is still pending.

Core environment tables now group settings visually by their key prefix, for example Stripe, Supabase and Discord, and show the number of distinct installed manifests declaring each key. A repeated connection profile of one package is counted once. These visual subgroups do not create new credential scopes, move settings or change password/reveal permissions.

[Next: install Core](/en/docs/getting-started)

## Store and order status — checked 29 October 2026

Extaas 0.1.37 presents two price cards: the complete ecosystem at €100/month with a €40 joining fee for a new subscription, and an individual service period at €1/day, minimum 10 days, for one selected linked Workspace or HA installation. Prices are final. The daily card has no GitHub installation-guide link. Osta.ee products are shown only when actual products are available.

Self-service 0.1.56 is installed. The server reserves capacity during owner approval and enforces a maximum of 100 active linked installations per account, including simultaneous pending approvals. Reconnecting the same active installation does not consume a second place. Three-calendar-month retention has tests, but automatic expiry remains inactive pending a verified production billing reader and scheduler. Test payment evidence never authorizes production access or automatic unlinking.

Stripe integration 0.1.7 and OUX Orders 0.2.1 are installed. The report remains unbound and displays a setup notice. Explicit sandbox account-read approval, account selection and reconciliation against actual test records remain unfinished. Production purchasing and entitlement enforcement are not complete.

## Core connection migration deployed — 29 October 2026

Core release `06a4a61` is deployed. OUX licensed GitHub Supabase, Stripe, Resend and Discord deliveries are active; old copies of the same identities are disabled. Existing credential values are unchanged. The OUX Supabase account retains its own profile; consumers of the other account use a separate named profile and corresponding keepalive schedule. Communication Supabase Auth-contact and Stripe customer-contact reads were explicitly approved. All five Applications were healthy after deployment and public domains returned HTTP 200. This does not establish finished production purchasing or automatic link retention; Communication contact reads passed a live UI check without source warnings; scheduled execution still needs acceptance.

## Discovery and Connect — 29 October 2026

Library module, integration and Application pages now manage installed copies. Browse available packages under Storage → Discovery, with search, package-type and connected-source filters. Opening a package for review does not install it. Different deliveries remain separate; activation restrictions still prevent conflicting provider identities from running together. Removing a source does not delete installed copies.

Extaas.com 0.1.37 publishes the bilingual Connect explanation at /et/connect and /en/connect (/@/connect uses the site's language navigation). The /@_connect/official and /@_connect/partner endpoints return reviewed source metadata only when configured. They currently respond with JSON 503 while the replacement public repository and approved Discord consumer connection are unfinished; an unavailable list is not a successful empty list. No private repository is advertised as publicly downloadable.

HA X shared package support and the Email enquiry inbox remain in development. These pages and API preparations do not establish cross-host installation, automatic webhook processing or production billing readiness.
