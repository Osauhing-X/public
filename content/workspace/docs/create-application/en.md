# Build a website or web app on Workspace

Start with the least complicated runtime. A price list, project brochure or help page can be plain HTML. A portal that signs users in, stores submissions or asks an integration for data needs server-side code. Both run on your own Core installation.

## Option A: static HTML

Create `applications/example-static/` with `README.md`, `manifest.json` and `public/index.html`. The HTML can be as small as `<!doctype html><meta charset="utf-8"><title>My site</title><h1>My site</h1>`. Use this manifest for the local test:

```json
{"schema_version":2,"id":"example-static","kind":"application","version":"1.0.0","name":"Example Static","environment":[],"exposure":{"mode":"port"},"runtime":{"type":"static","port":4180,"document_root":"public","healthcheck":{"path":"/"}},"cron":[]}
```

No Node entry, npm install or build step is required. Core serves supported public files from `runtime.document_root`, which must contain `index.html`. Put only files intended for visitors there. Directory listings and unsupported file types are not served; that is not a substitute for keeping private files out of the public directory. Use paths such as `./assets/site.css`, not `/assets/site.css`, if the app must also work below Core’s path prefix. A static app does not receive environment secrets or a server-side integration token.

## Option B: managed Node process

Use `applications/example-site/` with `README.md` and the files below. This example has no npm dependencies and does not implement a sign-in or storage system.

### manifest.json

```json
{
  "schema_version": 2,
  "id": "example-site",
  "kind": "application",
  "version": "1.0.0",
  "name": "Example Site",
  "description": "A minimal dedicated-port Node website.",
  "exposure": {
    "mode": "port"
  },
  "environment": [],
  "runtime": {
    "type": "node",
    "command": [
      "node",
      "server/index.mjs"
    ],
    "port": 4180,
    "restart": "on-failure",
    "healthcheck": {
      "path": "/health"
    }
  },
  "cron": []
}
```

### server/index.mjs

```js
import { createServer } from 'node:http';
const port = Number(process.env.PORT);
if (!Number.isInteger(port)) throw new Error('Core must supply PORT.');
createServer((request, response) => {
  if (request.url === '/health') {
    response.writeHead(200, { 'Content-Type': 'text/plain' }); return response.end('ok');
  }
  if (request.method !== 'GET' || request.url !== '/') {
    response.writeHead(404); return response.end('Not found');
  }
  response.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
  response.end('<!doctype html><title>Example Site</title><h1>Hello from Workspace</h1>');
}).listen(port, process.env.HOST || '127.0.0.1');
```

Use the assigned `HOST` and `PORT`. The manifest port is an initial request; another installed copy may receive a different port. Node applications also receive `APPLICATION_DATA_PATH` for instance data and `APPLICATION_SETTINGS` for declared settings. For scoped integration calls, keep the injected `CORE_URL` and `CORE_APPLICATION_TOKEN` in server code; see [connecting packages](/en/docs/connect-packages). Put compiled output behind a package-relative Node entry and use a lockfile plus declared npm/Node argument arrays if a framework needs preparation.

## Test locally before publishing

1. Install through **Library → Applications**, start the app and check its Open link and health endpoint. Check CSS or images and restart once.
2. `internal` mode uses Core’s authenticated path, not separate public hosting; choose it where suitable and test the app through that path. `port` mode allows direct access where the host permits it. The manifest does not create a DNS record, port mapping or firewall rule.
3. If you need a public website, follow [publishing a website](/en/docs/landing-page) and verify access on the exact hostname while signed out. A live health endpoint is not proof of correct account permissions or isolation. Applications use Core-managed runtimes; do not assume each gets its own Docker container.

See [package structure](/en/docs/package-structure) for where each file belongs.

**Development preview:** Put Core-owned `api/`, `sidebar/` and `read/` beside the manifest, outside the static web root. See [package extensions](/en/docs/package-extensions) for the distinction between Core's package interface and files served by your public site.
