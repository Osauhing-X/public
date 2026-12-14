# Test and troubleshoot a Workspace package

Before sharing a package, install it from the same ZIP or repository that someone else will use. A page opened straight from your source folder does not test what Core installs, shows or permits. Use a separate test installation and disposable data.

Record the Core version, package version, source and installed instance ID. Run the checks on the Core version you say you support. If your example uses the new guide, sidebar or discovered API folders, label it as a [development preview](/en/docs/package-extensions) until that exact behaviour is confirmed on a published image.

## Test a real action for each type

| Type | Check the result | Check the failure path |
| --- | --- | --- |
| **Module** | In [Example Counter](/en/docs/create-module), add one, reload and see `1`. Install a fresh second copy and see `0` there. | Submit an action the handler does not support. It should reject it and leave the count unchanged. |
| **Integration** | Bind the intended test account and call one [declared action](/en/docs/connect-packages). Check the returned fields as well as the success status. | Disconnect the account or remove the grant. A call that requires that connection should fail clearly without exposing its key. |
| **Application** | Open the installed URL. Check a page, an asset and a reload through the actual internal or port-based address. | Signed out, check that an internal app remains protected. For an intentionally public site, confirm only files meant for visitors are served. |
| **Service** | Use a test input and observe one scheduled run or a persistent worker start. Check the log and the resulting record. | Try an unavailable test dependency, then restore it. Check what happens on the next run and whether the same input produces a duplicate. |
| **Add-on** | For a [supported Core feature](/en/docs/addon-extension-points), check the intended placement with the owner installed and enabled. | Disable the add-on in the test installation and check that its native entry disappears. Test the direct address separately as a user without access. |

If a package combines features, run the applicable checks from more than one row.

## Start with the visible symptom

| What you see | Check next |
| --- | --- |
| A source change does not show up | Confirm the selected package source and installed version. Refresh the source if needed and apply the update to the intended instance. Reloading the browser alone does not install changed source files. |
| The main view or sidebar tab is missing | Check the installed package's `ui.document` for the main view. On the preview build, check `sidebar/<tab>/index.html` for a separate package tab. `ui.tab_label` names the module's main-view link; it does not create a tab. Test on the owning instance, not a different package page. |
| A guide opens, but its relative link does not | On the preview build, check that the target is present in the installed copy and listed among the discovered documents in **Information**. Match filename case and resolve the path relative to the source document. |
| An API works for the admin, but not from a consumer | Check the consumer's declaration, the selected provider instance and the named action grant. Verify that both instances are eligible in that context. An admin request does not verify the consumer's access. |
| A read action works, but the consumer cannot read a file | On the preview build, action access and file access are separate. Check the provider's **Settings → Data access**, the connection and the relative path under `data/`. Turn file access off if the consumer only needs actions. |
| The application runs, but a page or asset returns 404 | Compare the installed URL and declared document root. For a path-prefixed static app, try document-relative asset links such as `./assets/site.css`. Check the package's logs if the runtime failed to start. |

## Check an update, not just a fresh install

1. Install the previous supported package version and create one recognisable test record.
2. Keep the same package ID, raise the version and install the new version through the same source. Confirm the old record is still accessible and the new behaviour works.
3. Re-check required connections and denied access. For the preview sidebar, test switching tabs, Escape and reopening at narrow and wide widths. The main task should still work with the sidebar closed. If you also ship a public application, test its exact public address while signed out.
4. Save the outcome for the next person. Include the input, expected result, actual result and any checks you did not run. Remove tokens, cookies and real customer records from anything you share.

**Example test note:** “Example Counter 1.0.0 → 1.1.0 on Core [version]: instance A still showed 1 after update; fresh B showed 0. The optional count action failed before approval and returned 1 after linking A. File access and the public application path were not tested.” Keep preview-only results separate from the public-image checks.

Back to [package structure](/en/docs/package-structure) or [compare the five package types](/en/docs/package-types).
