# Workspace package types and manifests

Choose the type by asking **who uses it and where the work runs**. In an equipment lending setup, staff might book items in a module, an integration reads the inventory system, and a separate application shows availability to customers. Regular synchronisation may be a service. Use an add-on when you need an extension to Core itself.

| Type | When to use it | Key manifest field |
| --- | --- | --- |
| **Module** | A task view and business rules inside Workspace | `kind: "module"` |
| **Integration** | A reusable connection or action another package can call | `kind: "integration"` and a stable `integration_id` |
| **Application** | A separate website, web app or HTTP process | `kind: "application"` and a suitable `runtime` |
| **Service** | Scheduled or continuous work that does not need its own website | Integration contract with `service: true` or Node `runtime.background: true` |
| **Add-on** | A supported feature or system connector in Core itself | `kind: "addon"`; native functionality uses supported `core_features` or a dedicated connector |

## What all packages have in common

- **Identity.** Keep a stable `id`, `kind`, `version` and an `environment` array (empty when there are no settings). Supply a readable name and a README explaining what to install, what it does and how to verify it. A package ID is not an installation instance ID.
- **Permissions.** The manifest says what the package needs. Connections, accounts and access are authorised separately. A README, folder name, icon or valid manifest does not grant permission.
- **Installation and updates.** Core uses the installed copy. Changing a file in the source repository does not update that copy; increment the version and test the update separately.
- **Version.** The type identifiers below describe the published Core baseline. The new `read/`, package-owned `sidebar/` and discovered `api/<endpoint>/` examples are covered in the [development preview guide](/en/docs/package-extensions). Do not assume a preview example works on every published image.

## 1. Module: a task view inside Workspace

**Use it when** someone does their daily work in Core: checking out equipment, viewing assignments or correcting inventory records.

**What it can do:** open a sandboxed HTML view (`ui.document`), use its own data handler (`ui.data`) and keep instance-specific state. It can expose a selected read action (`api`) to another module or call a linked integration action. Declare the scope and select the appropriate installation.

**Boundary:** a typical module is not a separate HTTP server. Its browser code does not get direct access to other packages' state, files or credentials. Two installations can have different settings and data.

**Start with:** [build your first module](/en/docs/create-module) and [connect it to another package](/en/docs/connect-packages).

## 2. Integration: one connection and explicit actions

**Use it when** multiple packages need the same connection, such as a stock lookup or a mail-sending operation.

**What it can do:** declare `actions` and handlers, use a configured service account and return an agreed result. `integration_id` is a stable namespaced identifier. The consumer declares the exact action it needs, and the administrator selects a connection when the action requires one. Document the input, output and side effects.

**Boundary:** access to one action is not access to the whole service. Credentials stay on the server side. Sending a notification belongs here; the user-facing decision about who gets it and when can live in a module.

**Start with:** [build a small integration](/en/docs/create-integration).

## 3. Application: its own web surface

**Use it when** you need a separate staff site, a customer form or a web app. For example, a public equipment booking site can coexist with a private staff module.

**What it can do:** serve HTML (`runtime.type: "static"`), run a managed Node server (`"node"`), or run a Docker project where supported (`"container"`). An application declares `runtime.port`; a container also declares `runtime.container_port`. A Node application can declare and use a supported server-side integration gateway. Choose Core's internal mode or a dedicated port deliberately.

**Boundary:** the standard Core Compose installation does not enable Docker-backed applications. They require a separate Linux runtime setup and a Docker engine for applications. Static and current Docker application contracts do not have the same Core integration capabilities as Node applications. The public web root is not a place for package guides, API handlers or secrets. A manifest does not open a domain, firewall or host port.

**Start with:** [build a website or web app](/en/docs/create-application).

## 4. Service: work without an open view

**Use it when** work must run independently of the interface. For example, refresh stock periodically or consume an ongoing stream of sensor data.

**What it can do:** run a scheduled job through `cron` or use a persistent process. A persistent service uses `kind: "integration"` and `runtime: {"type":"node","background":true,"command":["node","server/worker.mjs"]}`. Supply the worker and any needed logging and restart rules. A scheduled integration can use `service: true` to appear as a service without starting a persistent process. Plan how repeated runs behave if a job is interrupted.

**Boundary:** `kind: "service"` is not a manifest value. `service: true` does not start work by itself; declare the work separately. If the task runs only after a click, an integration action is usually enough. Prefer a scheduled job if all you need is one periodic request.

## 5. Add-on: a feature in Core itself

**Use it when** a function belongs in Core's own navigation or a supported system surface. For example, Automations provides a shared **Work → Automations** destination; a block for one workflow can instead come from a regular module or integration.

**What it can do:** provide its own management page and documentation and activate a native feature that Core recognises. For example, `core_features: ["automations"]` connects a supported feature with an installed and enabled add-on. Some official system connectors also require a particular package identity and verified source.

**Boundary:** the manifest cannot pick an arbitrary spot in Core's header, another package's page or system settings. An add-on does not replace Core components or gain permission to run arbitrary scripts in them. If a placement is missing, add explicit Core support first or use a separate module or application.

**Next:** [add-on extension points and a practical example](/en/docs/addon-extension-points).

Before sharing the package, use the [testing and troubleshooting guide](/en/docs/test-package).
