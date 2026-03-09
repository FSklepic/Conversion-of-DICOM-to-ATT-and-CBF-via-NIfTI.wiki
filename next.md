dcm2niix -z y -o "NIfTI_output" C:\example-folder\download\DICOM\PA000001\ST000001

wsl
cd ~
cp -r "/mnt/c/example-folder/download" .
ls -l download/

fslinfo ST000001_3D_ASL_TI_=_1800_202602..._7000.nii.gz
fslmerge -t ASL_multiTI.nii.gz \
ST000001_3D_ASL_TI_=_1800_20260219141633_7000.nii.gz \
ST000001_3D_ASL_TI_=_2200_20260219141633_8000.nii.gz \
ST000001_3D_ASL_TI_=_2600_20260219141633_9000.nii.gz
fslinfo ASL_multiTI.nii.gz
trebao bi dobiti:
dim4 = 3


🔬 Preporučujem još jednu brzu provjeru (30 sekundi)
Pokreni u FSLeyes:

fsleyes ST000001_SG_3D_T1_0.6.nii.gz \
ASL_multiTI.nii.gz

i samo potvrdi:
✔ ASL overlay je u mozgu
✔ nema pomaka ili rotacije.


fslreorient2std ST000001_SG_3D_T1_0.6_20260219141633_4000.nii.gz T1_std.nii.gz
fslreorient2std ASL_multiTI.nii.gz ASL_std.nii.gz
fslreorient2std ST000001_3D_PD_TI_=_2600_20260219141633_6000.nii.gz PD_std.nii.gz


