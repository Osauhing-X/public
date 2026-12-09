# Publish the website, not Core administration

Want people to read about your business, send an enquiry or check their own order? The public address belongs to your **application**. [Workspace Core](/en/docs/workspace-core) runs it on your equipment or on hosting you choose; Osaühing X does not automatically host the application for you. Keep Core administration on a private network while you test.

## Start with one page

Choose one outcome for a visitor, such as reading your maintenance terms and finding a contact. For a page made of HTML, CSS, JavaScript and images, a static application is enough. Its package includes a `manifest.json`, `runtime.type: "static"`, a document directory such as `public`, and an `index.html` at that directory’s root. Core does not run npm or build source code when it starts a static package. If you use a framework, include its built output or choose an appropriate runtime. See [Create an application](/en/docs/create-application).

If visitors must send a form or view their data, you also need server-side processing and compatible connections. The **application** provides the page and controls customer access. A **module** can record the enquiry and provide a staff queue. An **integration** can send a confirmation through a configured provider. A **service** is a separate process that can run in the background; an **add-on** extends Core itself, for example by adding network configuration. None of these extras is required for a first static web page. A Website and Routes pairing is one possible package setup, not a prerequisite for publishing.

## Start and check it locally

Add a trusted package source under **Library → Packages**. Install it through **Library → Applications**, then open the installed copy. Start it if it is not already running. Check the home page and one nested page, and confirm that styles, images and language controls still work after refreshing. If it fails to start, begin with the application’s **Logs** tab.

A healthy dedicated-port application is not automatically reachable outside Docker or from the internet. Find its actual port under **Settings → Access & network**. For direct access from outside the container, explicitly map the appropriate port or use a proxy that can already reach the application on the same network. Do not expose the whole application port range to test one site.

## Connect a public address only after the site works

For example, visitors use `www.example.com`, while you manage Core at a separate private address. Enter an exact hostname, not a URL containing a scheme or path.

- **Route through Core:** preserve the visitor’s original hostname at the proxy or tunnel. Core matches the exact registered name to a dedicated-port application. In the current Core, the application’s **Settings → Access & network → Domains** field appears when the Cloudflare Connector add-on is installed. Adding the add-on does not by itself establish a working tunnel or DNS record.
- **Route directly to the application:** if your proxy can reach the application port, it can terminate HTTPS and route straight to that port instead. Core’s hostname mapping is not used in that setup. The relevant network path must already be available.

A public name needs working DNS and HTTPS. Core sign-in does not automatically protect an application on a dedicated port or public hostname. If customers need accounts, configure their access in the application and test it separately. Keep credentials on the server, not in files sent to the browser.

## Check before sharing the link

- Open the public hostname in a private browser window, ideally from a different network. Confirm that you see the application, not Core administration.
- Open a nested page directly, refresh it, and try an invalid URL. Check language switching, assets and the error page.
- Try the main action both when it succeeds and when a dependency fails. Verify what was written and that the message shown to the visitor reflects the result.

If your site accepts enquiries, continue with [Verify a customer workflow](/en/docs/customer-workflows).
