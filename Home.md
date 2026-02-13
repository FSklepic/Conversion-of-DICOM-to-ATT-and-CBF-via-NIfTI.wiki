DICOM (.dcm) to NIfTI (.nii)

Službeni github dokumentacija i upute za instalaciju MRIcroGL (linux) programa za pretvorbu dicoma u nifti (https://github.com/rordenlab/dcm2niix)

instalacija dcm2niix.exe programa curl -fLO https://github.com/rordenlab/dcm2niix/releases/latest/download/dcm2niix_lnx.zip

Kreirati mapu putem komande mkdir nifti_output

Terminal lociran u folderu gdje se nalazi dcm2niix.exe

DA — moraš ih spojiti u jedan 4D ASL dataset prije BASIL-a.
PD ostaje zasebno.
T1 ostaje zasebno.

jedan 4D file
gdje je dim4 = broj TI-ova

Provjera matrix size (dimenzije)
fslinfo ST000001_3D_ASL_TI_=_1800_11000.nii.gz
SVA tri TI moraju imati iste dim1-3

Provjera voxel size
Sve ASL serije moraju imati iste pixdim
PD mora imati iste pixdim
Ako se razlikuju → moraš registrirati prije spajanja.

Provjera pomaka (vizualno)
fsleyes TI1800.nii.gz TI2200.nii.gz TI2600.nii.gz PD.nii.gz
Uključi/isključi slojeve
Promijeni opacity
Provjeri poklapaju li se rubovi mozga
Ako vidiš da se mozak “pomiče” između TI → postoji motion → treba registracija.

Ako postoji mali pomak?
flirt -in TI2200 -ref TI1800 -out TI2200_reg -omat mat2200.mat

Ako je sve uredu onda fslmerge -t ST000001_ASL_multiTI.nii.gz \
ST000001_3D_ASL_TI_=_1800_20260113141347_11000.nii.gz \
ST000001_3D_ASL_TI_=_2200_20260113141347_12000.nii.gz \
ST000001_3D_ASL_TI_=_2600_20260113141347_13000.nii.gz
-t → spaja po time dimenziji (dim4)

provjera fslinfo asl_multiTI.nii.gz treba pisati dim4 3

KORAK 4 — Perfuzijsko modeliranje (BASIL)
basil 
oxford_asl \
-i asl_multiTI.nii.gz \
-o basil_output \
--casl \
--tis=1.8,2.2,2.6 \
--bolus=1.8 \
-c PD.nii.gz \
--spatial

Test jer je nesto krivo bilo, ne koristim kalibraciju -c PD.nii.gz: 
oxford_asl \
-i ST000001_ASL_multiTI.nii.gz \
-o basil_nocalib \
--casl \
--tis=1.8,2.2,2.6 \
--bolus=1.8 \
--spatial

oxford_asl \
-i ST000001_ASL_multiTI.nii.gz \
-o basil_pasl \
--tis=1.8,2.2,2.6 \
-c ST000001_3D_PD_TI_=_2600_20260113141347_10000.nii.gz \
--spatial


KORAK 5 — Izračun globalnih vrijednosti
Za globalne vrijednosti trebaju ti:
perfusion_calib.nii
arrival.nii
mask.nii

Globalno znači:





prosjek svih voxela unutar brain mask

5.1 Globalni CBF

U terminalu: fslstats perfusion_calib.nii -k mask.nii -M

Output koji dobiješ = 16431.801066
👉 globalni CBF (ml/100g/min)

5.2 Globalni ATT
Output = fslstats arrival.nii -k mask.nii -M
👉 globalni ATT (sekunde)


(Opcionalno) GM i WM posebno
Ako želiš siva/bijela tvar:

1️⃣ Segmentacija T1 (FAST): fast T1_brain.nii.gz
Dobit ćeš:

T1_brain_pve_1 → GM

T1_brain_pve_2 → WM

Zatim npr. za GM: fslstats perfusion_calib.nii -k T1_brain_pve_1.nii.gz -M
