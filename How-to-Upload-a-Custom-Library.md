<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/virtual-environments/components/custom-library-dialog/, frontend/src/app/features/virtual-environments/utils/staged-wheel.ts, frontend/src/app/features/virtual-environments/models/custom-library.model.ts -->
This page shows how to upload a Python package of your organization as a custom library, so that virtual environments can use it.

## Before you start

- Get the package as a wheel file (`.whl`) or a compressed source package (`.tar.gz`, `.tgz` or `.zip`). Each file can be at most 100 MB.
- Your role must allow you to create custom libraries.

## Steps

1. In the sidebar, click **Virtual Environments**.
2. Click the **Custom Libraries** tab.
3. Click **Create custom library**.

<p align="center"><img src="images/custom-libraries-tab.png" width="800" alt="The Custom Libraries tab with the Create custom library button."></p>

4. Drag the file into the dialog, or click the area and select the file.
5. To add more versions of the library, click **+ Add more files**.

<p align="center"><img src="images/create-custom-library.png" width="468" alt="The Create Custom Library dialog with two versions of one package."></p>

6. Click **Create library**.

Result: the library is on the **Custom Libraries** tab. EpicStaff takes the name of the library from the first file.

To use the library, add it to a virtual environment and select **Custom** in its row. See [How to create a virtual environment](How-to-Create-a-Virtual-Environment).

> Note: EpicStaff builds a wheel from a compressed source package. While it works, the card shows **Building**.
