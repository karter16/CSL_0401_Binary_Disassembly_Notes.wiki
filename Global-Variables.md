The following global variables have been identified:

# Master Binary  
| Variable     | Address    | Units     | Notes                                                                |
| ------------ | ---------- | --------- | -------------------------------------------------------------------- |
|              | 0x00003ffc |           | memory location in boot loader appears to identify Master vs Slave   |
| p_umg        | 0x00ff8082 | mbar      | ambient pressure in mbar                                             |
| lfr_nsoll    | 0x00ff81c2 |           |                                                                      |
|              | 0x00ff821c |           | tz_calculated_with_tkorr_adjustment                                  |
|              | 0x00ff821e |           | tz_min_calculated                                                    |
| tkatm_2      | 0x00ff8260 |           | tkatm - always seems to be used as tkatm_1 - tkatm_2 for some reason |
| tkatm_1      | 0x00ff8262 |           | tkatm - always seems to be used as tkatm_1 - tkatm_2 for some reason |
|              | 0x00ffd88a | Nm        | KF_MD_MIN_BRENN_Calculated                                           |
| md_min_start | 0x00ffd88e | Nm        | KF_MD_MIN_START_Calculated                                           |
|              | 0x00ffd894 | rpm       | KL_MD_MIN_DN_HYP_Calculated                                          |
|              | 0x00ffd8a0 | factor    |                                                                      |
|              | 0x00ffd8b0 | Nm        |                                                                      |
|              | 0x00ffd8e4 | Nm        | KF_MD_MAX_MD_IND_OPT_Calculated                                      |
|              | 0x00ffd8e8 | factor    |                                                                      |
|              | 0x00ffe61e |           | tz_tkorr_calculated                                                  |
|              | 0x00ffe62c |           | tz_phase_calculated                                                  |
|              | 0x00ffe652 | degrees   | KL_DYN_TZ_KR_Calculated                                              |
|              | 0x00ffe658 | ms/Segm   | KL_DYN_TRIGGER_DBGR_calculated                                       |
|              | 0x00ffe65a | ms/Segm   | KL_DYN_TRIGGER_KR_calculated                                         |
|              | 0x00ffe6fc |           | EGAS_MAX_WDK_Calculated                                              |
|              | 0x00ffe8e4 |           | KL_BZ_N_START_EXIT_Calculated                                        |
|              | 0x00ffe8e6 |           | KL_BZ_N_START_ENTRY_Calculated                                       |
|              | 0x00ffe8e8 |           | KL_BZ_WDK_LL_Calculated                                              |
|              | 0x00ffe8ea | %         | KF_BZ_WDK_VL_Calculated                                              |
|              | 0x00ffe976 |           | CSL_Unknown_Curve_2_Calculated                                       |
|              | 0x00ffe97a |           | Also_Relative_Fill?                                                  |
|              | 0x00ffea64 | mm        | KL__TOG_NIVEAU_calculated                                            |
|              | 0x00ffea84 | degrees C | KF_TOG_TEMP_Calculated                                               |
| tog_h        | 0x00ffea6e | msec      |                                                                      |
|              | 0x00ffecf8 | %         |                                                                      |
|              | 0x00ffed7c | degrees C |                                                                      |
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
|              | 0x00ffee06 |           | CSL_MAP_Current_Value_UnScaled                                       |
|              | 0x00ffee08 |           | CSL_MAP_Value_Calculated (scaled and offset)                         |
|              | 0x00ffee0a |           | CSL_MAP_Value_Calculated (within bounds)                             |
| ml_ll        | 0x00ffef1a | kg/hr     |                                                                      |
| ad_ta        | 0x00fff2be | ?         |                                                                      |