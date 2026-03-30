# Environment Setup: WSL 2, dcm2niix, and FSL

This guide will walk you through setting up the necessary tools for medical image processing on Windows. We will install **WSL 2** (a Linux subsystem inside Windows) and two essential applications: **dcm2niix** and **FSL**.

---

## 1. Setting up the WSL 2 Environment
WSL 2 allows you to run Linux tools directly on Windows without needing a separate computer or a complex virtual machine.

1. Press the **Windows Key** on your keyboard.
2. Type **cmd**.
3. Right-click on **Command Prompt** and select **Run as administrator**.
4. In the black terminal window, type the following command and press **Enter**:
   ```bash
   wsl --install
5. **Restart your computer.**
6. After restarting, open the **Command Prompt** again and verify the installation by typing:
   ```bash
   wsl --list --verbose
_You should see "Ubuntu" listed with Version 2._
7. **First Launch:** Find Ubuntu in your Windows Start Menu and open it. Follow the prompts to set up a Username and Password.
_(Note: When typing your password, characters will not appear on the screen—this is a normal security feature in Linux)._