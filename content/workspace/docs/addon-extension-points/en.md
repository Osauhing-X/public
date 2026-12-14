# Add-ons: where and how to extend Core

An add-on is an installable package. It can have its own management page under **Library → Addons**. To appear outside that page, it needs a feature and a placement that Core already supports. A tab in one package's sidebar is different from a navigation item for all of Workspace.

## Choose where the content belongs

| Desired placement or result | What to use |
| --- | --- |
| The add-on's own settings, logs or guide | Use the instance page under **Library → Addons → View**. Describe settings and access in the package README. Do not create a new system settings page for package-local configuration. |
| Help or filters in the sidebar for one package | In the development preview, use the package's own `sidebar/<tab>/index.html`. It opens only for that package. No native add-on feature is required. See the [package extensions example](/en/docs/package-extensions). |
| A reusable block in the automation builder | Use a supported module or integration automation block. The add-on supplies Core's builder; a separate package supplies the domain-specific action. |
| Content in a specific part of your web application | If the application supports imports, use a [declared application import](/en/docs/connect-packages). The application controls placement at its import point. |
| A shared navigation item, system settings tab or Core behaviour | Use a native feature implemented by Core. If the required placement does not exist, add explicit Core support first. |

`ui.tab_label` names the link to a module's main view. It neither names the separate package sidebar tab nor registers a system navigation item. The `contributes` declaration does not let a package override a Core-owned route or inject HTML into a management page.

## Example: how Automations appears under Work

The [official Automations add-on manifest](https://github.com/Osauhing-X/workspace_public_bundles/blob/workflow/addons/automations/manifest.json) includes:

```json
{
  "kind": "addon",
  "core_features": ["automations"],
  "runtime": { "type": "none" }
}
```

This excerpt is from the development branch. It is not an installable template for a new add-on or proof that this build has been released.

1. Core already knows the `automations` feature, its own view and the **Work → Automations** placement. The manifest does not choose the menu location. Core serves the view; the add-on does not run a separate web server.
2. An administrator installs and enables the appropriate official add-on. Core considers readiness and any licence restriction. Installing a disabled or unready package does not activate the feature.
3. Core adds the navigation item when the feature is active. Disabling or removing its owner removes that feature's entry. If multiple active packages claim the same native feature, Core leaves it inactive rather than selecting one arbitrarily.
4. Copying an identifier does not create a new view or bypass official package source checks. Known `core_features` identifiers include `automations`, `mcp` and `preferences`. Acceptance by the validator does not mean each add-on is bundled in every image or available in the installation.

## If the placement you need does not exist

Suppose you want a maintenance tab under **System → Settings**. You cannot make it appear by putting a DOM selector or an arbitrary route into the manifest. Use the package's own management page, or design a supported extension point in Core first:

1. **Specify the placement and audience.** Which part of which page shows it? Is it for the local administrator only, or a separately authorised user?
2. **Define the content contract.** What will it show or do? Who can read or change the data? Do not give the package general access to Core's DOM, user session or credentials.
3. **Bind the placement to an explicit feature.** Core owns the placement, access checks and native styling. The add-on declares the supported feature. A new manifest field or identifier works only after Core validates it and consumes it at that location.
4. **Test activation and removal.** Check the page without the add-on, after installation but before enabling, with the feature enabled, as a user without permission, and after disabling and removing the add-on. Try keyboard navigation and a narrow view. Test direct access to the page too: hiding a navigation item is not an access check.

Start with a [module](/en/docs/package-types) for a private task view or a [package sidebar tab](/en/docs/package-extensions) for controls that belong to one package page. Use a native add-on when the feature belongs in Core's shared interface or runtime.

Before sharing the package, use the [testing and troubleshooting guide](/en/docs/test-package).
