

This guide will walk you through setting up the necessary tools for medical image processing on Windows. We will install WSL 2 (a Linux subsystem inside Windows) and two essential applications: dcm2niix and FSL.

---

## 1. Setting up the WSL 2 Environment
WSL 2 allows you to run Linux tools directly on Windows without needing a separate computer or a complex virtual machine.

1. Press the Windows Key on your keyboard.
2. Type **cmd**.
3. Right-click on **Command Prompt** and select **Run as administrator**.
4. In the black terminal window, type the following command and press Enter:
   ```cmd
   wsl --install
   ```
5. *First Launch:* After installation command prompt will ask for *Username and Password*. Set it up and remember it.
> _(Note: When typing your password, characters will not appear on the screen—this is a normal security feature in Linux)._
6. Restart your computer.
7. After restarting, open the Command Prompt again and verify the installation by typing:
   ```cmd
   wsl --list --verbose
   ```  
   _You should see "Ubuntu" listed with Version 2._

8. Once you are done with that press **Windows + R** and than write **%UserProfile%** and press Enter
9. Search for .wslconfig file, if it doesn't exist create it (**Right click -> New -> Text Document** and call it .wslconfig and be sure to remove .txt extension if there is one)
10. Enter data to allocate more RAM to wsl by writting inside of document
   ```txteditor
   [wsl2]
   # Limit RAM usage (be sure to leave Wintows at least 4GB of RAM)
   memory=12GB 

   # Optional: Nubmer of cores to allocate
   processors=6
   ```  
11. Reset wsl
   ```cmd
   wsl --shutdown
   ```
---

## 2. Managing the WSL Environment
You can control the Linux environment using the standard Windows Command Prompt (CMD).

* To Start: Type `wsl` in CMD to enter the Linux terminal.
* To Shutdown: Type `wsl --shutdown` in CMD when you are finished working. This helps save your computer's memory (RAM) and should always be done after you are done using wsl.

### Updating the System
Before installing apps, it is best practice to refresh the system. Inside the Ubuntu terminal (press Windows button and type wsl), run:
   ``` bash
   sudo apt update && sudo apt upgrade -y
   ```
> _Note: From now on we will only use wsl terminal (press Windows button and type wsl)_

---

## 3. Installing dcm2niix
[dcm2niix](https://github.com/rordenlab/dcm2niix) is a tool used to convert medical images from DICOM format to NIfTI format.

1. Install required helper tools:
   ``` bash
   sudo apt update
   sudo apt install unzip pigz -y
   ```

2. Download and install the latest version:
   ``` bash
   curl -fLO https://github.com/rordenlab/dcm2niix/releases/latest/download/dcm2niix_lnx.zip
   unzip dcm2niix_lnx.zip
   sudo mv dcm2niix /usr/local/bin/
   ```

3. Verify Installation:
   ``` bash
   dcm2niix -h
   ``` 
_If a list of options appears, it works._

---

## 4. Installing FSL
[FSL](https://fsl.fmrib.ox.ac.uk/fsl/docs/install/index.html) is a comprehensive library of analysis tools for brain imaging data.

IMPORTANT: FSL is a very large package. The installation typically takes 10 to 20 minutes.

1. Download and run the installer script:
   ``` bash
   sudo apt install bzip2
   curl -Ls https://fsl.fmrib.ox.ac.uk/fsldownloads/fslconda/releases/getfsl.sh | bash
   ```

2. Follow the Prompts: Press Enter to accept the default locations for all questions.
3. Activation: Once finished, close and reopen your Ubuntu(wsl) terminal.
4. Test the Installation: 
   ``` bash
   fslmaths
   ```
5. Create new folder inside home directory (inside this directory we will store all DICOM files):
   ``` bash
   cd ~
   mkdir Data
   cd Data
   ```
---

### Sources and Documentation
* dcm2niix: https://github.com/rordenlab/dcm2niix
* FSL: https://fsl.fmrib.ox.ac.uk/fsl/docs/install/index.html