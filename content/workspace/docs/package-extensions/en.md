# Extend a Workspace package with a guide, sidebar and API

> **Core development preview.** The folder conventions and examples on this page target the development build. They are not instructions for the current public image. For a first package on the public image, use the [module tutorial](/en/docs/create-module) and the [declared action examples](/en/docs/connect-packages). Test these additions in a separate Core installation before using them in production.

Start with the private counter from the module tutorial. Keep its manifest, main view and saved state. Add a help tab, a guide and a read-only API that returns only the current count. Each extension is optional; a package can use just one of these folders.

```text
modules/example-counter/
  manifest.json
  README.md
  server/data.mjs
  ui/index.html
  read/start.md
  sidebar/counter-help/index.html
  sidebar/counter-help/tab.json
  api/count/index.mjs
  api/count/output.md
```

## Choose where the content belongs

| What you want to add | Where it goes |
| --- | --- |
| The main workspace for the task | The manifest's `ui.document`, if the package has a Core main view. For a module, set `ui.tab_label` to name the link to `#custom-view`. Core omits that link when there is no main view. |
| Help, filters or a supporting list | `sidebar/<tab>/index.html`. Core adds a separate tab for the installed package on its own detail page. |
| Installation or operating instructions | Markdown, PDF or DOCX in `read/`. Core shows discovered guides in **Information**. Existing root, `docs/` and API guides still work within discovery limits. |
| A small read-only result from package code | `api/<endpoint>/index.mjs`, or `index.js` when appropriate, with an optional `output.md` contract next to it. |

For a **module**, keep the primary task in its main view and use the sidebar for supporting controls. For an **integration** or **service**, use guides for setup and operating limits, and keep credential-backed operations in declared, scoped actions. For an **application**, keep its public web assets in its document root and put these Core folders beside the manifest, outside the public web root. A static site's browser code does not gain access to server credentials or a public API by adding `api/`. For a supported **add-on**, use these folders only where that Core feature supports them; creating a folder does not register a new Core capability.

## Planned: dashboard widgets and scheduled jobs

`widgets/` and `cron/` are planned as optional folders for all five package types (Module, Integration, Service, Application and Add-on). Each goes in the **individual package root** alongside `manifest.json`, not at the root of the package source. For static applications, keep both folders outside the public document root.

| Folder | Intended use |
| --- | --- |
| `widgets/` | Widgets users can add to their own `/portal` dashboard. For example, an orders module could show how many open orders the user can see. Installing a package does not add its widget to everyone's dashboard automatically. |
| `cron/` | Scheduled jobs contributed by the package. For example, an integration could refresh stock levels hourly. Scheduled jobs run in the background, not on the dashboard, and do not require a browser to be open. |

**Not available yet.** Creating a folder does not register a widget, start a job or grant data access. The file format, scheduling configuration and permission model are not final. Core already supports eligible jobs declared in the manifest’s `cron` field. Those jobs are unaffected: the planned change is a shared folder convention, not a new scheduler. See the [package structure guide](/en/docs/package-structure).

## Add a package tab and a guide

Save the JSON as `sidebar/counter-help/tab.json`, and the HTML as `sidebar/counter-help/index.html`.

```json
{"label":"Counter help"}
```

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Counter help</title>
<main>
  <h1>Counter help</h1>
  <p>Use Add one in the main view. Each installation keeps its own count.</p>
</main>
</html>
```

Open the installed counter as the local administrator. The **Counter help** tab uses `#aside:counter-help`, independently of the link to the main counter. Core draws the sidebar; your tab renders inside its own sandboxed frame. Don't add a second sidebar or put the only way to complete a task inside the tab. If a tab needs live state, request it from the main view when the tab opens; closing the tab can destroy its frame. Don't persist state solely in the sidebar.

In `read/start.md`, describe how to increment the counter and add a Markdown link with the text **Count response** and the relative target `../api/count/output.md`. A relative link to a discovered document opens in the package's Information view. To link directly to the guide from the package page, use `#document:read%2Fstart.md`. A path to an undiscovered document does not become an active link. Keep guides within eight levels below `read/` and keep assets small.

## Add the read-only count API

Use a lowercase endpoint ID of 1–63 characters, starting with a letter or digit. The remaining characters can also include hyphens and underscores. Core picks `index.mjs` ahead of `index.js`. Export a default handler and return JSON-compatible data. The module can omit a manifest `api` entry for this example. Existing declared IDs and reserved `files` and `crud` routes take priority; a module's 30-action limit includes declared and discovered actions.

```js
// api/count/index.mjs
export default function count({ payload }) {
  const value = payload.state?.count;
  return { count: Number.isSafeInteger(value) && value >= 0 ? value : 0 };
}
```

Save this as `api/count/output.md`:

```md
# Count

Returns the current count for this installation. A new counter starts at zero.

Example: `{"count":3}`. The action does not change the count.
```

This handler returns a small part of the target instance's state. It has no provider credentials and must not mutate state. In **Information → API endpoints**, check the installed instance's exact address. An authenticated local administrator can test it in the Core browser console on a test install:

```js
// Run from the signed-in Core page in your own test installation.
const instance = 'REPLACE_WITH_INSTALLED_INSTANCE_ID';
const response = await fetch('/@_packages/' + encodeURIComponent(instance) + '/api/count', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({})
});
if (!response.ok) throw new Error('Count request failed: ' + response.status);
console.log(await response.json());
```

The browser must already have a valid local admin session. This is a Core management endpoint, not an anonymous URL to use on an external site. The POST body must be a JSON object; keep it under 64,000 bytes. Use the actual installed instance ID, which is not the package's manifest ID.

## Read the count from a second module

Add the following field to the **consumer's** manifest. Do not copy it into the provider:

```json
{"modules":[{"id":"example-counter","actions":["count"]}]}
```

In the consumer's settings, select the exact provider installation under **Module API connections** and approve its `count` action. Both modules must be eligible, ready and in the supported source context. Connecting one instance does not authorize any other instance. In the consumer's iframe:

```js
// Call this from the consuming module's sandboxed UI, with a unique request ID.
function readCount(id) {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      window.removeEventListener('message', receive);
      reject(new Error('Count request timed out'));
    }, 10000);

    function receive(event) {
      const reply = event.data;
      if (event.source !== parent || reply?.type !== 'workspace:response' ||
          reply.id !== id) return;
      clearTimeout(timer);
      window.removeEventListener('message', receive);
      if (reply.status !== 200) return reject(new Error('Count request failed'));
      resolve(reply.result.result.count);
    }

    window.addEventListener('message', receive);
    parent.postMessage({
      type: 'workspace:request', id, method: 'POST', resource: 'module-api',
      body: { module: 'example-counter', action: 'count', payload: {} }
    }, '*');
  });
}
```

For example, call `await readCount(++sequence)` inside an async function, with a `sequence` counter shared by the iframe's requests. Display the result as text. No password, session cookie or application token belongs in the iframe code. The receiver checks the parent window and the matching request ID.

**File access is separate.** A `count` grant does not let the consumer read the provider's files by default. If you genuinely need file reads, explicitly enable **Settings → Data access** on the provider in addition to the approved connection. This allows reads from the provider's `data/` area, not writes, installed code or private state. In the bridge request use `files: { path: 'report.csv', download: true }` in place of `payload`; the bytes are at `event.data.result.bytes` on success. Use a relative path, and disable the setting if the connection should only call actions.

## Verify the installed copy

1. Install or update the development package with test data. Open the **Information** section and follow the guide link, then confirm **API endpoints** shows the `count` contract.
2. Open and close **Counter help** using the keyboard. Check narrow and wide layouts, light and dark themes, and that the main counter still works when the sidebar is closed.
3. Increment the counter and verify the API reads the new value. The second installed copy should keep its own value. The consumer must fail before approval and after you remove the connection. If you test file access, also verify that turning **Data access** off stops file reads without disabling the approved count action.
4. For a static application, confirm that installed `api/`, `read/` and `sidebar/` stay outside its public document root. Check the actual installed copy after updating, especially for previously imported sites.

See also: [package structure](/en/docs/package-structure), [create an integration](/en/docs/create-integration), [create an application](/en/docs/create-application), [connect packages](/en/docs/connect-packages).

The [package type handbook](/en/docs/package-types) compares all five types. The [add-on extension point guide](/en/docs/addon-extension-points) explains which features belong to Core and which stay on a package's own page.

Before sharing the package, use the [testing and troubleshooting guide](/en/docs/test-package).
