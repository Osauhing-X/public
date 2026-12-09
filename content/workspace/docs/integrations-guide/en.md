# Setting up integrations in Workspace

Start with one operation you can verify. If the office needs an online shop’s order status, the first test is reading one sample order. Sending emails, changing orders, and opening a public customer view can come later as separate decisions.

## Set up the connection for one test

1. **Check the consumer’s requirements.** Open the module or application’s **Requirements** or manifest. Note the integration ID, the operations it needs, and whether the connection is required or optional.
2. **Find the right package.** Choose a trusted source and check the integration’s own documentation. The provider name alone does not mean this copy supports the request you need.
3. **Assign the required settings.** Use the package’s **Environment** or **Configuration** view. Prefer a separate test account with only the permissions needed for the test. If the package supports an existing connection profile, choose and confirm it without sharing its keys again.
4. **Enable and bind.** Check the integration’s readiness. If the consumer requires an explicit selection, choose the installed service connection and, if needed, a specific profile in the consumer’s settings.
5. **Test from the consumer’s own view.** Read a safe sample record and compare the result with the source. Then check that a temporary error or missing record cannot present old data as current. Only after that, test the real workflow.

## What kind of connection do you need?

| Need | What to check |
| --- | --- |
| Bring Workspace packages in from GitHub | Choose the correct repository and branch. For a private repository, check the necessary read access without granting writes. |
| Route traffic from your domain to one application | A Cloudflare Tunnel connection or configured reverse proxy is a path for traffic, not permission to expose Core administration. See [publishing a website](/en/docs/landing-page). |
| Use a database, email provider, or other external API | Read the installed package’s contract. Supabase, Resend, Stripe, or any other provider requires a compatible package and your own service account; it is not a general Core installation requirement. |

## If the connection does not work

- **Installed but not ready:** check required keys, package state, and the exact connection and profile. A masked saved value is not necessarily empty.
- **The test works, but the module call fails:** check the consumer’s declared operation, the source boundary, and whether the connection was confirmed for that consumer. A successful integration-page test does not grant another package access.
- **The request and result do not match:** review the package log and compare the sample with the source. A read test does not prove that an email was sent or a payment processed. Before retrying a change, check whether the first attempt could have already succeeded.

Keep keys, tokens and webhook secrets out of public pages, URLs, Git, and screenshots. Core runs in your environment; you manage the external accounts, permissions, and usage.

The [integration reference](/en/docs/integrations) explains IDs and profiles. [Connecting packages](/en/docs/connect-packages) is a practical next step.
