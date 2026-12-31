# Workspace Core: the foundation for your workflows

The online shop has the order, the warehouse packs it and the customer needs to know when it is ready. That does not have to mean copying the same record three times. Workspace connects the tools you already use where manual handoffs are getting in the way.

**Core is the foundation. Workspace is the whole setup:** Core plus the packages and workflows you add. Core runs on a machine you choose; Osaühing X does not host your Core installation for you. You do not need to buy a licence or subscription to run Core. A paid catalogue, external services and custom development have their own terms.

## What can each type of package do?

| Type | What it does | In the order example |
| --- | --- | --- |
| Integration | Connects an external service and makes declared actions available to other packages. | Reads order numbers and lines from the online shop. |
| Module | Provides a view for a particular job within Workspace. | The warehouse packs an order while the office sees its confirmed status. |
| Application | Runs with its own interface; it can be a static website or a managed application process. | Shows the customer their confirmed order status on a separate website. |
| Service | Runs a background process without a separate web interface. Its manifest declares it as a Node integration with background execution. | Processes a supplier file and records the result of the import. |
| Addon | Extends Core itself. | The GitHub addon helps Core find repositories with a connected GitHub account. |

These are possible setups, not a list of features installed in Core out of the box. Choose, configure or build a package for the job. For example, start with a shared warehouse and office view, then add a separate customer view once the internal process works.

## Where to find things

- **Portal:** installation status and items that need attention.
- **Library → Packages:** find and install packages; the Sources view manages package sources. In the released interface, installed packages are also listed under **Applications, Modules, Integrations, Services** or **Addons**.
- In the released interface, **Work → Cron** and **Work → Jobs** show schedules and job status. **Automations** appears when its addon is enabled.
- **System → Settings**, **Environments** and **Processes:** Core settings, environment values and runtime information.

**Development preview:** The simplified Library sidebar uses **Packages**, **Scope**, **Map** and **Groups**. Open an installed package from Packages or Map to see its existing type-specific settings in **Scope**. Groups organize shared package data and membership; a virtual cluster or hub in Map is a visual grouping, not a data store or permission grant. **System → Logs** replaces the old Cron and Jobs screens for activity, queue and diagnostics. Configure schedules in the owning Service's **Settings → Scheduled tasks** when that capability is available. See [settings and maintenance](/en/docs/settings).

Available views depend on your Core version, permissions and installed addons. Removing a source is not the same as uninstalling a package or deleting its data. A suitable source must be reachable for updates.

## Local Core, public applications and external services are separate

You do not need to publish Core administration to test it locally. If you publish a customer order view, publish only that application. A domain does not implement authentication or decide which data an application can show.

Self-hosting does not turn external services into local ones. For example, an email integration sends the information it needs to the email provider. Install only package code you trust: runtime controls do not make unknown code safe automatically.

**Next step:** [install Core and try one example](/en/docs/getting-started). If Core is already running, [choose a module](/en/docs/modules), [connect a service](/en/docs/integrations-guide) or [see how packages interact](/en/docs/connect-packages).
