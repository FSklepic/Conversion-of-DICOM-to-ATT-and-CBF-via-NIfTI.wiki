# ⚠️ IMPORTANT: DATA PROCESSING WARNING

This set of commands and parameters for **oxford_asl** is optimized **exclusively** for:

* **Scanner:** Canon Galan 3T (Thalassotherapia Opatija)
* **Sequence:** 3D ASL (pCASL) with PD (M0) image labeled "3D PD TI = 2600"

---

### Key Parameter Notes:

* **--cgain 0.1**: This is a specific scaling factor (Gain) that corrects the signal intensity difference between the ASL and PD images on this specific Canon device. 
    * **Warning:** Using this value on other scanners (Siemens, GE, Philips) without verification will result in incorrect CBF values (likely 10x higher or lower than reality).

* **--tr 0.006**: This value is taken from the native Canon system JSON header. Although it represents the "pulse TR," the model uses it as a reference point for this specific protocol.

* **--bolus 1.8** and **--alpha 0.85**: These are calibrated according to pCASL standards for 3T magnets and Canon’s specific blood labeling specifications.

---

### Recommendation for Different Systems:

Before applying this code to data from another magnet or hospital system, you **must** perform a "pilot" analysis. Compare the resulting **GM Mean CBF** with the maps generated directly on the scanner (PACS) to confirm the accuracy of the **cgain** factor.

---
*Note: Using incorrect parameters in neuroimaging analysis can lead to significant errors in clinical interpretation.*