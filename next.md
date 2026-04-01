# ASL Neuroimaging Pipeline: Complete Guide (Canon Galan 3T)

This guide provides a comprehensive walkthrough for setting up the environment and executing the processing pipeline for Arterial Spin Labeling (ASL) data, optimized for the Canon Galan 3T system.

---

## 1. Environment Setup (WSL 2, dcm2niix, FSL)

### A. Setting up WSL 2
WSL 2 allows you to run Linux tools directly on Windows.
1. Open **Command Prompt** as Administrator.
2. Run the command: `wsl --install`
3. **Restart your computer.**
4. Launch **Ubuntu** from the Start Menu and set your username and password.

### B. Installing Applications
Inside the Ubuntu terminal, run the following commands:

# Update System
sudo apt update && sudo apt upgrade -y

# Install dcm2niix
sudo apt install unzip pigz -y
curl -fLO https://github.com/rordenlab/dcm2niix/releases/latest/download/dcm2niix_lnx.zip
unzip dcm2niix_lnx.zip
sudo mv dcm2niix /usr/local/bin/

# Install FSL (Takes 10-20 minutes)
curl -Ls https://fsl.fmrib.ox.ac.uk/fsldownloads/fslconda/releases/getfsl.sh | bash
# NOTE: Close and reopen the terminal after installation finishes.

---

## 2. ⚠️ CRITICAL: Scanner-Specific Warning
This pipeline is optimized **strictly** for the **Canon Galan 3T (Thalassotherapia Opatija)** using the **3D ASL (pCASL)** sequence.

* **--cgain 0.1**: Specific scaling factor for this device. Using this on Siemens/GE/Philips without verification will result in incorrect CBF values.
* **--tr 0.006**: Specific timing value extracted from Canon JSON headers.
* **--bolus 1.8** & **--alpha 0.85**: Calibrated to Canon's pCASL specifications.

---

## 3. Data Processing Workflow

### Step 1: Data Transfer & Conversion
Move your DICOM folder from Windows to WSL and convert to NIfTI.

# Move/Copy data to Linux Home
cp -r /mnt/c/<path_to_folder> ~/Data/
cd ~/Data/<your_folder_name>

# Convert DICOM to NIfTI
mkdir NIfTI_output
dcm2niix -z y -p y -o "./NIfTI_output" "./DICOM"

# Verify files
fslinfo NIfTI_output/<filename>
fsleyes NIfTI_output/<filename>

### Step 2: Merging & Preprocessing
cd NIfTI_output/

# Merge multiple TI volumes into one 4D file
fslmerge -t ASL_multiTI.nii.gz <TI_1800_file> <TI_2200_file> <TI_2600_file>

# Reorient to standard direction
fslreorient2std T1_raw.nii.gz T1_std.nii.gz
fslreorient2std ASL_multiTI.nii.gz ASL_std.nii.gz
fslreorient2std PD_raw.nii.gz PD_std.nii.gz

# Brain Extraction (BET) - Strip the skull
bet T1_std.nii.gz T1_brain.nii.gz -f 0.4 -g 0

# Downsample T1 to 1.0mm (Light version for WSL performance)
flirt -in T1_brain.nii.gz -ref T1_brain.nii.gz -applyisoxfm 1.0 -out T1_brain_light.nii.gz

### Step 3: Running oxford_asl
Check your JSON first:
grep "RepetitionTime" <PD_json_file>

# Run modeling
oxford_asl \
  -i ASL_std.nii.gz \
  -o asl_output \
  -c PD_std.nii.gz \
  --tis 1.8,2.2,2.6 \
  --bolus 1.8 \
  --casl \
  --iaf diff \
  --alpha 0.85 \
  --tr 0.006 \
  --cgain 0.1 \
  --spatial \
  --fixbolus \
  --mc \
  --artoff \
  -s T1_brain_light.nii.gz \
  --pvcorr

---

## 4. Quantitative Results Extraction
Navigate to: `asl_output/native_space/pvcorr`

* **Mean CBF (Whole Brain):** fslstats perfusion_calib.nii.gz -k ../mask.nii.gz -M
* **Mean ATT (Arrival Time):** fslstats arrival.nii.gz -k ../mask.nii.gz -M
* **Brain Volume ($mm^3$):** fslstats ../mask.nii.gz -V
* **GM Mean CBF:** cat perfusion_calib_gm_mean.txt
* **WM Mean CBF:** cat perfusion_wm_calib_wm_mean.txt

---

## 5. Standard Space & Regional Analysis (MNI)

### Step 1: Registration
# Register T1 to MNI Template
flirt -in T1_brain_light.nii.gz -ref $FSLDIR/data/standard/MNI152_T1_2mm_brain.nii.gz -out T1_to_MNI.nii.gz -omat T1_2_MNI.mat

# Transform CBF and ATT to MNI Space
convert_xfm -omat asl_2_MNI.mat -concat T1_2_MNI.mat asl_output/native_space/asl2struct.mat

flirt -in asl_output/native_space/pvcorr/perfusion_calib.nii.gz -ref $FSLDIR/data/standard/MNI152_T1_2mm_brain.nii.gz -applyxfm -init asl_2_MNI.mat -out CBF_PV_MNI.nii.gz
flirt -in asl_output/native_space/pvcorr/arrival.nii.gz -ref $FSLDIR/data/standard/MNI152_T1_2mm_brain.nii.gz -applyxfm -init asl_2_MNI.mat -out ATT_PV_MNI.nii.gz

### Step 2: Harvard-Oxford Atlas Extraction
# Extract Mean CBF per region (for all 48 regions)
fslstats -K $FSLDIR/data/atlases/HarvardOxford/HarvardOxford-cort-maxprob-thr25-2mm.nii.gz CBF_PV_MNI.nii.gz -M

# Extract Mean ATT per region
fslstats -K $FSLDIR/data/atlases/HarvardOxford/HarvardOxford-cort-maxprob-thr25-2mm.nii.gz ATT_PV_MNI.nii.gz -M

# Get Region Labels
cat $FSLDIR/data/atlases/HarvardOxford-Cortical.xml | grep "<label"