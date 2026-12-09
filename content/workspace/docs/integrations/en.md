# Integrations: controlled connections between tools

An integration is more than a place to paste a key. It defines which service can be reached and which server operations a consuming package may call. For example, an order module may need to read order status without being allowed to send email, edit products, or read the connection’s raw credential.

## Three things to keep separate

| Term | What it means |
| --- | --- |
| **Integration ID** | A stable manifest identifier that lets a consuming package declare the connection and operations it needs. |
| **Installed connection** | A particular installed copy in Core. Two copies of the same integration can serve different accounts or purposes. |
| **Connection profile** | For supported packages, an option to reuse already assigned connection settings. It does not create a service account or copy keys to the consumer. |

If a consumer needs a particular connection or profile, select and confirm it in its settings. A matching name or ID from another source does not automatically grant access. If the selected profile is removed or replaced, the consumer may need to be reconnected explicitly; it should not silently switch to another account.

## What operations does the package actually implement?

Check the installed integration’s documentation in **Information** or the package’s own guide. The manifest and package guide tell you which operations were implemented, what permission and settings they need, and what they return. A provider’s long API list does not mean every operation is available in its Workspace package.

The environment table masks saved secrets. The edit field accepts a replacement; viewing an existing secret is a separate local administrator action. If the package provides an optional report, use its **Load** or **Refresh** control. Opening the page does not run provider code. A report displays bounded data rather than arbitrary HTML; unavailable usage is not a measured zero. Refreshing a report is not permission to change anything in an external service.

Continue to [setting up an integration](/en/docs/integrations-guide) or, if you are writing the connection yourself, see [creating an integration](/en/docs/create-integration) and [connecting packages](/en/docs/connect-packages).
