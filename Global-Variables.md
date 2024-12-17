The following global variables have been identified:

# Master Binary  
| Variable     | Address    | Units     | Notes                                                                |
| ------------ | ---------- | --------- | -------------------------------------------------------------------- |
|              | 0x00003ffc |           | memory location in boot loader appears to identify Master vs Slave   |
| p_umg        | 0x00ff8082 | mbar      | ambient pressure in mbar                                             |
|              | 0x00ff8090 | km/h      | v_drive?                                                             |
|              | 0x00ff8096 | km/h      |                                                                      |
| lfr_nsoll    | 0x00ff81c2 |           |                                                                      |
|              | 0x00ff81c4 | rpm       | this is set to decimal 8000 and never written to again. Is this related to rev limit in some way?|
|              | 0x00ff81ec |           | this appears as though it may be some sort of factor related to kat heating. It seems to be used as a multiplier where Kath adjustments are applied.|
|              | 0x00ff821c |           | tz_calculated_with_tkorr_adjustment                                  |
|              | 0x00ff821e |           | tz_min_calculated                                                    |
|              | 0x00ff8250 |           | gear                                                                 |
| tkatm_2      | 0x00ff8260 |           | tkatm - always seems to be used as tkatm_1 - tkatm_2 for some reason |
| tkatm_1      | 0x00ff8262 |           | tkatm - always seems to be used as tkatm_1 - tkatm_2 for some reason |
|              | 0x00ffd886 | Nm        |                                                                      |
|              | 0x00ffd88a | Nm        | KF_MD_MIN_BRENN_Calculated                                           |
| md_min_start | 0x00ffd88e | Nm        | KF_MD_MIN_START_Calculated                                           |
|              | 0x00ffd894 | rpm       | KL_MD_MIN_DN_HYP_Calculated                                          |
|              | 0x00ffd8a0 | factor    |                                                                      |
| d_mdr        | 0x00ffd8ae | %/s       |                                                                      |
|              | 0x00ffd8b0 | Nm        | md_fw?                                                               |
|              | 0x00ffd8e4 | Nm        | KF_MD_MAX_MD_IND_OPT_Calculated                                      |
|              | 0x00ffd8e8 | factor    |                                                                      |
|              | 0x00ffd932 | Nm        |                                                                      |
|              | 0x00ffda06 | mA        |                                                                      |
|              | 0x00ffda0a | mA        |                                                                      |
|              | 0x00ffe61e |           | tz_tkorr_calculated                                                  |
|              | 0x00ffe62c |           | tz_phase_calculated                                                  |
|              | 0x00ffe652 | degrees   | KL_DYN_TZ_KR_Calculated                                              |
|              | 0x00ffe658 | ms/Segm   | KL_DYN_TRIGGER_DBGR_calculated                                       |
|              | 0x00ffe65a | ms/Segm   | KL_DYN_TRIGGER_KR_calculated                                         |
| edk_p        | 0x00ffe672 | %tv       |                                                                      |
| edk_vorst    | 0x00ffe67a | %tv       |                                                                      |
| pwg          | 0x00ffe6ce |           |                                                                      |
|              | 0x00ffe6d0 |           | also pwg?                                                            |
| edk_s        | 0x00ffe6fa | %         | edk_soll?                                                            |
|              | 0x00ffe6fc |           | EGAS_MAX_WDK_Calculated                                              |
|              | 0x00ffe8e2 |           | Appears to be some sort of operating mode bit flag                   |
|              | 0x00ffe8e4 |           | KL_BZ_N_START_EXIT_Calculated                                        |
|              | 0x00ffe8e6 |           | KL_BZ_N_START_ENTRY_Calculated                                       |
|              | 0x00ffe8e8 |           | KL_BZ_WDK_LL_Calculated                                              |
|              | 0x00ffe8ea | %         | KF_BZ_WDK_VL_Calculated                                              |
|              | 0x00ffe976 |           | CSL_Unknown_Curve_2_Calculated                                       |
|              | 0x00ffe97a |           | Also_Relative_Fill?                                                  |
|              | 0x00ffea64 | mm        | KL__TOG_NIVEAU_calculated                                            |
|              | 0x00ffea68 | msec      |                                                                      |
| tog_h        | 0x00ffea6e | msec      |                                                                      |
|              | 0x00ffea7e | mm        |                                                                      |
|              | 0x00ffea84 | degrees C | KF_TOG_TEMP_Calculated                                               |
|              | 0x00ffea98 |           | copy of TMOT?                                                        |
|              | 0x00ffea9a |           | copy of TMOT?                                                        |
|              | 0x00ffeab8 |           | copy of K_TOG_PCOUNT?                                                |
|              | 0x00ffeaba |           | copy of TOEL?                                                        |
|              | 0x00ffec47 | s         |                                                                      |
|              | 0x00ffecf8 | %         |                                                                      |
|              | 0x00ffed36 | L         | fuel tank level                                                      |
|              | 0x00ffed5a | degrees C | also TMOT?                                                           |
|              | 0x00ffed7c | degrees C |                                                                      |
|              | 0x00ffedc8 | s         |                                                                      |
| n            | 0x00ffedce | rpm       |                                                                      |
| n40          | 0x00ffedd0 | rpm       | n divided by 40                                                      |
| ml           | 0x00ffedd4 | kg/hr     |                                                                      |
| rf           | 0x00ffedd6 | -         | relative fill                                                        |
| rf5          | 0x00ffedd8 | -         | relative fill divided by 5                                           |
| tan          | 0x00ffedd9 | degrees C | Intake Air Temperature                                               |
| tmot         | 0x00ffedda | degrees C | Coolant Temperature                                                  |
| toel         | 0x00ffeddf | degrees C | Oil Temperature                                                      |
|              | 0x00ffede0 |           | The lsb is "Sport Mode" but not sure what the byte is as a whole     |
| ub           | 0x00ffede2 | volts     | Battery voltage                                                      |
|              | 0x00ffede4 | L         |                                                                      |
|              | 0x00ffee06 |           | CSL_MAP_Current_Value_UnScaled                                       |
|              | 0x00ffee08 |           | CSL_MAP_Value_Calculated (scaled and offset)                         |
|              | 0x00ffee0a |           | CSL_MAP_Value_Calculated (within bounds)                             |
| ml_ll        | 0x00ffef1a | kg/hr     |                                                                      |
| ad_ta        | 0x00fff2be | ?         |                                                                      |