The CSL variant of the E46 M3 utilizes a Manifold Absolute Pressure (MAP) sensor attached to a modified secondary air rail, rather than a MAF sensor in the intake elbow of the airbox. The reason for this is that the MAF sensor limits the cross-sectional area of the intake, and by switching to a MAP-based approach BMW were able to significantly increase the cross-sectional area of the intake on the CSL airbox.

This change of course necessitates a different approach to some of the DME code. Specifically to the way RF (Relative Filling) is calculated.

### What is Relative Filling?
Relative Filling is the amount of air and fuel entering the cylinders. An RF value of 100% represents the theoretical maximum charge of fuel and air. Once calculated, RF is used widely by the DME.

### How is Relative Filling calculated by a normal M3 with a MAF sensor?
For the normal M3, ML (air mass) is taken directly from the HFM1 (MAF) sensor and then used, along with rf_ml_const and N(rpm) to calculate RF.

### How is Relative Filling calculated by a CSL with a MAP sensor?
For the CSL the calculation of RF is more complicated because we have lost the MAF sensor and with it the ability to directly measure ML.
To understand how the CSL does it let's start at the end, and work backwards.


## rf_calc()
void rf_calc(void) runs in the segment task and updates the final relative filling (RF) value.

### Input Variables
* **m_720_map** (location: **0x00ffeee4**, units: **grams**)
* **m_norm** (location: **0x00ffeeb4**, units: **grams**)
* **m_norm_fakt** (location: **0x00ffeeb6**, units: **1/grams**)
* **N** (location: **0x00ffedce**, units: **rev/min**)
* **num_cylinders** (location: **0x00ffe540**, **units: none**)
* **rf_filter_korr** (location: **0x00ffedee**, **units: none**)
* **rf_hfm1** (location: **0x00ffedea**, units: **none**)
* **rf_p_kad_i** (location: **0x00ffeed8**, units: **none**)
* **rf_tabg_faktor** (location: **0x00ffeea6**, units: **none**)
* **RF_TI_CONST** (location: **0x00ff81c8**, units: **none**)
* **rf_wdk_ed_st** (location: **0x00ff807e**, units: **status byte**)
* **ZUSTAND_MOTOR** (location: **0x00ffe8e2**, units: **status byte**)

### Input Parameters
* k_ml_start 
* k_rf_cfg
* k_rf_start
* 
