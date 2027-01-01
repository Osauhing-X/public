# Core settings, maintenance and updates

A morning report did not go out. Was the connection out of date, the schedule paused, or the job itself unsuccessful? Choose the view that shows what happened before you run anything again.

## Where to look

| What are you trying to do? | Where to look |
| --- | --- |
| Review installation settings and release information | **System → Settings** and **System → Processes** |
| Manage Workspace users and access | **System → Users** (**Users and groups** with the LDAP add-on) |
| Review or change package configuration | The package’s **Settings**, **Configuration**, or **Environment** view, depending on its kind |
| Check a schedule or the outcome of an individual job | Released interface: **Work → Cron** or **Jobs**. Development preview: owning Service **Settings → Scheduled tasks**, and **System → Logs**. |
| Investigate a Core or application issue | **System → Processes**, the package’s own **Logs**, or, in the development preview, **System → Logs** |

## Environment settings: individual or shared?

**System → Environments** has **Individual** and **Group** views. **Individual** lists keys declared by installed packages. **Group** links selected keys to one group-owned value. That can help when two applications need the same test service; do not share one group between test and production credentials. Removing a link group restores the individual values.

Matching names do not make sources or keys share their values. Before editing, check the affected package and connection. Saving values does not automatically restart running applications. An Environment link group shares selected key values; it is not the package-data Group introduced in the development Library view.

**Reveal** is a separate action: a local administrator confirms their password to see a saved value. The ordinary editor does not show the existing secret. Do not share screenshots with revealed values or paste an environment file into Git or chat.

## When background work did not run

1. In the released interface, **Cron** shows schedules and recent results and **Jobs** shows queued, active and failed jobs. **Development preview:** schedules belong to the owning Service under **Settings → Scheduled tasks**, when available; **System → Logs** combines retained activity, diagnostics and the live queue. There is no separate global Cron editor.
2. Check whether the schedule is paused, the connection is confirmed and the package is ready. If a job may already have sent something or made a change, check its outcome before retrying. In Logs, a current queue entry and a retained activity record are different kinds of evidence.
3. **Automations** is available with its add-on and is separate from scheduled work. A saved workflow can be run manually; preparing a paused event subscription does not register a webhook or execute steps. In **request-only** mode, package scheduled jobs and separate application processes are disabled.

## Three different kinds of update

- **Refreshing a source** checks a repository or another package source. It does not replace the installed copy.
- **Updating a package** replaces the version of the chosen installed package. Review dependencies and check one real operation afterwards.
- **Updating Core** happens in your deployment environment. First back up persistent data and deployment configuration. Allow at least 45 seconds for a planned stop: Core waits up to 30 seconds for tracked jobs and allows up to five seconds for HTTP connections. That does not guarantee completion of a long job.

For Docker update and recovery steps, see the [installation guide](/en/docs/getting-started). If the issue is a service key or permission, continue with [configuring integrations](/en/docs/integrations-guide).
