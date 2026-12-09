# Modules: a tool inside your Workspace

A module is an installable tool for recurring work, such as reviewing jobs, managing incoming enquiries, or approving an order before handover. These are examples, not promises that a corresponding package ships with Core. Core runs the modules you choose on your own installation.

## Module, application, or integration?

Imagine a customer places an order and the office confirms the delivery date. An **Application** may present the customer-facing form; a **Module** shows the office work queue and lets staff approve delivery; an **Integration** provides a declared connection, for example to read orders from an existing shop. A **Service** is a background process without its own interface (declared as a Node integration). An **Addon** extends Core’s capabilities. You do not need all five to start: choose one concrete part of the work.

## Install and try it

1. Open **Library → Modules**, find a module from a trusted source, and review its **Requirements**.
2. Install it. **Installed** means a copy is present, not that every requirement is complete or every connection works.
3. Open **View**, then **Settings** if needed. Choose the declared connections and fill in the required settings. If the module includes documentation, read its own **Readme** and **Docs** views.
4. Run one safe trial, such as creating a test enquiry and checking who can actually see it. Installed instances have separate configuration. If two copies serve different purposes, check their data sources and permissions as well.

## What stays internal?

Installing a module does not publish it to the web or add it automatically to every application. A compatible application can use the module’s view or a declared action through a separate connection with appropriate permissions. Internal notes do not need to be shown in a customer view. Some modules keep state locally; you only need an external database when the particular package requires it.

To build your own, see [creating a module](/en/docs/create-module) and [connecting packages](/en/docs/connect-packages). If you first need an external source, see the [integration reference](/en/docs/integrations).
