# Module reference

A Workspace module is a tool you install through Core. Each installed instance has its own settings and data. A module can provide a private interface, public content for a compatible application, or both.

If you are building your own tool, see [create a module](/en/docs/create-module).

Required integrations and application capabilities are declared in the manifest. A copied package is not automatically enabled on every application or publicly visible. Verify the installed instance, attachment and data scope.

Private modules installed in Core can persist state without a general Supabase requirement. The manifest of the actual package determines its dependencies.
