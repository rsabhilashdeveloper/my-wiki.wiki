# 🚀 AzCopy Migration Guide (macOS)
> **Category:** Cloud Infrastructure / Azure  
> **Topic:** Server-Side Data Migration  
> **Updated:** 2026-03-05

---

### 📝 Overview
This guide outlines how to install **azcopy** on macOS and perform a high-speed **server-side copy** between Azure Storage accounts. This method ensures data moves directly between Azure data centers without consuming your local bandwidth.



---

### 1. 🛠️ Installation
We use Homebrew to manage the installation on macOS.

```bash
# Update Homebrew and install AzCopy
brew install azcopy

# Verify the installation
azcopy --version

# Replace <SOURCE_SAS_TOKEN> and <DEST_SAS_TOKEN> with your actual tokens
azcopy copy '[https://astgqcdwebsite01.file.core.windows.net/astgqcdwebsitefs01/moj/](https://astgqcdwebsite01.file.core.windows.net/astgqcdwebsitefs01/moj/)<SOURCE_SAS_TOKEN>' \
            '[https://astgqcswebsite01.file.core.windows.net/astgqcswebsite01/](https://astgqcswebsite01.file.core.windows.net/astgqcswebsite01/)<DEST_SAS_TOKEN>' \
            --recursive=true \
            --preserve-smb-permissions=true \
            --preserve-smb-info=true