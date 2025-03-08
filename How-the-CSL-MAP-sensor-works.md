# Overview

The CSL variant of the E46 M3 utilizes a Manifold Absolute Pressure (MAP) sensor attached to a modified secondary air rail, rather than a MAF sensor in the intake elbow of the airbox. The reason for this is that the MAF sensor limits the cross-sectional area of the intake, and by switching to a MAP-based approach BMW were able to significantly increase the cross-sectional area of the intake on the CSL airbox.

This change of course necessitates a different approach to some of the DME code. Specifically to the way RF (Relative Filling) is calculated.

## Acknowledgments
A big thank you to MPowerE36 @ NAM3Forum.com for their [excellent analysis and documentation](https://nam3forum.com/forums/forum/special-interests/coding-tuning/287069-csl-0401-program-binary-disassembly-notes?p=295331#post295331) of the calculations that go into determining RF based on the MAP sensor. Without this I would not have been able to produce this page.

Another big thank you to bmwfnatic @ NAM3Forum.com for all their help and guidance with disassembly, again without this help and support I wouldn't have got this far.

## TL;DR
Okay I want to know how the MAP sensor works but there's no way I'm reading all that. What's the quick summary?

By default the CSL software uses the MAP sensor to determine the actual pressure in the air intake and from that the actual mass of air entering the cylinders. The DME then uses this information to calculate the difference between the actual RF as measured by the MAP sensor and the nominal RF from the AlphaN table. This difference is fed as an integral component controller (look up PID controllers for more background) to correct error between the RF from AlphaN and actual RF from the MAP sensor. The integral controller is active in part-throttle, low to midrange RPM and 'locks' under heavier load/high RPM (e.g. it locks to whatever the last integral value was, but still affects the final RF).

So what does that mean? Let's see what this means for a couple of the common misconceptions about the CSL MAP sensor:

**Misconception 1: The MAP sensor is only used when there is an error with the throttle position sensor.**  
This is false. The MAP sensor is used in the calculation of RF under the normal operating state situation.

**Misconception 2: The MAP sensor only affects the RF output by a max of 2.5% - it's so small it's irrelevant.**  
This is also false. The integral component controller is limited to prevent integral wind-up which is a condition where the integral component ramps to infinity without being able to reduce error to zero. Where the 2.5% misconception has come from is that the integral component is limited to +/- 2.5% of maximum RF. E.g. if you consider that RF can be a value anywhere from 0 to 100, the integral controller component is limited to +/- 2.5% of 100. It is not 2.5% of current RF, but max RF. That means that at a point in time if the current RF from AlphaN is evaluated to be 10, then the integral component can correct the final RF to be anywhere between 7.5 and 12.5 which is 25% of the current RF both up and down, e.g. at that nominal RF the range is 50% of current RF. This is not a small, insignificant, adjustment, it is crucial to smooth drivability. Hopefully this now makes more sense as to why cars with MAP sensors perform so badly when the MAP sensor is disconnected or exposed to ambient pressure.


## Other Questions

**What is Relative Filling?**  
Relative Filling is the amount of air and fuel entering the cylinders. An `RF` value of 100% represents the theoretical maximum charge of fuel and air. Once calculated, `RF` is used widely by the DME.

**How is Relative Filling calculated by a normal M3 with a MAF sensor?**  
For the normal M3, `ML` (air mass) is taken directly from the HFM1 (MAF) sensor and then used, along with `rf_ml_const` and `N`(rpm) to calculate `RF`.

**How is Relative Filling calculated by a CSL with a MAP sensor?**  
For the CSL the calculation of RF is more complicated because we have lost the MAF sensor and with it the ability to directly measure `ML`. To understand how the CSL does it let's start at the end, and work backwards.

**I see that there is an option to calculate RF based purely on the MAP sensor reading, why didn't BMW do this?**  
I haven't tried it out yet to see what it's like, but without having done so my suspicion is that BMW probably found that it wasn't as responsive as the approach they ended up with. Under a sudden change in aq_rel (relative opening) it will take a small amount of time for the change in manifold vacuum to become measurable at the MAP sensor, whereas the AlphaN lookup determines the new nominal value almost instantly (within 1 segment). This means the RF calculation responds instantly to sudden throttle input changes while the integral component controller (still fairly quickly) catches up correcting error between nominal RF and actual RF based on measured conditions. I think BMW probably did it this way to get the best of both worlds.


# rf_calc()
`void rf_calc(void)` runs in the segment task and updates the final relative filling (RF) value.

## Input Variables
* **m_720_map** (location: **0x00ffeee4**, units: **grams**) the total mass of air in the current cylinder charges for 720 degrees of crankshaft rotation (1 cycle).
* **m_norm** (location: **0x00ffeeb4**, units: **grams**) the total mass of air the cylinders can hold at reference temperature (293K) and pressure (955mbar).
* **m_norm_fakt** (location: **0x00ffeeb6**, units: **1/grams**) a faktor calculated from m_norm which, when multiplied by `m_720_map`, results in `RF`.
* **ml_720_akt_zyl** (location: **0x00ffeec8**, units: **none**) used to track the current cylinder being evaluated for calculation of `ml_720[]`.
* **N** (location: **0x00ffedce**, units: **rev/min**) the current engine speed.
* **rf_filter_korr** (location: **0x00ffedee**, **units: none**) `RF` from the AlphaN tables corrected by `TAN` (Intake air temperature) and `P_UMG` (ambient air pressure as measured by the sensor onboard the DME).
* **rf_hfm1** (location: **0x00ffedea**, units: **none**) `RF` from `HFM1` (MAF sensor). This appears to be left over from BMW's development/tuning and is not able to be used.
* **rf_p_kad_i** (location: **0x00ffeed8**, units: **none**) integral feedback loop component which is used to adjust `RF` based on the MAP pressure sensor readings and calculation of `m_720_map`.
* **rf_tabg_faktor** (location: **0x00ffeea6**, units: **none**) `RF` adjustment factor based on current `TABG` (exhaust gas temperature).
* **RF_TI_CONST** (location: **0x00ff81c8**, units: **none**) used in the calculation of `TL` (load signal).
* **rf_wdk_ed_st** (location: **0x00ff807e**, units: **status byte**) error status byte which tracks if there are any WDK errors which impact `RF` calculation.
* **ZUSTAND_MOTOR** (location: **0x00ffe8e2**, units: **status byte**) engine status (e.g. ignition, starting, idle, partial load, full load, etc.).
* **zyl_count** (location: **0x00ffe540**, **units: none**) the number of cylinders the engine has. This is hardcoded in the 0401 program code rather than stored as a parameter.

## Input Parameters
* **k_ml_start** (location: **0xe5ea**, units: **kg/hr**) constant `ML` value to be used when the motor is starting
* **k_rf_cfg** (location: **0xe5e4**, units: **config byte**) used to configure how `RF` is calculated. Valid values: 0 = RF from AlphaN with TABG correction, 0x1 = RF from manifold absolute pressure, 0x4 = RF from HFM1 (MAF sensor), 0x10 = RF from AlphaN with TABG correction and MAP sensor integral controller correction (note that 0401 uses 0x12 by default however there is no practical difference between setting 0x10 and 0x12).
* **k_rf_start** (location: **0xe5e8**, units: **none**) constant `RF` value to be used when the motor is starting.
* **K_HFM_ML_SEG_MIN** (location: **0xe5e6**, units: **kg/hr**) minimum `ml_720` value used in the calculation of DAM.

## Output Variables
* **DAM** (location: **0x00ff8080**, units: **none**) Delta Air Mass - think of this as a derivative, its the change in air mass compared to 720 crankshaft degrees ago.
* **ML** (location: **0x00ffedd4**, units: **kg/hr**) Air mass flow - how much air is flowing through the cylinders in a given amount of time.
* **ml_720[]** (location: **0x00ffeeb8**, units: **kg/hr**) Air mass flow for a single 720 crankshaft degree cycle.
* **RF** (location: **0x00ffeeca**, units: **none**) Relative Filling.
* **RF5** (location: **0x00ffedd8**, units: **none**) RF/5, used in older portions of the code to save ROM space.
* **rf_p_kad** (location: **0x00ffeeca**, units: **none**) RF calculated directly based on the MAP sensor.
* **TL** (location: **0x00ffedd2**, units: **ms**) TL - injection load base.

## Code Listing
    void rf_calc(void)
    {
      int rf_filter_korr_tabg;
      int rf_p_kad_i_temp;
      ushort ml_720_min;
      short d_ml_720;
  
      rf_p_kad = (ushort)(((uint)m_norm_fakt * (int)m_720_map) / 65535);
      if ((ZUSTAND_MOTOR & Start) == 0) {
        RF = rf_p_kad;
        if (rf_wdk_ed_st == 0) {
          if ((k_rf_cfg & 1) == 0) {
            if ((k_rf_cfg & 4) == 0) {
              rf_filter_korr_tabg = (uint)rf_filter_korr * (uint)rf_tabg_faktor;
              if (rf_filter_korr_tabg < 0) {
                rf_filter_korr_tabg = rf_filter_korr_tabg + 0x3ff;
              }
              RF = (ushort)(rf_filter_korr_tabg >> 10);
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
            rf_filter_korr_tabg = (uint)rf_filter_korr * (uint)rf_tabg_faktor;
            if (rf_filter_korr_tabg < 0) {
              rf_filter_korr_tabg = rf_filter_korr_tabg + 0x3ff;
            }
            RF = (ushort)(rf_filter_korr_tabg >> 10);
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
    rf_p_kad = (ushort)(((uint)m_norm_fakt * (int)m_720_map) / 65535);

The function starts by calculating `rf_p_kad` which is relative filling calculated based purely on current manifold absolute pressure from `p_kad` (MAP sensor pressure). `m_norm_fakt` (1/grams) is multiplied by `m_720_map` (grams) and divided by 65535 as a conversion factor to get relative filling(`RF`).

    if ((ZUSTAND_MOTOR & Start) == 0) {
        RF = rf_p_kad;

The current state of the motor is checked and if the motor is not currently starting then `RF` is set to `rf_p_kad`.

    if (rf_wdk_ed_st == 0) {
      if ((k_rf_cfg & 1) == 0) {
        if ((k_rf_cfg & 4) == 0) {
          rf_filter_korr_tabg = (uint)rf_filter_korr * (uint)rf_tabg_faktor;

A series of conditions are checked. Firstly `rf_wdk_ed_st` is tested to ensure that no WDK errors that would impact the accurate calculation of `RF` exist. Provided that is successful `k_rf_cfg` bits 0 and 2 are checked. If they are both 0, then `rf_filter_korr` (RF from AlphaN) is multiplied by `rf_tabg_faktor` (adjustment to `RF` based on `TABG` (exhaust gas temperature) and stored in the local variable `rf_filter_korr_tabg`.

    if (rf_filter_korr_tabg < 0) {
      rf_filter_korr_tabg = rf_filter_korr_tabg + 0x3ff;
    }
    RF = (ushort)(rf_filter_korr_tabg >> 10);

`rf_filter_korr_tabg` is checked to ensure it's not negative, if it is an offset is applied (which effectively disappears when `rf_filter_korr_tabg` is right shifted by 10 to obtain `RF`). 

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

`k_rf_cfg` is again checked and if bit 4 is set then `RF` is adjusted by `rf_p_kad_i` (integral controller component). `rf_p_kad_i` is checked to ensure it's not negative and an offset is applied if required (again which disappears when `rf_p_kad_i` is right shifted by 6). `RF` (tabg adjusted) is added to `rf_p_kad_i` to obtain a final `RF` value (which is adjusted based on MAP sensor). `RF` is checked to ensure it's not negative, and if it is it's set to zero (can't have negative `RF`).

    else {
      RF = rf_hfm1;
    }

If `k_rf_cfg` bit 2 was not set to 0 then instead `RF` is obtained from `rf_hfm1` which is RF calculated based on MAF sensor. The 0401 program retains this option (presumably from BMW's development and testing), however it is not useable in practice as the CSL has no MAF sensor and the HFM1 A/D converter is repurposes for the CSL intake flap potentiometer.

    else {
      if (rf_wdk_ed_st == 1) {
        rf_filter_korr_tabg = (uint)rf_filter_korr * (uint)rf_tabg_faktor;
        if (rf_filter_korr_tabg < 0) {
          rf_filter_korr_tabg = rf_filter_korr_tabg + 0x3ff;
        }
        RF = (ushort)(rf_filter_korr_tabg >> 10);
      }
    }

If a WDK error does exist which impacts `RF` calculation then `RF` is derived directly from `rf_filter_korr` (RF from AlphaN) adjusted by `rf_tabg_faktor`.

    ML = (word)(((uint)N * ((int)((uint)RF * (uint)m_norm) / 1000)) / 25000);

Next `ML` (air mass flow) is calculated using the `RF` value we've just calculated.

    else {
        RF = k_rf_start;
        ML = k_ml_start;
      }

If the motor is currently starting then `RF` and `ML` are set to default values as specified in `k_rf_start` and `k_ml_start` respectively.

    if (RF < 0x4fb) {
      RF5 = (undefined)(RF / 5);
    }
    else {
      RF5 = 0xff;
    }

`RF5` is calculated by dividing `RF` by 5. `RF5` is used by some of the original code-base and is used particularly for table lookups as it allows the entire `RF` range to be represented in a 1 byte value and was therefore used to save ROM space.

    TL = (undefined2)((int)((uint)RF_TI_CONST * (uint)RF) / 2000);

`TL` is calculated by multiplying our `RF` value by `RF_TI_CONST` to obtain base injection time in ms.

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

`ml_720[]` is calculated every segment on a per-cylinder basis. To facilitate this `ml_720_akt_zyl` is used as a counter of "current cylinder" which is incremented each time rf_calc() runs. When `ml_720_akt_zyl` reaches `zyl_count` (the total number of cylinders the motor has) it is reset to 0.

`d_ml_720` (the difference in `ML` now and `ML` from 720 crankshaft degrees ago is calculated.
`ml_720` for the current cylinder is updated to the latest `ML`.
`ml_720_min` is set to the minimum `ML` segment value as specified by `K_HFM_ML_SEG_MIN`. If actual `ML` is larger than this then `ml_720_min` is updated to `ML`.

    DAM = (word)((int)((uint)N * (int)d_ml_720) / (int)(uint)ml_720_min);
    return;

Which then provides for the calculation of `DAM` (Delta Air Mass) before the function returns.


# rf_p_kad_i_calc()
`void rf_p_kad_i_calc(void)` runs in the 10ms task and updates the integral component controller rf_p_kad_i which is an error correction between nominal RF (from AlphaN) and actual measured RF based on the CSL's MAP sensor.

## Input Variables
* **TMOT** (location: **0x000ffedda**, units: **degrees C**)
* **ZUSTAND_MOTOR** (location: **0x00ffe8e2**, units: **status byte**) engine status (e.g. ignition, starting, idle, partial load, full load, etc.).
* **KATH_ST** (location: **0x00ff8237**, units: **status byte**) Activation flags for catalyst heating of the function modules.
* **VAN_ED_ST** (location: **0x00ff81f2**, units: **status byte**) Vanos error status byte.
* **P_UMG_DIAG_ST** (location: **0x00ffed3a**, units: **status byte**) `P_UMG` diagnostic status byte.
* **rf_wdk_ed_st** (location: **0x00ff807e**, units: **status byte**) Identifies WDK errors that impact `RF` calculation, this value is zero if there are no issues.
* **RF_DYN_ST** (location: **0x00ff807f**, units: **status byte**) RF Dynamics status byte.
* **SSP_DIAG_ST** (location: **0x00ffe969**, units: **status byte**) Secondary air pump diagnostic status byte.
* **SYS_TIMERTICS_COUNTER** (location: **0x00ffe500**, units: **ms**) Current system timer - measured in ms.
* **n_start_exit_time** (location: **0x00ffe8f4**, units: **ms**) Time since Motor left `n_start_exit` (motor RPM reached a speed at which the motor is considered to have started and reached idle).
* **rf_p_kad_i_st** (location: **0x00ffeed6**, units: **status byte**) Status byte used by `rf_p_kad_i_calc()` to manage flow of the function.
* **p_kvd_filter** (location: **0x00ffee0c**, units: **mbar**) Manifold vacuum pressure measured in mbar.
* **N** (location: **0x00ffedce**, units: **rev/min**) the current engine speed.
* **rf_p_kad** (location: **0x00ffeeca**, units: **none**) `RF` calculated directly based on the MAP sensor.
* **RF** (location: **0x00ffeeca**, units: **none**) Relative Filling.
* **rf_p_kad_i** (location: **0x00ffeed8**, units: **none**) Integral component for `RF` correction based on MAP sensor. This is both an input (n-1) and output (n).

## Input Parameters
* **k_rf_p_kad_tmot_min** (location: **0xe5ec**, units: **degrees C**) Minimum `TMOT` (motor temperature) required for `rf_p_kad_i` to be updated.
* **k_rf_p_kad_n_start_exit_time_min** (location: **0xe5ed**, units: **ms**) Minimum amount of time that must have passed since `n_start_exit` in order for `rf_p_kad_i` to be updated.
* **kf_rf_p_kad_i_fakt_n_p_kvd** (location: **0xe638**, units: **none**) Table which returns `rf_p_kad_i_fakt` based on inputs of `N` and `p_kvd`. This is what drives updating of `p_kad_i_fakt` being active in partial load situations.
* **k_rf_p_kad_i_min** (location: **0xe5ee**, units: **none**) The minimum (maximum negative) value that the integral component controller can sum to.
* **k_rf_p_kad_i_max** (location: **0xe5f0**, units: **none**) The maximum value that the integral component controller can sum to.
* **k_rf_p_kad_wdk_ed_ibegr** (location: **0xe5f2**, units: **none**) In the event that there is a WDK error `rf_p_kad_i` is ramped to zero at the rate of `k_rf_p_kad_wdk_ed_ibegr` per 10ms.

## Output Variables
* **rf_p_kad_i** (location: **0x00ffeed8**, units: **none**) Integral component for `RF` correction based on MAP sensor. This is both an input (n-1) and output (n). 

## Code Listing

    void rf_p_kad_i_calc(void)
    {
      uint rf_p_kad_i_fakt_temp;
      ushort p_kvd_filter_temp;
      int rf_p_kad_i_10ms;
      int rf_p_kad_diff;
      int rf_p_kad_i_[n+1];
  
      if ((((((k_rf_p_kad_tmot_min < TMOT) && ((ZUSTAND_MOTOR & (LL|TL|VL)) != 0)) &&
           ((KATH_ST & 0xf) == 0)) && (((VAN_ED_ST & 0xf0) == 0 && ((VAN_ED_ST & 0xf) == 0)))) &&
           ((P_UMG_DIAG_ST == error_free && ((rf_wdk_ed_st == 0 && ((RF_DYN_ST & 2) == 0)))))) &&
           (((SSP_DIAG_ST & 2) == 0 && ((uint)k_rf_p_kad_n_start_exit_time_min <=
           (uint)(SYS_TIMERTICS_COUNTER - n_start_exit_time) >> 10)))) {
        rf_p_kad_i_st = rf_p_kad_i_st | 1;
      }
      else {
        rf_p_kad_i_st = 0;
      }
      if ((rf_p_kad_i_st & 1) != 0) {
        p_kvd_filter_temp = p_kvd_filter;
        if ((short)p_kvd_filter < 0) {
          p_kvd_filter_temp = 0;
        }
        rf_p_kad_i_fakt_temp = kfu_wint(&kf_rf_p_kad_i_fakt_n_p_kvd.sizeX,N,p_kvd_filter_temp);
        rf_p_kad_i_fakt = (short)rf_p_kad_i_fakt_temp;
        if (rf_p_kad_i_fakt == 0) {
          rf_p_kad_i_st = rf_p_kad_i_st | 2;
        }
        else {
          rf_p_kad_i_st = rf_p_kad_i_st & 0xfd;
        }
        if ((rf_p_kad_i_st & 2) == 0) {
          rf_p_kad_diff = ((uint)rf_p_kad - (uint)RF) * 64;
          rf_p_kad_i_10ms = (int)(rf_p_kad_diff * (rf_p_kad_i_fakt_temp & 0xffff)) >> 0x10;
          if (rf_p_kad_i_10ms == 0) {
            if (0 < rf_p_kad_diff) {
              rf_p_kad_i_10ms = 1;
            }
            if (rf_p_kad_diff < 0) {
              rf_p_kad_i_10ms = -1;
            }
          }
          rf_p_kad_i_[n+1] = rf_p_kad_i + rf_p_kad_i_10ms;
          if (rf_p_kad_i_[n+1] < k_rf_p_kad_i_min) {
            rf_p_kad_i_[n+1] = (int)k_rf_p_kad_i_min;
          }
          if (k_rf_p_kad_i_max < rf_p_kad_i_[n+1]) {
            rf_p_kad_i_[n+1] = (int)k_rf_p_kad_i_max;
          }
          rf_p_kad_i = (short)rf_p_kad_i_[n+1];
        }
      }
      if (rf_wdk_ed_st != 0) {
        if ((int)rf_p_kad_i < -(int)k_rf_p_kad_wdk_ed_ibegr) {
          rf_p_kad_i = k_rf_p_kad_wdk_ed_ibegr + rf_p_kad_i;
          return;
        }
        if (k_rf_p_kad_wdk_ed_ibegr < rf_p_kad_i) {
          rf_p_kad_i = rf_p_kad_i - k_rf_p_kad_wdk_ed_ibegr;
          return;
        }
        rf_p_kad_i = 0;
      }
      return;
    }

## Code Walkthrough

    if ((((((k_rf_p_kad_tmot_min < TMOT) && ((ZUSTAND_MOTOR & (LL|TL|VL)) != 0)) &&
         ((KATH_ST & 0xf) == 0)) && (((VAN_ED_ST & 0xf0) == 0 && ((VAN_ED_ST & 0xf) == 0)))) &&
         ((P_UMG_DIAG_ST == error_free && ((rf_wdk_ed_st == 0 && ((RF_DYN_ST & 2) == 0)))))) &&
         (((SSP_DIAG_ST & 2) == 0 && ((uint)k_rf_p_kad_n_start_exit_time_min <=
         (uint)(SYS_TIMERTICS_COUNTER - n_start_exit_time) >> 10)))) {

The function starts by validating all of the criteria which must be true in order for rf_p_kad_i to be updated. `TMOT` (motor temperature) must be above the minimum specified in `k_rf_p_kad_tmot_min`, the motor must be running, there must be no KATH (Cat heating) in play, there must be no Vanos errors, `P_UMG` (ambient pressure) must be error free, there must be no WDK errors that affect `RF` calculation, RF dynamics must not be in play, Secondary air pump must be error free, and at least `k_rf_p_kad_n_start_exit_time_min` must have passed since the motor achieved n_start_exit (RPM at which the motor is considered to have started).

    rf_p_kad_i_st = rf_p_kad_i_st | 1;
    else {
      rf_p_kad_i_st = 0;
    }

If the conditions are met then the code sets bit 0 of `rf_p_kad_i_st` to guide the subsequent function flow, otherwise bit 0 is cleared.

    if ((rf_p_kad_i_st & 1) != 0) {
      p_kvd_filter_temp = p_kvd_filter;

If `rf_p_kad_i_st` bit 0 is set then take a copy of `p_kvd_filter` (manifold vacuum pressure) and store it in the local variable `p_kvd_filter_temp`.

    if ((short)p_kvd_filter < 0) {
      p_kvd_filter_temp = 0;
    }

If `p_kvd_filter` is less than zero then set the local variable to zero - we aren't interested in situations where we have negative manifold vacuum.

    rf_p_kad_i_fakt_temp = kfu_wint(&kf_rf_p_kad_i_fakt_n_p_kvd.sizeX,N,p_kvd_filter_temp);
    rf_p_kad_i_fakt = (short)rf_p_kad_i_fakt_temp;

Next the function looks up `rf_p_kad_i_fakt` from the table `kf_rf_p_kad_i_fakt_n_p_kvd` which takes as inputs `N` (rpm) and `p_kvd_filter_temp` (manifold vacuum). It returns the integral gain to be used based on the inputs. In the standard 0401 partial the table looks like this:

<img width="323" alt="kf_rf_p_kad_i_fakt_n_p_kvd" src="https://github.com/user-attachments/assets/248a1cdb-b93e-4803-b03c-5013aa100263" />

Where the x axis (columns) are N and the y axis (rows) are `p_kvd_filter` (manifold vacuum pressure).

    if (rf_p_kad_i_fakt == 0) {
      rf_p_kad_i_st = rf_p_kad_i_st | 2;
    }
    else {
      rf_p_kad_i_st = rf_p_kad_i_st & 0xfd;
    }

If `rf_p_kad_i_fakt` is 0 then it means that we are outside the engine speed/vacuum range at which the integral controller is active. Bit 1 of `rf_p_kad_i_st` is set to guide function flow. Otherwise bit 1 is cleared.

    if ((rf_p_kad_i_st & 2) == 0) {
      rf_p_kad_diff = ((uint)rf_p_kad - (uint)RF) * 64;

If `rf_p_kad_i_st` bit 1 is not set then it means that the integral controller is active. `rf_p_kad_diff` is calculated which evaluates the difference between `rf_p_kad` (actual `RF` based purely on MAP sensor) and `RF` (the final rf from `rf_calc()`). The result is multiplied by 64 as a scaling factor.

    rf_p_kad_i_10ms = (int)(rf_p_kad_diff * (rf_p_kad_i_fakt_temp & 0xffff)) >> 0x10;

`rf_p_kad_i_10ms` is the contribution to `rf_p_kad_i` from the last 10ms since the function last run. It is calculated by multiplying the difference `rf_p_kad_diff` with the integral gain `rf_p_kad_i_fakt_temp`. The result is right shifted 16 bits as a scaling factor.

    if (rf_p_kad_i_10ms == 0) {
      if (0 < rf_p_kad_diff) {
        rf_p_kad_i_10ms = 1;
      }
      if (rf_p_kad_diff < 0) {
        rf_p_kad_i_10ms = -1;
      }
    }

`rf_p_kad_i_10ms` is evaluated to see if it is zero. If it is then it means the value was small (remember it's been right shifted by 16 bits so we've lost some detail). To combat this and to avoid `rf_p_kad_i` getting stuck the code checks `rf_p_kad_diff` and then increments or decrements `rf_p_kad_i_10ms` by 1 based on whether `rf_p_kad_diff` is greater than or less than zero. This ensures that the integral controller can continue to adjust for even small variances.

    rf_p_kad_i_[n+1] = rf_p_kad_i + rf_p_kad_i_10ms;

This is the actual calculation of the integral component. An integral component remember is the sum of the error. Here we calculate the new value for `rf_p_kad_i` by adding `rf_p_kad_i_10ms` to it and storing the result in the local variable `rf_p_kad_i_[n+1]`.

    if (rf_p_kad_i_[n+1] < k_rf_p_kad_i_min) {
      rf_p_kad_i_[n+1] = (int)k_rf_p_kad_i_min;
    }
    if (k_rf_p_kad_i_max < rf_p_kad_i_[n+1]) {
      rf_p_kad_i_[n+1] = (int)k_rf_p_kad_i_max;
    }  

Next the new integral component value is evaluated to ensure it is within the bounds set by `k_rf_p_kad_i_min` and `k_rf_p_kad_i_max`. This is done to avoid integral wind-up. by default `k_rf_p_kad_i_min` and `k_rf_p_kad_i_max` are set to limit the integral component to +/- 2.5% of maximum RF.

    rf_p_kad_i = (short)rf_p_kad_i_[n+1];

The new integral controller value is then written to `rf_p_kad_i`.

    if (rf_wdk_ed_st != 0) {
      if ((int)rf_p_kad_i < -(int)k_rf_p_kad_wdk_ed_ibegr) {
        rf_p_kad_i = k_rf_p_kad_wdk_ed_ibegr + rf_p_kad_i;
        return;
      }
      if (k_rf_p_kad_wdk_ed_ibegr < rf_p_kad_i) {
        rf_p_kad_i = rf_p_kad_i - k_rf_p_kad_wdk_ed_ibegr;
        return;
      }
      rf_p_kad_i = 0;
    }
    return;

If there is a WDK error which affects RF calculation then the use of the integral component is suspended. To avoid a sudden change in `RF` the integral controller is ramped to zero at the rate specified by `k_rf_p_kad_wdk_ed_ibegr`. `rf_p_kad_i` is evaluated to see whether it is positive or negative and accordingly `k_rf_p_kad_wdk_ed_ibegr` is subtracted from or added to the current `rf_p_kad_i` to progressively ramp it to zero each time the function runs.

Lastly the function returns.