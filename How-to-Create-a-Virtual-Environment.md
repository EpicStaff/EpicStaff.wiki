<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/virtual-environments/components/venv-dialog/, frontend/src/app/features/virtual-environments/models/venv.model.ts -->
This page shows how to create a virtual environment with the Python libraries that your code needs.

## Before you start

- Your role must allow you to create virtual environments.

## Steps

1. In the sidebar, click **Virtual Environments**.
2. Click **Create virtual environment**.

<p align="center"><img src="images/venv-create-button.png" width="800" alt="The Virtual Environments page with the Create virtual environment button."></p>

3. In **Name**, enter a name, for example "spreadsheet tools".
4. Click **+ Add library**.
5. In **Library Name**, enter the name of the library.
6. If the library must have one version, enter it in **Version**, for example `2.31.0`.
7. If the library is a custom library of your organization, select **Custom** in its row.

<p align="center"><img src="images/create-virtual-environment.png" width="800" alt="The Create virtual environment dialog with one library from PyPI and one custom library."></p>

8. Do steps 4–7 again for each library.
9. Click **Create virtual environment**.

Result: EpicStaff builds the virtual environment. When it is ready, EpicStaff shows a message and the card has no status label.

> Note: The name can contain letters, digits, spaces, `_` and `-`.

> Note: With **Custom**, EpicStaff takes the library from the custom libraries of your organization, not from PyPI. See [How to upload a custom library](How-to-Upload-a-Custom-Library).

> Note: In **Specification**, you can allow a range of versions instead of one version, for example `>=1.0,<2.0`.
