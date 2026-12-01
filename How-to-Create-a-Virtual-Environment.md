<!-- page-type: how-to -->
<!-- covers: frontend/src/app/features/virtual-environments/components/venv-dialog/, frontend/src/app/features/virtual-environments/models/venv.model.ts -->
# How to create a virtual environment

## Before you start

- Your role must allow you to create virtual environments.

## Steps

1. In the sidebar, click **Virtual Environments**.
2. Click **Create virtual environment**.
3. In **Name**, enter a name, for example "spreadsheet tools".
4. Click **+ Add library**.
5. In **Library Name**, enter the name of the library.
6. If the library must have one version, enter it in **Version**, for example `2.31.0`.
7. If the library is a custom library of your organization, select **Custom** in its row.
8. Do steps 4–7 again for each library.
9. Click **Create virtual environment**.

Result: EpicStaff builds the virtual environment. When it is ready, EpicStaff shows a message and the card has no status label.

> Note: The name can contain letters, digits, spaces, `_` and `-`.

> Note: In **Specification**, you can allow a range of versions instead of one version, for example `>=1.0,<2.0`.
