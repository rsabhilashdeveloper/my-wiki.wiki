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