# API documentation for packages

**Development preview.** Automatic discovery of the optional `api.yaml` reference is implemented in the development Core; older installations do not display it automatically. Check the Core version before expecting the API section.

An Application, Module, Integration, Service or Add-on can include an optional `api.yaml` at the package code root. This optional file describes existing HTTP endpoints so other developers can connect their own package content more easily. It is not required for package installation or operation. On a supporting Core, a valid file appears as a read-only **API** section in package **Information** (under **Scope** in the simplified Library). If there is no file, there is no section. An invalid document displays an error without changing package functionality.

In the pending [metadata layout](/en/docs/package-structure), `meta/manifest.json` moves separately; leave `api.yaml` at the code root. This migration is not released.

## Example

```yaml
/api/orders:
  GET:
    description: Get orders
    respond:
      - id: int4
        status: done | wait | query
  POST:
    description: Create an order
    headers:
      Content-Type: application/json
    body:
      product:
        type: string
      quantity: int4
    respond:
      success: true | false
      id: int4

/api/update:
  POST:
    description: Update branch
    body:
      branch: live | dev
      group:
        type: int8
      force: true | false
    respond:
      success: true | false
      id: int4
```

These routes are fictional examples, not built-in Workspace endpoints.

## Structure

| Field | Meaning |
| --- | --- |
| Path | The endpoint address, e.g. `/api/orders`. |
| Method | HTTP method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, etc. |
| `description` | What the operation does. |
| `headers` | Optional: only required or relevant request headers. Never include secret values. |
| `body` | Optional: request data; leave it out for requests without a body. |
| `respond` | The expected response data, including nested objects and arrays. |

The author chooses the property names. Use `type: string` or a recognised shorthand like `id: int4` to indicate the expected data type. Use inline `|` to separate fixed accepted values, for example `branch: live | dev` or `success: true | false`. These are Workspace conventions on top of YAML, not native YAML enums. Type descriptions must reflect the actual wire format (especially full-range large integers).

## Sensitive headers

Headers vary from request to request. Describe a required header without revealing its value.

```yaml
headers:
  Authorization:
    type: string
    secret: true
```

The proposed `secret: true` marker describes a sensitive field. It does not retrieve a saved secret. Do not write real tokens, keys, passwords, private records or Environment values into this file.

## API section in Core

The API section is a read-only reference of methods, paths, descriptions, declared headers and body, and expected responses. Package APIs are intended for internal use within Workspace. External access requires a deliberately implemented Application interface or an explicitly configured tunnel with appropriate authentication and access controls. The file does not create endpoints, execute requests, enable packages or grant access. Runtime handlers and approved connections remain authoritative. Do not describe a private module adapter as a public HTTP route.

See [Package structure](/en/docs/package-structure) and the [YAML specification](https://yaml.org/spec/1.2.2/) for general file syntax.
