# 🚀 AzCopy Migration Guide (macOS)

This guide outlines how to install **AzCopy** on macOS and perform a server-side copy between Azure Storage accounts. Server-side copies move data directly between Azure servers, ensuring high speeds without consuming your local bandwidth.

---

## 1. Installation

We use **Homebrew** to install AzCopy.

1.  **Open Terminal.**
2.  **Run the installation command:**
    ```bash
    brew install azcopy
    ```
3.  **Verify the installation:**
    ```bash
    azcopy --version
    ```

---

## 2. Generate SAS Tokens

To authorize the copy effectively without a full login, use **Shared Access Signature (SAS)** tokens for both the source and destination storage accounts.

1.  Log in to the [Azure Portal](https://portal.azure.com).
2.  Navigate to the **Source Storage Account** (e.g., `astgqcdwebsitefs01`).
3.  In the left menu, select **Security + networking** > **Shared access signature**.
4.  Configure the following settings:
    * **Allowed services:** Check `File` (and `Blob` if needed; for file shares, `File` is critical).
    * **Allowed resource types:** Check `Service`, `Container`, and `Object`.
    * **Allowed permissions:** * **Source:** Check `Read`, `List`.
        * **Destination:** Check `Write`, `Create`, `Read`, `List`.
    * **Expiry:** Set a valid end time/date.
5.  Click **Generate SAS and connection string**.
6.  Copy the **SAS token** string (it starts with `?sv=...`).
7.  **Repeat** these steps for the **Destination Storage Account**.

---

## 3. Run the Migration

### Template Command
Replace the `<Placeholders>` with your actual SAS tokens. 

```bash
azcopy copy 'https://<SOURCE_ACCOUNT>.file.core.windows.net/<SHARE>/<PATH>/?<SOURCE_SAS_TOKEN>' \
            'https://<DEST_ACCOUNT>.file.core.windows.net/<SHARE>/?<DEST_SAS_TOKEN>' \
            --recursive=true \
            --preserve-smb-permissions=true \
            --preserve-smb-info=true

azcopy sync '[https://drupalsharedstg003.file.core.windows.net/drupal-common-fileshare/moj/?sv=2024-11-04&ss=bfqt&srt=sco&sp=rwdlacupiytfx&se=2026-02-01T19:08:58Z&st=2026-02-01T10:53:58Z&spr=https&sig=TDteGMcbJ%2FSInSgTC0T9eY7cuYiyXT%2FZjXcZJnl2hvE%3D](https://drupalsharedstg003.file.core.windows.net/drupal-common-fileshare/moj/?sv=2024-11-04&ss=bfqt&srt=sco&sp=rwdlacupiytfx&se=2026-02-01T19:08:58Z&st=2026-02-01T10:53:58Z&spr=https&sig=TDteGMcbJ%2FSInSgTC0T9eY7cuYiyXT%2FZjXcZJnl2hvE%3D)' \
            '[https://astgqcdwebsite01.file.core.windows.net/astgqcdwebsitefs01/?sv=2024-11-04&ss=bfqt&srt=sco&sp=rwdlacupiytfx&se=2026-02-01T19:31:32Z&st=2026-02-01T11:16:32Z&spr=https&sig=Cg4CUXdYGrxvNOAIRT8YbeGGYzafuvvXiJ%2Bfr2DungA%3D](https://astgqcdwebsite01.file.core.windows.net/astgqcdwebsitefs01/?sv=2024-11-04&ss=bfqt&srt=sco&sp=rwdlacupiytfx&se=2026-02-01T19:31:32Z&st=2026-02-01T11:16:32Z&spr=https&sig=Cg4CUXdYGrxvNOAIRT8YbeGGYzafuvvXiJ%2Bfr2DungA%3D)' \
            --recursive=true \
            --preserve-smb-permissions=true \
            --preserve-smb-info=true


azcopy jobs show <JOB_ID> --with-status=Failed

```

# 🚀 Azure Web App Deployment Configuration

This document outlines the command used to update the container image for the staging environment.
This Azure CLI command is used to update the runtime stack or container image for an existing Azure App Service (Web App). Specifically, it tells Azure to pull a new Docker image from a private Azure Container Registry (ACR) and deploy it to your staging web app.

Command Breakdown
az webapp config set: The base command to update the configuration of a Web App.

--resource-group rg-ase01-staging: Specifies the Resource Group where the app lives.

--name app-caa-stage-001: The specific name of your Web App.

--linux-fx-version: This is the "magic" flag. For Docker-based apps, it follows the format DOCKER|<registry-url>/<image>:<tag>.

Registry: crcaastage001.azurecr.io

Image: qcstaging

Tag/Version: 4388 (likely a specific build number from a CI/CD pipeline).

## Deployment Details
| Parameter | Value |
| :--- | :--- |
| **Environment** | Staging |
| **Resource Group** | `rg-ase01-staging` |
| **App Name** | `app-caa-stage-001` |
| **Registry** | `crcaastage001.azurecr.io` |
| **Image Tag** | `4388` |

---

## Execution Command

Run the following command in the Azure CLI or your CI/CD pipeline (e.g., GitHub Actions or Azure DevOps) to trigger a pull of the new image:

```bash
az webapp config set \
  --resource-group rg-ase01-staging \
  --name app-caa-stage-001 \
  --linux-fx-version "DOCKER|crcaastage001.azurecr.io/qcstaging:4388"


---