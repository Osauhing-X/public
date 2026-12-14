# Connect packages without sharing credentials

Choose the connection by the job it does. Suppose a warehouse needs to answer three questions: how many items are in stock, whether a supplier connection is configured, and which stock message a customer may see. Those are three separate contracts. A connection is not a general grant to read another package or its settings.

| What needs to happen? | Which contract? |
| --- | --- |
| A module reads a specifically exposed stock count from another module | **Module API connections** |
| A private module UI invokes a declared integration action | **Service connections** + module provider bridge |
| A Node application calls a declared integration action | **Service connections** + server-side application gateway |
| A module contributes content to a compatible website implementation | **Application assignment** + declared content import supported by that website |

## Module reads another module

The stock provider accepts only the read operation that its manifest declares:

```json
{"api":[{"id":"stock-count","mode":"read","entry":"api/stock.mjs","export":"stock"}]}
```

```js
// api/stock.mjs
export function stock({ payload }) {
  const count = payload.state?.stock;
  return { available: Number.isSafeInteger(count) && count >= 0 ? count : null };
}
```

The consumer adds `"modules": [{"id":"inventory","actions":["stock-count"]}]` to its own manifest. The local administrator selects an eligible installed instance under **Module API connections** and confirms read access. The sandboxed UI uses the Core bridge, not an arbitrary URL:

```js
parent.postMessage({
  type: 'workspace:request', id: 1, method: 'POST', resource: 'module-api',
  body: { module: 'inventory', action: 'stock-count', payload: {} }
}, '*');
```

Match the response ID and check the parent frame as in the [module example](/en/docs/create-module). Both modules must be ready, allowed and from the same source group; Core also records their Application contexts. Moving either module invalidates the grant. This handler gets the target module’s own state and an empty environment. It cannot write through this API and does not provide a public endpoint.

## Module calls an integration

Use the verified address displayed by the provider under **API endpoints**, e.g. `github:your-org/example-service`. Add `"module_service_gateway": 1` and a narrow `integrations[]` dependency listing only the needed action. In `ui.provider_actions[]` add a binding such as `{"id":"check-connection","integration_id":"github:your-org/example-service","action":"connection-status"}`. The module needs `ui.data`. Select the intended installed provider under **Service connections**. Then the module UI can send a normal bridge POST with `{"action":"provider","operation":"check-connection","payload":{}}`. Its data handler can handle `integration-result` and project just the public-safe boolean from the [integration example](/en/docs/create-integration). A denied or timed-out call is not a successful check.

Only actions configured for the relevant module access mode may be used. For declared read inputs to a Module API handler, the provider must explicitly mark the action `requires_binding: true` and `module_read: true`; inputs are fixed by the manifest, not by the browser. Do not assume a general provider query will work.

## A Node app calls an integration privately

Declare the verified provider address and permitted actions in the application manifest, and select the intended integration instance under **Service connections**. For the publisher-qualified gateway, include `"integration_gateway": 1`. In application **server code**, send JSON to `CORE_URL/@_integrations/call` with `Authorization: Bearer <CORE_APPLICATION_TOKEN>` and `Content-Type: application/json`. Example body:

```json
{"provider":"github:your-org/example-service","action":"connection-status","payload":{}}
```

Read the `result` only on success. Use the actual injected Core URL and token, never an address or credential provided by a client. Static applications have no server-side gateway credential. A supported legacy namespaced `integration_id` does not bypass permission checks or choose an account automatically.

## Keep public output separate

A compatible website implementation may support module contributions, such as a named `application_imports` entry for a widget. Link it to the intended Application instance only if it supports that contract; neither compatibility metadata nor a marker such as `[import:booking]` connects it by itself. A public export should return only explicitly intended fields and escape untrusted text when rendered. Do not show credentials, private records, internal notes or unfinished entries.

Test one allowed action, an undeclared action that must fail, a missing binding and logged-out public output. A change to a provider, its profile or an Application context can require a new confirmation. Keep each package separately versioned.

On the public image, use the manifest-declared action below. The [development preview tutorial](/en/docs/package-extensions) adds a folder-based read API and explains when separate file access is needed.
