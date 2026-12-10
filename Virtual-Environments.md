<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/virtual-environments/, src/django_app/rbac/access/catalog.py -->
A virtual environment is a set of Python libraries that your code can use. The Python nodes of a flow and your custom tools can run inside one.

## Why you need them

Code often needs libraries that EpicStaff does not include. For example, a tool that reads spreadsheets of spare parts needs a library for spreadsheets. A virtual environment keeps these libraries in one place, with fixed versions. Many tools and flows can use the same virtual environment.

## What a virtual environment has

- A name, unique in your organization.
- A list of libraries. For each library, you can set a version, or a specification that says which versions are allowed.

When you save a virtual environment, EpicStaff builds it. The card shows **Queued** while it waits and **Building** while it installs the libraries. If the build fails, the card shows **Failed**. Point to the label to see the error. A virtual environment that is ready shows no label.

If you select a virtual environment that is still building, the flow waits until the build is done.

## Custom libraries

A custom library is a Python package that your organization uploads itself, for example a package for an internal system. It is on the **Custom Libraries** tab of **Virtual Environments**.

You upload a wheel file (`.whl`) or a compressed source package (`.tar.gz`, `.tgz` or `.zip`). Each file can be at most 100 MB. To use a custom library, add it to a virtual environment and select **Custom** in its row.

## How it works with other parts

- A [custom tool](How-to-Create-a-Custom-Tool) and the [Python node](How-to-Write-a-Python-Node#set-the-time-limit-and-the-libraries) select a virtual environment in **Virtual environment**.
- Without a virtual environment, the code runs in the default environment of EpicStaff.

## Step-by-step instructions

- [How to create a virtual environment](How-to-Create-a-Virtual-Environment)
- [How to upload a custom library](How-to-Upload-a-Custom-Library)
