# Build on Workspace Core

Start with the smallest component that solves a real problem. For an equipment register, a **module** can give the team a private tool checkout view. An **integration** can read an existing inventory system. An **application** can provide a separate staff or customer site. A **service** can do continuous background work; an **add-on** extends Core itself. You do not need all five to start. Core and its packages run on an installation you manage; Osaühing X does not host it for you.

| What you need | What to build |
| --- | --- |
| A private job view inside Workspace | **Module**: the UI and business rules for a workflow. |
| A reusable connection to an outside API | **Integration**: a declared contract for narrow operations and their results. |
| A separate website, form or server | **Application**: a static site or managed Node web process. |
| Scheduled or continuous background work | **Service:** an integration with `service: true`, or a persistent Node process with `runtime.background: true`. There is no separate `kind: "service"`. |
| A feature hooked into Core itself | **Add-on**: `kind: "addon"`. Core accepts only the feature names it explicitly supports. This does not load arbitrary Core code or install Home Assistant Python integrations. |

## From a folder to an installable package

```text
my-workspace-packages/
  modules/example-counter/
    manifest.json
    README.md
    ui/index.html
    server/data.mjs
  integrations/example-service/
    manifest.json
    README.md
    CHANGELOG.md
    api/
    server/actions.mjs
  applications/example-static/
    manifest.json
    README.md
    public/index.html
```

`manifest.json` describes what Core may load. Include a stable lowercase `id`, `kind`, `version` and an `environment` array (use `[]` when none is needed). An integration also needs a stable namespaced `integration_id`. Keep a README explaining purpose, installation and a test. For integrations, keep `CHANGELOG.md` and document the callable contract under `api/`: inputs, results, errors, required connection and any side effect. These documentation conventions are not runtime permissions. A JavaScript entry with `.mjs` is ESM without a separate `package.json`; if you use ESM in `.js`, declare it in `package.json`. Commit a lockfile if you use npm dependencies.

The files you need then follow the actual manifest. For example, a static application needs `index.html` in its declared document root, not an npm build. A module API is an explicitly scoped interface, not a way to publish the module’s data. Folders such as `api/`, `cron/` and `automation/` do not create an endpoint, job or event subscription on their own. If you document provider limits, give the plan, unit, reset window, date checked and official source; an unavailable measurement is not zero.

## Pending metadata and Blueprint layout (not released)

Core draft [#229](https://github.com/Osauhing-X/workspace_core/pull/229) proposes separating metadata from the code root. This is not guidance for an existing dev or live installation; continue using the layout above until the compatible release and migration are reviewed.

```text
modules/example-counter/
  meta/
    manifest.json
    README.md
    DOCS.md
    CHANGELOG.md
    logo.svg
    banner.webp
    media/
  ui/index.html
  server/data.mjs
  api.yaml
```

The proposed reader supports either the existing root `manifest.json` or `meta/manifest.json`, never both. Keep the package root, ID and code-root-relative entry paths unchanged. Documents and artwork are optional; the legacy icon keeps its existing path. Leave `api.yaml`, executable files and build metadata in their original code-root locations. Optional media is not automatically public or a gallery feature.

**Compatibility exception:** Code-free Types containing only metadata must retain their single legacy root `manifest.json` for now; a descriptor under `meta/` without independent package content is ambiguous. Do not duplicate it, add placeholder files or change the package root to make discovery pass. The explicit source-root choice is a separate proposal, not implemented yet.

Separate Blueprint drafts [#226](https://github.com/Osauhing-X/workspace_core/pull/226) and [#227](https://github.com/Osauhing-X/workspace_core/pull/227) describe `blueprints/<collection>/meta/manifest.json`, a direct JSON array of plans, not a package Type:

```json
[
  {
    "id": "team-tools",
    "name": "Team tools",
    "description": "A package collection.",
    "packages": [
      {"id": "calendar", "source": "https://github.com/example/workspace-packages", "branch": "main"}
    ]
  }
]
```

Each entry declares its own ID and illustrative source; branch is optional. A collection can have an optional README and `meta/media/<blueprint-id>/`. The draft parser/preview only describes metadata; it does not install or activate packages, guarantee reuse, resolve real sources, publish media or grant access. These proposals are not available in the current installed dev/live releases.

## Install, test and update without editing Core

1. Add your repository, ZIP or supported network source to Core, then install the package from the Library. Core copies the installation into its persistent data; editing the source is not an update to an already installed instance.
2. Open one small workflow with disposable data. Verify denied access and missing settings as well as the happy path. Only install packages you trust: a valid manifest does not prove that the implementation is safe.
3. Keep the package ID stable, raise its version and review the update. A new capability or provider connection may need separate confirmation. Do not copy secret values into the manifest, README, repository or logs.

Next: [build a module](/en/docs/create-module), [build an integration](/en/docs/create-integration), [build an application](/en/docs/create-application), or [connect existing packages](/en/docs/connect-packages).

**Development preview:** The new [package extensions guide](/en/docs/package-extensions) shows where to place `read/`, `sidebar/` and a folder-based read-only API. Use the tutorials above for the current public image; the preview has additional discovery rules.

The [package type handbook](/en/docs/package-types) compares all five types. The [add-on extension point guide](/en/docs/addon-extension-points) explains which features belong to Core and which stay on a package's own page.

Before sharing the package, use the [testing and troubleshooting guide](/en/docs/test-package).

[Package API documentation](/en/docs/package-api) introduces the proposed compact `api.yaml` HTTP reference format.
