<!-- page-type: concept -->
<!-- covers: frontend/src/app/features/virtual-environments/, src/django_app/rbac/access/catalog.py, src/django_app/proxies/sandbox/services.py -->
A virtual environment is a set of Python libraries that your code can use. The Python nodes of a flow and your custom tools can run inside one.

## Why you need them

Code often needs libraries that EpicStaff does not include. For example, a tool that reads spreadsheets of spare parts needs a library for spreadsheets. A virtual environment keeps these libraries in one place, with fixed versions. Many tools and flows can use the same virtual environment.

## What a virtual environment has

- A name, unique in your organization.
- A list of libraries. For each library, you can set a version, or a specification that says which versions are allowed.

When you save a virtual environment, EpicStaff builds it. The card shows **Queued** (1) while it waits and **Building** (2) while it installs the libraries. If the build fails, the card shows **Failed**. Point to the label to see the error (3). A virtual environment that is ready shows no label.

<p align="center"><img src="images/venv-statuses.png" width="800" alt="Three virtual environments with the statuses Queued, Building and Failed, and the error of the failed build."></p>

If you select a virtual environment that is still building, EpicStaff asks you first: **This environment is still building**. **Use it anyway** selects it, and the flow waits until the build is done. EpicStaff shows a message when a build is ready or failed.

When a newer version of a library is available, the card of the virtual environment shows a mark. Point to it to see the updates.

The code that runs in a virtual environment can have Storage permissions that your role does not have. Then you can rename the virtual environment, but you cannot change its libraries.

## Custom libraries

A custom library is a Python package that your organization uploads itself, for example a package for an internal system. It is on the **Custom Libraries** tab of **Virtual Environments**.

You upload a wheel file (`.whl`) or a compressed source package (`.tar.gz`, `.tgz` or `.zip`). Each file can be at most 100 MB. To use a custom library, add it to a virtual environment and select **Custom** in its row.

## Delete a virtual environment or a custom library

A deleted virtual environment or custom library does not go to the [Recycle Bin](Recycle-Bin). EpicStaff deletes it permanently, and you cannot restore it.

You cannot delete a virtual environment while code uses it, for example a custom tool or a Python node. Select another virtual environment in that code first. EpicStaff names the items that use it. A tool or a flow in the Recycle Bin also keeps the virtual environment until it is deleted permanently.

You cannot delete a custom library while a virtual environment uses it. Remove the library from these virtual environments first.

## How it works with other parts

- A [custom tool](How-to-Create-a-Custom-Tool) and the [Python node](How-to-Write-a-Python-Node#set-the-time-limit-and-the-libraries) select a virtual environment in **Virtual environment**.
- Without a virtual environment, the code runs in the default environment of EpicStaff.

## Step-by-step instructions

- [How to create a virtual environment](How-to-Create-a-Virtual-Environment)
- [How to upload a custom library](How-to-Upload-a-Custom-Library)
