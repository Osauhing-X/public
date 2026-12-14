# Build a small Workspace integration

Give one service connection a clear purpose. For example, before using an inventory API, make a status action that returns whether a setting exists. This lesson makes no external request and never returns the setting itself. The first real provider call can then be added and tested independently.

## Declare the contract

Create `integrations/example-service/` with `manifest.json` and `server/actions.mjs`. Add `README.md`, `CHANGELOG.md`, and describe this call in `api/README.md`: no input fields, one boolean result, no side effects, and an explicitly selected service connection. See [the package structure](/en/docs/package-structure).

### manifest.json

```json
{
  "schema_version": 2,
  "id": "example-service",
  "integration_id": "com.example.service",
  "kind": "integration",
  "version": "1.0.0",
  "name": "Example Service",
  "description": "A minimal declared server action.",
  "environment": [
    {
      "key": "EXAMPLE_SERVICE_KEY",
      "required": false,
      "secret": true,
      "description": "Optional example credential; never returned to the browser."
    }
  ],
  "actions": [
    {
      "id": "connection-status",
      "requires_binding": true,
      "module_read": true,
      "entry": "server/actions.mjs",
      "export": "connectionStatus"
    }
  ],
  "runtime": {
    "type": "none"
  },
  "cron": []
}
```

### server/actions.mjs

```js
export function connectionStatus({ environment }) {
  return { configured: Boolean(environment.EXAMPLE_SERVICE_KEY) };
}
```

`configured: true` only means Core supplied a setting. It does not mean a key is valid, an external API is reachable, or an account is authorised. For this example you can leave the field blank or use a disposable placeholder to test the two results.

## Verify the address and select the installation

In the installed integration, open **API endpoints** and use the exact address shown there. For GitHub it may be `github:your-org/example-service`; Core derives the publisher from the installed source, not a package’s `author` claim. System integrations may show `core:workspace/…`. A ZIP or network delivery requires verified domain ownership for a publisher-qualified `domain:…` address; a manifest `domain` field by itself does not prove that. Optional `api_id` changes the address segment without renaming the installed package ID. Retain the namespaced `integration_id` for the legacy contract when needed.

Have the consumer declare the address and `connection-status`, then select the intended instance under **Service connections**. An address connects identities, not credentials: it does not select an account or inherit a key. This action explicitly requires a binding and opts into the module read contract. See [how to wire consumers](/en/docs/connect-packages).

## Turn the check into a provider call

Use a documented, fixed provider origin; validate input, set a timeout, check the response status and return only the fields needed by the caller. Never return the whole environment or send it to the browser. Before adding write, billing or messaging actions, define confirmation and duplicate handling. Test an unselected provider, the wrong action, a missing setting and a successful call with a non-production account.

**Development preview:** You can add `read/` operating guides and a package-owned sidebar under [package extensions](/en/docs/package-extensions). Keep the declared service action above for credential-backed work. Folder-based read endpoints do not replace the scoped provider gateway.
