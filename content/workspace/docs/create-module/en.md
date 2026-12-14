# Build your first Workspace module

Build something you can test in two minutes: a counter that belongs to one installation. Click **Add one**, reload, and the number should still be there. Install a second copy, and it should start at zero. The same read/validate/write pattern can later record equipment checks or queue totals, without giving a UI direct access to data files.

## Three files and a README

Create `modules/example-counter/` with `README.md`, `manifest.json`, `server/data.mjs` and `ui/index.html`. No dependencies or external service are needed. The `.mjs` extension means the handler is an ES module; a separate `package.json` is not needed for this example. See [the package structure](/en/docs/package-structure) for when additional files are useful.

### manifest.json

```json
{
  "schema_version": 2,
  "id": "example-counter",
  "kind": "module",
  "version": "1.0.0",
  "name": "Example Counter",
  "description": "A private counter using Core-owned instance persistence.",
  "environment": [],
  "runtime": {
    "type": "none"
  },
  "ui": {
    "document": "ui/index.html",
    "data": {
      "entry": "server/data.mjs",
      "export": "manage"
    }
  },
  "cron": []
}
```

### server/data.mjs

```js
export function manage({ payload }) {
  const count = Number.isSafeInteger(payload.state?.count) ? payload.state.count : 0;
  if (payload.operation === 'read') return { result: { count } };
  if (payload.operation !== 'write' || payload.body?.action !== 'increment') {
    throw new Error('Unsupported counter operation.');
  }
  if (count >= 1000000) throw new Error('Counter limit reached.');
  const state = { count: count + 1 };
  return { state, result: state };
}
```

### ui/index.html

```html
<!doctype html>
<html lang="en"><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Example Counter</title>
<h1>Example Counter</h1><p id="value" role="status">Loading…</p>
<button id="increment" type="button" disabled>Add one</button>
<script>
let sequence = 0;
const waiting = new Map();
function request(method, body) {
  return new Promise((resolve, reject) => {
    const id = ++sequence;
    const timer = setTimeout(() => {
      waiting.delete(id); reject(new Error('Result not confirmed. Reload before retrying.'));
    }, 45000);
    waiting.set(id, { resolve, reject, timer });
    parent.postMessage({ type: 'workspace:request', id, method, body }, '*');
  });
}
addEventListener('message', event => {
  if (event.source !== parent || event.data?.type !== 'workspace:response') return;
  const pending = waiting.get(event.data.id);
  if (!pending) return;
  waiting.delete(event.data.id); clearTimeout(pending.timer);
  if (event.data.status >= 400) pending.reject(new Error(event.data.result?.error || 'Failed'));
  else pending.resolve(event.data.result);
});
const button = document.getElementById('increment');
const value = document.getElementById('value');
function display(result) { value.textContent = String(result.count); }
button.onclick = async () => {
  button.disabled = true;
  try { display(await request('POST', { action: 'increment' })); button.disabled = false; }
  catch (error) { value.textContent = error.message; }
};
request('GET').then(result => { display(result); button.disabled = false; })
  .catch(error => { value.textContent = error.message; });
</script></html>
```

## What travels across the bridge?

1. The module UI runs in an opaque-origin iframe. It sends a `workspace:request` with an ID to its parent, and checks that the matching `workspace:response` came from that parent. `*` is used here because the sandbox has an opaque origin; it is not permission to accept any sender or include secrets.
2. Core checks authorization, then calls the declared data handler. The handler gets the operation, validated-by-package input and the instance’s existing state. The browser does not receive filesystem access or administrator cookies.
3. Reads return `{result}` only. Writes may return `{state, result}`; Core persists the instance’s state with a revision check. The handler must still validate allowed actions and values. If a write times out, reload and check the saved value before retrying instead of blindly submitting again.

## Check the result

- Install the package through **Library → Modules**, open the module, click the button and reload.
- Add a second copy and check that its number is independent. A rejected action must not change either count.
- Test keyboard controls and a narrow viewport. Core centres the expected content mount; you are still responsible for responsive layout. A calendar or board can deliberately declare `ui.content_width: "full"`.

Next: [connect another module or use a scoped integration action](/en/docs/connect-packages).

**Next in the development preview:** [Extend this counter with a private read API, guide and sidebar tab](/en/docs/package-extensions). The example reads the same saved count without giving the consumer permission to change it.
