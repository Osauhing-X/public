# Core settings, maintenance and updates

A morning report did not go out. Was the connection out of date, the schedule paused, or the job itself unsuccessful? Choose the view that shows what happened before you run anything again.

## Where to look

| What are you trying to do? | Where to look |
| --- | --- |
| Review installation settings and release information | **System → Settings** and **System → Processes** |
| Manage Workspace users and access | **System → Users** (**Users and groups** with the LDAP add-on) |
| Review or change package configuration | The package’s **Settings**, **Configuration**, or **Environment** view, depending on its kind |
| Check a schedule or the outcome of an individual job | **Work → Cron** or **Jobs** |
| Investigate a Core or application issue | **System → Processes** or the package’s own **Logs** |

## Environment settings: individual or shared?

**System → Environments** has **Individual** and **Group** views. **Individual** lists keys declared by installed packages. **Group** links selected keys to one group-owned value. That can help when two applications need the same test service; do not share one group between test and production credentials. Removing a link group restores the individual values.

**Saved source settings** is a separate view of source-owned settings. Matching names do not make sources or keys share their values. Before editing, check the affected package, source, and connection. Saving values does not automatically restart running applications.

**Reveal** is a separate action: a local administrator confirms their password to see a saved value. The ordinary editor does not show the existing secret. Do not share screenshots with revealed values or paste an environment file into Git or chat.

## When background work did not run

1. **Cron** shows schedules and recent results. Check whether the schedule is paused, the connection is confirmed, and the package is ready.
2. **Jobs** shows queued, active, and failed jobs. New successful jobs are not kept there as history. If a job may already have sent something or made a change, check the outcome before retrying.
3. **Automations** is available with its add-on and is separate from Cron. A saved workflow can be run manually; preparing a paused event subscription does not register a webhook or execute steps. In **request-only** mode, package Cron jobs and separate application processes are disabled.

## Three different kinds of update

- **Refreshing a source** checks a repository or another package source. It does not replace the installed copy.
- **Updating a package** replaces the version of the chosen installed package. Review dependencies and check one real operation afterwards.
- **Updating Core** happens in your deployment environment. First back up persistent data and deployment configuration. Allow at least 45 seconds for a planned stop: Core waits up to 30 seconds for tracked jobs and allows up to five seconds for HTTP connections. That does not guarantee completion of a long job.

For Docker update and recovery steps, see the [installation guide](/en/docs/getting-started). If the issue is a service key or permission, continue with [configuring integrations](/en/docs/integrations-guide).
