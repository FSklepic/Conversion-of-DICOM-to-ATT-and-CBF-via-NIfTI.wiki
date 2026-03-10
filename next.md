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

1. Ekstrakcija mozga (BET)
oxford_asl najbolje radi kada mu daš sliku mozga bez lubanje. Pokreni ovo prvo:

Bash
bet ST000001_SG_3D_T1_0.6_20260219141633_17000.nii.gz t1_brain.nii.gz
Sada ćeš u folderu dobiti datoteku t1_brain.nii.gz koju je program maloprije tražio.

2. Smanjenje rezolucije (Opcionalno, ali preporučeno za WSL)
Budući da ti je T1 jako visoke rezolucije (0.6mm), a WSL ima malo RAM-a, sigurnije je napraviti i "lakšu" verziju:

Bash
flirt -in t1_brain.nii.gz -ref t1_brain.nii.gz -applyisoxfm 1.0 -out t1_brain_light.nii.gz


oxford_asl \
-i asl_4D.nii.gz \
-o asl_output_final \
-c ST000001_3D_PD_TI_=_2600_20260219141633_6000.nii.gz \
--tis 1.8,2.2,2.6 \
--bolus 0.7 \
--iaf diff \
--alpha 0.95 \
--tr 0.006 \
--spatial \
--fixbolus


 ili sa struct mapom

oxford_asl \
-i asl_4D.nii.gz \
-o asl_output_final_PV \
-c ST000001_3D_PD_TI_=_2600_20260219141633_6000.nii.gz \
--tis 1.8,2.2,2.6 \
--bolus 0.7 \
--iaf diff \
--alpha 0.95 \
--tr 0.006 \
--spatial \
--fixbolus \
-s t1_brain_light.nii.gz \
--pvcorr


pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output$ cd asl_output_final_PV/
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output/asl_output_final_PV$ cd native_space/
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output/asl_output_final_PV/native_space$ cd pvcorr/
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output/asl_output_final_PV/native_space/pvcorr$ fslstats perfusion_calib.nii.gz -k ../mask.nii.gz -M
14.627738
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output/asl_output_final_PV/native_space/pvcorr$ fslstats arrival.nii.gz -k ../mask.nii.gz -M
0.721611
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output/asl_output_final_PV/native_space/pvcorr$ cat perfusion_calib_gm_mean.txt
11.468339
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output/asl_output_final_PV/native_space/pvcorr$ cat arrival_gm_mean.txt
0.560973
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output/asl_output_final_PV/native_space/pvcorr$ cat perfusion_wm_calib_wm_mean.txt
7.343527
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output/asl_output_final_PV/native_space/pvcorr$ cat arrival_wm_wm_mean.txt
0.984051

Provjera registracije (1.000)
pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output$ fslhd asl_output_final_PV/struct_space/perfusion_calib.nii.gz | grep pixdimim

Da bismo došli do te tablice iz Harvard-Oxford atlasa, moramo proći kroz tri brza podkoraka:

1. Registracija tvog T1 na MNI standard
Prvo moramo reći računalu kako tvoj specifični T1 mozak paše na standardni MNI152 mozak (2mm rezolucija).

Pokreni ovu naredbu iz glavnog foldera:

Bash
flirt -in t1_brain_light.nii.gz \
      -ref $FSLDIR/data/standard/MNI152_T1_2mm_brain.nii.gz \
      -out struct_na_std.nii.gz \
      -omat struct2std.mat \
      -bins 256 -distsearch 1 -cost corratio -dof 12
Ova naredba stvara "kartu" (struct2std.mat) koja povezuje tvoju glavu sa standardnom.

2. Prebacivanje CBF-a u MNI prostor
Sada koristimo tu kartu da prebacimo tvoj CBF (koji je već na T1) u taj isti standardni prostor:

Bash
applyxfm4D asl_output_final_PV/struct_space/perfusion_calib.nii.gz \
           $FSLDIR/data/standard/MNI152_T1_2mm_brain.nii.gz \
           asl_output_final_PV/struct_space/perfusion_std.nii.gz \
           struct2std.mat --singlematrix
Učini isto i za ATT (arrival):

Bash
applyxfm4D asl_output_final_PV/struct_space/arrival.nii.gz \
           $FSLDIR/data/standard/MNI152_T1_2mm_brain.nii.gz \
           asl_output_final_PV/struct_space/arrival_std.nii.gz \
           struct2std.mat --singlematrix

3. Provjera u FSLeyes-u (Ključni dokaz)
Sada otvori standardni mozak i svoju novu datoteku:

Bash
fsleyes $FSLDIR/data/standard/MNI152_T1_2mm_brain.nii.gz asl_output_final_PV/struct_space/perfusion_std.nii.gz
Ako se tvoj CBF sada poklapa s ovim "općim" mozgom iz FSL baze, spreman si za atlas.

1. Provjeri imamo li mapu atlasa
Prvo pokreni ovo da vidiš putanju do atlasa (to će nam trebati za tablicu):

Bash
ls $FSLDIR/data/atlases/HarvardOxford/HarvardOxford-cort-maxprob-thr25-2mm.nii.gz

2. Generiraj tablicu za sve regije odjednom
Umjesto atlasquery, upotrijebit ćemo fslstats. Ova naredba će "proći" kroz tvoj CBF i za svaku regiju atlasa (ukupno ih je 48 u ovom atlasu) izračunati srednju vrijednost.

Pokreni ovo za CBF:

Bash
fslstats -K $FSLDIR/data/atlases/HarvardOxford/HarvardOxford-cort-maxprob-thr25-2mm.nii.gz \
         asl_output_final_PV/struct_space/perfusion_std.nii.gz -M
Pokreni ovo za ATT (ako si napravio arrival_std.nii.gz):

Bash
fslstats -K $FSLDIR/data/atlases/HarvardOxford/HarvardOxford-cort-maxprob-thr25-2mm.nii.gz \
         asl_output_final_PV/struct_space/arrival_std.nii.gz -M

Kako dobiti Volumen regija?
Profesor traži i volumen. To dobivaš iz same datoteke atlasa (jer je ona ista za sve pacijente u MNI prostoru):

Bash
fslstats -K $FSLDIR/data/atlases/HarvardOxford/HarvardOxford-cort-maxprob-thr25-2mm.nii.gz \
         $FSLDIR/data/atlases/HarvardOxford/HarvardOxford-cort-maxprob-thr25-2mm.nii.gz -V

Imaš ukupno 48 regija. Kompletnu listu naziva za Harvard-Oxford Cortical atlas možeš naći tako da u terminal upišeš:
cat $FSLDIR/data/atlases/HarvardOxford-Cortical.xml | grep "<label"
(ili ih jednostavno preuzmi s interneta pod tim nazivom).

# Srednji CBF za LIJEVU stranu (L)
fslstats asl_output_final_PV/struct_space/perfusion_std.nii.gz -l 0 -M

# Srednji CBF za DESNU stranu (R)
fslstats asl_output_final_PV/struct_space/perfusion_std.nii.gz -r 0 -M

Global Brain: Pokreni fslstats asl_output_final_PV/struct_space/perfusion_std.nii.gz -M. Taj broj upiši u red "Global Brain".

White Matter: Pokreni fslstats asl_output_final_PV/struct_space/perfusion_std.nii.gz -k asl_output_final_PV/native_space/wm_mask.nii.gz -M. Taj broj upiši u red "White Matter".

pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output$ fslstats asl_output_final_PV/struct_space/perfusion_std.nii.gz -k $FSLDIR/data/standard/MNI152_T1_2mm_brain_mask.nii.gz -M

8.214439

Gemini said
Evo nas! Taj broj (8.21) je puno realniji "Globalni" prosjek za tvoj trenutni set podataka nego onih 5.56. Iako je i dalje na nižoj strani (što je, ponavljam, normalno zbog tvoje PV korekcije), sada barem znamo da računaš samo unutar mozga, a ne i prazan prostor oko njega.

pc@DESKTOP-TSTJONT:~/download/DICOM/PA000001/NIfTI_output$ fslstats $FSLDIR/data/standard/MNI152_T1_2mm_brain_mask.nii.gz -V
228483 1827864.000000 global brain volumen






