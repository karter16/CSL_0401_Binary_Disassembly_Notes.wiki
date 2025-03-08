# Overview

The CSL variant of the E46 M3 utilizes a Manifold Absolute Pressure (MAP) sensor attached to a modified secondary air rail, rather than a MAF sensor in the intake elbow of the airbox. The reason for this is that the MAF sensor limits the cross-sectional area of the intake, and by switching to a MAP-based approach BMW were able to significantly increase the cross-sectional area of the intake on the CSL airbox.

This change of course necessitates a different approach to some of the DME code. Specifically to the way RF (Relative Filling) is calculated.

## What is Relative Filling?
Relative Filling is the amount of air and fuel entering the cylinders. An RF value of 100% represents the theoretical maximum charge of fuel and air. Once calculated, RF is used widely by the DME.

## How is Relative Filling calculated by a normal M3 with a MAF sensor?
For the normal M3, ML (air mass) is taken directly from the HFM1 (MAF) sensor and then used, along with rf_ml_const and N(rpm) to calculate RF.

## How is Relative Filling calculated by a CSL with a MAP sensor?
For the CSL the calculation of RF is more complicated because we have lost the MAF sensor and with it the ability to directly measure ML.
To understand how the CSL does it let's start at the end, and work backwards.


# rf_calc()
`void rf_calc(void)` runs in the segment task and updates the final relative filling (RF) value.

## Input Variables
* **m_720_map** (location: **0x00ffeee4**, units: **grams**) the total mass of air in the current cylinder charges for 720 degrees of crankshaft rotation (1 cycle).
* **m_norm** (location: **0x00ffeeb4**, units: **grams**) the total mass of air the cylinders can hold at reference temperature (293K) and pressure (955mbar).
* **m_norm_fakt** (location: **0x00ffeeb6**, units: **1/grams**) a faktor calculated from m_norm which, when multiplied by m_720_map, results in RF.
* **ml_720_akt_zyl** (location: **0x00ffeec8**, units: **none**) used to track the current cylinder being evaluated for calculation of ml_720[].
* **N** (location: **0x00ffedce**, units: **rev/min**) the current engine speed.
* **rf_filter_korr** (location: **0x00ffedee**, **units: none**) RF from the AlphaN tables corrected by TAN and P_UMG.
* **rf_hfm1** (location: **0x00ffedea**, units: **none**) RF from HFM1 (MAF sensor). This appears to be left over from BMW's development/tuning and is not able to be used.
* **rf_p_kad_i** (location: **0x00ffeed8**, units: **none**) integral feedback loop component which is used to adjust RF based on the MAP pressure sensor readings and calculation of m_720_map.
* **rf_tabg_faktor** (location: **0x00ffeea6**, units: **none**) RF adjustment factor based on current TABG (exhaust gas temperature).
* **RF_TI_CONST** (location: **0x00ff81c8**, units: **none**) used in the calculation of TL (load signal).
* **rf_wdk_ed_st** (location: **0x00ff807e**, units: **status byte**) error status byte which tracks if there are any WDK errors which impact RF calculation.
* **ZUSTAND_MOTOR** (location: **0x00ffe8e2**, units: **status byte**) engine status (e.g. ignition, starting, idle, partial load, full load, etc.).
* **zyl_count** (location: **0x00ffe540**, **units: none**) the number of cylinders the engine has. This is hardcoded in the 0401 program code rather than stored as a parameter.

## Input Parameters
* **k_ml_start** (location: **0xe5ea**, units: **kg/hr**) constant ML value to be used when the motor is starting
* **k_rf_cfg** (location: **0xe5e4**, units: **config byte**) used to configure how RF is calculated.
* **k_rf_start** (location: **0xe5e8**, units: **none**) constant RF value to be used when the motor is starting.
* **K_HFM_ML_SEG_MIN** (location: **0xe5e6**, units: **kg/hr**) minimum ml_720 value used in the calculation of DAM.

## Output Variables
* **DAM** (location: **0x00ff8080**, units: **none**) 
* **ML** (location: **0x00ffedd4**, units: **kg/hr**) 
* **ml_720[]** (location: **0x00ffeeb8**, units: **kg/hr**) 
* **RF** (location: **0x00ffeeca**, units: **none**)
* **RF5** (location: **0x00ffedd8**, units: **none**)  
* **rf_p_kad** (location: **0x00ffeeca**, units: **none**) 
* **TL** (location: **0x00ffedd2**, units: **ms**) 

## Code Listing
    void rf_calc(void)
    {
      int rf_filter_korr_tabg_fakt;
      int rf_p_kad_i_temp;
      ushort ml_720_min;
      short d_ml_720;
  
      rf_p_kad = (ushort)(((uint)m_norm_fakt * (int)m_720_map) / 65535);
      if ((ZUSTAND_MOTOR & Start) == 0) {
        RF = rf_p_kad;
        if (rf_wdk_ed_st == 0) {
          if ((k_rf_cfg & 1) == 0) {
            if ((k_rf_cfg & 4) == 0) {
              rf_filter_korr_tabg_fakt = (uint)rf_filter_korr * (uint)rf_tabg_faktor;
              if (rf_filter_korr_tabg_fakt < 0) {
                rf_filter_korr_tabg_fakt = rf_filter_korr_tabg_fakt + 0x3ff;
              }
              RF = (ushort)(rf_filter_korr_tabg_fakt >> 10);
              if ((k_rf_cfg & 0x10) != 0) {
                rf_p_kad_i_temp = (int)rf_p_kad_i;
                if (rf_p_kad_i < 0) {
                  rf_p_kad_i_temp = rf_p_kad_i_temp + 0x3f;
                }
                RF = (short)(rf_p_kad_i_temp >> 6) + RF;
                if ((short)RF < 0) {
                  RF = 0;
                }
              }
            }
            else {
              RF = rf_hfm1;
            }
          }
        }
        else {
          if (rf_wdk_ed_st == 1) {
            rf_filter_korr_tabg_fakt = (uint)rf_filter_korr * (uint)rf_tabg_faktor;
            if (rf_filter_korr_tabg_fakt < 0) {
              rf_filter_korr_tabg_fakt = rf_filter_korr_tabg_fakt + 0x3ff;
            }
            RF = (ushort)(rf_filter_korr_tabg_fakt >> 10);
          }
        }
        ML = (word)(((uint)N * ((int)((uint)RF * (uint)m_norm) / 1000)) / 25000);
      }
      else {
        RF = k_rf_start;
        ML = k_ml_start;
      }
      if (RF < 0x4fb) {
        RF5 = (undefined)(RF / 5);
      }
      else {
        RF5 = 0xff;
      }
      TL = (undefined2)((int)((uint)RF_TI_CONST * (uint)RF) / 2000);
      ml_720_akt_zyl = ml_720_akt_zyl + 1;
      if (ml_720_akt_zyl == zyl_count) {
        ml_720_akt_zyl = 0;
      }
      d_ml_720 = ML - ml_720[ml_720_akt_zyl];
      ml_720[ml_720_akt_zyl] = ML;
      ml_720_min = K_HFM_ML_SEG_MIN;
      if (K_HFM_ML_SEG_MIN < ML) {
        ml_720_min = ML;
      }
      DAM = (word)((int)((uint)N * (int)d_ml_720) / (int)(uint)ml_720_min);
      return;
    }

## Code Walkthrough
