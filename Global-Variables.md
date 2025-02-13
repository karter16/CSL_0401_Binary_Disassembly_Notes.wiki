The following global variables have been identified. Note that these global variable names have been identified from multiple sources and it is possible that some are not correct/have been renamed along the way.

Global Variable names which have been deduced are in Pascal Case with underscores to identify them.

# Master Binary  
| Name                                                      | Location | Units | Notes                                                                                                                                                |   |
|-----------------------------------------------------------|----------|-------|------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| N_SEGMENT                                                 | 00ff8056 |       |                                                                                                                                                      |   |
| N_DYN_ST                                                  | 00ff8058 |       |                                                                                                                                                      |   |
| D_N_SEGMENT                                               | 00ff805a |       |                                                                                                                                                      |   |
| D_N                                                       | 00ff805c |       |                                                                                                                                                      |   |
| D_N40                                                     | 00ff805e |       |                                                                                                                                                      |   |
| SK_HW_PWG1M_AD                                            | 00ff8060 |       |                                                                                                                                                      |   |
| PWG_MODE_DPR                                              | 00ff8062 |       |                                                                                                                                                      |   |
| PWG_SOLL_DPR                                              | 00ff8064 |       |                                                                                                                                                      |   |
| WDK1_DPR                                                  | 00ff8068 |       |                                                                                                                                                      |   |
| WDK2_DPR                                                  | 00ff806a |       |                                                                                                                                                      |   |
| WDK1_ABS_DPR                                              | 00ff806c |       |                                                                                                                                                      |   |
| WDK2_ABS_DPR                                              | 00ff806e |       |                                                                                                                                                      |   |
| WDK_ZUSTAND_DPR                                           | 00ff8070 |       |                                                                                                                                                      |   |
| WDK_MODE_DPR                                              | 00ff8071 |       |                                                                                                                                                      |   |
| WDK_SEGM                                                  | 00ff8072 |       |                                                                                                                                                      |   |
| WDK                                                       | 00ff8074 |       |                                                                                                                                                      |   |
| UEXT1M_DPR                                                | 00ff8076 |       |                                                                                                                                                      |   |
| RF_DYN_ST                                                 | 00ff807f |       |                                                                                                                                                      |   |
| P_UMG                                                     | 00ff8082 | mbar  | ambient pressure in mbar                                                                                                                             |   |
| TAN_ED                                                    | 00ff8083 |       |                                                                                                                                                      |   |
| TMOT_ST1                                                  | 00ff8084 |       |                                                                                                                                                      |   |
| TMOT_START                                                | 00ff8085 |       |                                                                                                                                                      |   |
| TMOT_ED                                                   | 00ff8086 |       |                                                                                                                                                      |   |
| TABG                                                      | 00ff8088 |       |                                                                                                                                                      |   |
| TKA_ED                                                    | 00ff808c |       |                                                                                                                                                      |   |
| TOEL_MAX                                                  | 00ff808d |       |                                                                                                                                                      |   |
| T_UMG                                                     | 00ff808e |       |                                                                                                                                                      |   |
| T_UMG_ST                                                  | 00ff808f |       |                                                                                                                                                      |   |
| V                                                         | 00ff8090 | km/h  |                                                                                                                                                      |   |
| V_ST                                                      | 00ff8092 |       |                                                                                                                                                      |   |
| V_VORDERACHSE                                             | 00ff8094 |       |                                                                                                                                                      |   |
| V_ANTRIEB                                                 | 00ff8096 | km/h  |                                                                                                                                                      |   |
| D_V                                                       | 00ff8098 |       |                                                                                                                                                      |   |
| V_RAD_HR                                                  | 00ff809a |       |                                                                                                                                                      |   |
| V_RAD_HL                                                  | 00ff809c |       |                                                                                                                                                      |   |
| V_RAD_VR                                                  | 00ff809e |       |                                                                                                                                                      |   |
| V_RAD_VL                                                  | 00ff80a0 |       |                                                                                                                                                      |   |
| V_RAD_ST                                                  | 00ff80a2 |       |                                                                                                                                                      |   |
| UB_ED                                                     | 00ff80a3 |       |                                                                                                                                                      |   |
| UB_HR_ST                                                  | 00ff80a4 |       |                                                                                                                                                      |   |
| UB_UEXT_HR_ST                                             | 00ff80a5 |       |                                                                                                                                                      |   |
| BELU_ST                                                   | 00ff80a6 |       |                                                                                                                                                      |   |
| SLP_ST                                                    | 00ff80a7 |       |                                                                                                                                                      |   |
| SLS_ST1                                                   | 00ff80a8 |       |                                                                                                                                                      |   |
| SLS_ST2                                                   | 00ff80a9 |       |                                                                                                                                                      |   |
| SLS_TI_F_DIAG                                             | 00ff80aa |       |                                                                                                                                                      |   |
| SLS_K_ED                                                  | 00ff80ac |       |                                                                                                                                                      |   |
| SLV_ST                                                    | 00ff80ad |       |                                                                                                                                                      |   |
| SLV_ED                                                    | 00ff80ae |       |                                                                                                                                                      |   |
| ELU_ED                                                    | 00ff80af |       |                                                                                                                                                      |   |
| SSP_ST                                                    | 00ff80b0 |       |                                                                                                                                                      |   |
| START_STATUS                                              | 00ff80b1 |       |                                                                                                                                                      |   |
| START_COUNTER                                             | 00ff80b2 |       |                                                                                                                                                      |   |
| KKOS_ST_VERBAUT                                           | 00ff80b3 |       |                                                                                                                                                      |   |
| KKOS_ST_TREIBER                                           | 00ff80b4 |       |                                                                                                                                                      |   |
| KKOS_ST                                                   | 00ff80b5 |       |                                                                                                                                                      |   |
| SCHALT_START_BEGIN                                        | 00ff80b6 |       |                                                                                                                                                      |   |
| SCHALTER_CAN                                              | 00ff80b7 |       |                                                                                                                                                      |   |
| S_GANG_ED                                                 | 00ff80b8 |       |                                                                                                                                                      |   |
| S_BLS_ED_DPR                                              | 00ff80b9 |       |                                                                                                                                                      |   |
| S_BLS_TIME_LA_ST                                          | 00ff80ba |       |                                                                                                                                                      |   |
| S_KRAFTSCHLUSS                                            | 00ff80bb |       |                                                                                                                                                      |   |
| MIL_ST                                                    | 00ff80bc |       |                                                                                                                                                      |   |
| USV1                                                      | 00ff80be |       |                                                                                                                                                      |   |
| USV2                                                      | 00ff80c0 |       |                                                                                                                                                      |   |
| USN1                                                      | 00ff80c2 |       |                                                                                                                                                      |   |
| USN2                                                      | 00ff80c4 |       |                                                                                                                                                      |   |
| LA_ST_EIN1                                                | 00ff80c6 |       |                                                                                                                                                      |   |
| LA_ST_EIN2                                                | 00ff80c7 |       |                                                                                                                                                      |   |
| LA_TMOT_SCHWELLE                                          | 00ff80c8 |       |                                                                                                                                                      |   |
| LA_F_REGLER1                                              | 00ff80ca |       |                                                                                                                                                      |   |
| LA_F_REGLER2                                              | 00ff80cc |       |                                                                                                                                                      |   |
| LAA_F1                                                    | 00ff80ce |       |                                                                                                                                                      |   |
| LAA_F2                                                    | 00ff80d0 |       |                                                                                                                                                      |   |
| LA_P_SPR_COUNT1                                           | 00ff80d6 |       |                                                                                                                                                      |   |
| LA_P_SPR_COUNT2                                           | 00ff80d7 |       |                                                                                                                                                      |   |
| LASV1_ED                                                  | 00ff80d8 |       |                                                                                                                                                      |   |
| LASV2_ED                                                  | 00ff80d9 |       |                                                                                                                                                      |   |
| LSHV1_ED                                                  | 00ff80da |       |                                                                                                                                                      |   |
| LSHV2_ED                                                  | 00ff80db |       |                                                                                                                                                      |   |
| BA_F_TI                                                   | 00ff80dc |       |                                                                                                                                                      |   |
| TE_ED                                                     | 00ff80e4 |       |                                                                                                                                                      |   |
| OEK_L1_ED                                                 | 00ff80e5 |       |                                                                                                                                                      |   |
| OEK_R1_ED                                                 | 00ff80e6 |       |                                                                                                                                                      |   |
| OEK_L2_ED                                                 | 00ff80e7 |       |                                                                                                                                                      |   |
| OEK_R2_ED                                                 | 00ff80e8 |       |                                                                                                                                                      |   |
| TI_F_KATS2                                                | 00ff80fa |       |                                                                                                                                                      |   |
| TI_ST_HELP                                                | 00ff80fc |       |                                                                                                                                                      |   |
| TI_F_WL_SLS                                               | 00ff80fe |       |                                                                                                                                                      |   |
| CRB_LA_STATUS1                                            | 00ff812e |       |                                                                                                                                                      |   |
| CRB_LA_STATUS2                                            | 00ff812f |       |                                                                                                                                                      |   |
| CRB_TEFC_CID                                              | 00ff8130 |       |                                                                                                                                                      |   |
| CRB_TEFC_MESS                                             | 00ff8132 |       |                                                                                                                                                      |   |
| CRB_TEFC_GRENZE                                           | 00ff8134 |       |                                                                                                                                                      |   |
| CRB_LDP_CID                                               | 00ff8136 |       |                                                                                                                                                      |   |
| CRB_LDP_MESS                                              | 00ff8138 |       |                                                                                                                                                      |   |
| CRB_LDP_GRENZE                                            | 00ff813a |       |                                                                                                                                                      |   |
| MIL_ST_S                                                  | 00ff8147 |       |                                                                                                                                                      |   |
| SK_MM_CONTR                                               | 00ff815a |       |                                                                                                                                                      |   |
| SK_TI_CONTR                                               | 00ff815b |       |                                                                                                                                                      |   |
| SK_NMAX_CONTR                                             | 00ff815c |       |                                                                                                                                                      |   |
| SK_EDK_CONTR                                              | 00ff815d |       |                                                                                                                                                      |   |
| SK_VMAX_CONTR                                             | 00ff8160 |       |                                                                                                                                                      |   |
| LDPH_VERBAUT                                              | 00ff8161 |       |                                                                                                                                                      |   |
| MD_SK_ST                                                  | 00ff8162 |       |                                                                                                                                                      |   |
| MD_NBEGR_ST                                               | 00ff8163 |       |                                                                                                                                                      |   |
| MD_NMAX_ST                                                | 00ff8164 |       |                                                                                                                                                      |   |
| MD_TZ_RED                                                 | 00ff8170 |       |                                                                                                                                                      |   |
| MD_MOTOR                                                  | 00ff817e |       |                                                                                                                                                      |   |
| MD_DYN_ST                                                 | 00ff8180 |       |                                                                                                                                                      |   |
| MD_ETA_ZW_MIN                                             | 00ff8182 |       |                                                                                                                                                      |   |
| MD_ETA_ZW_STAT                                            | 00ff8184 |       |                                                                                                                                                      |   |
| MD_ETA_KR                                                 | 00ff8186 |       |                                                                                                                                                      |   |
| MD_ETA_ZW_VE                                              | 00ff8188 |       |                                                                                                                                                      |   |
| MD_ETA_ZW_NE                                              | 00ff818a |       |                                                                                                                                                      |   |
| MD_ETA_KATH                                               | 00ff818c |       |                                                                                                                                                      |   |
| MD_IND_VE                                                 | 00ff818e |       |                                                                                                                                                      |   |
| MD_LA_IST                                                 | 00ff8191 |       |                                                                                                                                                      |   |
| FGR_B_AKTIV_DPR                                           | 00ff8192 |       |                                                                                                                                                      |   |
| FGR_DPR_ST                                                | 00ff8193 |       |                                                                                                                                                      |   |
| ASC_ALIVE                                                 | 00ff8194 |       |                                                                                                                                                      |   |
| ASC_BLS                                                   | 00ff8195 |       |                                                                                                                                                      |   |
| ASC_SCHALTER                                              | 00ff8196 |       |                                                                                                                                                      |   |
| ASC_AX                                                    | 00ff8197 |       |                                                                                                                                                      |   |
| ASC_AY                                                    | 00ff8198 |       |                                                                                                                                                      |   |
| ASC_A_ST                                                  | 00ff8199 |       |                                                                                                                                                      |   |
| ASC_AX_DPR                                                | 00ff819a |       |                                                                                                                                                      |   |
| ASC_AY_DPR                                                | 00ff819c |       |                                                                                                                                                      |   |
| MD_ST                                                     | 00ff819e |       |                                                                                                                                                      |   |
| MD_ST_TZ                                                  | 00ff819f |       |                                                                                                                                                      |   |
| MD_ST_EINGRIFF                                            | 00ff81a0 |       |                                                                                                                                                      |   |
| MD_NORM_CAN                                               | 00ff81a4 |       |                                                                                                                                                      |   |
| MD_IND_NE_IST                                             | 00ff81a5 |       |                                                                                                                                                      |   |
| MD_IND_NE                                                 | 00ff81a6 |       |                                                                                                                                                      |   |
| MD_IND_LM_IST                                             | 00ff81a8 |       |                                                                                                                                                      |   |
| MD_REIB                                                   | 00ff81a9 |       |                                                                                                                                                      |   |
| ML_SOLL_DPR                                               | 00ff81aa |       |                                                                                                                                                      |   |
| CAN_TEL_EMPF                                              | 00ff81ac |       |                                                                                                                                                      |   |
| CAN_N_ELU                                                 | 00ff81ae |       |                                                                                                                                                      |   |
| CAN_EKP_CRASH                                             | 00ff81b0 |       |                                                                                                                                                      |   |
| CAN_KM_STAND                                              | 00ff81b2 |       |                                                                                                                                                      |   |
| CAN_S_FST                                                 | 00ff81b4 |       |                                                                                                                                                      |   |
| CAN_KEY_INFO_ST                                           | 00ff81b5 |       |                                                                                                                                                      |   |
| FST_ST                                                    | 00ff81b6 |       |                                                                                                                                                      |   |
| LWS_LRW                                                   | 00ff81b8 |       |                                                                                                                                                      |   |
| LWS_LRWPKT                                                | 00ff81ba |       |                                                                                                                                                      |   |
| CAN_ED_ASC                                                | 00ff81bc |       |                                                                                                                                                      |   |
| CAN_ED_INSTR                                              | 00ff81bd |       |                                                                                                                                                      |   |
| CAN_ED_LWS                                                | 00ff81be |       |                                                                                                                                                      |   |
| CAN_ED_ZSG                                                | 00ff81bf |       |                                                                                                                                                      |   |
| CAN_ED_SMG                                                | 00ff81c0 |       |                                                                                                                                                      |   |
| LLR_N_SOLL                                                | 00ff81c2 |       |                                                                                                                                                      |   |
| N_BEGRENZER                                               | 00ff81c4 | rpm   |                                                                                                                                                      |   |
| LLS_TV_AQ                                                 | 00ff81c6 |       |                                                                                                                                                      |   |
| RF_TI_CONST                                               | 00ff81c8 |       |                                                                                                                                                      |   |
| RF_PT_KORR                                                | 00ff81ca |       |                                                                                                                                                      |   |
| RF_DELTA                                                  | 00ff81cc |       |                                                                                                                                                      |   |
| TI_AUSBLEND_IST                                           | 00ff81ce |       |                                                                                                                                                      |   |
| TI_ED_EV_SUMME                                            | 00ff81d2 |       |                                                                                                                                                      |   |
| TI_EINFAHR_ST                                             | 00ff81d3 |       |                                                                                                                                                      |   |
| KVA_CAN                                                   | 00ff81d6 |       |                                                                                                                                                      |   |
| LAA_SCHW_ST1                                              | 00ff81d8 |       |                                                                                                                                                      |   |
| LAA_SCHW_ST2                                              | 00ff81d9 |       |                                                                                                                                                      |   |
| AVAN2_IST                                                 | 00ff81de |       |                                                                                                                                                      |   |
| Unknown_0401_Specific_CSL_AlphaH_Kath_Factor?_DAT00ff81ec | 00ff81ec |       | this appears as though it may be some sort of factor related to kat heating. It seems to be used as a multiplier where Kath adjustments are applied. |   |
| AVAN1_ST                                                  | 00ff81f1 |       |                                                                                                                                                      |   |
| VAN_ED_ST                                                 | 00ff81f2 |       |                                                                                                                                                      |   |
| N_EVAN1                                                   | 00ff81f4 |       |                                                                                                                                                      |   |
| DSV_TR_ED                                                 | 00ff81f6 |       |                                                                                                                                                      |   |
| LDP_FLAGS                                                 | 00ff81f7 |       |                                                                                                                                                      |   |
| LDPH_ST                                                   | 00ff81f8 |       |                                                                                                                                                      |   |
| TEFC_LL_ST                                                | 00ff81f9 |       |                                                                                                                                                      |   |
| AUSS_ANZ_ZYL_OFF                                          | 00ff81fa |       |                                                                                                                                                      |   |
| TZ[1OF8]                                                  | 00ff81fc |       |                                                                                                                                                      |   |
| TZ_ETA_BASIS                                              | 00ff821c |       |                                                                                                                                                      |   |
| TZ_MIN                                                    | 00ff821e |       |                                                                                                                                                      |   |
| TZ_MD[8OF8]                                               | 00ff822e |       |                                                                                                                                                      |   |
| TZ_KATH_ETA_OFFSET                                        | 00ff8232 |       |                                                                                                                                                      |   |
| TZ_ED_STATUS                                              | 00ff8235 |       |                                                                                                                                                      |   |
| TZ_SA_FLAG                                                | 00ff8236 |       |                                                                                                                                                      |   |
| KATH_ST                                                   | 00ff8237 |       |                                                                                                                                                      |   |
| KATH_ZUSTAND                                              | 00ff8238 |       |                                                                                                                                                      |   |
| KATS_LA                                                   | 00ff8239 |       |                                                                                                                                                      |   |
| KATS_MD                                                   | 00ff823a |       |                                                                                                                                                      |   |
| LLS_ST                                                    | 00ff823b |       |                                                                                                                                                      |   |
| LFR_ST                                                    | 00ff823c |       |                                                                                                                                                      |   |
| MD_LLRP                                                   | 00ff823e |       |                                                                                                                                                      |   |
| MD_LLR_TZ                                                 | 00ff8240 |       |                                                                                                                                                      |   |
| MD_AR                                                     | 00ff8242 |       |                                                                                                                                                      |   |
| SWE_STATUS                                                | 00ff8244 |       |                                                                                                                                                      |   |
| SA_WE_ST                                                  | 00ff8247 |       |                                                                                                                                                      |   |
| EDK_TR_DIAG_STAT                                          | 00ff8249 |       |                                                                                                                                                      |   |
| CFG_ROLLENBETRIEB                                         | 00ff824c |       |                                                                                                                                                      |   |
| TOG_CAN_ST                                                | 00ff824d |       |                                                                                                                                                      |   |
| TOG_ED                                                    | 00ff824e |       |                                                                                                                                                      |   |
| NOISE_ST                                                  | 00ff824f |       |                                                                                                                                                      |   |
| GANG                                                      | 00ff8250 |       |                                                                                                                                                      |   |
| KR_DTZ_SUM                                                | 00ff8252 |       |                                                                                                                                                      |   |
| KR_DTZ_SUM1                                               | 00ff8254 |       |                                                                                                                                                      |   |
| KR_DTZ_SUM2                                               | 00ff8256 |       |                                                                                                                                                      |   |
| KA_DTZ_SUM                                                | 00ff8258 |       |                                                                                                                                                      |   |
| KA_DTZ_SUM1                                               | 00ff825a |       |                                                                                                                                                      |   |
| KA_DTZ_SUM2                                               | 00ff825c |       |                                                                                                                                                      |   |
| DYN_ST                                                    | 00ff825e |       |                                                                                                                                                      |   |
| SA_DYN_HANDSHAKE                                          | 00ff825f |       |                                                                                                                                                      |   |
| T_MOTOR_AUS                                               | 00ff8260 |       |                                                                                                                                                      |   |
| T_RELATIV                                                 | 00ff8262 |       |                                                                                                                                                      |   |
| T_RELATIV_ST                                              | 00ff8264 |       |                                                                                                                                                      |   |
| T_MOTOR_STEHT                                             | 00ff8266 |       |                                                                                                                                                      |   |
| T_ML                                                      | 00ff8268 |       |                                                                                                                                                      |   |
| T_ML_SEIT_START                                           | 00ff826c |       |                                                                                                                                                      |   |
| EGAS_IPK                                                  | 00ff8286 |       |                                                                                                                                                      |   |
| HDW_IPK_STAT                                              | 00ff8289 |       |                                                                                                                                                      |   |
| HDW_A                                                     | 00ff828a |       |                                                                                                                                                      |   |
| PCNTRL_TIMER_M                                            | 00ff828e |       |                                                                                                                                                      |   |
| PCNTRL_TIMER_S                                            | 00ff8290 |       |                                                                                                                                                      |   |
| SMG_DWF_DPR                                               | 00ff8298 |       |                                                                                                                                                      |   |
| 0401_Specific_Snorkel_Flap_Status                         | 00ff8299 |       |                                                                                                                                                      |   |
| MCSFLA_ST_M                                               | 00ff829c |       |                                                                                                                                                      |   |
| MCSFLA_ST_S                                               | 00ff829d |       |                                                                                                                                                      |   |
| MCSFLA_VERS_M                                             | 00ff829e |       |                                                                                                                                                      |   |
| MCSFLA_VERS_S                                             | 00ff82a0 |       |                                                                                                                                                      |   |
| MCSFLA_NEW_M                                              | 00ff82a2 |       |                                                                                                                                                      |   |
| MCSFLA_NEW_S                                              | 00ff82a4 |       |                                                                                                                                                      |   |
| SK_FGR_DPR_STAT                                           | 00ff82a6 |       |                                                                                                                                                      |   |
| NW_SYNCREQUEST_M                                          | 00ff82a7 |       |                                                                                                                                                      |   |
| NW_SYNCREQUEST_S                                          | 00ff82a8 |       |                                                                                                                                                      |   |
| DWF_ST_DPR                                                | 00ff82a9 |       |                                                                                                                                                      |   |
| EGS_STATUS                                                | 00ff82aa |       |                                                                                                                                                      |   |
| VMAX_ST                                                   | 00ff82ab |       |                                                                                                                                                      |   |
| GEN_ST                                                    | 00ff8748 |       |                                                                                                                                                      |   |
| EE_ERROR_MASK                                             | 00ffd184 |       |                                                                                                                                                      |   |
| SK_RAM_ST                                                 | 00ffd196 |       |                                                                                                                                                      |   |
| SK_ROM_ST                                                 | 00ffd198 |       |                                                                                                                                                      |   |
| SK_ADC_ST                                                 | 00ffd19a |       |                                                                                                                                                      |   |
| SK_SIM_ST                                                 | 00ffd19c |       |                                                                                                                                                      |   |
| SK_ROX_ST                                                 | 00ffd19e |       |                                                                                                                                                      |   |
| FSP.FZ                                                    | 00ffd201 |       |                                                                                                                                                      |   |
| ED_FIL.ART[1]                                             | 00ffd4d0 |       |                                                                                                                                                      |   |
| ED_FIL.OBD[1]                                             | 00ffd4d2 |       |                                                                                                                                                      |   |
| FF_RDY                                                    | 00ffd7ca |       |                                                                                                                                                      |   |
| FF_DCY_CNT                                                | 00ffd7cc |       |                                                                                                                                                      |   |
| FF_WUC_CNT                                                | 00ffd7d0 |       |                                                                                                                                                      |   |
| FF_CODE                                                   | 00ffd7da |       |                                                                                                                                                      |   |
| FF_INDEX                                                  | 00ffd7dc |       |                                                                                                                                                      |   |
| FF_RD1                                                    | 00ffd820 |       |                                                                                                                                                      |   |
| FF_RD2                                                    | 00ffd822 |       |                                                                                                                                                      |   |
| FF_RD3                                                    | 00ffd824 |       |                                                                                                                                                      |   |
| FF_RD6                                                    | 00ffd82a |       |                                                                                                                                                      |   |
| FF_RD7                                                    | 00ffd82c |       |                                                                                                                                                      |   |
| FF_RD8                                                    | 00ffd82e |       |                                                                                                                                                      |   |
| FF_RD9                                                    | 00ffd830 |       |                                                                                                                                                      |   |
| OBD_STATE                                                 | 00ffd840 |       |                                                                                                                                                      |   |
| OBD_STEUER                                                | 00ffd841 |       |                                                                                                                                                      |   |
| OBD_ST1                                                   | 00ffd842 |       |                                                                                                                                                      |   |
| OBD_RDY_MASK                                              | 00ffd84a |       |                                                                                                                                                      |   |
| OBD_ACT_MASK                                              | 00ffd84c |       |                                                                                                                                                      |   |
| T_START                                                   | 00ffd84e |       |                                                                                                                                                      |   |
| TSTART                                                    | 00ffd852 |       |                                                                                                                                                      |   |
| OBD_EE_LOCK                                               | 00ffd853 |       |                                                                                                                                                      |   |
| ED_COUNT                                                  | 00ffd854 |       |                                                                                                                                                      |   |
| MD_IND_MAX                                                | 00ffd880 |       |                                                                                                                                                      |   |
| MD_IND_MIN                                                | 00ffd882 |       |                                                                                                                                                      |   |
| MD_IND_MIN_GES                                            | 00ffd884 |       |                                                                                                                                                      |   |
| MD_IND_SCHLEPP                                            | 00ffd886 |       |                                                                                                                                                      |   |
| MD_IND_VERBRAUCHER                                        | 00ffd888 |       |                                                                                                                                                      |   |
| MD_MIN_BRENNGRENZE                                        | 00ffd88a |       |                                                                                                                                                      |   |
| MD_MIN_START                                              | 00ffd88e |       |                                                                                                                                                      |   |
| MD_MIN_DN_HYP                                             | 00ffd894 |       |                                                                                                                                                      |   |
| MD_IND_BRENNGRENZE                                        | 00ffd896 |       |                                                                                                                                                      |   |
| MD_REIB_OFFSET                                            | 00ffd898 |       |                                                                                                                                                      |   |
| MD_REIB_ABREG                                             | 00ffd89a |       |                                                                                                                                                      |   |
| MD_MIN_F_LLRA                                             | 00ffd89c |       |                                                                                                                                                      |   |
| MD_FW_REL                                                 | 00ffd8a2 |       |                                                                                                                                                      |   |
| MD_IND_FGR                                                | 00ffd8a4 |       |                                                                                                                                                      |   |
| MD_WUNSCH_REL                                             | 00ffd8a6 |       |                                                                                                                                                      |   |
| MD_LS_KF                                                  | 00ffd8a8 |       |                                                                                                                                                      |   |
| D_MD_REL                                                  | 00ffd8ae |       |                                                                                                                                                      |   |
| MD_FW                                                     | 00ffd8b0 |       |                                                                                                                                                      |   |
| MD_FW_FILTER                                              | 00ffd8b2 |       |                                                                                                                                                      |   |
| MD_SAWE_FILTER                                            | 00ffd8b4 |       |                                                                                                                                                      |   |
| MD_SAWE_VERH                                              | 00ffd8b6 |       |                                                                                                                                                      |   |
| MD_LS_DELTA                                               | 00ffd8b8 |       |                                                                                                                                                      |   |
| MD_DP_DELTA                                               | 00ffd8ba |       |                                                                                                                                                      |   |
| MD_DP_FAKTOR                                              | 00ffd8bc |       |                                                                                                                                                      |   |
| MD_IND_WUNSCH                                             | 00ffd8be |       |                                                                                                                                                      |   |
| MD_IND_WUNSCH_BEGR                                        | 00ffd8c2 |       |                                                                                                                                                      |   |
| MD_IND_WUNSCH_KORR                                        | 00ffd8c4 |       |                                                                                                                                                      |   |
| MD_IND_WUNSCH_RED                                         | 00ffd8c6 |       |                                                                                                                                                      |   |
| MD_IND_WUNSCH_RED_KORR                                    | 00ffd8c8 |       |                                                                                                                                                      |   |
| MD_RES                                                    | 00ffd8ca |       |                                                                                                                                                      |   |
| MD_MAX_BEGR                                               | 00ffd8cc |       |                                                                                                                                                      |   |
| MD_MAX_BEGR_IST                                           | 00ffd8ce |       |                                                                                                                                                      |   |
| MD_MAX_BEGR_SOLL                                          | 00ffd8d0 |       |                                                                                                                                                      |   |
| MD_BEGR_T                                                 | 00ffd8d2 |       |                                                                                                                                                      |   |
| MD_BEGR_ST                                                | 00ffd8d3 |       |                                                                                                                                                      |   |
| MD_IND_VMAX                                               | 00ffd8d4 |       |                                                                                                                                                      |   |
| MD_IND_ASC                                                | 00ffd8d6 |       |                                                                                                                                                      |   |
| MD_IND_MSR                                                | 00ffd8d7 |       |                                                                                                                                                      |   |
| MD_IND_ASC_LM                                             | 00ffd8d8 |       |                                                                                                                                                      |   |
| MD_IND_ASC_LM_ABS                                         | 00ffd8da |       |                                                                                                                                                      |   |
| MD_IND_IST                                                | 00ffd8dc |       |                                                                                                                                                      |   |
| MD_IND_ASC_ABS                                            | 00ffd8de |       |                                                                                                                                                      |   |
| MD_IND_MSR_ABS                                            | 00ffd8e0 |       |                                                                                                                                                      |   |
| MD_NORM                                                   | 00ffd8e2 |       |                                                                                                                                                      |   |
| MD_IND_OPT                                                | 00ffd8e4 |       |                                                                                                                                                      |   |
| MD_IND_OPT_KORR                                           | 00ffd8e6 |       |                                                                                                                                                      |   |
| MD_ETA_LAMBDA                                             | 00ffd8e8 |       |                                                                                                                                                      |   |
| MD_ETA_KR_FILTER                                          | 00ffd8ea |       |                                                                                                                                                      |   |
| MD_LLRI                                                   | 00ffd8f0 |       |                                                                                                                                                      |   |
| MD_LLRA                                                   | 00ffd8f2 |       |                                                                                                                                                      |   |
| MD_LLRA_KO                                                | 00ffd8f4 |       |                                                                                                                                                      |   |
| MD_RF_ROH                                                 | 00ffd8f6 |       |                                                                                                                                                      |   |
| MD_RF_SOLL                                                | 00ffd8f8 |       |                                                                                                                                                      |   |
| ML_SOLL                                                   | 00ffd8fc |       |                                                                                                                                                      |   |
| MD_RF_KORR                                                | 00ffd8fe |       |                                                                                                                                                      |   |
| ML_SOLL_LLS                                               | 00ffd900 |       |                                                                                                                                                      |   |
| ML_SOLL_MAX_LLS                                           | 00ffd902 |       |                                                                                                                                                      |   |
| ML_SOLL_WDK                                               | 00ffd904 |       |                                                                                                                                                      |   |
| RF_SOLL_WDK                                               | 00ffd906 |       |                                                                                                                                                      |   |
| MD_RES_KATH                                               | 00ffd908 |       |                                                                                                                                                      |   |
| MD_RES_KATH_ROH                                           | 00ffd90a |       |                                                                                                                                                      |   |
| MD_RES_KATH_FAKTOR                                        | 00ffd90c |       |                                                                                                                                                      |   |
| MD_RES_LRW_ROH                                            | 00ffd90e |       |                                                                                                                                                      |   |
| MD_RES_LRW_ST                                             | 00ffd910 |       |                                                                                                                                                      |   |
| MD_RES_LRW                                                | 00ffd912 |       |                                                                                                                                                      |   |
| MD_NMAX_BEGR                                              | 00ffd914 |       |                                                                                                                                                      |   |
| NMAX_DAUER                                                | 00ffd916 |       |                                                                                                                                                      |   |
| NMAX_PROFIL_I                                             | 00ffd918 |       |                                                                                                                                                      |   |
| P_MOTOR                                                   | 00ffd91a |       |                                                                                                                                                      |   |
| MD_NBEGR_ABSTAND                                          | 00ffd91c |       |                                                                                                                                                      |   |
| MD_NBEGR_ANZAHL                                           | 00ffd91e |       |                                                                                                                                                      |   |
| MD_NBEGR_I                                                | 00ffd920 |       |                                                                                                                                                      |   |
| MD_NBEGR_P                                                | 00ffd924 |       |                                                                                                                                                      |   |
| MD_NBEGR_T                                                | 00ffd926 |       |                                                                                                                                                      |   |
| MD_NBEGR_I_ZIEL                                           | 00ffd928 |       |                                                                                                                                                      |   |
| MD_NBEGR_RAMPE                                            | 00ffd92c |       |                                                                                                                                                      |   |
| MD_BEGR_AUSS_ST                                           | 00ffd930 |       |                                                                                                                                                      |   |
| MD_BEGR_AUSS                                              | 00ffd932 |       |                                                                                                                                                      |   |
| SERVO_MODE                                                | 00ffda00 |       |                                                                                                                                                      |   |
| SERVO_I_ED                                                | 00ffda01 |       |                                                                                                                                                      |   |
| SERVO_V_ED                                                | 00ffda02 |       |                                                                                                                                                      |   |
| SERVO_TAST                                                | 00ffda04 |       |                                                                                                                                                      |   |
| SERVO_I_SOLL_ROH                                          | 00ffda06 |       |                                                                                                                                                      |   |
| SERVO_I_SOLL                                              | 00ffda08 |       |                                                                                                                                                      |   |
| SERVO_I_IST                                               | 00ffda0a |       |                                                                                                                                                      |   |
| SERVO_DI_OLD                                              | 00ffda0c |       |                                                                                                                                                      |   |
| SERVO_S_CNT                                               | 00ffda0e |       |                                                                                                                                                      |   |
| PDR_ZUSTAND                                               | 00ffda7c |       |                                                                                                                                                      |   |
| PDR_ED                                                    | 00ffda7d |       |                                                                                                                                                      |   |
| PDR_STATUS                                                | 00ffda7e |       |                                                                                                                                                      |   |
| PDR_PHASE                                                 | 00ffda7f |       |                                                                                                                                                      |   |
| PDR_M_ZUSTAND                                             | 00ffda80 |       |                                                                                                                                                      |   |
| PDR_ABL_CNT                                               | 00ffda81 |       |                                                                                                                                                      |   |
| OEK_STATUS                                                | 00ffda88 |       |                                                                                                                                                      |   |
| OEK_L_ED                                                  | 00ffda8a |       |                                                                                                                                                      |   |
| OEK_R_ED                                                  | 00ffda8b |       |                                                                                                                                                      |   |
| OEK_T_CNT                                                 | 00ffda8c |       |                                                                                                                                                      |   |
| OEK_T_NL_CNT                                              | 00ffda8d |       |                                                                                                                                                      |   |
| HDWM_A_1                                                  | 00ffda8e |       |                                                                                                                                                      |   |
| HDWM_A_2                                                  | 00ffda92 |       |                                                                                                                                                      |   |
| HDWM_A_3                                                  | 00ffda96 |       |                                                                                                                                                      |   |
| A_QUER_BER                                                | 00ffdab2 |       |                                                                                                                                                      |   |
| FZG_R                                                     | 00ffdab4 |       |                                                                                                                                                      |   |
| A_QUER_L_T                                                | 00ffdab6 |       |                                                                                                                                                      |   |
| A_QUER_R_T                                                | 00ffdab8 |       |                                                                                                                                                      |   |
| A_QUER_L_SEC                                              | 00ffdaba |       |                                                                                                                                                      |   |
| A_QUER_R_SEC                                              | 00ffdabc |       |                                                                                                                                                      |   |
| CAN_ERROR_FLAGS                                           | 00ffdb00 |       |                                                                                                                                                      |   |
| CAN_ERRORCOUNT                                            | 00ffdb02 |       |                                                                                                                                                      |   |
| CAN_ISR_COUNT                                             | 00ffdb04 |       |                                                                                                                                                      |   |
| CAN_ED_TSPERR                                             | 00ffdb06 |       |                                                                                                                                                      |   |
| LWS_STAT                                                  | 00ffdb07 |       |                                                                                                                                                      |   |
| DSC_L_DDS                                                 | 00ffdb08 |       |                                                                                                                                                      |   |
| CAN_TEL_ST                                                | 00ffdb0c |       |                                                                                                                                                      |   |
| ASC_ED                                                    | 00ffdb0e |       |                                                                                                                                                      |   |
| ASC_ABBRUCH                                               | 00ffdb0f |       |                                                                                                                                                      |   |
| CAN_ED                                                    | 00ffdb10 |       |                                                                                                                                                      |   |
| CAN_KKOS_LM                                               | 00ffdb11 |       |                                                                                                                                                      |   |
| ASC_AX_ROH                                                | 00ffdb12 |       |                                                                                                                                                      |   |
| ASC_AY_ROH                                                | 00ffdb13 |       |                                                                                                                                                      |   |
| EGS_MD_IND_GS                                             | 00ffdb18 |       |                                                                                                                                                      |   |
| EGS_MD_GETRIEBE                                           | 00ffdb1a |       |                                                                                                                                                      |   |
| EGS_TIMER                                                 | 00ffdb1c |       |                                                                                                                                                      |   |
| ASC2_BYTE[1OF4]                                           | 00ffdb1e |       |                                                                                                                                                      |   |
| SYS_TIMERTICS_COUNTER                                     | 00ffe500 |       |                                                                                                                                                      |   |
| SYS_SEC_COUNTER                                           | 00ffe504 |       |                                                                                                                                                      |   |
| CFG_RAM.SG_TYP                                            | 00ffe50c |       |                                                                                                                                                      |   |
| CFG_RAM.SG_MODE                                           | 00ffe50d |       |                                                                                                                                                      |   |
| TimerTics_To_Next_Sec                                     | 00ffe56a |       |                                                                                                                                                      |   |
| QADC_ERR_COUNT                                            | 00ffe5cc |       |                                                                                                                                                      |   |
| PSYNC_ST                                                  | 00ffe5cd |       |                                                                                                                                                      |   |
| PCNTRL_ZUSTAND                                            | 00ffe5d8 |       |                                                                                                                                                      |   |
| TZ_KANALSTATUS                                            | 00ffe604 |       |                                                                                                                                                      |   |
| TZ_GRUND                                                  | 00ffe606 |       |                                                                                                                                                      |   |
| TZ_STAT                                                   | 00ffe608 |       |                                                                                                                                                      |   |
| TZ_ZWB                                                    | 00ffe60a |       |                                                                                                                                                      |   |
| TZ_ZWB_INCR                                               | 00ffe60c |       |                                                                                                                                                      |   |
| TZ_OFFSET_Z                                               | 00ffe60e |       |                                                                                                                                                      |   |
| TZ_TKORR                                                  | 00ffe61e |       |                                                                                                                                                      |   |
| TZ_DYN_OFFSET                                             | 00ffe620 |       |                                                                                                                                                      |   |
| TZ_ZWB_DYN_KR                                             | 00ffe622 |       |                                                                                                                                                      |   |
| TZ_ZWB_DYN_DBGR                                           | 00ffe624 |       |                                                                                                                                                      |   |
| TZ_DYN_KR_SEGM                                            | 00ffe626 |       |                                                                                                                                                      |   |
| TZ_DYN_DBGR_SEGM                                          | 00ffe627 |       |                                                                                                                                                      |   |
| TZ_SZ                                                     | 00ffe628 |       |                                                                                                                                                      |   |
| TZ_SZ_IONSTR                                              | 00ffe62a |       |                                                                                                                                                      |   |
| TZ_PHASE                                                  | 00ffe62c |       |                                                                                                                                                      |   |
| TZ_ISR_COUNT                                              | 00ffe62f |       |                                                                                                                                                      |   |
| TZ_KL15AUS_COUNT                                          | 00ffe630 |       |                                                                                                                                                      |   |
| TZ_IOS                                                    | 00ffe631 |       |                                                                                                                                                      |   |
| TZ_KATH_FAKTOR                                            | 00ffe632 |       |                                                                                                                                                      |   |
| TZ_KATH_GEWICHTUNG                                        | 00ffe634 |       |                                                                                                                                                      |   |
| TZ_KATH_ETA_ROH                                           | 00ffe636 |       |                                                                                                                                                      |   |
| TZ_SA_OFFSET                                              | 00ffe638 |       |                                                                                                                                                      |   |
| TZ_SA_DELTA                                               | 00ffe63a |       |                                                                                                                                                      |   |
| TZ_AUSS_MUSTER                                            | 00ffe648 |       |                                                                                                                                                      |   |
| TZ_AUSS_ABSCHALTFLAG                                      | 00ffe649 |       |                                                                                                                                                      |   |
| TZ_AUSS_ST                                                | 00ffe64a |       |                                                                                                                                                      |   |
| TZ_AUSS_ZYKLUS                                            | 00ffe64b |       |                                                                                                                                                      |   |
| TZ_AUSS_ANZ                                               | 00ffe64c |       |                                                                                                                                                      |   |
| TZ_AUSS_SEQ_ZAEHLER                                       | 00ffe64d |       |                                                                                                                                                      |   |
| DYN_KR_TZ                                                 | 00ffe64e |       |                                                                                                                                                      |   |
| DYN_DBGR_TZ                                               | 00ffe650 |       |                                                                                                                                                      |   |
| DYN_KR_ST                                                 | 00ffe654 |       |                                                                                                                                                      |   |
| DYN_DBGR_ST                                               | 00ffe655 |       |                                                                                                                                                      |   |
| DYN_TRIGGER                                               | 00ffe656 |       |                                                                                                                                                      |   |
| DYN_TRIGGER_DBGR                                          | 00ffe658 |       |                                                                                                                                                      |   |
| DYN_TRIGGER_KR                                            | 00ffe65a |       |                                                                                                                                                      |   |
| DYN_SPERRFLAG                                             | 00ffe65c |       |                                                                                                                                                      |   |
| EDK_SOLL                                                  | 00ffe666 |       |                                                                                                                                                      |   |
| EDK_SOLL_ADAPT                                            | 00ffe668 |       |                                                                                                                                                      |   |
| EDK_DELTA                                                 | 00ffe66a |       |                                                                                                                                                      |   |
| EDK_HW_ED                                                 | 00ffe66c |       |                                                                                                                                                      |   |
| EDK_STATUS                                                | 00ffe66d |       |                                                                                                                                                      |   |
| EDK_I_ST                                                  | 00ffe66e |       |                                                                                                                                                      |   |
| EDK_LR_I                                                  | 00ffe670 |       |                                                                                                                                                      |   |
| EDK_P                                                     | 00ffe672 |       |                                                                                                                                                      |   |
| EDK_I                                                     | 00ffe674 |       |                                                                                                                                                      |   |
| EDK_D                                                     | 00ffe676 |       |                                                                                                                                                      |   |
| EDK_REG                                                   | 00ffe678 |       |                                                                                                                                                      |   |
| EDK_VORST                                                 | 00ffe67a |       |                                                                                                                                                      |   |
| EDK_AUS                                                   | 00ffe67c |       |                                                                                                                                                      |   |
| EDK_KORR_FAK                                              | 00ffe67e |       |                                                                                                                                                      |   |
| EDK_KORR                                                  | 00ffe680 |       |                                                                                                                                                      |   |
| EDK_D_IST                                                 | 00ffe694 |       |                                                                                                                                                      |   |
| EDK_D_GRAD                                                | 00ffe696 |       |                                                                                                                                                      |   |
| EDK_SOLL_DIAG                                             | 00ffe698 |       |                                                                                                                                                      |   |
| EDK_SOLL_INC                                              | 00ffe69a |       |                                                                                                                                                      |   |
| EDK_HT_MAX                                                | 00ffe69c |       |                                                                                                                                                      |   |
| EDK_DS2_TSTELL                                            | 00ffe69e |       |                                                                                                                                                      |   |
| EDK_DS2_TSCHLIESS                                         | 00ffe6a0 |       |                                                                                                                                                      |   |
| EDK_DS2_ABW_UMAX                                          | 00ffe6a2 |       |                                                                                                                                                      |   |
| EDK_DS2_ABW_OMAX                                          | 00ffe6a4 |       |                                                                                                                                                      |   |
| EDK_DS2_ABW_MW                                            | 00ffe6a6 |       |                                                                                                                                                      |   |
| EDK_DS2_SOLLW_ALT                                         | 00ffe6a8 |       |                                                                                                                                                      |   |
| EDK_DS2_STATUS                                            | 00ffe6aa |       |                                                                                                                                                      |   |
| EDK_DS2_ADAPT_STAT                                        | 00ffe6ab |       |                                                                                                                                                      |   |
| EDK_T_AUFWEITUNG                                          | 00ffe6b2 |       |                                                                                                                                                      |   |
| EDK_I_BEGR                                                | 00ffe6b4 |       |                                                                                                                                                      |   |
| EDK_ANZ_IBEGR                                             | 00ffe6b6 |       |                                                                                                                                                      |   |
| EDK_ANZ_IANSCHLAG                                         | 00ffe6b8 |       |                                                                                                                                                      |   |
| PWG_SOLL                                                  | 00ffe6ce |       |                                                                                                                                                      |   |
| PWG                                                       | 00ffe6d0 |       |                                                                                                                                                      |   |
| PWG_ZUSTAND                                               | 00ffe6d2 |       |                                                                                                                                                      |   |
| D_PWG                                                     | 00ffe6d4 |       |                                                                                                                                                      |   |
| PWG1                                                      | 00ffe6d6 |       |                                                                                                                                                      |   |
| PWG2                                                      | 00ffe6d8 |       |                                                                                                                                                      |   |
| PWG1_ED                                                   | 00ffe6da |       |                                                                                                                                                      |   |
| PWG2_ED                                                   | 00ffe6db |       |                                                                                                                                                      |   |
| PWG1_VGL_ED                                               | 00ffe6dc |       |                                                                                                                                                      |   |
| PWG2_VGL_ED                                               | 00ffe6dd |       |                                                                                                                                                      |   |
| PWG_ST                                                    | 00ffe6de |       |                                                                                                                                                      |   |
| PWG1_ABS                                                  | 00ffe6e0 |       |                                                                                                                                                      |   |
| PWG1_A0                                                   | 00ffe6e2 |       |                                                                                                                                                      |   |
| PWG2_ABS                                                  | 00ffe6e4 |       |                                                                                                                                                      |   |
| PWG2_A0                                                   | 00ffe6e6 |       |                                                                                                                                                      |   |
| PWG1_A0_ZAEHLER                                           | 00ffe6e8 |       |                                                                                                                                                      |   |
| PWG2_A0_ZAEHLER                                           | 00ffe6e9 |       |                                                                                                                                                      |   |
| PWG_MAX_DIFF                                              | 00ffe6ea |       |                                                                                                                                                      |   |
| PWG_MAX_DIFF_ADAPT                                        | 00ffe6ec |       |                                                                                                                                                      |   |
| PWG_SOLL_ANF_2                                            | 00ffe6ee |       |                                                                                                                                                      |   |
| PWG_SOLL_ANF_2_FAK                                        | 00ffe6ef |       |                                                                                                                                                      |   |
| EGAS_BEGR_FLAG                                            | 00ffe6f0 |       |                                                                                                                                                      |   |
| EGAS_MAXKRAFT_FLAG                                        | 00ffe6f1 |       |                                                                                                                                                      |   |
| EGAS_MAXKRAFT_TIMER                                       | 00ffe6f2 |       |                                                                                                                                                      |   |
| EGAS_MAXKRAFT_COUNT                                       | 00ffe6f4 |       |                                                                                                                                                      |   |
| EGAS_SOLL_STATUS                                          | 00ffe6f7 |       |                                                                                                                                                      |   |
| EGAS_IST                                                  | 00ffe6f8 |       |                                                                                                                                                      |   |
| EGAS_SOLL                                                 | 00ffe6fa |       |                                                                                                                                                      |   |
| EGAS_MAX_WDK                                              | 00ffe6fc |       |                                                                                                                                                      |   |
| WDK_SOLL                                                  | 00ffe6fe |       |                                                                                                                                                      |   |
| KM_FEN_VIRT                                               | 00ffe75a |       |                                                                                                                                                      |   |
| KM_CFG                                                    | 00ffe75b |       |                                                                                                                                                      |   |
| KM_AVAN_OFFSET                                            | 00ffe75c |       |                                                                                                                                                      |   |
| KM_FEN_SCHIEB                                             | 00ffe75d |       |                                                                                                                                                      |   |
| KM_N_MAX_ST                                               | 00ffe75e |       |                                                                                                                                                      |   |
| KM_TEL.ST[1OF8]                                           | 00ffe760 |       |                                                                                                                                                      |   |
| KM_TEL.AD_ROH[1OF8]                                       | 00ffe770 |       |                                                                                                                                                      |   |
| KM_TEL.AD_FILT[1OF8]                                      | 00ffe780 |       |                                                                                                                                                      |   |
| KM_TEL.MW[1OF8\|1OF5]                                     | 00ffe790 |       |                                                                                                                                                      |   |
| KM_TEL.MW[1OF8\|2OF5]                                     | 00ffe792 |       |                                                                                                                                                      |   |
| KM_TEL.MW[1OF8\|3OF5]                                     | 00ffe794 |       |                                                                                                                                                      |   |
| KM_TEL.MW[1OF8\|4OF5]                                     | 00ffe796 |       |                                                                                                                                                      |   |
| KM_ST                                                     | 00ffe7e0 |       |                                                                                                                                                      |   |
| KM_ST_ZYL[1OF8]                                           | 00ffe7e2 |       |                                                                                                                                                      |   |
| KM_ZYL                                                    | 00ffe7ea |       |                                                                                                                                                      |   |
| KM_ZYL_IND                                                | 00ffe7eb |       |                                                                                                                                                      |   |
| KM_AD_FILT                                                | 00ffe7ec |       |                                                                                                                                                      |   |
| KM_N40_BAK                                                | 00ffe7ed |       |                                                                                                                                                      |   |
| KM_FHIP                                                   | 00ffe7ee |       |                                                                                                                                                      |   |
| KM_IHIP[1OF8]                                             | 00ffe7f0 |       |                                                                                                                                                      |   |
| KM_FEN_L                                                  | 00ffe7f8 |       |                                                                                                                                                      |   |
| KM_FEN_A                                                  | 00ffe7fa |       |                                                                                                                                                      |   |
| KM_FEN_E                                                  | 00ffe7fc |       |                                                                                                                                                      |   |
| KM_DYN_VERZ                                               | 00ffe7fe |       |                                                                                                                                                      |   |
| KM_DIAG_CNT                                               | 00ffe7ff |       |                                                                                                                                                      |   |
| KM_ST_ED                                                  | 00ffe800 |       |                                                                                                                                                      |   |
| KM_ED_SENS[1OF4]                                          | 00ffe802 |       |                                                                                                                                                      |   |
| KM_ED_BAUS[1OF2]                                          | 00ffe806 |       |                                                                                                                                                      |   |
| KM_ED_MA                                                  | 00ffe808 |       |                                                                                                                                                      |   |
| KM_ED_LAUT                                                | 00ffe809 |       |                                                                                                                                                      |   |
| KM_DYN_KOMP                                               | 00ffe80a |       |                                                                                                                                                      |   |
| KM_ED_LAUT_FILTER                                         | 00ffe80c |       |                                                                                                                                                      |   |
| KD_CFG                                                    | 00ffe80e |       |                                                                                                                                                      |   |
| KD_MEM[1OF8]                                              | 00ffe810 |       |                                                                                                                                                      |   |
| KD_FILT_S                                                 | 00ffe820 |       |                                                                                                                                                      |   |
| KD_FILT_D                                                 | 00ffe821 |       |                                                                                                                                                      |   |
| KD_KFAKT[1OF8]                                            | 00ffe822 |       |                                                                                                                                                      |   |
| KD_KFAKT[2OF8]                                            | 00ffe824 |       |                                                                                                                                                      |   |
| KD_KFAKT[3OF8]                                            | 00ffe826 |       |                                                                                                                                                      |   |
| KD_KFAKT[4OF8]                                            | 00ffe828 |       |                                                                                                                                                      |   |
| KD_KFAKT[5OF8]                                            | 00ffe82a |       |                                                                                                                                                      |   |
| KD_KFAKT[6OF8]                                            | 00ffe82c |       |                                                                                                                                                      |   |
| KD_KFAKT[7OF8]                                            | 00ffe82e |       |                                                                                                                                                      |   |
| KD_KFAKT[8OF8]                                            | 00ffe830 |       |                                                                                                                                                      |   |
| KD_KWICHT_D                                               | 00ffe832 |       |                                                                                                                                                      |   |
| KD_FAKT_STARK                                             | 00ffe833 |       |                                                                                                                                                      |   |
| KATH_AKTIVZEIT                                            | 00ffe8c4 |       |                                                                                                                                                      |   |
| KATH_ENDEZEIT                                             | 00ffe8c6 |       |                                                                                                                                                      |   |
| TPU_ST_M                                                  | 00ffe8c8 |       |                                                                                                                                                      |   |
| TPU_ZOT_ZYL_M                                             | 00ffe8c9 |       |                                                                                                                                                      |   |
| TPU_SEGM_INDEX_M                                          | 00ffe8ca |       |                                                                                                                                                      |   |
| TPU_SEGM_INDEX_TASK                                       | 00ffe8cb |       |                                                                                                                                                      |   |
| TPU_ZW                                                    | 00ffe8cc |       |                                                                                                                                                      |   |
| TPU_PMMX_IRQ_M                                            | 00ffe8cd |       |                                                                                                                                                      |   |
| TPU_IRQ_ZAHN_M                                            | 00ffe8ce |       |                                                                                                                                                      |   |
| TPU_IRQ_COUNT_M                                           | 00ffe8cf |       |                                                                                                                                                      |   |
| TPU_NW_POS_M                                              | 00ffe8d0 |       |                                                                                                                                                      |   |
| NO_ZAEHLER_M                                              | 00ffe8d4 |       |                                                                                                                                                      |   |
| NO_ZAEHLER_VSP_M                                          | 00ffe8d8 |       |                                                                                                                                                      |   |
| NW_ST_M                                                   | 00ffe8da |       |                                                                                                                                                      |   |
| NW_ED_M                                                   | 00ffe8db |       |                                                                                                                                                      |   |
| ZUSTAND_MOTOR                                             | 00ffe8e2 |       |                                                                                                                                                      |   |
| N_START_EXIT                                              | 00ffe8e4 |       |                                                                                                                                                      |   |
| N_START_ENTRY                                             | 00ffe8e6 |       |                                                                                                                                                      |   |
| BZ_WDKLL                                                  | 00ffe8e8 |       |                                                                                                                                                      |   |
| BZ_WDKVL                                                  | 00ffe8ea |       |                                                                                                                                                      |   |
| DWF_ST                                                    | 00ffe8fe |       |                                                                                                                                                      |   |
| DWF_TIMER                                                 | 00ffe8ff |       |                                                                                                                                                      |   |
| GANG_NV                                                   | 00ffe900 |       |                                                                                                                                                      |   |
| NOISE_T2                                                  | 00ffe904 |       |                                                                                                                                                      |   |
| NOISE_T3                                                  | 00ffe906 |       |                                                                                                                                                      |   |
| START_ED                                                  | 00ffe909 |       |                                                                                                                                                      |   |
| START_GND_ED                                              | 00ffe90a |       |                                                                                                                                                      |   |
| KKOS_ED                                                   | 00ffe920 |       |                                                                                                                                                      |   |
| SLP_ED                                                    | 00ffe923 |       |                                                                                                                                                      |   |
| SLP_ML                                                    | 00ffe924 |       |                                                                                                                                                      |   |
| T_SLV_AUS                                                 | 00ffe928 |       |                                                                                                                                                      |   |
| SLV_ZYKLUS                                                | 00ffe92a |       |                                                                                                                                                      |   |
| SLV_STARTS                                                | 00ffe92b |       |                                                                                                                                                      |   |
| SLV_STARTS_ADAPT                                          | 00ffe92c |       |                                                                                                                                                      |   |
| CRB_SLS_DIAG_USV1                                         | 00ffe93e |       |                                                                                                                                                      |   |
| CRB_SLS_DIAG_USV2                                         | 00ffe940 |       |                                                                                                                                                      |   |
| SLS_DIAG_USV1                                             | 00ffe942 |       |                                                                                                                                                      |   |
| SLS_DIAG_USV2                                             | 00ffe944 |       |                                                                                                                                                      |   |
| SLS_ST_BANDENDE                                           | 00ffe946 |       |                                                                                                                                                      |   |
| SLS_D_ED                                                  | 00ffe947 |       |                                                                                                                                                      |   |
| SLS_DIAG                                                  | 00ffe948 |       |                                                                                                                                                      |   |
| SLS_ML_VERH                                               | 00ffe94a |       |                                                                                                                                                      |   |
| LDPH_ED                                                   | 00ffe94d |       |                                                                                                                                                      |   |
| BELU_ED                                                   | 00ffe954 |       |                                                                                                                                                      |   |
| BELU_SH_TO_UB_ED                                          | 00ffe955 |       |                                                                                                                                                      |   |
| BELU_OPEN_ED                                              | 00ffe956 |       |                                                                                                                                                      |   |
| SSP_DIAG_ST                                               | 00ffe969 |       |                                                                                                                                                      |   |
| SSP_DIAG_ED                                               | 00ffe96a |       |                                                                                                                                                      |   |
| SSP_ED                                                    | 00ffe96b |       |                                                                                                                                                      |   |
| VERS_ST_M                                                 | 00ffe96c |       |                                                                                                                                                      |   |
| 0401_Specific_RO                                          | 00ffe97a |       |                                                                                                                                                      |   |
| FR_RF_DELTA                                               | 00ffe9ee |       |                                                                                                                                                      |   |
| FR_ANT_I                                                  | 00ffe9f0 |       |                                                                                                                                                      |   |
| FR_REG_I                                                  | 00ffe9f2 |       |                                                                                                                                                      |   |
| FR_REGLER                                                 | 00ffe9f6 |       |                                                                                                                                                      |   |
| FRA_TIMER                                                 | 00ffe9f8 |       |                                                                                                                                                      |   |
| FRA_TEMP_OFFSET                                           | 00ffe9fc |       |                                                                                                                                                      |   |
| FRA.ML_START                                              | 00ffea02 |       |                                                                                                                                                      |   |
| FRA.FLAGS                                                 | 00ffea04 |       |                                                                                                                                                      |   |
| FRA.ML_ADAPTION                                           | 00ffea06 |       |                                                                                                                                                      |   |
| FRA_ML_OFFSET                                             | 00ffea0a |       |                                                                                                                                                      |   |
| LFRA_TIMER                                                | 00ffea14 |       |                                                                                                                                                      |   |
| LFRA_SPERREN                                              | 00ffea16 |       |                                                                                                                                                      |   |
| LFRA_KO.MD.INTEGRATOR                                     | 00ffea18 |       |                                                                                                                                                      |   |
| LFRA_KO.MD.ADAPT                                          | 00ffea18 |       |                                                                                                                                                      |   |
| LFRA_KO.MD_START                                          | 00ffea1c |       |                                                                                                                                                      |   |
| LFRA_KO.FLAGS                                             | 00ffea1e |       |                                                                                                                                                      |   |
| LFRA.MD.INTEGRATOR                                        | 00ffea20 |       |                                                                                                                                                      |   |
| LFRA.MD.ADAPT                                             | 00ffea20 |       |                                                                                                                                                      |   |
| LFRA.MD_START                                             | 00ffea24 |       |                                                                                                                                                      |   |
| LFRA.FLAGS                                                | 00ffea26 |       |                                                                                                                                                      |   |
| LFR.N_GRAD                                                | 00ffea2a |       |                                                                                                                                                      |   |
| LFR.N_PRE                                                 | 00ffea2c |       |                                                                                                                                                      |   |
| LFR.MD_ADAPTION                                           | 00ffea2e |       |                                                                                                                                                      |   |
| LFR.MDP                                                   | 00ffea30 |       |                                                                                                                                                      |   |
| LFR.MDI                                                   | 00ffea32 |       |                                                                                                                                                      |   |
| LFR.MD_TZ                                                 | 00ffea34 |       |                                                                                                                                                      |   |
| LFR.DN                                                    | 00ffea36 |       |                                                                                                                                                      |   |
| LFR.ZUSTAND                                               | 00ffea38 |       |                                                                                                                                                      |   |
| LFR.FLAGS                                                 | 00ffea39 |       |                                                                                                                                                      |   |
| LFR_N.N_STAT                                              | 00ffea3c |       |                                                                                                                                                      |   |
| LFR_N.N_OFFSET                                            | 00ffea3e |       |                                                                                                                                                      |   |
| LFR_N.N_SOLL                                              | 00ffea40 |       |                                                                                                                                                      |   |
| LFR_N.TAU_NSOLL                                           | 00ffea42 |       |                                                                                                                                                      |   |
| B_WDK_KEINE_DROSSEL                                       | 00ffea4a |       |                                                                                                                                                      |   |
| LFROBD_ST                                                 | 00ffea4b |       |                                                                                                                                                      |   |
| LFROBD_MN_CNT                                             | 00ffea4c |       |                                                                                                                                                      |   |
| LFROBD_MX_CNT                                             | 00ffea4e |       |                                                                                                                                                      |   |
| LFROBD_SA_CNT                                             | 00ffea50 |       |                                                                                                                                                      |   |
| LLS_OBD_ED                                                | 00ffea51 |       |                                                                                                                                                      |   |
| LFR_I_AUF                                                 | 00ffea52 |       |                                                                                                                                                      |   |
| LFR_I_AFR                                                 | 00ffea54 |       |                                                                                                                                                      |   |
| NMAX_SEIT_START                                           | 00ffea56 |       |                                                                                                                                                      |   |
| CAN_LFR_N_FIL_K                                           | 00ffea58 |       |                                                                                                                                                      |   |
| CAN_LFR_N_ALT                                             | 00ffea5a |       |                                                                                                                                                      |   |
| TOG_TEMP_NRF                                              | 00ffea5c |       |                                                                                                                                                      |   |
| TOG_TEMP_V_OFFSET                                         | 00ffea5e |       |                                                                                                                                                      |   |
| TOG_TEMP_NIV_OFFSET                                       | 00ffea5f |       |                                                                                                                                                      |   |
| TOG_TEMP_DTM_OFFSET                                       | 00ffea60 |       |                                                                                                                                                      |   |
| TOG_TEMP_TUMG_OFFSET                                      | 00ffea61 |       |                                                                                                                                                      |   |
| TOG_TEMP_FIL_K                                            | 00ffea62 |       |                                                                                                                                                      |   |
| TOG_KORR                                                  | 00ffea64 |       |                                                                                                                                                      |   |
| TOG_IMP_SUM                                               | 00ffea66 |       |                                                                                                                                                      |   |
| TOG_IMP                                                   | 00ffea68 |       |                                                                                                                                                      |   |
| TOG_N_SUM                                                 | 00ffea6a |       |                                                                                                                                                      |   |
| TOG_N                                                     | 00ffea6c |       |                                                                                                                                                      |   |
| TOG_COUNT                                                 | 00ffea6d |       |                                                                                                                                                      |   |
| TOG_HEIZ                                                  | 00ffea6e |       |                                                                                                                                                      |   |
| TOG_LEVEL_SUM                                             | 00ffea70 |       |                                                                                                                                                      |   |
| TOG_FLAG                                                  | 00ffea72 |       |                                                                                                                                                      |   |
| TOG_IMP_COUNT                                             | 00ffea73 |       |                                                                                                                                                      |   |
| TOG_LEVEL                                                 | 00ffea74 |       |                                                                                                                                                      |   |
| TOG_NIVEAU                                                | 00ffea75 |       |                                                                                                                                                      |   |
| TOG_LEVEL_K                                               | 00ffea76 |       |                                                                                                                                                      |   |
| TOG_KONTR                                                 | 00ffea77 |       |                                                                                                                                                      |   |
| TOG_SYSTIME                                               | 00ffea78 |       |                                                                                                                                                      |   |
| TOG_SEC_COUNTER                                           | 00ffea7c |       |                                                                                                                                                      |   |
| TOG_IMP_MIN1                                              | 00ffea7e |       |                                                                                                                                                      |   |
| TOG_FLANKE_POS                                            | 00ffea80 |       |                                                                                                                                                      |   |
| TOEL_RAW                                                  | 00ffea84 |       |                                                                                                                                                      |   |
| TOG_ST                                                    | 00ffea85 |       |                                                                                                                                                      |   |
| TOG_ASCAY_SUM                                             | 00ffea86 |       |                                                                                                                                                      |   |
| TOG_TEMP_NIVEAU                                           | 00ffea88 |       |                                                                                                                                                      |   |
| TOG_P_DIFF                                                | 00ffea8a |       |                                                                                                                                                      |   |
| TOG_P_ANF                                                 | 00ffea8c |       |                                                                                                                                                      |   |
| TOG_KORR_P                                                | 00ffea8e |       |                                                                                                                                                      |   |
| TOG_KORR_AY                                               | 00ffea8f |       |                                                                                                                                                      |   |
| TOG_A_SPERR_COUNT                                         | 00ffea90 |       |                                                                                                                                                      |   |
| TOG_TKA_D                                                 | 00ffea92 |       |                                                                                                                                                      |   |
| TOG_TMOT_D                                                | 00ffea94 |       |                                                                                                                                                      |   |
| TOG_TOEL_D                                                | 00ffea96 |       |                                                                                                                                                      |   |
| TOG_TMOT                                                  | 00ffea98 |       |                                                                                                                                                      |   |
| TOG_TKA                                                   | 00ffea99 |       |                                                                                                                                                      |   |
| TOG_TOEL                                                  | 00ffea9a |       |                                                                                                                                                      |   |
| TOG_T_START                                               | 00ffea9c |       |                                                                                                                                                      |   |
| TOEL_W                                                    | 00ffea9e |       |                                                                                                                                                      |   |
| TOG_TOEL_N                                                | 00ffeaa0 |       |                                                                                                                                                      |   |
| TOG_TOEL_ALT                                              | 00ffeaa2 |       |                                                                                                                                                      |   |
| TOG_FF.FREEZE_FLAG                                        | 00ffeaa4 |       |                                                                                                                                                      |   |
| TOG_FF.TOG_CAN_ST                                         | 00ffeaa5 |       |                                                                                                                                                      |   |
| TOG_FF.TOG_NIVEAU                                         | 00ffeaa6 |       |                                                                                                                                                      |   |
| TOG_FF.TOG_FF_KM                                          | 00ffeaa8 |       |                                                                                                                                                      |   |
| TOG_T_FLAG                                                | 00ffeaaa |       |                                                                                                                                                      |   |
| TOG_ADAPT_ST                                              | 00ffeaab |       |                                                                                                                                                      |   |
| TOG_ADAPT_TIMER                                           | 00ffeaac |       |                                                                                                                                                      |   |
| TOG_RAW_OFFSET                                            | 00ffeaad |       |                                                                                                                                                      |   |
| TOG_ADAPT_DIFF                                            | 00ffeaae |       |                                                                                                                                                      |   |
| TOEL_WANNE                                                | 00ffeaaf |       |                                                                                                                                                      |   |
| TOG_ADAPT_ANZAHL                                          | 00ffeab0 |       |                                                                                                                                                      |   |
| TOG_ADAPT_OFFSET                                          | 00ffeab2 |       |                                                                                                                                                      |   |
| TOG_ASCAX_SUM                                             | 00ffeab4 |       |                                                                                                                                                      |   |
| TOG_KORR_AX                                               | 00ffeab6 |       |                                                                                                                                                      |   |
| TOG_P_COUNT                                               | 00ffeab8 |       |                                                                                                                                                      |   |
| TOEL_ABSTELL                                              | 00ffeaba |       |                                                                                                                                                      |   |
| TOG_UB_OFFSET                                             | 00ffeabb |       |                                                                                                                                                      |   |
| SWE_SWR                                                   | 00ffeb7c |       |                                                                                                                                                      |   |
| SWE_SWL                                                   | 00ffeb7d |       |                                                                                                                                                      |   |
| SWE_VHR                                                   | 00ffeb7e |       |                                                                                                                                                      |   |
| SWE_VHL                                                   | 00ffeb80 |       |                                                                                                                                                      |   |
| SWE_VDIFF                                                 | 00ffeb82 |       |                                                                                                                                                      |   |
| AVAN2_IMPULS                                              | 00ffec28 |       |                                                                                                                                                      |   |
| AVAN2_IST_POS[1OF7]                                       | 00ffec2c |       |                                                                                                                                                      |   |
| AVAN2_GPOS                                                | 00ffec3a |       |                                                                                                                                                      |   |
| AVAN2_FPOS                                                | 00ffec3c |       |                                                                                                                                                      |   |
| AVAN2_SOLL                                                | 00ffec3e |       |                                                                                                                                                      |   |
| AVAN2_ED_HALL                                             | 00ffec40 |       |                                                                                                                                                      |   |
| DSV_ST                                                    | 00ffec46 |       |                                                                                                                                                      |   |
| VVDP_VERBAUT                                              | 00ffec48 |       |                                                                                                                                                      |   |
| N_ST                                                      | 00ffec50 |       |                                                                                                                                                      |   |
| NMAX_FF_FLAG                                              | 00ffec51 |       |                                                                                                                                                      |   |
| N_MAX                                                     | 00ffec52 |       |                                                                                                                                                      |   |
| N_SEGMENT_ROH                                             | 00ffec54 |       |                                                                                                                                                      |   |
| N_FILTER                                                  | 00ffec56 |       |                                                                                                                                                      |   |
| T_NBEGR                                                   | 00ffec58 |       |                                                                                                                                                      |   |
| T_SEGMENT                                                 | 00ffec5c |       |                                                                                                                                                      |   |
| T_PERIOD                                                  | 00ffec60 |       |                                                                                                                                                      |   |
| T_SEGMENT_HW                                              | 00ffec62 |       |                                                                                                                                                      |   |
| D_N_GEFILTERT                                             | 00ffec9e |       |                                                                                                                                                      |   |
| NMAX_FF.ANZAHL                                            | 00ffeca0 |       |                                                                                                                                                      |   |
| NMAX_FF.DN                                                | 00ffeca2 |       |                                                                                                                                                      |   |
| NMAX_FF.T                                                 | 00ffeca4 |       |                                                                                                                                                      |   |
| NMAX_FF.V                                                 | 00ffeca6 |       |                                                                                                                                                      |   |
| NMAX_FF.PWG                                               | 00ffeca8 |       |                                                                                                                                                      |   |
| NMAX_FF.GANG                                              | 00ffeca9 |       |                                                                                                                                                      |   |
| NMAX_FF.KM_STAND                                          | 00ffecaa |       |                                                                                                                                                      |   |
| N_T_DWF[1OF8]                                             | 00ffecac |       |                                                                                                                                                      |   |
| N_T_DWF[2OF8]                                             | 00ffecae |       |                                                                                                                                                      |   |
| N_T_DWF[3OF8]                                             | 00ffecb0 |       |                                                                                                                                                      |   |
| N_T_DWF[4OF8]                                             | 00ffecb2 |       |                                                                                                                                                      |   |
| N_T_DWF[5OF8]                                             | 00ffecb4 |       |                                                                                                                                                      |   |
| N_T_DWF[6OF8]                                             | 00ffecb6 |       |                                                                                                                                                      |   |
| N_T_DWF[7OF8]                                             | 00ffecb8 |       |                                                                                                                                                      |   |
| N_T_DWF[8OF8]                                             | 00ffecba |       |                                                                                                                                                      |   |
| WDK_WELLE_NIO                                             | 00ffece8 |       |                                                                                                                                                      |   |
| WDK1_SPRING_DELTA                                         | 00ffecea |       |                                                                                                                                                      |   |
| WDK2_SPRING_DELTA                                         | 00ffecec |       |                                                                                                                                                      |   |
| WDK_SPRING_NIO                                            | 00ffecee |       |                                                                                                                                                      |   |
| WDK1                                                      | 00ffecf0 |       |                                                                                                                                                      |   |
| WDK2                                                      | 00ffecf2 |       |                                                                                                                                                      |   |
| WDK1_ABS                                                  | 00ffecf4 |       |                                                                                                                                                      |   |
| WDK_ZUSTAND                                               | 00ffecf6 |       |                                                                                                                                                      |   |
| WDK_WORD                                                  | 00ffecf8 |       |                                                                                                                                                      |   |
| WDK2_ABS                                                  | 00ffecfa |       |                                                                                                                                                      |   |
| D_WDK_WORD                                                | 00ffecfc |       |                                                                                                                                                      |   |
| WDK_RF_ED_CNT                                             | 00ffecfe |       |                                                                                                                                                      |   |
| WDK_RF_IO_DELTA                                           | 00ffed00 |       |                                                                                                                                                      |   |
| WDK_RF_NIO                                                | 00ffed02 |       |                                                                                                                                                      |   |
| WDK1_RF_IO_RING                                           | 00ffed04 |       |                                                                                                                                                      |   |
| WDK2_RF_IO_RING                                           | 00ffed06 |       |                                                                                                                                                      |   |
| WDK1_RF_IO                                                | 00ffed08 |       |                                                                                                                                                      |   |
| WDK2_RF_IO                                                | 00ffed09 |       |                                                                                                                                                      |   |
| WDK_A0_PREDRIVE_ZAEHLER                                   | 00ffed0a |       |                                                                                                                                                      |   |
| WDK2_A0_PREDRIVE_ZAEHLER                                  | 00ffed0b |       |                                                                                                                                                      |   |
| WDK_A100_ZAEHLER                                          | 00ffed0c |       |                                                                                                                                                      |   |
| WDK1_A0_MIN                                               | 00ffed0e |       |                                                                                                                                                      |   |
| WDK2_A0_MIN                                               | 00ffed10 |       |                                                                                                                                                      |   |
| WDK1_A0_MAX                                               | 00ffed12 |       |                                                                                                                                                      |   |
| WDK2_A0_MAX                                               | 00ffed14 |       |                                                                                                                                                      |   |
| WDK1_A100_MIN                                             | 00ffed16 |       |                                                                                                                                                      |   |
| WDK2_A100_MIN                                             | 00ffed18 |       |                                                                                                                                                      |   |
| WDK1_A100_MAX                                             | 00ffed1a |       |                                                                                                                                                      |   |
| WDK2_A100_MAX                                             | 00ffed1c |       |                                                                                                                                                      |   |
| WDK_AUSWAHL                                               | 00ffed1e |       |                                                                                                                                                      |   |
| WDK1_ED                                                   | 00ffed1f |       |                                                                                                                                                      |   |
| WDK2_ED                                                   | 00ffed20 |       |                                                                                                                                                      |   |
| WDK_VGL_ED                                                | 00ffed21 |       |                                                                                                                                                      |   |
| WDK_DOPPEL_ED                                             | 00ffed22 |       |                                                                                                                                                      |   |
| WDK_ADAPT                                                 | 00ffed23 |       |                                                                                                                                                      |   |
| WDK_MAX_DIFF                                              | 00ffed24 |       |                                                                                                                                                      |   |
| WDK_MAX_DIFF_ADAPT                                        | 00ffed26 |       |                                                                                                                                                      |   |
| WDK1_NORM                                                 | 00ffed28 |       |                                                                                                                                                      |   |
| WDK2_NORM                                                 | 00ffed2a |       |                                                                                                                                                      |   |
| WDK1_A0_ZAEHLER                                           | 00ffed2c |       |                                                                                                                                                      |   |
| WDK2_A0_ZAEHLER                                           | 00ffed2d |       |                                                                                                                                                      |   |
| WDK1_A0                                                   | 00ffed2e |       |                                                                                                                                                      |   |
| WDK2_A0                                                   | 00ffed30 |       |                                                                                                                                                      |   |
| FST_VERBR                                                 | 00ffed32 |       |                                                                                                                                                      |   |
| FST_KVA_OLD                                               | 00ffed34 |       |                                                                                                                                                      |   |
| FST_MIN                                                   | 00ffed35 |       |                                                                                                                                                      |   |
| FST_MAX                                                   | 00ffed36 |       |                                                                                                                                                      |   |
| FST_ED                                                    | 00ffed37 |       |                                                                                                                                                      |   |
| P_UMG_ED                                                  | 00ffed39 |       |                                                                                                                                                      |   |
| P_UMG_DIAG_ST                                             | 00ffed3a |       |                                                                                                                                                      |   |
| P_UMG_ROH                                                 | 00ffed3c |       |                                                                                                                                                      |   |
| P_UMG_FILTER                                              | 00ffed3e |       |                                                                                                                                                      |   |
| K_P_UMG_ERSATZ                                            | 00ffed40 |       |                                                                                                                                                      |   |
| P_UMG_HOEHE                                               | 00ffed42 |       |                                                                                                                                                      |   |
| T_UMG_ERSATZ                                              | 00ffed48 |       |                                                                                                                                                      |   |
| TAN_DIAG_TIME                                             | 00ffed4a |       |                                                                                                                                                      |   |
| TAN_ROH                                                   | 00ffed4c |       |                                                                                                                                                      |   |
| TAN_DIAG_START                                            | 00ffed4e |       |                                                                                                                                                      |   |
| TMOT_TIME_FEHLER_MIN                                      | 00ffed52 |       |                                                                                                                                                      |   |
| TMOT_ABSTELL                                              | 00ffed5a |       |                                                                                                                                                      |   |
| TMOT_STA                                                  | 00ffed5b |       |                                                                                                                                                      |   |
| TMOT_OBD_ED                                               | 00ffed5c |       |                                                                                                                                                      |   |
| TMOT_ST2                                                  | 00ffed5d |       |                                                                                                                                                      |   |
| TMOT_ROH                                                  | 00ffed5e |       |                                                                                                                                                      |   |
| TMOT_TKA_START                                            | 00ffed60 |       |                                                                                                                                                      |   |
| TMOT_MODELL                                               | 00ffed62 |       |                                                                                                                                                      |   |
| TMOT_DIAG_SA_TIME                                         | 00ffed66 |       |                                                                                                                                                      |   |
| TMOT_DIAG_LL_MAX                                          | 00ffed68 |       |                                                                                                                                                      |   |
| TMOT_DIAG_LL_WAIT                                         | 00ffed6a |       |                                                                                                                                                      |   |
| TABG_ED                                                   | 00ffed75 |       |                                                                                                                                                      |   |
| TABG_ROH                                                  | 00ffed78 |       |                                                                                                                                                      |   |
| TDME                                                      | 00ffed80 |       |                                                                                                                                                      |   |
| TDME_ED                                                   | 00ffed81 |       |                                                                                                                                                      |   |
| TDME_ANSTIEG                                              | 00ffed82 |       |                                                                                                                                                      |   |
| TDME_ABFALL                                               | 00ffed83 |       |                                                                                                                                                      |   |
| TDME_RDKS                                                 | 00ffed84 |       |                                                                                                                                                      |   |
| TDME_MAX                                                  | 00ffed85 |       |                                                                                                                                                      |   |
| TDME_MIN                                                  | 00ffed86 |       |                                                                                                                                                      |   |
| TDME_TIME_ZAEHLER                                         | 00ffed88 |       |                                                                                                                                                      |   |
| TDME_ZYKLEN                                               | 00ffed8c |       |                                                                                                                                                      |   |
| TKATM_OEX                                                 | 00ffed9a |       |                                                                                                                                                      |   |
| TKATM_EX                                                  | 00ffed9c |       |                                                                                                                                                      |   |
| UEXT1M                                                    | 00ffed9e |       |                                                                                                                                                      |   |
| UEXT2M_KORREKTUR                                          | 00ffeda0 |       |                                                                                                                                                      |   |
| UEXT1M_ED                                                 | 00ffeda2 |       |                                                                                                                                                      |   |
| UEXT2M                                                    | 00ffeda4 |       |                                                                                                                                                      |   |
| UEXT1M_KORREKTUR                                          | 00ffeda6 |       |                                                                                                                                                      |   |
| UEXT2M_ED                                                 | 00ffeda8 |       |                                                                                                                                                      |   |
| V_MAX                                                     | 00ffedaa |       |                                                                                                                                                      |   |
| V_DIREKT                                                  | 00ffedac |       |                                                                                                                                                      |   |
| V_ASC                                                     | 00ffedae |       |                                                                                                                                                      |   |
| V_DIREKT_ED                                               | 00ffedb0 |       |                                                                                                                                                      |   |
| V_DOPPEL_ED                                               | 00ffedb1 |       |                                                                                                                                                      |   |
| V_ISR_TIMEOUT                                             | 00ffedb2 |       |                                                                                                                                                      |   |
| V_T_SA_START                                              | 00ffedb8 |       |                                                                                                                                                      |   |
| S_KL50_ED                                                 | 00ffedbe |       |                                                                                                                                                      |   |
| S_BLS_ED                                                  | 00ffedbf |       |                                                                                                                                                      |   |
| S_BLS_ED_FILTER                                           | 00ffedc0 |       |                                                                                                                                                      |   |
| S_BLS_TIME_BTS_E36_7                                      | 00ffedc2 |       |                                                                                                                                                      |   |
| S_BLS_EPZ_BTS_E36_7                                       | 00ffedc4 |       |                                                                                                                                                      |   |
| S_BLS_EPZ_BLS_E36_7                                       | 00ffedc5 |       |                                                                                                                                                      |   |
| S_BLS_TIME_LA                                             | 00ffedc6 |       |                                                                                                                                                      |   |
| KATS_INTEGRAL                                             | 00ffedc8 |       |                                                                                                                                                      |   |
| KATS_SA_DELAY                                             | 00ffedca |       |                                                                                                                                                      |   |
| KATS_ED                                                   | 00ffedcc |       |                                                                                                                                                      |   |
| N                                                         | 00ffedce |       |                                                                                                                                                      |   |
| N40                                                       | 00ffedd0 |       |                                                                                                                                                      |   |
| ML                                                        | 00ffedd4 |       |                                                                                                                                                      |   |
| RF                                                        | 00ffedd6 |       |                                                                                                                                                      |   |
| RF5                                                       | 00ffedd8 |       |                                                                                                                                                      |   |
| TAN                                                       | 00ffedd9 |       |                                                                                                                                                      |   |
| TMOT                                                      | 00ffedda |       |                                                                                                                                                      |   |
| TKATM                                                     | 00ffeddc |       |                                                                                                                                                      |   |
| TKA                                                       | 00ffedde |       |                                                                                                                                                      |   |
| TOEL                                                      | 00ffeddf |       |                                                                                                                                                      |   |
| SCHALT_M_ST                                               | 00ffede0 |       |                                                                                                                                                      |   |
| SCHALT_S_ST                                               | 00ffede1 |       |                                                                                                                                                      |   |
| UB                                                        | 00ffede2 |       |                                                                                                                                                      |   |
| ASC_ST                                                    | 00ffede3 |       |                                                                                                                                                      |   |
| CAN_FST                                                   | 00ffede4 |       |                                                                                                                                                      |   |
| LDP_ED_DECKEL                                             | 00ffede5 |       |                                                                                                                                                      |   |
| RF_SK_WDK1                                                | 00ffedf4 |       |                                                                                                                                                      |   |
| RF_SK_WDK2                                                | 00ffedf6 |       |                                                                                                                                                      |   |
| RF_FILTER_DYN                                             | 00ffedfc |       |                                                                                                                                                      |   |
| ML                                                        | 00ffee0a |       |                                                                                                                                                      |   |
| RF                                                        | 00ffeeca |       |                                                                                                                                                      |   |
| LLS_TV                                                    | 00ffef00 |       |                                                                                                                                                      |   |
| LLS_TV_MIN_START                                          | 00ffef02 |       |                                                                                                                                                      |   |
| LLS_ML_NOTLUFT                                            | 00ffef04 |       |                                                                                                                                                      |   |
| LLS_O_ED                                                  | 00ffef06 |       |                                                                                                                                                      |   |
| LLS_S_ED                                                  | 00ffef07 |       |                                                                                                                                                      |   |
| LLS_M_ED                                                  | 00ffef08 |       |                                                                                                                                                      |   |
| LLS_TV_BEGR                                               | 00ffef09 |       |                                                                                                                                                      |   |
| LLR_QVS_ROH                                               | 00ffef14 |       |                                                                                                                                                      |   |
| LLR_QVS                                                   | 00ffef16 |       |                                                                                                                                                      |   |
| LLR_TAU_QVS                                               | 00ffef18 |       |                                                                                                                                                      |   |
| LLR_QSOLL                                                 | 00ffef1a |       |                                                                                                                                                      |   |
| LLR_ZUSTAND                                               | 00ffef1c |       |                                                                                                                                                      |   |
| LLR_FLAGS                                                 | 00ffef1d |       |                                                                                                                                                      |   |
| DB_TBGND                                                  | 00ffefd0 |       |                                                                                                                                                      |   |
| DB_TBGND_AV                                               | 00ffefd2 |       |                                                                                                                                                      |   |
| DB_TBGND_MAX                                              | 00ffefd4 |       |                                                                                                                                                      |   |
| DB_STACK_MAX                                              | 00ffefd6 |       |                                                                                                                                                      |   |
| EXC_PC                                                    | 00ffefd8 |       |                                                                                                                                                      |   |
| EXC_VEKTOR                                                | 00ffefdc |       |                                                                                                                                                      |   |
| EXC_COUNTER                                               | 00ffefde |       |                                                                                                                                                      |   |
| EXC_ADR                                                   | 00ffefe0 |       |                                                                                                                                                      |   |
| EXC_SSW                                                   | 00ffefe4 |       |                                                                                                                                                      |   |
| PCNTRL_RESET_COUNT                                        | 00ffefe6 |       |                                                                                                                                                      |   |
| PCNTRL_RESET_ZUSTAND                                      | 00ffefe7 |       |                                                                                                                                                      |   |
| PWG_MODE                                                  | 00ffefe9 |       |                                                                                                                                                      |   |
| WDK_MODE                                                  | 00ffefea |       |                                                                                                                                                      |   |
| SYSERRORCODE                                              | 00ffefec |       |                                                                                                                                                      |   |
| SYSERRORCOUNT                                             | 00ffefee |       |                                                                                                                                                      |   |
| SYSERRORTN                                                | 00ffefef |       |                                                                                                                                                      |   |
| POR_MUSTER                                                | 00ffeff8 |       |                                                                                                                                                      |   |
| POR                                                       | 00ffeffc |       |                                                                                                                                                      |   |
| QADC_QADCMCR                                              | 00fff200 |       |                                                                                                                                                      |   |
| QADC_QADCINT                                              | 00fff204 |       |                                                                                                                                                      |   |
| QADC_PORTQA                                               | 00fff206 |       |                                                                                                                                                      |   |
| QADC_PORTQB                                               | 00fff207 |       |                                                                                                                                                      |   |
| QADC_DDRQA                                                | 00fff208 |       |                                                                                                                                                      |   |
| QADC_QACR0                                                | 00fff20a |       |                                                                                                                                                      |   |
| QADC_QACR1                                                | 00fff20c |       |                                                                                                                                                      |   |
| QADC_QACR2                                                | 00fff20e |       |                                                                                                                                                      |   |
| QADC_CCW                                                  | 00fff230 |       |                                                                                                                                                      |   |
| TDME_AD                                                   | 00fff2ba |       |                                                                                                                                                      |   |
| DK1_AD                                                    | 00fff2c0 |       |                                                                                                                                                      |   |
| CTM4_BIUMCR                                               | 00fff400 |       |                                                                                                                                                      |   |
| CTM4_CPCR                                                 | 00fff408 |       |                                                                                                                                                      |   |
| CTM4_MCSM2SIC                                             | 00fff410 |       |                                                                                                                                                      |   |
| CTM4_MCSM2ML                                              | 00fff414 |       |                                                                                                                                                      |   |
| AVAN2_VENTIL_F                                            | 00fff428 |       | This label is from 1801 but not convinced it is correct                                                                                              |   |
| EVAN2_VENTIL_F                                            | 00fff438 |       | This label is from 1801 but not convinced it is correct                                                                                              |   |
| CTM4_MCSM11SIC                                            | 00fff458 |       |                                                                                                                                                      |   |
| CTM4_MCSM11ML                                             | 00fff45c |       |                                                                                                                                                      |   |
| CTM4_FCSM12SIC                                            | 00fff460 |       |                                                                                                                                                      |   |
| _SIM_SIMCR                                                | 00fffa00 |       |                                                                                                                                                      |   |
| SIM_SIMCR                                                 | 00fffa00 |       |                                                                                                                                                      |   |
| SIM_SYNCR                                                 | 00fffa04 |       |                                                                                                                                                      |   |
| RESET_STATUS                                              | 00fffa07 |       |                                                                                                                                                      |   |
| SIM_PORTE0                                                | 00fffa11 |       |                                                                                                                                                      |   |
| SIM_DDRE                                                  | 00fffa15 |       |                                                                                                                                                      |   |
| SIM_PEPAR                                                 | 00fffa17 |       |                                                                                                                                                      |   |
| SIM_PORTF0                                                | 00fffa19 |       |                                                                                                                                                      |   |
| SIM_DDRF                                                  | 00fffa1d |       |                                                                                                                                                      |   |
| SIM_PFPAR                                                 | 00fffa1f |       |                                                                                                                                                      |   |
| SIM_SYPCR                                                 | 00fffa21 |       |                                                                                                                                                      |   |
| SIM_PICR                                                  | 00fffa22 |       |                                                                                                                                                      |   |
| SIM_SWSR                                                  | 00fffa27 |       |                                                                                                                                                      |   |
| SIM_CREG                                                  | 00fffa38 |       |                                                                                                                                                      |   |
| SIM_PORTC                                                 | 00fffa41 |       |                                                                                                                                                      |   |
| SIM_CSPAR0                                                | 00fffa44 |       |                                                                                                                                                      |   |
| SIM_CSPAR1                                                | 00fffa46 |       |                                                                                                                                                      |   |
| SIM_CSBARBT                                               | 00fffa48 |       |                                                                                                                                                      |   |
| SIM_CSBARBT                                               | 00fffa4a |       |                                                                                                                                                      |   |
| SIM_CSBAR0                                                | 00fffa4c |       |                                                                                                                                                      |   |
| SIM_CSOR0                                                 | 00fffa4e |       |                                                                                                                                                      |   |
| SIM_CSBAR1                                                | 00fffa50 |       |                                                                                                                                                      |   |
| SIM_CSOR1                                                 | 00fffa52 |       |                                                                                                                                                      |   |
| SIM_CSBAR2                                                | 00fffa54 |       |                                                                                                                                                      |   |
| SIM_CSOR2                                                 | 00fffa56 |       |                                                                                                                                                      |   |
| SIM_CSBAR3                                                | 00fffa58 |       |                                                                                                                                                      |   |
| SIM_CSOR3                                                 | 00fffa5a |       |                                                                                                                                                      |   |
| SIM_CSBAR4                                                | 00fffa5c |       |                                                                                                                                                      |   |
| SIM_CSOR4                                                 | 00fffa5e |       |                                                                                                                                                      |   |
| SIM_CSBAR5                                                | 00fffa60 |       |                                                                                                                                                      |   |
| SIM_CSOR5                                                 | 00fffa62 |       |                                                                                                                                                      |   |
| SIM_CSBAR6                                                | 00fffa64 |       |                                                                                                                                                      |   |
| SIM_CSOR6                                                 | 00fffa66 |       |                                                                                                                                                      |   |
| SIM_CSBAR7                                                | 00fffa68 |       |                                                                                                                                                      |   |
| SIM_CSOR7                                                 | 00fffa6a |       |                                                                                                                                                      |   |
| SIM_CSBAR8                                                | 00fffa6c |       |                                                                                                                                                      |   |
| SIM_CSOR8                                                 | 00fffa6e |       |                                                                                                                                                      |   |
| SIM_CSBAR9                                                | 00fffa70 |       |                                                                                                                                                      |   |
| SIM_CSOR9                                                 | 00fffa72 |       |                                                                                                                                                      |   |
| SIM_CSBAR10                                               | 00fffa74 |       |                                                                                                                                                      |   |
| SIM_CSOR10                                                | 00fffa76 |       |                                                                                                                                                      |   |
| TPU_TRAMMCR                                               | 00fffb00 |       |                                                                                                                                                      |   |
| TPU_TRAMTST                                               | 00fffb02 |       |                                                                                                                                                      |   |
| TPU_TRAMBAR                                               | 00fffb04 |       |                                                                                                                                                      |   |
| SRAM_RAMTST                                               | 00fffb42 |       |                                                                                                                                                      |   |
| QSM_QSMCR                                                 | 00fffc00 |       |                                                                                                                                                      |   |
| QSM_QILR                                                  | 00fffc04 |       |                                                                                                                                                      |   |
| QSM_QIVR                                                  | 00fffc05 |       |                                                                                                                                                      |   |
| QSM_PORTQS                                                | 00fffc15 |       |                                                                                                                                                      |   |
| QSM_PQSPAR                                                | 00fffc16 |       |                                                                                                                                                      |   |
| QSM_DDRQS                                                 | 00fffc17 |       |                                                                                                                                                      |   |
| QSM_SPCR3                                                 | 00fffc1e |       |                                                                                                                                                      |   |
| QSM_SPSR                                                  | 00fffc1f |       |                                                                                                                                                      |   |
| TPU_TPUMCR                                                | 00fffe00 |       |                                                                                                                                                      |   |
| TPU_TICR                                                  | 00fffe08 |       |                                                                                                                                                      |   |
| TPU_CIER                                                  | 00fffe0a |       |                                                                                                                                                      |   |
| TPU_CPR0                                                  | 00fffe1c |       |                                                                                                                                                      |   |
| TPU_SEGM_PERIOD                                           | 00ffff10 |       |                                                                                                                                                      |   |
| TPU_PMMX_STATUS                                           | 00ffff14 |       |                                                                                                                                                      |   |
| TPU_STARTPERIOD                                           | 00ffff16 |       |                                                                                                                                                      |   |
| TPU_LINK                                                  | 00ffff1b |       |                                                                                                                                                      |   |
| TPU_COUNT720                                              | 00ffff1b |       |                                                                                                                                                      |   |
| PSP1_HIGH_TIME                                            | 00ffff22 |       |                                                                                                                                                      |   |
| PSP1_END_ANGLE                                            | 00ffff24 |       |                                                                                                                                                      |   |
| TPU_TOOTH_PERIOD                                          | 00fffffc |       |                                                                                                                                                      |   |


# Slave Binary  
| Name                                                   | Location | Units | Notes |
|--------------------------------------------------------|----------|-------|-------|
| K_VERS_UP_S                                            | 00088000 |       |       |
| K_VERS_PROGR_S                                         | 00088002 |       |       |
| cfg_s.baureihe                                         | 00088006 |       |       |
| cfg_s.motortyp                                         | 00088007 |       |       |
| cfg_s.getriebetyp                                      | 00088008 |       |       |
| cfg_s.status                                           | 0008800f |       |       |
| cfg_s.betriebsmode                                     | 00088011 |       |       |
| K_RESET_CONTROL_S                                      | 00088014 |       |       |
| K_PCNTRL_MAX_RESET_S                                   | 00088015 |       |       |
| K_DEBUG_CONTROL_S                                      | 00088016 |       |       |
| K_PCNTRL_TIMEOUT_S                                     | 00088017 |       |       |
| K_PCNTRL_ZEIT_S                                        | 00088018 |       |       |
| K_PCNTRL_BITMSK_S                                      | 0008801a |       |       |
| K_ED_UBMIN_S                                           | 0008801c |       |       |
| K_CAN_MESS1                                            | 0008801d |       |       |
| K_CAN_MESS2                                            | 0008801e |       |       |
| K_CAN_MESS3                                            | 0008801f |       |       |
| K_CAN_MESS4                                            | 00088020 |       |       |
| K_CAN_SEGM1                                            | 00088023 |       |       |
| K_CAN_SEGM2                                            | 00088024 |       |       |
| K_DA_S5                                                | 0008802a |       |       |
| K_DA_S6                                                | 0008802b |       |       |
| K_DA_SEITE_S                                           | 0008802c |       |       |
| K_MIL_MODE_S                                           | 0008802d |       |       |
| K_MIL_MIN_ERR_CNT_S                                    | 0008802e |       |       |
| K_NW_DETECT_S                                          | 00088040 |       |       |
| K_NW_MFMIN_S                                           | 00088041 |       |       |
| K_NW_MFMAX_S                                           | 00088042 |       |       |
| K_NW_MAX_FAIL_S                                        | 00088044 |       |       |
| K_TI_EINFAHR_N_MAX                                     | 00088060 |       |       |
| K_TI_EINFAHR_KM                                        | 00088062 |       |       |
| K_TI_START                                             | 00088064 |       |       |
| K_TIENDE_START                                         | 00088066 |       |       |
| K_TI_SCH_NAS                                           | 00088068 |       |       |
| K_TI_LL_MIN                                            | 0008806a |       |       |
| K_TI_LL_MAX                                            | 0008806c |       |       |
| K_TI_D_WL                                              | 0008806e |       |       |
| K_TI_GA                                                | 00088070 |       |       |
| K_TI_KATS                                              | 00088072 |       |       |
| K_TI_KATS_FAK_SCHNELL                                  | 00088074 |       |       |
| K_TI_F_KATS_MAX                                        | 00088076 |       |       |
| K_TI_KATS_TABG_EIN                                     | 00088078 |       |       |
| K_TI_KATS_TABG_SCHNELL                                 | 0008807a |       |       |
| K_TI_KATS_TABG_AUS                                     | 0008807c |       |       |
| K_TI_TAU_NAS                                           | 0008807e |       |       |
| K_TI_TMIN_WNAS                                         | 0008807f |       |       |
| K_TI_TMAX_WNAS                                         | 00088080 |       |       |
| K_TI_TMOT_HS                                           | 00088081 |       |       |
| K_TI_TMOT_KS                                           | 00088082 |       |       |
| K_TI_WKS_B1                                            | 00088083 |       |       |
| K_TI_WNAS                                              | 00088084 |       |       |
| K_TIENDE_TMOT                                          | 00088085 |       |       |
| K_TIENDE_TMOT_HYS                                      | 00088086 |       |       |
| K_TI_WL_LA_AB                                          | 00088087 |       |       |
| K_T_EKP_ON                                             | 00088088 |       |       |
| Unknown_K_TI_???_DAT_0008808a                          | 0008808a |       |       |
| K_TI_UB_ED                                             | 0008808b |       |       |
| K_TIENDE_TEST_OFFSET                                   | 0008808c |       |       |
| K_TIENDE_TAU                                           | 0008808e |       |       |
| K_TIENDE_TAU1                                          | 0008808f |       |       |
| K_TI_MIN                                               | 00088090 |       |       |
| K_TI_MAX                                               | 00088092 |       |       |
| K_TI_NO                                                | 00088094 |       |       |
| K_N_LL_SYNC                                            | 00088096 |       |       |
| K_TIENDE_N_TAU                                         | 00088097 |       |       |
| K_TI_WKS_B2                                            | 00088098 |       |       |
| K_TIENDE_TAU2                                          | 00088099 |       |       |
| K_TI_AUSS_CFG                                          | 0008809a |       |       |
| K_TI_AUSS_COUNT                                        | 0008809b |       |       |
| K_TI_AUSS_BEREICH                                      | 0008809c |       |       |
| K_TI_AUSS_ZYL                                          | 0008809d |       |       |
| K_TI_PT_KORR_NMAX                                      | 0008809e |       |       |
| K_N_MAX_VFEHLER                                        | 000880a0 |       |       |
| K_N_MAX_FZ_STEHT                                       | 000880a2 |       |       |
| K_TI_SKS                                               | 000880a4 |       |       |
| K_N_MAX_KATS                                           | 000880a6 |       |       |
| KL_TI_N_KS                                             | 000880a8 |       |       |
| KL_TI_N_ZWD_LL                                         | 000880b0 |       |       |
| KL_TI_NO                                               | 000880be |       |       |
| KL_TI_NO_VSP                                           | 000880cc |       |       |
| KL_TI_TAN_HS                                           | 000880de |       |       |
| KL_TI_TAN_NAS                                          | 000880f0 |       |       |
| KL_TI_TMOT_B2                                          | 00088102 |       |       |
| KL_TI_TMOT_KS                                          | 00088108 |       |       |
| KL_TI_TMOT_NAS                                         | 0008812a |       |       |
| KL_TI_TMOT_VSP                                         | 00088138 |       |       |
| KL_TI_UB                                               | 0008815a |       |       |
| KL_TI_WE_OFF_S                                         | 00088170 |       |       |
| KL_TI_WE_OFF_H_SMG                                     | 0008818a |       |       |
| KL_TI_WE_IGN_S                                         | 000881a4 |       |       |
| KL_TI_WE_IGN_H_SMG                                     | 000881b2 |       |       |
| KL_TIENDE_N                                            | 000881c0 |       |       |
| KL_TIENDE_N_NSP                                        | 000881de |       |       |
| KL_TI_KATS_RF_SCHW_N                                   | 000881fc |       |       |
| KL_TI_KATS_DELTA_ML                                    | 0008820e |       |       |
| KL_TI_PT_KORR                                          | 00088218 |       |       |
| KL_TI_TMOT_TAN_OFFS                                    | 00088222 |       |       |
| KL_TI_N_VL_ZYL1                                        | 0008822c |       |       |
| KL_TI_N_VL_ZYL2                                        | 0008825e |       |       |
| KL_TI_N_VL_ZYL3                                        | 00088290 |       |       |
| KL_TI_N_VL_ZYL4                                        | 000882c2 |       |       |
| KL_TI_N_VL_ZYL5                                        | 000882f4 |       |       |
| KL_TI_N_VL_ZYL6                                        | 00088326 |       |       |
| KL_TI_N_VL_ZYL7                                        | 00088358 |       |       |
| KL_TI_N_VL_ZYL8                                        | 0008838a |       |       |
| KL_TI_START_F_P_UMG                                    | 000883bc |       |       |
| KL_TI_WKS_ML_TMOT                                      | 000883c6 |       |       |
| KL_TI_WKS_MS_TMOT                                      | 000883d8 |       |       |
| KL_N_MAX                                               | 000883e2 |       |       |
| KL_N_MAX_SK                                            | 00088404 |       |       |
| K_NMAX_TI_OFFSET                                       | 0008841a |       |       |
| KL_TI_KATS_VL_N                                        | 0008841c |       |       |
| KF_TI_KATS_N_RF                                        | 0008842e |       |       |
| KF_TI_N_RF_SLP_F                                       | 0008846c |       |       |
| KF_TI_N_RF_KAT_F                                       | 000884ce |       |       |
| KF_TI_N_RF_WL                                          | 00088530 |       |       |
| KF_TI_TMOT_TML_SLP_F                                   | 00088592 |       |       |
| KF_TI_TMOT_TML_KAT_F                                   | 00088634 |       |       |
| KF_TI_TMOT_TML_SLP_M                                   | 000886d6 |       |       |
| KF_TI_TMOT_TML_KAT_M                                   | 00088778 |       |       |
| KF_TI_TMOT_TML_WL                                      | 0008881a |       |       |
| KF_TI_N_RF                                             | 000888bc |       |       |
| KF_TI_TAN_TMOT_NAS                                     | 000889d2 |       |       |
| KF_TIENDE_N_RF                                         | 000889ec |       |       |
| KF_TI_N_RF_SLP_M                                       | 00088a6a |       |       |
| KF_TI_N_RF_KAT_M                                       | 00088acc |       |       |
| KF_TI_N_RF_VL                                          | 00088b2e |       |       |
| KF_TI_PT_KORR_N_RF                                     | 00088b90 |       |       |
| KF_TI_EV_ABGESCH_N_RF                                  | 00088bb8 |       |       |
| K_TE_ADAPT_TAU                                         | 00088bea |       |       |
| K_TEA_AB_VIRTUELL                                      | 00088bec |       |       |
| K_TE_TMOT                                              | 00088bed |       |       |
| K_TE_AUF                                               | 00088bee |       |       |
| K_TE_ZU_LIMIT                                          | 00088bef |       |       |
| K_TE_ZU_LERN                                           | 00088bf0 |       |       |
| K_TE_TVTE_GA                                           | 00088bf1 |       |       |
| K_TEA_AB_SA                                            | 00088bf2 |       |       |
| K_TEA_AB_LERN                                          | 00088bf3 |       |       |
| K_TE_TVTE_TAU                                          | 00088bf4 |       |       |
| K_TE_LA_MIN                                            | 00088bf6 |       |       |
| K_TE_T_LERN                                            | 00088bf8 |       |       |
| K_TE_T_SPUEL_MIN                                       | 00088bfa |       |       |
| K_TE_T_SPUEL                                           | 00088bfc |       |       |
| K_TE_T_SPUEL_VERL                                      | 00088bfe |       |       |
| K_TEA_FMAX                                             | 00088c00 |       |       |
| K_TEA_FMIN1_LL                                         | 00088c02 |       |       |
| K_TEA_TAU                                              | 00088c04 |       |       |
| K_TEA_AB_TLSCH                                         | 00088c06 |       |       |
| K_TEA_AB_TLLA                                          | 00088c07 |       |       |
| K_TE_AUF1                                              | 00088c08 |       |       |
| K_TE_F_VENTIL_MAX                                      | 00088c0a |       |       |
| K_TE_TV_MIN                                            | 00088c0c |       |       |
| K_TEA_FSETZ_MIN                                        | 00088c0e |       |       |
| K_TEA_LA_SCHW                                          | 00088c10 |       |       |
| K_TEA_LA_ZERO                                          | 00088c12 |       |       |
| K_TEA_FMIN_GRENZW                                      | 00088c14 |       |       |
| K_TEA_FSPUEL                                           | 00088c16 |       |       |
| K_TEA_FSPUEL_VERL                                      | 00088c18 |       |       |
| K_TE_CONFIG                                            | 00088c1a |       |       |
| K_TE_VERL_COUNT                                        | 00088c1b |       |       |
| K_LA_TE_VERZ                                           | 00088c1c |       |       |
| K_TE_TETV_OFFEN_T                                      | 00088c1e |       |       |
| K_TE_F_TI_MIN2                                         | 00088c20 |       |       |
| K_TE_F_TI_MIN1                                         | 00088c22 |       |       |
| K_TE_TI_ZU                                             | 00088c24 |       |       |
| K_TEA_TI_FMIN_GRENZ                                    | 00088c26 |       |       |
| KL_TE_N_RF                                             | 00088c28 |       |       |
| KF_TE_N_RF_TVTE                                        | 00088c42 |       |       |
| KF_TEA_FMIN_N_RF                                       | 00088cc4 |       |       |
| KF_TEA_FMIN1_N_RF                                      | 00088cf6 |       |       |
| KF_TEA_FSETZ_N_RF                                      | 00088d28 |       |       |
| KL_TE_TI_I_MIN                                         | 00088e04 |       |       |
| K_CAN_UBMIN_S                                          | 00088e16 |       |       |
| K_CAN_ED_TSPERR_S                                      | 00088e17 |       |       |
| K_SA_N40_HYS                                           | 00088e18 |       |       |
| K_SA_MSR_SPERRZEIT                                     | 00088e19 |       |       |
| K_SA_MD_NE_MIN                                         | 00088e1a |       |       |
| K_WE_MD_HYS                                            | 00088e1c |       |       |
| K_WE_DN40_HARD                                         | 00088e1e |       |       |
| K_SA_MD_HYS                                            | 00088e20 |       |       |
| K_SA_N40_KKOS_ON                                       | 00088e22 |       |       |
| K_SA_WDK                                               | 00088e23 |       |       |
| K_SA_TZ_MIN_HYS                                        | 00088e24 |       |       |
| K_SA_TKAT                                              | 00088e26 |       |       |
| KL_SA_N40_HYS_GANG                                     | 00088e28 |       |       |
| KL_SA_N40_GANG                                         | 00088e3a |       |       |
| KL_SA_N40_TMOT                                         | 00088e4c |       |       |
| KL_SA_N40_DN40                                         | 00088e56 |       |       |
| KF_SA_TIME_TMOT_N40                                    | 00088e60 |       |       |
| K_LL_TI_FAC                                            | 00089000 |       |       |
| K_LL_ABW_MAX                                           | 00089010 |       |       |
| K_LL_SYNC_CONTROL                                      | 00089012 |       |       |
| K_LL_AKTIV_CONTROL                                     | 00089013 |       |       |
| K_LL_TAN_MIN                                           | 00089014 |       |       |
| K_LL_TAN_MAX                                           | 00089015 |       |       |
| K_LL_TMOT_MIN                                          | 00089016 |       |       |
| K_LL_TMOT_MAX                                          | 00089017 |       |       |
| K_LL_N_ANZ                                             | 00089018 |       |       |
| K_LL_DN_MAX                                            | 0008901a |       |       |
| K_LL_N_MAX                                             | 0008901c |       |       |
| K_LL_V_MAX                                             | 0008901e |       |       |
| K_LL_TEA_MIN                                           | 00089020 |       |       |
| K_LL_SYNC_SPERRZEIT                                    | 00089022 |       |       |
| KL_LL_TI_T                                             | 00089024 |       |       |
| Unknown_K_EWS_MaxRetries???_DAT_0008903f               | 0008903f |       |       |
| K_TZ_ZKUE_CONTROL                                      | 00089048 |       |       |
| K_TZ_ZKUE_SPERR                                        | 00089049 |       |       |
| K_TZ_ZKUE_RF_MIN                                       | 0008904a |       |       |
| K_AR_TMOT_MIN                                          | 0008904c |       |       |
| K_AR_NMIN                                              | 0008904e |       |       |
| K_AR_NMAX                                              | 00089050 |       |       |
| K_AR_RFMIN                                             | 00089052 |       |       |
| K_AR_RFMAX                                             | 00089054 |       |       |
| K_AR_VMIN                                              | 00089056 |       |       |
| K_AR_VMAX                                              | 00089058 |       |       |
| K_AR_T_TRIGGER                                         | 0008905a |       |       |
| K_AR_T_AKTIV                                           | 0008905c |       |       |
| K_AR_ANZ_TRIGGER                                       | 0008905e |       |       |
| K_AR_ENABLE                                            | 0008905f |       |       |
| K_AR_MDB1                                              | 00089060 |       |       |
| K_AR_MDB2                                              | 00089062 |       |       |
| KF_AR_NGRAD1                                           | 00089064 |       |       |
| KF_AR_NGRAD2                                           | 000890c6 |       |       |
| KF_AR_MD                                               | 00089128 |       |       |
| K_EVAN1_RAD                                            | 00089800 |       |       |
| K_EVAN1_OFFSET                                         | 00089802 |       |       |
| K_EVAN1_SOLL_OFFSET                                    | 00089804 |       |       |
| K_EVAN1_N_OFF                                          | 00089806 |       |       |
| K_EVAN1_IMPULS_MIN                                     | 00089808 |       |       |
| K_EVAN1_SOLL_MAX                                       | 0008980a |       |       |
| K_EVAN1_SOLL_MIN                                       | 0008980c |       |       |
| K_EVAN1_SOLL_ERSATZ                                    | 0008980e |       |       |
| K_EVAN1_SOLL_DICHT                                     | 00089810 |       |       |
| K_EVAN1_AUF_FAKT                                       | 00089812 |       |       |
| K_EVAN1_AB_FAKT                                        | 00089814 |       |       |
| K_EVAN_AB_BEGR                                         | 00089816 |       |       |
| K_EVAN_TMOT_BEGR                                       | 00089817 |       |       |
| K_EVAN1_T_DRUCKAB                                      | 00089818 |       |       |
| K_EVAN_POS_ABSTELL                                     | 0008981a |       |       |
| K_EVAN_T_START_DLY                                     | 0008981c |       |       |
| K_EVAN1_DRUCK                                          | 0008981e |       |       |
| K_EVAN1_DRUCK_HYS                                      | 00089820 |       |       |
| K_EVAN1_REGLER_TAU                                     | 00089822 |       |       |
| K_EVAN1_XD_REG_MIN                                     | 00089823 |       |       |
| K_EVAN1_XD_MAX                                         | 00089824 |       |       |
| K_EVAN1_ADAP_ANSCHLAG                                  | 00089826 |       |       |
| K_EVAN1_ADAP_SOLL_MIN                                  | 00089828 |       |       |
| K_VAN1_ADAP_LIMIT                                      | 0008982a |       |       |
| K_VAN1_ADAP_NACHFUEHR                                  | 0008982b |       |       |
| K_VAN1_ADAP_DAUER                                      | 0008982c |       |       |
| K_VAN1_ADAP_START_DLY                                  | 0008982e |       |       |
| K_VAN1_ADAP_PAUSE                                      | 00089830 |       |       |
| K_VAN1_ADAP_TMOT_MIN                                   | 00089831 |       |       |
| K_VAN1_ADAP_TOEL_MIN                                   | 00089832 |       |       |
| K_VAN1_REG_PAUSE                                       | 00089833 |       |       |
| K_VAN_LLR_NSOLL                                        | 00089834 |       |       |
| K_EVAN1_SMG_MD_MIN                                     | 00089836 |       |       |
| K_EVAN1_SMG_MD_ABBR                                    | 00089838 |       |       |
| K_EVAN1_SMG_N_MIN                                      | 0008983a |       |       |
| K_EVAN1_SMG_N_ABBR                                     | 0008983c |       |       |
| K_EVAN1_SMG_AQ_REL                                     | 0008983e |       |       |
| K_EVAN1_SMG_DAUER_MAX                                  | 00089840 |       |       |
| K_EVAN1_SMG_T_AUFREG                                   | 00089841 |       |       |
| KL_EVAN1_TOEL_KP                                       | 00089842 |       |       |
| KL_EVAN1_SOLL_NOISE                                    | 00089854 |       |       |
| KL_EVAN_SOLL_BEGR                                      | 00089860 |       |       |
| KL_VAN_KATH_TMOT                                       | 00089876 |       |       |
| KL_EVAN_BEGR_DAUER                                     | 000898a0 |       |       |
| KL_VAN_VENTIL_UB                                       | 000898ba |       |       |
| KL_EVAN_T_DRUCK                                        | 000898c6 |       |       |
| KF_EVAN1_SOLL                                          | 000898ce |       |       |
| KF_EVAN1_SOLL_KATH                                     | 00089a10 |       |       |
| KF_EVAN1_SOLL_DMAX                                     | 00089b52 |       |       |
| K_AVAN1_RAD                                            | 00089bb4 |       |       |
| K_AVAN1_OFFSET                                         | 00089bb6 |       |       |
| K_AVAN1_SOLL_OFFSET                                    | 00089bb8 |       |       |
| K_AVAN1_N_OFF                                          | 00089bba |       |       |
| K_AVAN1_IMPULS_MIN                                     | 00089bbc |       |       |
| K_AVAN1_SOLL_MAX                                       | 00089bbe |       |       |
| K_AVAN1_SOLL_MIN                                       | 00089bc0 |       |       |
| K_AVAN1_SOLL_ERSATZ                                    | 00089bc2 |       |       |
| K_AVAN1_SOLL_DICHT                                     | 00089bc4 |       |       |
| K_AVAN1_T_DRUCKAB                                      | 00089bca |       |       |
| K_AVAN1_T_ENTL                                         | 00089bcc |       |       |
| K_AVAN1_REGLER_TAU                                     | 00089bce |       |       |
| K_AVAN1_XD_REG_MIN                                     | 00089bcf |       |       |
| K_AVAN1_XD_MAX                                         | 00089bd0 |       |       |
| K_AVAN1_ADAP_ANSCHLAG                                  | 00089bd2 |       |       |
| K_AVAN1_ADAP_SOLL_MAX                                  | 00089bd3 |       |       |
| K_AVAN1_CONTROL                                        | 00089bd4 |       |       |
| KL_AVAN1_TOEL_KP                                       | 00089bd6 |       |       |
| KL_AVAN1_SOLL_NOISE                                    | 00089be8 |       |       |
| KF_AVAN1_SOLL                                          | 00089bf4 |       |       |
| KF_AVAN1_SOLL_KATH                                     | 00089d36 |       |       |
| KF_AVAN1_SOLL_DMAX                                     | 00089e78 |       |       |
| K_DKBA_NMAX                                            | 00089eda |       |       |
| KL_DKBA_TRIGGER                                        | 00089edc |       |       |
| KL_DKBA_TMOT                                           | 00089efe |       |       |
| KL_DKBA_AQ_REL                                         | 00089f18 |       |       |
| KF_DKBA_SOFT_RF_N                                      | 00089f32 |       |       |
| KF_DKBA_HARD_RF_N                                      | 00089f64 |       |       |
| KF_RF_N_AQ_REL                                         | 00089f96 |       |       |
| K_NFF_ZYL_ENABLE                                       | 0008a184 |       |       |
| K_NFF_ZYL                                              | 0008a185 |       |       |
| KL_NFF_FENSTER_A                                       | 0008a186 |       |       |
| KL_NFF_FENSTER_E                                       | 0008a1b0 |       |       |
| Unknown_K_???_DAT0008a1da                              | 0008a1da |       |       |
| Unknown_K_???_DAT0008a1dc                              | 0008a1dc |       |       |
| Unknown_K_???_DAT0008a1de                              | 0008a1de |       |       |
| Unknown_K_???_DAT0008a1df                              | 0008a1df |       |       |
| Unknown_K_???_DAT0008a1e0                              | 0008a1e0 |       |       |
| Unknown_K_???_DAT0008a1e2                              | 0008a1e2 |       |       |
| Unknown_KL_???_DAT0008a1e4                             | 0008a1e4 |       |       |
| Unknown_K_???_DAT0008a1fa                              | 0008a1fa |       |       |
| Unknown_K_???_DAT0008a1fc                              | 0008a1fc |       |       |
| Unknown_K_???_DAT0008a1fe                              | 0008a1fe |       |       |
| Unknown_K_???_DAT0008a200                              | 0008a200 |       |       |
| Unknown_K_???_DAT0008a202                              | 0008a202 |       |       |
| Unknown_K_???_DAT0008a204                              | 0008a204 |       |       |
| Unknown_KL_???_DAT0008a206                             | 0008a206 |       |       |
| Unknown_K_???_DAT0008a228                              | 0008a228 |       |       |
| Unknown_K_???_DAT0008a24a                              | 0008a24a |       |       |
| Unknown_K_???_DAT0008a24c                              | 0008a24c |       |       |
| Unknown_K_???_DAT0008a24e                              | 0008a24e |       |       |
| Unknown_K_???_DAT0008a251                              | 0008a251 |       |       |
| Unknown_K_???_DAT0008a252                              | 0008a252 |       |       |
| Unknown_K_???_DAT0008a253                              | 0008a253 |       |       |
| Unknown_K_???_DAT0008a254                              | 0008a254 |       |       |
| Unknown_K_???_DAT0008a255                              | 0008a255 |       |       |
| Unknown_K_???_DAT0008a256                              | 0008a256 |       |       |
| Unknown_K_???_DAT0008a258                              | 0008a258 |       |       |
| Unknown_K_???_DAT0008a259                              | 0008a259 |       |       |
| Unknown_K_???_DAT0008a25a                              | 0008a25a |       |       |
| Unknown_K_???_DAT0008a25c                              | 0008a25c |       |       |
| Unknown_K_???_DAT0008a25e                              | 0008a25e |       |       |
| Unknown_K_???_DAT0008a260                              | 0008a260 |       |       |
| Unknown_K_???_DAT0008a262                              | 0008a262 |       |       |
| Unknown_K_???_DAT0008a263                              | 0008a263 |       |       |
| Unknown_K_???_DAT0008a264                              | 0008a264 |       |       |
| Unknown_K_???_DAT0008a265                              | 0008a265 |       |       |
| K_BA_AKTIV_SCHWELLE                                    | 0008a266 |       |       |
| K_BA_IGN_DECAY_NEG                                     | 0008a267 |       |       |
| K_BA_IGN_DECAY_POS                                     | 0008a268 |       |       |
| K_BA_FAKT_MIN                                          | 0008a26a |       |       |
| K_BA_FAKT_MAX                                          | 0008a26c |       |       |
| K_BA_ZEIT_WIEDEREINSETZEN                              | 0008a26e |       |       |
| KL_BA_DAM_POS                                          | 0008a270 |       |       |
| KF_BA_FAKT_TMOT_TAN                                    | 0008a28a |       |       |
| KL_BA_FAKT_RED_TMOT                                    | 0008a2ec |       |       |
| KL_BA_FAKT_ZEIT                                        | 0008a306 |       |       |
| KL_BA_DAM_NEG                                          | 0008a328 |       |       |
| KF_BA_FAKT_RED_POS_TMOT_N                              | 0008a342 |       |       |
| KF_BA_FAKT_RED_NEG_TMOT_N                              | 0008a374 |       |       |
| KF_BA_FAKT_RF_N                                        | 0008a3a6 |       |       |
| KF_BA_FAKT_RF_N_NEG                                    | 0008a408 |       |       |
| KF_BA_POS_TMOT_N                                       | 0008a46a |       |       |
| KF_BA_NEG_TMOT_N                                       | 0008a49c |       |       |
| KL_BA_AQ_DELTA_NEG                                     | 0008a4ce |       |       |
| KL_BA_AQ_DELTA_POS                                     | 0008a4dc |       |       |
| KL_BA_IGN_NEG_TMOT                                     | 0008a4ea |       |       |
| KL_BA_IGN_RED_NEG_TMOT                                 | 0008a4f4 |       |       |
| KL_BA_IGN_POS_TMOT                                     | 0008a4fe |       |       |
| KL_BA_IGN_RED_POS_TMOT                                 | 0008a508 |       |       |
| K_SMG_TAU_MD_FAHRER                                    | 0008a800 |       |       |
| K_SMG_TAU_DN_FILTER                                    | 0008a801 |       |       |
| K_SMG_TAU_DN_DWF                                       | 0008a802 |       |       |
| K_SMG_TAU_KSCHLUPF                                     | 0008a803 |       |       |
| K_SMG_TAU_AX_BERECH                                    | 0008a804 |       |       |
| K_SMG_TAU_AX_MESS                                      | 0008a805 |       |       |
| K_SMG_TAU_AX_BERG                                      | 0008a806 |       |       |
| K_SMG_TAU_DMD_FAHRER                                   | 0008a807 |       |       |
| K_SMG_TAU_RSCHLUPF                                     | 0008a808 |       |       |
| K_SMG_TAU_DSC_ABS                                      | 0008a809 |       |       |
| K_SMG_J_MOTOR                                          | 0008a80a |       |       |
| K_SMG_R_RAD_DYN                                        | 0008a80c |       |       |
| Unknown_K_SMG_???_DAT_0008a80e                         | 0008a80e |       |       |
| K_SMG_PROG_MIN_ZR                                      | 0008a80f |       |       |
| K_SMG_N_ABRISS_HYS                                     | 0008a810 |       |       |
| Unknown_K_SMG_???_DAT_0008a811                         | 0008a811 |       |       |
| K_SMG_N_NULL                                           | 0008a812 |       |       |
| K_SMG_M_NULL                                           | 0008a813 |       |       |
| Unknown_CSL_Specific_K_SMG_???_DAT0008a814             | 0008a814 |       |       |
| K_SMG_KSCHLUPF_SCHW_AUF                                | 0008a815 |       |       |
| Unknown_K_SMG_???_DAT_0008a816                         | 0008a816 |       |       |
| Unknown_K_SMG_???_DAT_0008a817                         | 0008a817 |       |       |
| Unknown_K_SMG_???_DAT_0008a818                         | 0008a818 |       |       |
| Unknown_K_SMG_???_DAT_0008a819                         | 0008a819 |       |       |
| Unknown_K_SMG_???_DAT_0008a81a                         | 0008a81a |       |       |
| Unknown_K_SMG_???_DAT_0008a81b                         | 0008a81b |       |       |
| Unknown_K_SMG_???_DAT_0008a81c                         | 0008a81c |       |       |
| Unknown_K_SMG_???_DAT_0008a81e                         | 0008a81e |       |       |
| K_SMG_KI_AKS_AY_MAX                                    | 0008a820 |       |       |
| Unknown_K_SMG_???_DAT_0008a821                         | 0008a821 |       |       |
| K_SMG_KI_NEU_AY_MAX                                    | 0008a822 |       |       |
| K_SMG_KI_DELTA_PWG                                     | 0008a823 |       |       |
| Unknown_K_SMG_???_DAT_0008a824                         | 0008a824 |       |       |
| K_SMG_T_KORR_AB_MIN                                    | 0008a825 |       |       |
| Unknown_K_SMG_???_DAT_0008a826                         | 0008a826 |       |       |
| K_SMG_NO_LW_N_SCHW                                     | 0008a828 |       |       |
| K_SMG_TESTMODE                                         | 0008a829 |       |       |
| Unknown_K_SMG_???_DAT_0008a82a                         | 0008a82a |       |       |
| Unknown_K_SMG_???_DAT_0008a82c                         | 0008a82c |       |       |
| K_SMG_MD_FW_SA_D_M                                     | 0008a82e |       |       |
| Unknown_K_SMG_???_DAT_0008a830                         | 0008a830 |       |       |
| Unknown_K_SMG_???_DAT_0008a832                         | 0008a832 |       |       |
| K_SMG_KUPP_M_NORM                                      | 0008a834 |       |       |
| K_SMG_KUPP_DM_MIN                                      | 0008a835 |       |       |
| K_SMG_KUPP_DM_RAB                                      | 0008a836 |       |       |
| K_SMG_KUPP_DM_SOLL_F                                   | 0008a837 |       |       |
| Unknown_K_SMG_???_DAT_0008a838                         | 0008a838 |       |       |
| K_SMG_KUPP_M_MAX_2                                     | 0008a83a |       |       |
| Unknown_K_SMG_???_DAT_0008a83c                         | 0008a83c |       |       |
| Unknown_K_SMG_???_DAT_0008a83d                         | 0008a83d |       |       |
| K_SMG_KUPP_N_KSCHUTZ                                   | 0008a83e |       |       |
| Unknown_K_SMG_???_DAT_0008a840                         | 0008a840 |       |       |
| Unknown_K_SMG_???_DAT_0008a842                         | 0008a842 |       |       |
| Unknown_K_SMG_???_DAT_0008a844                         | 0008a844 |       |       |
| Unknown_K_SMG_???_DAT_0008a846                         | 0008a846 |       |       |
| Unknown_K_SMG_???_DAT_0008a848                         | 0008a848 |       |       |
| Unknown_K_SMG_???_DAT_0008a84a                         | 0008a84a |       |       |
| Unknown_K_SMG_???_DAT_0008a84c                         | 0008a84c |       |       |
| K_SMG_N_ZIEL_OFF_SCH                                   | 0008a84e |       |       |
| Unknown_K_SMG_???_DAT_0008a850                         | 0008a850 |       |       |
| Unknown_K_SMG_???_DAT_0008a852                         | 0008a852 |       |       |
| Unknown_K_SMG_???_DAT_0008a853                         | 0008a853 |       |       |
| K_SMG_DN_ZIEL_OFF_AH                                   | 0008a854 |       |       |
| K_SMG_N_ZIEL_ABWUERG                                   | 0008a855 |       |       |
| Unknown_K_SMG_???_DAT_0008a856                         | 0008a856 |       |       |
| K_SMG_MOT_NL_T_MAX                                     | 0008a858 |       |       |
| Unknown_K_SMG_???_DAT_0008a85a                         | 0008a85a |       |       |
| K_SMG_MOT_NL_DDK_MAX                                   | 0008a85c |       |       |
| K_SMG_MOT_NL_TZ_AB                                     | 0008a85d |       |       |
| Unknown_K_SMG_???_DAT_0008a85e                         | 0008a85e |       |       |
| Unknown_K_SMG_???_DAT_0008a860                         | 0008a860 |       |       |
| Unknown_SMG_DAT_0008a862                               | 0008a862 |       |       |
| Unknown_K_SMG_???_DAT_0008a865                         | 0008a865 |       |       |
| Unknown_K_SMG_???_DAT_0008a866                         | 0008a866 |       |       |
| Unknown_K_SMG_???_DAT_0008a867                         | 0008a867 |       |       |
| K_SMG_MOT_RAB_M_MIN                                    | 0008a86a |       |       |
| K_SMG_MOT_RAB_M_MAX                                    | 0008a86c |       |       |
| K_SMG_MOT_RAB_T_MAX                                    | 0008a86e |       |       |
| K_SMG_MOT_N_REG_P_AH                                   | 0008a870 |       |       |
| K_SMG_MOT_N_REG_P_KH                                   | 0008a871 |       |       |
| K_SMG_MOT_N_REG_I                                      | 0008a872 |       |       |
| K_SMG_MOT_N_REG_I_AH                                   | 0008a873 |       |       |
| K_SMG_MOT_N_REG_I_KH                                   | 0008a874 |       |       |
| K_SMG_MOT_N_REG_I_SCHW                                 | 0008a876 |       |       |
| K_SMG_MOT_N_REG_I_T                                    | 0008a878 |       |       |
| K_SMG_MOT_N_REG_M_STG                                  | 0008a87a |       |       |
| K_SMG_MOT_N_REG_D_MIN                                  | 0008a87c |       |       |
| K_SMG_MOT_N_REG_D_MAX                                  | 0008a87e |       |       |
| K_SMG_MOT_N_REG_M_MAX                                  | 0008a880 |       |       |
| K_SMG_MOT_N_REG_T_MAX                                  | 0008a882 |       |       |
| Unknown_K_SMG_???_DAT_0008a883                         | 0008a883 |       |       |
| K_SMG_MOT_ANF_N_OFF                                    | 0008a884 |       |       |
| K_SMG_MOT_ANF_FW_X                                     | 0008a886 |       |       |
| K_SMG_MOT_ANF_STG_X                                    | 0008a888 |       |       |
| Unknown_K_SMG_???_DAT_0008a88a                         | 0008a88a |       |       |
| Unknown_K_SMG_???_DAT_0008a88c                         | 0008a88c |       |       |
| Unknown_K_SMG_???_DAT_0008a88d                         | 0008a88d |       |       |
| K_SMG_MOT_RS_N_SCHW                                    | 0008a88e |       |       |
| K_SMG_MOT_RS_S_SCHW                                    | 0008a890 |       |       |
| K_SMG_MOT_RS_N_OFF                                     | 0008a892 |       |       |
| K_SMG_MOT_RS_T_LO                                      | 0008a894 |       |       |
| K_SMG_MOT_RS_T_HI                                      | 0008a895 |       |       |
| Unknown_K_SMG_???_DAT_0008a896                         | 0008a896 |       |       |
| Unknown_K_SMG_???_DAT_0008a898                         | 0008a898 |       |       |
| K_SMG_ETA_RES_ANF                                      | 0008a89a |       |       |
| K_SMG_ETA_RES_SCHA                                     | 0008a89b |       |       |
| Unknown_K_SMG_???_DAT_0008a89c                         | 0008a89c |       |       |
| Unknown_K_SMG_???_DAT_0008a89d                         | 0008a89d |       |       |
| K_SMG_ETA_RES_RS                                       | 0008a89e |       |       |
| K_SMG_ETA_RES_MIN                                      | 0008a8a0 |       |       |
| Unknown_K_SMG_???_DAT_0008a8a2                         | 0008a8a2 |       |       |
| K_SMG_BERG_V_MIN_SCHW                                  | 0008a8a3 |       |       |
| K_SMG_BERG_V_MAX_SCHW                                  | 0008a8a4 |       |       |
| K_SMG_BERG_MD_KW_SCHW                                  | 0008a8a5 |       |       |
| K_SMG_ADAPT_SP_TOEL                                    | 0008a8a6 |       |       |
| K_SMG_ADAPT_SP_DMD_FW                                  | 0008a8a8 |       |       |
| K_SMG_ADAPT_SP_DM_MAX                                  | 0008a8aa |       |       |
| K_SMG_SK_RSCHLUPF_MAX                                  | 0008a8ac |       |       |
| K_SMG_SK_N_GETR_DELTA                                  | 0008a8ad |       |       |
| K_SMG_SK_N_GETR_T_MAX                                  | 0008a8ae |       |       |
| K_SMG_SK_N_ZIEL_DELTA                                  | 0008a8af |       |       |
| K_SMG_SK_N_ZIEL_T_MAX                                  | 0008a8b0 |       |       |
| K_SMG_SK_N_BER_DELTA                                   | 0008a8b1 |       |       |
| K_SMG_SK_N_BER_T_MAX                                   | 0008a8b2 |       |       |
| K_SMG_SK_N_MAX_EKR                                     | 0008a8b3 |       |       |
| K_SMG_SK_N_MAX_T_EKR                                   | 0008a8b4 |       |       |
| K_SMG_SK_MD_CHK_MAX                                    | 0008a8b6 |       |       |
| Unknown_K_SMG_???_DAT0008a8b8                          | 0008a8b8 |       |       |
| Unknown_K_SMG_???_DAT_0008a8ba                         | 0008a8ba |       |       |
| K_SMG_SK_M_OFF_ST_1                                    | 0008a8bc |       |       |
| K_SMG_SK_M_OFF_ST_2                                    | 0008a8bd |       |       |
| K_SMG_SK_M_OFF_ST_3                                    | 0008a8be |       |       |
| K_SMG_DWF_N_MIN_RS                                     | 0008a8c0 |       |       |
| K_SMG_DWF_AX_VORWARN                                   | 0008a8c2 |       |       |
| K_SMG_DWF_AX_FLASH                                     | 0008a8c3 |       |       |
| Unknown_K_SMG_???_DAT_0008a8c4                         | 0008a8c4 |       |       |
| K_SMG_DWF_N_VORWARN                                    | 0008a8c5 |       |       |
| K_SMG_DWF_T_VORWARN                                    | 0008a8c6 |       |       |
| K_SMG_DWF_T_VOR_HYS                                    | 0008a8c7 |       |       |
| K_SMG_DWF_N_VOR_HYS                                    | 0008a8c8 |       |       |
| K_SMG_DWF_T_FLASH                                      | 0008a8c9 |       |       |
| K_SMG_DWF_DT_FLASH                                     | 0008a8ca |       |       |
| K_SMG_DWF_CFG_HS                                       | 0008a8cb |       |       |
| K_SMG_I_HA                                             | 0008a8cc |       |       |
| K_SMG_I_GANG_1                                         | 0008a8cd |       |       |
| Unknown_KL_SMG_???_DAT0008a0d4                         | 0008a8d4 |       |       |
| Unknown_KL_SMG_???_DAT0008a8e2                         | 0008a8e2 |       |       |
| KL_SMG_T_KORR_AB                                       | 0008a8f0 |       |       |
| KL_SMG_N_ABRISS_SCHW                                   | 0008a8fe |       |       |
| KL_SMG_FW_REL_VIRT                                     | 0008a908 |       |       |
| KL_SMG_KI_DAY_MAX                                      | 0008a910 |       |       |
| Unknown_KL_SMG_???_DAT0008a918                         | 0008a918 |       |       |
| KL_SMG_KUPP_M_AB_ZH                                    | 0008a926 |       |       |
| KL_SMG_KUPP_M_AB_ZR                                    | 0008a938 |       |       |
| KL_SMG_KUPP_M_AB_SH                                    | 0008a94a |       |       |
| KL_SMG_KUPP_M_AB_SR_                                   | 0008a95c |       |       |
| Unknown_KL_SMG_???_DAT_0008a96e                        | 0008a96e |       |       |
| KL_SMG_KUPP_M_AUF_Z1                                   | 0008a97c |       |       |
| KL_SMG_KUPP_M_AUF_S1                                   | 0008a98e |       |       |
| Unknown_KL_SMG_???_DAT0008a9a0                         | 0008a9a0 |       |       |
| Unknown_KL_SMG_???_DAT_0008a9aa                        | 0008a9aa |       |       |
| Unknown_KL_SMG_???_DAT_0008a9b4                        | 0008a9b4 |       |       |
| Unknown_KL_SMG_???_DAT_0008a9be                        | 0008a9be |       |       |
| KL_SMG_KUPP_M_AB_OFF                                   | 0008a9cc |       |       |
| Unknown_KL_SMG_???_DAT_0008a9da                        | 0008a9da |       |       |
| KL_SMG_MOT_M_AB_SR                                     | 0008aa1e |       |       |
| KL_SMG_KUPP_M_AB_OFF                                   | 0008aa30 |       |       |
| KL_SMG_N_ZIEL_OFF_MA                                   | 0008aa3a |       |       |
| Unknown_KL_SMG_???_DAT_0008aa44                        | 0008aa44 |       |       |
| Unknown_KL_SMG_???_DAT_0008aa52                        | 0008aa52 |       |       |
| KL_SMG_MOT_N_REG_P_K                                   | 0008aa60 |       |       |
| KL_SMG_MOT_N_REG_P_U                                   | 0008aa6e |       |       |
| KL_SMG_MOT_N_REG_P_D                                   | 0008aa7c |       |       |
| KL_SMG_MOT_N_REG_D_U                                   | 0008aa8a |       |       |
| KL_SMG_MOT_N_REG_D_D                                   | 0008aa98 |       |       |
| KL_SMG_MOT_DN_SOLL                                     | 0008aaa6 |       |       |
| KL_SMG_MOT_DN_REG_P                                    | 0008aac0 |       |       |
| KL_SMG_MOT_J_MOTOR                                     | 0008aaca |       |       |
| Unknown_SMG_KL_MOT_M_VOR_AUFDAT_???_0008aad2           | 0008aad2 |       |       |
| Unknown_KL_SMG_???_DAT_0008aadc                        | 0008aadc |       |       |
| Unknown_KL_SMG_???_DAT_0008aae4                        | 0008aae4 |       |       |
| KL_SMG_N_ZIEL_OFF_AH                                   | 0008aaf6 |       |       |
| KL_SMG_MOT_M_MAX_AH                                    | 0008aafe |       |       |
| KL_SMG_PROG_MAX_TOEL                                   | 0008ab06 |       |       |
| KL_SMG_PROG_MIN_BERG                                   | 0008ab10 |       |       |
| KL_SMG_MOT_ANF_M_RAM                                   | 0008ab1a |       |       |
| KF_SMG_KI_AB_K                                         | 0008ab22 |       |       |
| KF_SMG_KI_AB_S                                         | 0008ab62 |       |       |
| KF_SMG_KI_SCHA_K                                       | 0008aba2 |       |       |
| KF_SMG_KI_SCHA_SCH_K                                   | 0008abe2 |       |       |
| KF_SMG_KI_AUF_K                                        | 0008ac22 |       |       |
| KF_SMG_KI_AUF_SCH_K                                    | 0008ac62 |       |       |
| KF_SMG_KI_AB_SCH_S                                     | 0008aca2 |       |       |
| KF_SMG_KI_AB_SCH_K                                     | 0008acc6 |       |       |
| KF_SMG_KI_SCHA_SCH_S                                   | 0008acea |       |       |
| KF_SMG_KI_SCHA_SCH_K                                   | 0008ad0e |       |       |
| KF_SMG_KI_AUF_SCH_S                                    | 0008ad32 |       |       |
| KF_SMG_KI_AUF_SCH_K                                    | 0008ad56 |       |       |
| KF_SMG_T_ABREGEL                                       | 0008ad7a |       |       |
| KF_SMG_T_AUFREGEL                                      | 0008adca |       |       |
| KF_SMG_BW_NULL                                         | 0008ae1a |       |       |
| KF_SMG_N_ZIEL_OFF_K                                    | 0008ae4c |       |       |
| KF_SMG_N_ZIEL_OFF_S                                    | 0008ae70 |       |       |
| KF_SMG_SK_M_OFF_ST_0                                   | 0008ae94 |       |       |
| Unknown_KF_SMG_???_DAT_0008aeb4                        | 0008aeb4 |       |       |
| K_LU_CFG                                               | 0008b00c |       |       |
| K_LU_N_MIN                                             | 0008b00e |       |       |
| K_LU_START_DELAY                                       | 0008b010 |       |       |
| K_LU_SCHW_ANH                                          | 0008b012 |       |       |
| K_LU_SCHW_EV_ERR                                       | 0008b013 |       |       |
| K_LU_SA_DELAY                                          | 0008b014 |       |       |
| K_LU_KKOS_DELAY                                        | 0008b015 |       |       |
| K_LU_KUPPL_DELAY                                       | 0008b016 |       |       |
| K_LU_AUSKUPPL_DELAY                                    | 0008b017 |       |       |
| K_LU_SWE_DELAY                                         | 0008b018 |       |       |
| K_LU_MD_DELAY                                          | 0008b019 |       |       |
| K_LU_TZ_DELAY                                          | 0008b01a |       |       |
| K_LU_TZ_DELTA                                          | 0008b01c |       |       |
| K_LU_ACT_N_MIN                                         | 0008b01e |       |       |
| K_LU_ACT_N_MAX                                         | 0008b020 |       |       |
| K_LU_ADAP_DELAY                                        | 0008b022 |       |       |
| K_LU_ADAP_N_MIN                                        | 0008b024 |       |       |
| K_LU_ADAP_N_MAX                                        | 0008b026 |       |       |
| K_LU_ADAP_GANG_MIN                                     | 0008b028 |       |       |
| K_LU_ADAP_LIMIT                                        | 0008b02a |       |       |
| K_LU_ADAP_ENDE                                         | 0008b02c |       |       |
| KL_LU_START_DLY                                        | 0008b02e |       |       |
| KL_LU_START_TRIG_OFF                                   | 0008b036 |       |       |
| KL_LU_SCHW_KATH                                        | 0008b03e |       |       |
| KL_LU_ADAP_FILT                                        | 0008b046 |       |       |
| KL_LU_FAKT_1                                           | 0008b054 |       |       |
| KL_LU_FAKT_2                                           | 0008b066 |       |       |
| KL_LU_FAKT_3                                           | 0008b078 |       |       |
| KL_LU_FAKT_4                                           | 0008b08a |       |       |
| KL_LU_FAKT_5                                           | 0008b09c |       |       |
| KL_LU_FAKT_6                                           | 0008b0ae |       |       |
| KL_LU_FAKT_KRU                                         | 0008b0c0 |       |       |
| KL_LU_FILT_KRU                                         | 0008b0d2 |       |       |
| KL_LU_SCHW_TMOT                                        | 0008b0e4 |       |       |
| KL_LU_RF_MIN                                           | 0008b0f2 |       |       |
| KL_LU_MD_DELTA_POS                                     | 0008b114 |       |       |
| KL_LU_MD_DELTA_NEG                                     | 0008b136 |       |       |
| KF_LU_OFFS_1                                           | 0008b158 |       |       |
| KF_LU_OFFS_2                                           | 0008b1ea |       |       |
| KF_LU_OFFS_3                                           | 0008b27c |       |       |
| KF_LU_OFFS_4                                           | 0008b30e |       |       |
| KF_LU_OFFS_5                                           | 0008b3a0 |       |       |
| KF_LU_OFFS_6                                           | 0008b432 |       |       |
| KF_LU_SCHWELLE                                         | 0008b4c4 |       |       |
| K_AUSS_CFG                                             | 0008b58a |       |       |
| K_AUSS_KS                                              | 0008b58c |       |       |
| K_AUSS_ABG1                                            | 0008b58e |       |       |
| K_AUSS_ABG                                             | 0008b58f |       |       |
| K_AUSS_RATE_ABG_ZYL                                    | 0008b590 |       |       |
| K_AUSS_ANZ_ZYL_OFF                                     | 0008b591 |       |       |
| K_AUSS_ANZ_SA                                          | 0008b592 |       |       |
| K_AUSS_SA_TMIN                                         | 0008b593 |       |       |
| KL_AUSS_WICHT_TKAT                                     | 0008b594 |       |       |
| KF_AUSS_WICHT_KS                                       | 0008b59e |       |       |
| K_MCSFLA_CONTROL_S                                     | 0008b5d0 |       |       |
| K_SK_HW_AD_DELTA_MAX                                   | 0008b5d2 |       |       |
| K_SK_HW_AD_STAT_ZAEHLER                                | 0008b5d3 |       |       |
| K_SK_HW_AD_ED_ZAEHLER                                  | 0008b5d4 |       |       |
| K_SK_HW_AD_STAT                                        | 0008b5d5 |       |       |
| K_SK_CONTROL_S                                         | 0008b5d6 |       |       |
| K_SK_UEBERGANG2_S                                      | 0008b5d7 |       |       |
| K_SK_UEBERGANG3_S                                      | 0008b5d8 |       |       |
| K_SK_UEBERGANG4_S                                      | 0008b5d9 |       |       |
| K_SK_TR_MAX                                            | 0008b5da |       |       |
| K_SKS_IPK_TIMEOUT                                      | 0008b5db |       |       |
| KF_SK_TR_UW_S                                          | 0008b5dc |       |       |
| KF_SK_TR_SB_S                                          | 0008b60e |       |       |
| KL_SK_TR_SW_S                                          | 0008b628 |       |       |
| KL_SK_TR_UB_S                                          | 0008b63a |       |       |
| K_SK_FGR_BLS_CNT                                       | 0008b644 |       |       |
| K_MD_TZ_CONTROL                                        | 0008b800 |       |       |
| K_MD_BEZUG_ZW                                          | 0008b801 |       |       |
| K_MD_KR_CONTROL                                        | 0008b802 |       |       |
| K_MD_ETA_STAT_TAU                                      | 0008b803 |       |       |
| K_MD_ETA_EINGRIFF                                      | 0008b804 |       |       |
| KF_MD_POLYNOM_A                                        | 0008b806 |       |       |
| KF_MD_POLYNOM_B                                        | 0008b9f4 |       |       |
| K_MD_POLYNOM_A_LL                                      | 0008ba3a |       |       |
| K_MD_POLYNOM_B_LL                                      | 0008ba3c |       |       |
| K_MD_TZMIN_HYS                                         | 0008ba3e |       |       |
| KF_MD_ZW_OPT                                           | 0008ba40 |       |       |
| KL_MD_ZW_OPT_LL                                        | 0008bc2e |       |       |
| KL_MD_ZW_TMOT                                          | 0008bc48 |       |       |
| KF_MD_LAMBDA                                           | 0008bc62 |       |       |
| KL_MD_ZW_LA                                            | 0008bc9c |       |       |
| K_MD_SK_ETA_MIN                                        | 0008bcb6 |       |       |
| K_MD_SK_TIRED_MIN                                      | 0008bcb8 |       |       |
| K_MD_SK_TIRED_HYS                                      | 0008bcba |       |       |
| K_TEFC_CFG                                             | 0008c000 |       |       |
| K_TEFC_DELAY                                           | 0008c002 |       |       |
| K_TEFC_N_MIN                                           | 0008c004 |       |       |
| K_TEFC_N_MAX                                           | 0008c005 |       |       |
| K_TEFC_RF_MIN                                          | 0008c006 |       |       |
| K_TEFC_RF_MAX                                          | 0008c007 |       |       |
| K_TEFC_TEA_DELAY                                       | 0008c008 |       |       |
| K_TEFC_TEA_MAX                                         | 0008c00a |       |       |
| K_TEFC_TEA_OK                                          | 0008c00c |       |       |
| K_TEFC_TEA_ANZ                                         | 0008c00d |       |       |
| K_TEFC_UB_DELTA                                        | 0008c00e |       |       |
| K_TEFC_TOEL_MIN                                        | 0008c00f |       |       |
| K_TEFC_LRW_DELTA                                       | 0008c010 |       |       |
| K_TEFC_LL_ML_MAX                                       | 0008c012 |       |       |
| K_TEFC_LL_DELAY                                        | 0008c013 |       |       |
| K_TEFC_LL_KKOS_EIN_MIN                                 | 0008c014 |       |       |
| K_TEFC_LL_KKOS_AUS_MAX                                 | 0008c016 |       |       |
| K_TEFC_RAMPE                                           | 0008c018 |       |       |
| K_TEFC_RAMPE_ABBRUCH                                   | 0008c01a |       |       |
| K_TEFC_TETV_MAX                                        | 0008c01c |       |       |
| K_TEFC_LL_DAUER                                        | 0008c01e |       |       |
| K_TEFC_LL_DELTA                                        | 0008c01f |       |       |
| K_TEFC_LL_ZU_DELTA                                     | 0008c020 |       |       |
| K_TEFC_LL_OK                                           | 0008c021 |       |       |
| K_TEFC_LL_ANZ                                          | 0008c022 |       |       |
| K_LDP_CFG                                              | 0008c024 |       |       |
| K_LDP_2_STABIL                                         | 0008c025 |       |       |
| K_LDP_ANZ_FAHRTEN                                      | 0008c026 |       |       |
| K_LDP_GROB_OHNE_FEIN                                   | 0008c027 |       |       |
| K_LDP_ANZ_DECKEL                                       | 0008c028 |       |       |
| K_LDP_ANZ_DECKEL_LECK                                  | 0008c029 |       |       |
| K_LDP_ABBR_FEIN                                        | 0008c02a |       |       |
| K_LDP_ABBR_FEUCHT_MAX                                  | 0008c02b |       |       |
| K_LDP_ABBR_FEUCHT_HEIZ                                 | 0008c02c |       |       |
| K_LDP_I_DT2_FILT                                       | 0008c02e |       |       |
| K_LDP_I_FAKT_CCDECKEL                                  | 0008c030 |       |       |
| K_LDP_I_FAKT_GROB                                      | 0008c031 |       |       |
| K_LDP_DI_STABIL                                        | 0008c032 |       |       |
| K_LDP_DI_BETANK                                        | 0008c034 |       |       |
| K_LDP_DI_DECKEL                                        | 0008c036 |       |       |
| K_LDP_I_FAKT_P                                         | 0008c038 |       |       |
| K_LDP_I_REF_MIN                                        | 0008c03a |       |       |
| K_LDP_I_REF_MAX                                        | 0008c03c |       |       |
| K_LDP_I_REF_DIFF                                       | 0008c03e |       |       |
| K_LDP_I_REF_1_2_DIFF                                   | 0008c040 |       |       |
| K_LDP_T_ABSTELL                                        | 0008c042 |       |       |
| K_LDP_T_ML_MIN                                         | 0008c044 |       |       |
| K_LDP_T_DECKEL_ML_MIN                                  | 0008c046 |       |       |
| K_LDP_T_START_DLY                                      | 0008c048 |       |       |
| K_LDP_T_AY_DLY                                         | 0008c049 |       |       |
| K_LDP_T_FEUCHT_DLY                                     | 0008c04a |       |       |
| K_LDP_T_REF                                            | 0008c04c |       |       |
| K_LDP_T_VENT_CHK                                       | 0008c04d |       |       |
| K_LDP_T_MESS_GES                                       | 0008c04e |       |       |
| K_LDP_T_CC_DAUER                                       | 0008c050 |       |       |
| K_LDP_T_VENT_UM                                        | 0008c052 |       |       |
| K_LDP_T_KURZSCHL                                       | 0008c053 |       |       |
| K_LDP_DU_MAX                                           | 0008c054 |       |       |
| K_LDP_UB_MAX                                           | 0008c055 |       |       |
| K_LDP_UB_MIN                                           | 0008c056 |       |       |
| K_LDP_TEMP_MAX                                         | 0008c057 |       |       |
| K_LDP_TEMP_MIN                                         | 0008c058 |       |       |
| K_LDP_TEMP_DECKEL_MAX                                  | 0008c059 |       |       |
| K_LDP_TEMP_DECKEL_MIN                                  | 0008c05a |       |       |
| K_LDP_TEMP_VENT_MIN                                    | 0008c05b |       |       |
| K_LDP_TEMP_START_MIN                                   | 0008c05c |       |       |
| K_LDP_V_MIN                                            | 0008c05d |       |       |
| K_LDP_I_KURZSCHL                                       | 0008c05e |       |       |
| K_LDP_TP_I_ROH                                         | 0008c060 |       |       |
| K_LDP_TP_UB                                            | 0008c061 |       |       |
| K_LDP_TP_I_BEG                                         | 0008c062 |       |       |
| K_LDP_TP_I                                             | 0008c064 |       |       |
| K_LDP_TP_I_TANK                                        | 0008c066 |       |       |
| K_LDP_FST_MAX                                          | 0008c068 |       |       |
| K_LDP_FST_MIN                                          | 0008c069 |       |       |
| K_LDP_FST_DECKEL_MAX                                   | 0008c06a |       |       |
| K_LDP_P_MIN                                            | 0008c06b |       |       |
| K_LDP_AY_MAX                                           | 0008c06c |       |       |
| K_LDP_FAKT_T_DECKEL                                    | 0008c06d |       |       |
| K_LDP_DI_DU                                            | 0008c06e |       |       |
| KL_LDP_T_GROB                                          | 0008c070 |       |       |
| KL_LDP_T_FEIN_MIN                                      | 0008c07e |       |       |
| KL_LDP_T_STABIL                                        | 0008c08c |       |       |
| KL_LDP_HOEHE_KORR                                      | 0008c09a |       |       |
| KL_LDP_I_REF_KORR                                      | 0008c0a0 |       |       |
| KL_LDP_KORR_FAKT                                       | 0008c0a8 |       |       |
| KL_LDP_FST_MAX_STAND                                   | 0008c0be |       |       |
| K_ELU_TAN_ECKERT                                       | 0008c0c8 |       |       |
| K_ELU_N_ECKERT                                         | 0008c0c9 |       |       |
| K_ELU_DIAG_V_E36_7                                     | 0008c0ca |       |       |
| K_ELU_DIAG_TMOT_E36_7                                  | 0008c0cb |       |       |
| K_ELU_TMOT_E36_7                                       | 0008c0cc |       |       |
| K_ELU_TMOT_HYS_E36_7                                   | 0008c0cd |       |       |
| K_ELU_V_E36_7                                          | 0008c0ce |       |       |
| K_ELU_V_HYS_E36_7                                      | 0008c0cf |       |       |
| K_ELU_HYS_SCHLEPP                                      | 0008c0d0 |       |       |
| K_ELU_TKA_TMOT_DIFF                                    | 0008c0d1 |       |       |
| K_ELU_PWM_MIN                                          | 0008c0d2 |       |       |
| K_ELU_PWM_MAX                                          | 0008c0d3 |       |       |
| K_ELU_PWM_AUS                                          | 0008c0d4 |       |       |
| K_ELU_PWM_TAU                                          | 0008c0d5 |       |       |
| K_ELU_START_TIME                                       | 0008c0d6 |       |       |
| K_ELU_UB_NORM                                          | 0008c0d7 |       |       |
| K_ELU_UB_ED                                            | 0008c0d8 |       |       |
| K_ELU_TAN                                              | 0008c0d9 |       |       |
| K_ELU_TAN_HYS                                          | 0008c0da |       |       |
| K_ELU_TAN_DREH                                         | 0008c0db |       |       |
| K_ELU_KKOS_ERSATZ                                      | 0008c0dc |       |       |
| K_ELU_DIAG_OP_BEGIN                                    | 0008c0dd |       |       |
| K_ELU_DIAG_OP_ANSTEUER                                 | 0008c0de |       |       |
| K_ELU_DIAG_OP_ABTAST                                   | 0008c0df |       |       |
| K_ELU_DIAG_OP_WAIT                                     | 0008c0e0 |       |       |
| K_ELU_DIAG_OP_PWM                                      | 0008c0e1 |       |       |
| K_ELU_DIAG_FENSTER                                     | 0008c0e2 |       |       |
| K_ELU_DIAG_V                                           | 0008c0e3 |       |       |
| K_ELU_KKOS                                             | 0008c0e4 |       |       |
| KL_ELU_TKA                                             | 0008c0f4 |       |       |
| KL_ELU_V                                               | 0008c102 |       |       |
| K_EKP_PERIOD                                           | 0008c110 |       |       |
| K_EKP_LOWTIME_MIN                                      | 0008c112 |       |       |
| K_EKP_U_SH_TO_GND                                      | 0008c113 |       |       |
| K_EKP_U_OPEN_LOAD                                      | 0008c114 |       |       |
| K_EKP_U_UNPLAUSIBEL                                    | 0008c115 |       |       |
| K_EKP_CRASH                                            | 0008c116 |       |       |
| K_EKP_START_ENDE                                       | 0008c117 |       |       |
| K_EKP_TMOT_MIN                                         | 0008c118 |       |       |
| K_EKP_TAN_MIN                                          | 0008c119 |       |       |
| KF_EKP_TV                                              | 0008c11a |       |       |
| KL_EKP_UB_KORR                                         | 0008c14c |       |       |
| K_LA_TMOT_UNTER_SCH                                    | 0008c800 |       |       |
| K_LA_TMOT_OBER_SCH                                     | 0008c801 |       |       |
| K_LA_FREIGABE                                          | 0008c802 |       |       |
| K_LA_TMOT_SCHWELLE                                     | 0008c803 |       |       |
| K_LA_T_RF                                              | 0008c804 |       |       |
| K_LA_N_VL                                              | 0008c806 |       |       |
| K_LA_UF                                                | 0008c808 |       |       |
| K_LA_UM                                                | 0008c80a |       |       |
| K_LA_T_EIN                                             | 0008c80c |       |       |
| K_LA_T_AUS                                             | 0008c80e |       |       |
| K_LASN_TAU                                             | 0008c810 |       |       |
| K_LA_LASV_TEMP                                         | 0008c812 |       |       |
| K_LA_LSHV_T                                            | 0008c814 |       |       |
| K_LAS_NP                                               | 0008c816 |       |       |
| K_LAS_M                                                | 0008c818 |       |       |
| K_LA_FMAX                                              | 0008c81a |       |       |
| K_LA_FMIN                                              | 0008c81c |       |       |
| K_LAS_R_FETT                                           | 0008c820 |       |       |
| K_LAS_R_MAGER                                          | 0008c822 |       |       |
| K_LAA_TMOT_MIN                                         | 0008c824 |       |       |
| K_LAA_TMOT_MAX                                         | 0008c825 |       |       |
| K_LAA_TAN                                              | 0008c826 |       |       |
| K_LAA_TAU                                              | 0008c828 |       |       |
| K_LAA_FMAX                                             | 0008c82a |       |       |
| K_LAA_FMIN                                             | 0008c82c |       |       |
| K_LAA_ML_SO1                                           | 0008c82e |       |       |
| K_LAA_ML_SU2                                           | 0008c830 |       |       |
| K_LAA_N_SO1                                            | 0008c832 |       |       |
| K_LAA_RF_SU2                                           | 0008c834 |       |       |
| K_LAA_TAU1                                             | 0008c836 |       |       |
| K_LAA_TAU2                                             | 0008c838 |       |       |
| K_LAA_T_US                                             | 0008c83a |       |       |
| K_LAA_OFFSET_MAX                                       | 0008c83c |       |       |
| K_LAA_OFFSET_MIN                                       | 0008c83e |       |       |
| K_LAA_V                                                | 0008c840 |       |       |
| K_LAA_N_NORM                                           | 0008c841 |       |       |
| K_LAA_N_NORM_MIN                                       | 0008c842 |       |       |
| K_LA_TI_MIN                                            | 0008c844 |       |       |
| K_LAA_OFFSET_O                                         | 0008c846 |       |       |
| K_LAA_OFFSET_U                                         | 0008c848 |       |       |
| K_LAA_F_O                                              | 0008c84a |       |       |
| K_LAA_F_U                                              | 0008c84c |       |       |
| K_LA_BA_OFF_POS                                        | 0008c84e |       |       |
| K_LA_BA_OFF_NEG                                        | 0008c850 |       |       |
| K_LA_TMOT_KS_MIN                                       | 0008c852 |       |       |
| K_LA_TMOT_KS_MAX                                       | 0008c853 |       |       |
| K_LA_TMOT_HS_MIN                                       | 0008c854 |       |       |
| K_LA_TMOT_HS_MAX                                       | 0008c855 |       |       |
| K_LA_TV_OF_TML                                         | 0008c856 |       |       |
| K_LA_DELTA_DYN                                         | 0008c858 |       |       |
| K_LA_T_DYN                                             | 0008c85a |       |       |
| K_LA_USV_GMW_N_MAX                                     | 0008c85c |       |       |
| K_LA_USV_GMW_RF_MIN                                    | 0008c85e |       |       |
| K_LA_USV_GMW_RF_MAX                                    | 0008c860 |       |       |
| K_LA_USV_GMW_TAU                                       | 0008c862 |       |       |
| K_LA_USV_GMW_HYS                                       | 0008c864 |       |       |
| K_LA_USV_GMW_MAX_INI                                   | 0008c866 |       |       |
| K_LA_USV_GMW_MIN_INI                                   | 0008c868 |       |       |
| K_LA_GRENZ_INI                                         | 0008c86a |       |       |
| K_LA_USV_HUB_DIAG                                      | 0008c86c |       |       |
| K_LA_USV_HUB_P_SPR                                     | 0008c86e |       |       |
| K_KSD_N_MIN                                            | 0008c870 |       |       |
| K_KSD_N_MAX                                            | 0008c872 |       |       |
| K_KSD_RF_MIN                                           | 0008c874 |       |       |
| K_KSD_RF_MAX                                           | 0008c876 |       |       |
| K_KSD_P_SPR                                            | 0008c878 |       |       |
| K_KSD_TMOT_MIN                                         | 0008c879 |       |       |
| K_KSD_TMOT_MAX                                         | 0008c87a |       |       |
| K_KSD_TAN                                              | 0008c87b |       |       |
| K_KSD_V                                                | 0008c87c |       |       |
| K_KSD_LL_LAM_MAX                                       | 0008c87e |       |       |
| K_KSD_LL_LAM_MIN                                       | 0008c880 |       |       |
| K_KSD_TL_LAM_MAX                                       | 0008c882 |       |       |
| K_KSD_TL_LAM_MIN                                       | 0008c884 |       |       |
| K_KSD_DIAG_T                                           | 0008c886 |       |       |
| K_KSD_LL_MIN_T                                         | 0008c888 |       |       |
| K_KSD_LL_MAX_T                                         | 0008c88a |       |       |
| K_KSD_TL_MIN_T                                         | 0008c88c |       |       |
| K_KSD_TL_MAX_T                                         | 0008c88e |       |       |
| K_KSD_OEL_SPERR_MAX                                    | 0008c890 |       |       |
| K_LA_USV_KATS                                          | 0008c892 |       |       |
| K_LA_USN_KATS                                          | 0008c894 |       |       |
| K_LAS_KATS_TEMP                                        | 0008c896 |       |       |
| KL_LA_N                                                | 0008c898 |       |       |
| KL_LA_RESET_TAN                                        | 0008c8b6 |       |       |
| KL_LAA_N                                               | 0008c8c8 |       |       |
| KL_LA_TV_OF_KS_TML                                     | 0008c8de |       |       |
| KL_KSD_T_MOT                                           | 0008c8f0 |       |       |
| KL_KSD_OEL_INC                                         | 0008c8fe |       |       |
| KL_KSD_OEL_DEC                                         | 0008c908 |       |       |
| KL_LA_TV_OF_HS_TML                                     | 0008c912 |       |       |
| KF_LA_KP_POS                                           | 0008c924 |       |       |
| KF_LA_KP_NEG                                           | 0008c962 |       |       |
| KF_LA_KI_POS                                           | 0008c9a0 |       |       |
| KF_LA_KI_NEG                                           | 0008c9de |       |       |
| KF_LA_TV                                               | 0008ca1c |       |       |
| KF_LASV_TAU                                            | 0008ca4c |       |       |
| K_LASV_T_MAX                                           | 0008ca7e |       |       |
| K_LASV_T_ERW_MAX                                       | 0008ca80 |       |       |
| K_LASV_T_MIN                                           | 0008ca82 |       |       |
| K_LASV_T_GND                                           | 0008ca84 |       |       |
| K_LASV_T_OL                                            | 0008ca86 |       |       |
| K_LASV_T_ERW_OL                                        | 0008ca88 |       |       |
| K_LAS_FMAX                                             | 0008ca8a |       |       |
| K_LAS_TEMP                                             | 0008ca8c |       |       |
| K_LA_T_FMIN                                            | 0008ca8e |       |       |
| K_LA_T_FMAX                                            | 0008ca90 |       |       |
| K_LAS_UMAX                                             | 0008ca92 |       |       |
| K_LAS_UMIN                                             | 0008ca94 |       |       |
| K_LSHV_T_AKTIV                                         | 0008ca96 |       |       |
| K_LSHN_T_AKTIV                                         | 0008ca98 |       |       |
| K_LASN_T_MAX                                           | 0008ca9a |       |       |
| K_LASN_T_OL                                            | 0008ca9c |       |       |
| K_LASN_T_GND                                           | 0008ca9e |       |       |
| K_LAS_N_DIAG_SCHW                                      | 0008caa0 |       |       |
| K_LAS_RF_DIAG_SCHW                                     | 0008caa2 |       |       |
| K_LAS_T_STAB                                           | 0008caa4 |       |       |
| K_LAS_TABG                                             | 0008caa6 |       |       |
| K_LSH_UB_MAX                                           | 0008caa8 |       |       |
| K_LSH_RF_HYS                                           | 0008caaa |       |       |
| K_LSH_TABG_MAX                                         | 0008caac |       |       |
| K_LSH_TKAT_MAX                                         | 0008caae |       |       |
| K_LSH_TAUP                                             | 0008cab0 |       |       |
| KL_LSHV_T_EIN                                          | 0008cab2 |       |       |
| KL_LSHN_T_EIN                                          | 0008caba |       |       |
| KL_LSH_RF_AUS                                          | 0008cac2 |       |       |
| KL_LSHV_UB_TA                                          | 0008cad8 |       |       |
| KL_LSHN_UB_TA                                          | 0008cae2 |       |       |
| K_LSH_TAUP_T                                           | 0008caec |       |       |
| K_LSHV1_DIAG_RU                                        | 0008caee |       |       |
| K_LSHV2_DIAG_RU                                        | 0008caf0 |       |       |
| K_LSHN1_DIAG_RU                                        | 0008caf2 |       |       |
| K_LSHN2_DIAG_RU                                        | 0008caf4 |       |       |
| K_LSHV1_DIAG_RO                                        | 0008caf6 |       |       |
| K_LSHV2_DIAG_RO                                        | 0008caf8 |       |       |
| K_LSHN1_DIAG_RO                                        | 0008cafa |       |       |
| K_LSHN2_DIAG_RO                                        | 0008cafc |       |       |
| K_LSH_R_TAU                                            | 0008cafe |       |       |
| KL_LA_SOND_TEMP                                        | 0008cb00 |       |       |
| K_LANK_KA_US                                           | 0008cb22 |       |       |
| K_LA_KA_SA_T                                           | 0008cb24 |       |       |
| K_LA_KA_ML_MIN                                         | 0008cb26 |       |       |
| K_LA_KA_ML_MAX                                         | 0008cb28 |       |       |
| K_LA_OBD_FREIGABE                                      | 0008cb2a |       |       |
| K_LA_ALT_TV_MIN                                        | 0008cb2c |       |       |
| K_LA_ALT_TV_MAX                                        | 0008cb2e |       |       |
| K_LA_ALT_TV_MAX_COUNT                                  | 0008cb30 |       |       |
| K_LA_ALT_TV_MIN_COUNT                                  | 0008cb31 |       |       |
| K_LA_ALT_TV_INC                                        | 0008cb32 |       |       |
| K_LA_ALT_TV_DEC                                        | 0008cb33 |       |       |
| K_LA_ALT_P_TEMP                                        | 0008cb34 |       |       |
| K_LA_ALT_P_TAU                                         | 0008cb36 |       |       |
| K_LA_ALT_P_VERZ_T                                      | 0008cb38 |       |       |
| K_LA_ALT_P_N_MIN                                       | 0008cb3a |       |       |
| K_LA_ALT_P_N_MAX                                       | 0008cb3c |       |       |
| K_LA_ALT_P_RF_MIN                                      | 0008cb3e |       |       |
| K_LA_ALT_P_RF_MAX                                      | 0008cb40 |       |       |
| K_LA_ALT_P_ANZ_SPR                                     | 0008cb42 |       |       |
| K_LA_ALT_P_ANZ_DIAG                                    | 0008cb43 |       |       |
| K_LA_ALT_P_MAX                                         | 0008cb44 |       |       |
| K_LA_ALT_P_MIN                                         | 0008cb46 |       |       |
| K_LA_ALT_P_MAX_KONV                                    | 0008cb48 |       |       |
| K_LA_ALT_P_MIN_KONV                                    | 0008cb4a |       |       |
| K_LA_ALT_P_TE_SPUEL                                    | 0008cb4c |       |       |
| K_LA_ALTER_S_SA_US                                     | 0008cb50 |       |       |
| K_LA_ALTER_S_SA_T                                      | 0008cb52 |       |       |
| K_LA_ALTER_S_ML                                        | 0008cb54 |       |       |
| K_LA_ALTER_S_TML                                       | 0008cb56 |       |       |
| K_LA_ALTER_S_WE_T                                      | 0008cb58 |       |       |
| K_LA_ALTER_S_SA_WE_T                                   | 0008cb5a |       |       |
| K_LA_ALTER_S_TV_T                                      | 0008cb5c |       |       |
| K_LA_ALTER_US_FETT                                     | 0008cb5e |       |       |
| K_LA_ALTER_US_FETT_MAX                                 | 0008cb60 |       |       |
| K_LA_ALTER_S_NMIN                                      | 0008cb62 |       |       |
| K_LA_ALTER_S_NMAX                                      | 0008cb64 |       |       |
| K_LA_ALTER_S_WE_ML                                     | 0008cb66 |       |       |
| K_LA_ALTER_S_COUNT                                     | 0008cb68 |       |       |
| K_LA_ALTER_S_SMG_COUNT                                 | 0008cb69 |       |       |
| K_LA_KONV_T_MOT                                        | 0008cb6a |       |       |
| K_LA_KONV_DIAG_T                                       | 0008cb6c |       |       |
| K_LA_KONV_SMG_DIAG_T                                   | 0008cb6e |       |       |
| K_LA_KONV_AKTIV_T                                      | 0008cb70 |       |       |
| K_LA_KONV_AKTIV_HYS_T                                  | 0008cb72 |       |       |
| K_LA_KONV_N_MAX                                        | 0008cb74 |       |       |
| K_LA_KONV_TKAT                                         | 0008cb76 |       |       |
| K_LA_KONV_GR_N_MAX                                     | 0008cb78 |       |       |
| K_LA_KONV_GR_N_MIN                                     | 0008cb7a |       |       |
| K_LA_KONV_GR_RF_MAX                                    | 0008cb7c |       |       |
| K_LA_KONV_GR_RF_MIN                                    | 0008cb7e |       |       |
| K_LA_KONV_T_UMG                                        | 0008cb80 |       |       |
| K_LA_KONV_TEA_SCHW                                     | 0008cb82 |       |       |
| K_LA_KONV_FH_TAU                                       | 0008cb84 |       |       |
| K_LA_KONV_FT_TAU                                       | 0008cb85 |       |       |
| K_LA_KONV_APPL_TAU                                     | 0008cb86 |       |       |
| K_LA_KONV_WB_VKAT                                      | 0008cb88 |       |       |
| K_LA_KONV_ANZ_GRENZ                                    | 0008cb8a |       |       |
| K_LA_KONV_KF_ADAPT                                     | 0008cb8b |       |       |
| K_LA_KONV_KF_INIT                                      | 0008cb8c |       |       |
| K_LA_KONV_NKAT_SCHW                                    | 0008cb8e |       |       |
| K_LA_KONV_NKAT_TIME                                    | 0008cb90 |       |       |
| K_LA_ALT_SPR_ANZ_MAGER                                 | 0008cb91 |       |       |
| K_LA_ALT_SPR_ANZ_FETT                                  | 0008cb92 |       |       |
| K_LA_ALT_SPR_M_QUOT                                    | 0008cb94 |       |       |
| K_LA_ALT_SPR_F_QUOT                                    | 0008cb96 |       |       |
| K_LA_ALT_SPR_HYS                                       | 0008cb98 |       |       |
| K_LA_USV_SPR_P_SPR                                     | 0008cb9a |       |       |
| K_LA_ALT_SPR_TEMP                                      | 0008cb9c |       |       |
| K_LA_ALT_SPR_N_MIN                                     | 0008cb9e |       |       |
| K_LA_ALT_SPR_N_MAX                                     | 0008cba0 |       |       |
| K_LA_ALT_SPR_RF_MIN                                    | 0008cba2 |       |       |
| K_LA_ALT_SPR_RF_MAX                                    | 0008cba4 |       |       |
| KL_LA_KA_TV_ML                                         | 0008cba6 |       |       |
| KL_LA_ALTER_S_TV                                       | 0008cbbc |       |       |
| KL_LA_KONV_TEA_F                                       | 0008cbca |       |       |
| KF_LA_ALT_P_FAK_N_RF                                   | 0008cbd8 |       |       |
| KF_LA_KONV_QUOT_GRENZ                                  | 0008cbfa |       |       |
| KF_LA_ALT_SPR_FETT_GRENZ                               | 0008cc1a |       |       |
| KF_LA_ALT_SPR_MAGER_GRENZ                              | 0008cc58 |       |       |
| K_LANK_USF                                             | 0008cc96 |       |       |
| K_LANK_USM                                             | 0008cc98 |       |       |
| K_LANK_T_EIN                                           | 0008cc9a |       |       |
| K_LANK_T_AUS                                           | 0008cc9c |       |       |
| K_LA_T_AKTIV                                           | 0008cc9e |       |       |
| K_LANK_TKAT_SCHW                                       | 0008cca0 |       |       |
| K_LANK_ML_SCHW                                         | 0008cca2 |       |       |
| K_LANK_N_MAX                                           | 0008cca4 |       |       |
| K_LANK_N_MIN                                           | 0008cca6 |       |       |
| K_LANK_RF_MAX                                          | 0008cca8 |       |       |
| K_LANK_RF_MIN                                          | 0008ccaa |       |       |
| K_LANK_I_TV_MIN                                        | 0008ccac |       |       |
| K_LANK_I_TV_MAX                                        | 0008ccae |       |       |
| K_LANK_I_GEM_MIN                                       | 0008ccb0 |       |       |
| K_LANK_I_GEM_MAX                                       | 0008ccb2 |       |       |
| K_LANK_I_GEM_TAU                                       | 0008ccb4 |       |       |
| K_LANK_I_AD_TAU                                        | 0008ccb6 |       |       |
| K_LANK_TEA_SCHW                                        | 0008ccb8 |       |       |
| K_LANK_TAU_S                                           | 0008ccba |       |       |
| K_LANK_FILT_UNT                                        | 0008ccbc |       |       |
| K_LANK_FILT_OB                                         | 0008ccbe |       |       |
| K_LANK_FILT_TIME                                       | 0008ccc0 |       |       |
| KL_LANK_P_TV                                           | 0008ccc2 |       |       |
| KL_LANK_I_TV                                           | 0008ccf4 |       |       |
| KL_LANK_I_ML_FAK                                       | 0008cd26 |       |       |
| KL_LANK_P_ML_FAK                                       | 0008cd40 |       |       |
| KL_LANK_P_KAT_KONV                                     | 0008cd5a |       |       |
| KF_LANK_USN_SOLL                                       | 0008cd64 |       |       |
| KF_LANK_FAK_N_RF                                       | 0008cd96 |       |       |
| KF_LANK_TAU_L                                          | 0008cdf8 |       |       |
| K_UB_DIAG_MIN                                          | 0008d800 |       |       |
| K_UB_ML_MIN                                            | 0008d801 |       |       |
| K_UB_DIAG_MAX                                          | 0008d802 |       |       |
| K_UB_ERSATZ                                            | 0008d803 |       |       |
| K_UB_TAU                                               | 0008d804 |       |       |
| K_UB_START_TIME                                        | 0008d805 |       |       |
| K_UB_HR_TIME                                           | 0008d806 |       |       |
| K_TKA_DIAG_MIN                                         | 0008d808 |       |       |
| K_TKA_DIAG_MAX                                         | 0008d809 |       |       |
| K_TKA_TAU                                              | 0008d80a |       |       |
| KL_TKA_NTC                                             | 0008d80c |       |       |
| K_S_GANG_LL_ED                                         | 0008d82e |       |       |
| K_S_GANG_SA_ED                                         | 0008d830 |       |       |
| K_S_GANG1_NV_MIN                                       | 0008d832 |       |       |
| K_S_GANG1_NV_MAX                                       | 0008d834 |       |       |
| K_S_GANG2_NV_MIN                                       | 0008d836 |       |       |
| K_S_GANG2_NV_MAX                                       | 0008d837 |       |       |
| K_S_GANG3_NV_MIN                                       | 0008d838 |       |       |
| K_S_GANG3_NV_MAX                                       | 0008d839 |       |       |
| K_S_GANG4_NV_MIN                                       | 0008d83a |       |       |
| K_S_GANG4_NV_MAX                                       | 0008d83b |       |       |
| K_S_GANG5_NV_MIN                                       | 0008d83c |       |       |
| K_S_GANG5_NV_MAX                                       | 0008d83d |       |       |
| K_S_GANG6_NV_MIN                                       | 0008d83e |       |       |
| K_S_GANG6_NV_MAX                                       | 0008d83f |       |       |
| K_S_GANG7_NV_MIN                                       | 0008d840 |       |       |
| K_S_GANG7_NV_MAX                                       | 0008d841 |       |       |
| K_TOGLAMP_START_E36_7                                  | 0008d842 |       |       |
| K_TOGLAMP_KLA_E36_7                                    | 0008d843 |       |       |
| K_ED_CONTROL                                           | 0008e000 |       |       |
| K_FSP_CONCEPT                                          | 0008e002 |       |       |
| K_FSP_TIMER                                            | 0008e003 |       |       |
| K_DS2_VMAX                                             | 0008e004 |       |       |
| K_ED_FIL_CTL[129]                                      | 0008e020 |       |       |
| K_ED_FIL_CTL[178]                                      | 0008e2ce |       |       |
| K_ED_FIL_CTL[179]                                      | 0008e2dc |       |       |
| Unknown_K_???_DAT_0008e706                             | 0008e706 |       |       |
| Unknown_K_???_DAT_0008e707                             | 0008e707 |       |       |
| K_DCY_N_MIN_S                                          | 0008e708 |       |       |
| K_DCY_DELAY_S                                          | 0008e70a |       |       |
| K_TMOT_OBD_WARM_S                                      | 0008e70b |       |       |
| Shared_N                                               | 00ff8030 |       |       |
| Shared_N40                                             | 00ff8034 |       |       |
| Shared_TL                                              | 00ff8036 |       |       |
| Shared_ML                                              | 00ff803a |       |       |
| Shared_RF                                              | 00ff803e |       |       |
| Shared_RF5                                             | 00ff8042 |       |       |
| Shared_TAN                                             | 00ff8046 |       |       |
| Shared_TMOT                                            | 00ff8048 |       |       |
| Shared_TOEL                                            | 00ff804a |       |       |
| Shared_TKATM                                           | 00ff804c |       |       |
| Shared_SCHALT_M_ST                                     | 00ff804e |       |       |
| Shared_SCHALT_S_ST                                     | 00ff8050 |       |       |
| Shared_TKA                                             | 00ff8052 |       |       |
| Shared_UB                                              | 00ff8054 |       |       |
| N_SEGMENT                                              | 00ff8056 |       |       |
| N_DYN_ST                                               | 00ff8058 |       |       |
| D_N_SEGMENT                                            | 00ff805a |       |       |
| D_N40                                                  | 00ff805e |       |       |
| SK_HW_PWG1M_AD                                         | 00ff8060 |       |       |
| PWG_MODE_DPR                                           | 00ff8062 |       |       |
| PWG_SOLL_DPR                                           | 00ff8064 |       |       |
| WDK1_DPR                                               | 00ff8068 |       |       |
| WDK1_ABS_DPR                                           | 00ff806c |       |       |
| WDK2_ABS_DPR                                           | 00ff806e |       |       |
| WDK_ZUSTAND_DPR                                        | 00ff8070 |       |       |
| WDK_MODE_DPR                                           | 00ff8071 |       |       |
| WDK                                                    | 00ff8074 |       |       |
| UEXT1M_DPR                                             | 00ff8076 |       |       |
| RF_DYN_ST                                              | 00ff807f |       |       |
| DAM                                                    | 00ff8080 |       |       |
| P_UMG                                                  | 00ff8082 |       |       |
| TAN_ED                                                 | 00ff8083 |       |       |
| TMOT_ST1                                               | 00ff8084 |       |       |
| TMOT_START                                             | 00ff8085 |       |       |
| TMOT_ED                                                | 00ff8086 |       |       |
| TABG                                                   | 00ff8088 |       |       |
| TKA_ED                                                 | 00ff808c |       |       |
| T_UMG                                                  | 00ff808e |       |       |
| T_UMG_ST                                               | 00ff808f |       |       |
| V                                                      | 00ff8090 |       |       |
| V_ST                                                   | 00ff8092 |       |       |
| V_VORDERACHSE                                          | 00ff8094 |       |       |
| V_ANTRIEB                                              | 00ff8096 |       |       |
| UB_ED                                                  | 00ff80a3 |       |       |
| UB_HR_ST                                               | 00ff80a4 |       |       |
| UB_UEXT_HR_ST                                          | 00ff80a5 |       |       |
| BELU_ST                                                | 00ff80a6 |       |       |
| SLP_ST                                                 | 00ff80a7 |       |       |
| SLS_ST1                                                | 00ff80a8 |       |       |
| SLS_ST2                                                | 00ff80a9 |       |       |
| SLS_TI_F_DIAG                                          | 00ff80aa |       |       |
| SLS_K_ED                                               | 00ff80ac |       |       |
| SLV_ST                                                 | 00ff80ad |       |       |
| SLV_ED                                                 | 00ff80ae |       |       |
| ELU_ED                                                 | 00ff80af |       |       |
| SSP_ST                                                 | 00ff80b0 |       |       |
| KKOS_ST_TREIBER                                        | 00ff80b4 |       |       |
| KKOS_ST                                                | 00ff80b5 |       |       |
| SCHALT_START_BEGIN                                     | 00ff80b6 |       |       |
| SCHALTER_CAN                                           | 00ff80b7 |       |       |
| S_GANG_ED                                              | 00ff80b8 |       |       |
| S_BLS_TIME_LA_ST                                       | 00ff80ba |       |       |
| S_KRAFTSCHLUSS                                         | 00ff80bb |       |       |
| MIL_ST                                                 | 00ff80bc |       |       |
| USV1                                                   | 00ff80be |       |       |
| USV2                                                   | 00ff80c0 |       |       |
| USN1                                                   | 00ff80c2 |       |       |
| USN2                                                   | 00ff80c4 |       |       |
| LA_ST_EIN1                                             | 00ff80c6 |       |       |
| LA_ST_EIN2                                             | 00ff80c7 |       |       |
| LA_TMOT_SCHWELLE                                       | 00ff80c8 |       |       |
| LA_F_REGLER1                                           | 00ff80ca |       |       |
| LA_F_REGLER2                                           | 00ff80cc |       |       |
| LAA_F1                                                 | 00ff80ce |       |       |
| LAA_F2                                                 | 00ff80d0 |       |       |
| LAA_REGLER1                                            | 00ff80d2 |       |       |
| LAA_REGLER2                                            | 00ff80d4 |       |       |
| LA_P_SPR_COUNT1                                        | 00ff80d6 |       |       |
| LA_P_SPR_COUNT2                                        | 00ff80d7 |       |       |
| LASV1_ED                                               | 00ff80d8 |       |       |
| LASV2_ED                                               | 00ff80d9 |       |       |
| LSHV1_ED                                               | 00ff80da |       |       |
| LSHV2_ED                                               | 00ff80db |       |       |
| BA_F_TI                                                | 00ff80dc |       |       |
| AQ_REL                                                 | 00ff80de |       |       |
| AQ_REL_DELTA                                           | 00ff80e0 |       |       |
| AQ_REL_OLD                                             | 00ff80e2 |       |       |
| TE_ED                                                  | 00ff80e4 |       |       |
| OEK_L1_ED                                              | 00ff80e5 |       |       |
| OEK_R1_ED                                              | 00ff80e6 |       |       |
| TI_F_KATS2                                             | 00ff80fa |       |       |
| TI_ST_HELP                                             | 00ff80fc |       |       |
| TI_F_WL_SLS                                            | 00ff80fe |       |       |
| CRB_LA_STATUS1                                         | 00ff812e |       |       |
| CRB_LA_STATUS2                                         | 00ff812f |       |       |
| CRB_TEFC_CID                                           | 00ff8130 |       |       |
| CRB_TEFC_MESS                                          | 00ff8132 |       |       |
| CRB_TEFC_GRENZE                                        | 00ff8134 |       |       |
| CRB_LDP_CID                                            | 00ff8136 |       |       |
| CRB_LDP_MESS                                           | 00ff8138 |       |       |
| CRB_LDP_GRENZE                                         | 00ff813a |       |       |
| MIL_ST_S                                               | 00ff8147 |       |       |
| Shared_ASC_ST                                          | 00ff8154 |       |       |
| Shared_CAN_FST                                         | 00ff8156 |       |       |
| Shared_LDP_ED_DECKEL                                   | 00ff8158 |       |       |
| SK_MM_CONTR                                            | 00ff815a |       |       |
| SK_TI_CONTR                                            | 00ff815b |       |       |
| SK_NMAX_CONTR                                          | 00ff815c |       |       |
| SK_EDK_CONTR                                           | 00ff815d |       |       |
| TETV                                                   | 00ff815e |       |       |
| SK_VMAX_CONTR                                          | 00ff8160 |       |       |
| LDPH_VERBAUT                                           | 00ff8161 |       |       |
| MD_SK_ST                                               | 00ff8162 |       |       |
| MD_NBEGR_ST                                            | 00ff8163 |       |       |
| MD_NMAX_ST                                             | 00ff8164 |       |       |
| MD_TZ_RED                                              | 00ff8170 |       |       |
| MD_DYN_ST                                              | 00ff8180 |       |       |
| MD_ETA_ZW_MIN                                          | 00ff8182 |       |       |
| MD_ETA_ZW_STAT                                         | 00ff8184 |       |       |
| MD_ETA_KR                                              | 00ff8186 |       |       |
| MD_ETA_ZW_VE                                           | 00ff8188 |       |       |
| MD_ETA_ZW_NE                                           | 00ff818a |       |       |
| MD_ETA_KATH                                            | 00ff818c |       |       |
| MD_IND_VE                                              | 00ff818e |       |       |
| MD_LA_IST                                              | 00ff8191 |       |       |
| FGR_B_AKTIV_DPR                                        | 00ff8192 |       |       |
| FGR_DPR_ST                                             | 00ff8193 |       |       |
| ASC_SCHALTER                                           | 00ff8196 |       |       |
| ASC_AX                                                 | 00ff8197 |       |       |
| ASC_AY                                                 | 00ff8198 |       |       |
| ASC_A_ST                                               | 00ff8199 |       |       |
| ASC_AY_DPR                                             | 00ff819c |       |       |
| MD_ST                                                  | 00ff819e |       |       |
| MD_ST_TZ                                               | 00ff819f |       |       |
| MD_NORM_CAN                                            | 00ff81a4 |       |       |
| MD_IND_NE_IST                                          | 00ff81a5 |       |       |
| MD_IND_NE                                              | 00ff81a6 |       |       |
| MD_REIB                                                | 00ff81a9 |       |       |
| ML_SOLL_DPR                                            | 00ff81aa |       |       |
| CAN_TEL_EMPF                                           | 00ff81ac |       |       |
| CAN_N_ELU                                              | 00ff81ae |       |       |
| CAN_EKP_CRASH                                          | 00ff81b0 |       |       |
| CAN_KM_STAND                                           | 00ff81b2 |       |       |
| CAN_S_FST                                              | 00ff81b4 |       |       |
| CAN_KEY_INFO_ST                                        | 00ff81b5 |       |       |
| FST_ST                                                 | 00ff81b6 |       |       |
| LWS_LRW                                                | 00ff81b8 |       |       |
| CAN_ED_INSTR                                           | 00ff81bd |       |       |
| CAN_ED_SMG                                             | 00ff81c0 |       |       |
| LLR_N_SOLL                                             | 00ff81c2 |       |       |
| N_BEGRENZER                                            | 00ff81c4 |       |       |
| RF_TI_CONST                                            | 00ff81c8 |       |       |
| RF_PT_KORR                                             | 00ff81ca |       |       |
| RF_DELTA                                               | 00ff81cc |       |       |
| TI_AUSBLEND_IST                                        | 00ff81ce |       |       |
| TI_AUSBLEND_SOLL                                       | 00ff81cf |       |       |
| TI_ST_PSP                                              | 00ff81d0 |       |       |
| TI_ED_EV_SUMME                                         | 00ff81d2 |       |       |
| TI_EINFAHR_ST                                          | 00ff81d3 |       |       |
| TI_F_MD                                                | 00ff81d4 |       |       |
| KVA_CAN                                                | 00ff81d6 |       |       |
| LAA_SCHW_ST1                                           | 00ff81d8 |       |       |
| LAA_SCHW_ST2                                           | 00ff81d9 |       |       |
| AVAN1_IST                                              | 00ff81da |       |       |
| EVAN1_IST                                              | 00ff81dc |       |       |
| VAN_LLR_NSOLL                                          | 00ff81e2 |       |       |
| EVAN_SOLL                                              | 00ff81e4 |       |       |
| EVAN_KP                                                | 00ff81e6 |       |       |
| AVAN_SOLL                                              | 00ff81e8 |       |       |
| AVAN_KP                                                | 00ff81ea |       |       |
| AVAN1_SOLL_FAKTOR                                      | 00ff81ec |       |       |
| VAN_VENTIL_UB                                          | 00ff81ee |       |       |
| EVAN1_ST                                               | 00ff81f0 |       |       |
| AVAN1_ST                                               | 00ff81f1 |       |       |
| VAN_ED_ST                                              | 00ff81f2 |       |       |
| VAN_ADAP_ST                                            | 00ff81f3 |       |       |
| N_EVAN1                                                | 00ff81f4 |       |       |
| LDP_FLAGS                                              | 00ff81f7 |       |       |
| LDPH_ST                                                | 00ff81f8 |       |       |
| TEFC_LL_ST                                             | 00ff81f9 |       |       |
| AUSS_ANZ_ZYL_OFF                                       | 00ff81fa |       |       |
| TZ[1OF8]                                               | 00ff81fc |       |       |
| TZ[2OF8]                                               | 00ff81fe |       |       |
| TZ[3OF8]                                               | 00ff8200 |       |       |
| TZ[4OF8]                                               | 00ff8202 |       |       |
| TZ[5OF8]                                               | 00ff8204 |       |       |
| TZ[6OF8]                                               | 00ff8206 |       |       |
| TZ_VE[1OF8]                                            | 00ff820c |       |       |
| TZ_ETA_BASIS                                           | 00ff821c |       |       |
| TZ_MIN                                                 | 00ff821e |       |       |
| TZ_MD[1OF8]                                            | 00ff8220 |       |       |
| TZ_MD[2OF8]                                            | 00ff8222 |       |       |
| TZ_MD[3OF8]                                            | 00ff8224 |       |       |
| TZ_MD[4OF8]                                            | 00ff8226 |       |       |
| TZ_MD[5OF8]                                            | 00ff8228 |       |       |
| TZ_MD[6OF8]                                            | 00ff822a |       |       |
| TZ_MD[7OF8]                                            | 00ff822c |       |       |
| TZ_MD[8OF8]                                            | 00ff822e |       |       |
| TZ_MD_MITTEL                                           | 00ff8230 |       |       |
| TZ_KATH_ETA_OFFSET                                     | 00ff8232 |       |       |
| TZ_ED_STATUS                                           | 00ff8235 |       |       |
| TZ_SA_FLAG                                             | 00ff8236 |       |       |
| KATH_ST                                                | 00ff8237 |       |       |
| KATH_ZUSTAND                                           | 00ff8238 |       |       |
| KATS_LA                                                | 00ff8239 |       |       |
| KATS_MD                                                | 00ff823a |       |       |
| LLS_ST                                                 | 00ff823b |       |       |
| LFR_ST                                                 | 00ff823c |       |       |
| MD_LLRP                                                | 00ff823e |       |       |
| MD_LLR_TZ                                              | 00ff8240 |       |       |
| MD_AR                                                  | 00ff8242 |       |       |
| SWE_STATUS                                             | 00ff8244 |       |       |
| SA_WE_ST                                               | 00ff8247 |       |       |
| BA_ST                                                  | 00ff8248 |       |       |
| EDK_TR_DIAG_STAT                                       | 00ff8249 |       |       |
| CFG_ROLLENBETRIEB                                      | 00ff824c |       |       |
| TOG_CAN_ST                                             | 00ff824d |       |       |
| TOG_ED                                                 | 00ff824e |       |       |
| NOISE_ST                                               | 00ff824f |       |       |
| GANG                                                   | 00ff8250 |       |       |
| KR_DTZ_SUM                                             | 00ff8252 |       |       |
| KR_DTZ_SUM1                                            | 00ff8254 |       |       |
| KR_DTZ_SUM2                                            | 00ff8256 |       |       |
| KA_DTZ_SUM                                             | 00ff8258 |       |       |
| KA_DTZ_SUM1                                            | 00ff825a |       |       |
| KA_DTZ_SUM2                                            | 00ff825c |       |       |
| DYN_ST                                                 | 00ff825e |       |       |
| SA_DYN_HANDSHAKE                                       | 00ff825f |       |       |
| T_RELATIV                                              | 00ff8262 |       |       |
| T_RELATIV_ST                                           | 00ff8264 |       |       |
| T_MOTOR_STEHT                                          | 00ff8266 |       |       |
| T_ML                                                   | 00ff8268 |       |       |
| T_ML_SEIT_START                                        | 00ff826c |       |       |
| EGAS_IPK                                               | 00ff8286 |       |       |
| PCNTRL_TIMER_S                                         | 00ff828e |       |       |
| PCNTRL_TIMER_S                                         | 00ff8290 |       |       |
| SMG_DWF_DPR                                            | 00ff8298 |       |       |
| MCSFLA_ST_M                                            | 00ff829c |       |       |
| MCSFLA_ST_S                                            | 00ff829d |       |       |
| MCSFLA_VERS_M                                          | 00ff829e |       |       |
| MCSFLA_VERS_S                                          | 00ff82a0 |       |       |
| MCSFLA_NEW_M                                           | 00ff82a2 |       |       |
| MCSFLA_NEW_S                                           | 00ff82a4 |       |       |
| SK_FGR_DPR_STAT                                        | 00ff82a6 |       |       |
| NW_SYNCREQUEST_M                                       | 00ff82a7 |       |       |
| NW_SYNCREQUEST_S                                       | 00ff82a8 |       |       |
| DWF_ST_DPR                                             | 00ff82a9 |       |       |
| EGS_STATUS                                             | 00ff82aa |       |       |
| VMAX_ST                                                | 00ff82ab |       |       |
| EE_ERROR_MASK                                          | 00ffd184 |       |       |
| SK_RAM_ST                                              | 00ffd188 |       |       |
| SK_ROM_ST                                              | 00ffd18a |       |       |
| SK_ADC_ST                                              | 00ffd18c |       |       |
| SK_SIM_ST                                              | 00ffd18e |       |       |
| SK_ROX_ST                                              | 00ffd190 |       |       |
| FSP.FZ                                                 | 00ffd201 |       |       |
| ED_FIL.ART[129]                                        | 00ffd4d0 |       |       |
| ED_FIL.OBD[129]                                        | 00ffd4d2 |       |       |
| ED_FIL.OBD[144]                                        | 00ffd52c |       |       |
| ED_FIL.OBD[145]                                        | 00ffd532 |       |       |
| ED_FIL.OBD[172]                                        | 00ffd5d4 |       |       |
| ED_FIL.OBD[173]                                        | 00ffd5da |       |       |
| ED_FIL.OBD[178]                                        | 00ffd5f8 |       |       |
| FF_RDY                                                 | 00ffd7ca |       |       |
| FF_DCY_CNT                                             | 00ffd7cc |       |       |
| FF_WUC_CNT                                             | 00ffd7d0 |       |       |
| FF_CODE                                                | 00ffd7da |       |       |
| FF_INDEX                                               | 00ffd7dc |       |       |
| FF_RD1                                                 | 00ffd820 |       |       |
| FF_RD2                                                 | 00ffd822 |       |       |
| FF_RD3                                                 | 00ffd824 |       |       |
| FF_RD4                                                 | 00ffd826 |       |       |
| FF_RD5                                                 | 00ffd828 |       |       |
| FF_RD6                                                 | 00ffd82a |       |       |
| FF_RD7                                                 | 00ffd82c |       |       |
| FF_RD8                                                 | 00ffd82e |       |       |
| FF_RD9                                                 | 00ffd830 |       |       |
| OBD_STATE                                              | 00ffd840 |       |       |
| OBD_STEUER                                             | 00ffd841 |       |       |
| OBD_ST1                                                | 00ffd842 |       |       |
| OBD_RDY_MASK                                           | 00ffd84a |       |       |
| OBD_ACT_MASK                                           | 00ffd84c |       |       |
| T_START                                                | 00ffd84e |       |       |
| TSTART                                                 | 00ffd852 |       |       |
| OBD_EE_LOCK                                            | 00ffd853 |       |       |
| ED_COUNT                                               | 00ffd854 |       |       |
| ED_TEST                                                | 00ffd858 |       |       |
| ETA_VE1                                                | 00ffd8a4 |       |       |
| ETA_VE2                                                | 00ffd8a6 |       |       |
| ETA_VE3                                                | 00ffd8a8 |       |       |
| ETA_VE4                                                | 00ffd8aa |       |       |
| ETA_VE5                                                | 00ffd8ac |       |       |
| ETA_VE6                                                | 00ffd8ae |       |       |
| ETA_VE7                                                | 00ffd8b0 |       |       |
| ETA_VE8                                                | 00ffd8b2 |       |       |
| ETA_NE1                                                | 00ffd8b4 |       |       |
| ETA_NE2                                                | 00ffd8b6 |       |       |
| ETA_NE3                                                | 00ffd8b8 |       |       |
| ETA_NE4                                                | 00ffd8ba |       |       |
| ETA_NE5                                                | 00ffd8bc |       |       |
| ETA_NE6                                                | 00ffd8be |       |       |
| ETA_NE7                                                | 00ffd8c0 |       |       |
| ETA_NE8                                                | 00ffd8c2 |       |       |
| MD_ZW_OPT_KORR                                         | 00ffd8c6 |       |       |
| MD_POLYNOM_A                                           | 00ffd8c8 |       |       |
| MD_POLYNOM_B                                           | 00ffd8ca |       |       |
| MD_ETA_ZW_SOLL                                         | 00ffd8ce |       |       |
| MD_MCS_ZYL                                             | 00ffd8d0 |       |       |
| MD_ETA_ZW_EINGR                                        | 00ffd8d2 |       |       |
| MD_KR_DTZ_MITTEL                                       | 00ffd8d4 |       |       |
| MD_IND_BEZUG_ZW                                        | 00ffd8d6 |       |       |
| MD_IND_IST_SKMIN                                       | 00ffd8d8 |       |       |
| MD_SK_TIRED                                            | 00ffd8da |       |       |
| MD_SK_TI_ST                                            | 00ffd8db |       |       |
| MD_SK_VERH                                             | 00ffd8dc |       |       |
| MD_IND_NE_AKT                                          | 00ffd8de |       |       |
| MD_IND_VE_AKT                                          | 00ffd8e0 |       |       |
| LA_ST_AUS                                              | 00ffd908 |       |       |
| LA_RF_SCH                                              | 00ffd90a |       |       |
| LA_KP                                                  | 00ffd90c |       |       |
| LA_KI                                                  | 00ffd90d |       |       |
| LA_TV                                                  | 00ffd90e |       |       |
| LA_F_KI1                                               | 00ffd910 |       |       |
| USV1_WECHSEL_TIME                                      | 00ffd912 |       |       |
| LA_SGN1                                                | 00ffd916 |       |       |
| LA_ST_REGLER1                                          | 00ffd917 |       |       |
| LA_SGN2                                                | 00ffd918 |       |       |
| LA_ST_REGLER2                                          | 00ffd919 |       |       |
| LA_F_KI2                                               | 00ffd91a |       |       |
| USV2_WECHSEL_TIME                                      | 00ffd91c |       |       |
| TI_F_ADAPT1                                            | 00ffd920 |       |       |
| TI_F_ADAPT2                                            | 00ffd921 |       |       |
| TI_OFFSET_ADAPT1                                       | 00ffd922 |       |       |
| TI_OFFSET_ADAPT2                                       | 00ffd924 |       |       |
| LAA_OFFSET1                                            | 00ffd926 |       |       |
| LAA_OFFSET2                                            | 00ffd92a |       |       |
| LAA_ST                                                 | 00ffd92e |       |       |
| KSD1_ED                                                | 00ffd92f |       |       |
| KSD2_ED                                                | 00ffd930 |       |       |
| KSD_ST                                                 | 00ffd931 |       |       |
| KSD_LAA_F1                                             | 00ffd932 |       |       |
| KSD_LAA_F2                                             | 00ffd934 |       |       |
| KSD_LAA_OFFSET1                                        | 00ffd936 |       |       |
| KSD_LAA_OFFSET2                                        | 00ffd93a |       |       |
| KSD_F1_DELTA                                           | 00ffd93e |       |       |
| KSD_F2_DELTA                                           | 00ffd940 |       |       |
| KSD_OFFSET1_DELTA_MS                                   | 00ffd942 |       |       |
| KSD_OFFSET2_DELTA_MS                                   | 00ffd946 |       |       |
| KSD_OFFSET1_DELTA                                      | 00ffd94a |       |       |
| KSD_OFFSET2_DELTA                                      | 00ffd94c |       |       |
| KSD_LAM1                                               | 00ffd94e |       |       |
| KSD_LAM2                                               | 00ffd950 |       |       |
| KSD_OEL_SPERR                                          | 00ffd952 |       |       |
| KSD_LL_MAX_T1                                          | 00ffd954 |       |       |
| KSD_LL_MAX_T2                                          | 00ffd956 |       |       |
| KSD_LL_MIN_T1                                          | 00ffd958 |       |       |
| KSD_LL_MIN_T2                                          | 00ffd95a |       |       |
| KSD_TL_MAX_T1                                          | 00ffd95c |       |       |
| KSD_TL_MAX_T2                                          | 00ffd95e |       |       |
| KSD_TL_MIN_T1                                          | 00ffd960 |       |       |
| KSD_TL_MIN_T2                                          | 00ffd962 |       |       |
| KSD_DIAG_TIME1                                         | 00ffd964 |       |       |
| KSD_DIAG_TIME2                                         | 00ffd966 |       |       |
| KSD_LL_MAX_TRIG1                                       | 00ffd968 |       |       |
| KSD_LL_MAX_TRIG2                                       | 00ffd969 |       |       |
| KSD_LL_MIN_TRIG1                                       | 00ffd96a |       |       |
| KSD_LL_MIN_TRIG2                                       | 00ffd96b |       |       |
| KSD_TL_MAX_TRIG1                                       | 00ffd96c |       |       |
| KSD_TL_MAX_TRIG2                                       | 00ffd96d |       |       |
| KSD_TL_MIN_TRIG1                                       | 00ffd96e |       |       |
| KSD_TL_MIN_TRIG2                                       | 00ffd96f |       |       |
| LA_TV_OFFSET                                           | 00ffd970 |       |       |
| LA_TV1_AKTIV                                           | 00ffd972 |       |       |
| LA_TV2_AKTIV                                           | 00ffd974 |       |       |
| LA_TV1                                                 | 00ffd976 |       |       |
| LA_TV2                                                 | 00ffd978 |       |       |
| USV1_MAX_GMW                                           | 00ffd97a |       |       |
| USV2_MAX_GMW                                           | 00ffd97c |       |       |
| USV1_MIN_GMW                                           | 00ffd97e |       |       |
| USV2_MIN_GMW                                           | 00ffd980 |       |       |
| USV1_GRENZ_OB                                          | 00ffd982 |       |       |
| USV2_GRENZ_OB                                          | 00ffd984 |       |       |
| USV1_GRENZ_UNT                                         | 00ffd986 |       |       |
| USV2_GRENZ_UNT                                         | 00ffd988 |       |       |
| LA_VKAT1_HUB_ED                                        | 00ffd98a |       |       |
| LA_VKAT2_HUB_ED                                        | 00ffd98b |       |       |
| LA_VKAT1_HUB                                           | 00ffd98c |       |       |
| LA_VKAT2_HUB                                           | 00ffd98e |       |       |
| LASV1_ST_TST                                           | 00ffd990 |       |       |
| LASV2_ST_TST                                           | 00ffd991 |       |       |
| LASV1_T_MAX                                            | 00ffd992 |       |       |
| LASV1_T_MIN                                            | 00ffd996 |       |       |
| LASV1_T_GND                                            | 00ffd99a |       |       |
| LASV1_T_OL                                             | 00ffd99e |       |       |
| LASV2_T_MAX                                            | 00ffd9a2 |       |       |
| LASV2_T_MIN                                            | 00ffd9a6 |       |       |
| LASV2_T_GND                                            | 00ffd9aa |       |       |
| LASV2_T_OL                                             | 00ffd9ae |       |       |
| LA1_ED                                                 | 00ffd9b2 |       |       |
| LA2_ED                                                 | 00ffd9b3 |       |       |
| LA1_T_ED                                               | 00ffd9b4 |       |       |
| LA2_T_ED                                               | 00ffd9b8 |       |       |
| LASN1_ST_TST                                           | 00ffd9bc |       |       |
| LASN2_ST_TST                                           | 00ffd9bd |       |       |
| LASN1_ED                                               | 00ffd9be |       |       |
| LASN2_ED                                               | 00ffd9bf |       |       |
| LASN1_T_MAX                                            | 00ffd9c0 |       |       |
| LASN1_T_GND                                            | 00ffd9c4 |       |       |
| LASN1_T_OL                                             | 00ffd9c8 |       |       |
| LASN2_T_MAX                                            | 00ffd9cc |       |       |
| LASN2_T_GND                                            | 00ffd9d0 |       |       |
| LASN2_T_OL                                             | 00ffd9d4 |       |       |
| LASV1_T_STAB                                           | 00ffd9d8 |       |       |
| LASV2_T_STAB                                           | 00ffd9dc |       |       |
| LASN1_T_STAB                                           | 00ffd9e0 |       |       |
| LASN2_T_STAB                                           | 00ffd9e4 |       |       |
| LA_FREEZE_FLAG                                         | 00ffd9e8 |       |       |
| LAFF_N                                                 | 00ffd9ea |       |       |
| LAFF_RF                                                | 00ffd9ec |       |       |
| LAFF_TKATM                                             | 00ffd9ee |       |       |
| LAFF_SLV_ST                                            | 00ffd9f0 |       |       |
| LAFF_TMOT                                              | 00ffd9f1 |       |       |
| LAFF_TABG                                              | 00ffd9f2 |       |       |
| LAFF_USV1                                              | 00ffd9f4 |       |       |
| LAFF_USV2                                              | 00ffd9f6 |       |       |
| LAFF_USN1                                              | 00ffd9f8 |       |       |
| LAFF_USN2                                              | 00ffd9fa |       |       |
| LAFF_LASV1_ST_TST                                      | 00ffd9fc |       |       |
| LAFF_LASV2_ST_TST                                      | 00ffd9fd |       |       |
| LAFF_LASN1_ST_TST                                      | 00ffd9fe |       |       |
| LAFF_LASN2_ST_TST                                      | 00ffd9ff |       |       |
| LAFF_LA_F_REGLER1                                      | 00ffda00 |       |       |
| LAFF_LA_F_REGLER2                                      | 00ffda02 |       |       |
| LAFF_LA_ST_AUS                                         | 00ffda04 |       |       |
| LAFF_LA_ST_EIN1                                        | 00ffda05 |       |       |
| LAFF_LA_ST_EIN2                                        | 00ffda06 |       |       |
| LAFF_T_ML                                              | 00ffda08 |       |       |
| LAFF_LSHV_R2_GMW                                       | 00ffda0a |       |       |
| LAFF_LSHV_R1_GMW                                       | 00ffda0c |       |       |
| LAFF_LSHN_R1_GMW                                       | 00ffda0e |       |       |
| LA_TE_FREIGABE1                                        | 00ffda12 |       |       |
| LA_TE_FREIGABE2                                        | 00ffda14 |       |       |
| LSHV_T_EIN                                             | 00ffda28 |       |       |
| LSHN_T_EIN                                             | 00ffda29 |       |       |
| LSH_RF_AUS                                             | 00ffda2a |       |       |
| LSHV1_ST                                               | 00ffda2c |       |       |
| LSHV2_ST                                               | 00ffda2d |       |       |
| LSHN1_ST                                               | 00ffda2e |       |       |
| LSHN2_ST                                               | 00ffda2f |       |       |
| LSHV1_TA                                               | 00ffda30 |       |       |
| LSHV2_TA                                               | 00ffda31 |       |       |
| LSHN1_TA                                               | 00ffda32 |       |       |
| LSHN2_TA                                               | 00ffda33 |       |       |
| LSHV_I1                                                | 00ffda3c |       |       |
| LSHV_I2                                                | 00ffda3e |       |       |
| LSHN_I1                                                | 00ffda40 |       |       |
| LSHN_I2                                                | 00ffda42 |       |       |
| LSHV_I1_AD                                             | 00ffda44 |       |       |
| LSHV_I2_AD                                             | 00ffda46 |       |       |
| LSHN_I1_AD                                             | 00ffda48 |       |       |
| LSHN_I2_AD                                             | 00ffda4a |       |       |
| LSHV_I1_SUM                                            | 00ffda4c |       |       |
| LSHV_I2_SUM                                            | 00ffda4e |       |       |
| LSHN_I1_SUM                                            | 00ffda50 |       |       |
| LSHN_I2_SUM                                            | 00ffda52 |       |       |
| LSHV_DIAG_R1                                           | 00ffda54 |       |       |
| LSHV_DIAG_R2                                           | 00ffda56 |       |       |
| LSHN_DIAG_R1                                           | 00ffda58 |       |       |
| LSHN_DIAG_R2                                           | 00ffda5a |       |       |
| LSHV_R1_GMW                                            | 00ffda5c |       |       |
| LSHV_R2_GMW                                            | 00ffda5e |       |       |
| LSHN_R1_GMW                                            | 00ffda60 |       |       |
| LSHN_R2_GMW                                            | 00ffda62 |       |       |
| LSHV_I1_COUNTER                                        | 00ffda64 |       |       |
| LSHV_I2_COUNTER                                        | 00ffda65 |       |       |
| LSHN_I1_COUNTER                                        | 00ffda66 |       |       |
| LSHN_I2_COUNTER                                        | 00ffda67 |       |       |
| LSHN1_ED                                               | 00ffda68 |       |       |
| LSHN2_ED                                               | 00ffda69 |       |       |
| LSHV1_TR_ED                                            | 00ffda6a |       |       |
| LSHV2_TR_ED                                            | 00ffda6b |       |       |
| LSHN1_TR_ED                                            | 00ffda6c |       |       |
| LSHN2_TR_ED                                            | 00ffda6d |       |       |
| LASV1_TEMP                                             | 00ffda6e |       |       |
| LASV2_TEMP                                             | 00ffda70 |       |       |
| LASN1_TEMP                                             | 00ffda72 |       |       |
| LASN2_TEMP                                             | 00ffda74 |       |       |
| SA_N40_GANG                                            | 00ffda90 |       |       |
| SA_N40_WIEDEREINSETZEN                                 | 00ffda91 |       |       |
| SA_N40_TMOT                                            | 00ffda92 |       |       |
| SA_N40_HYST_GANG                                       | 00ffda93 |       |       |
| SA_N40_DN40                                            | 00ffda94 |       |       |
| SA_N40_KKOS                                            | 00ffda95 |       |       |
| SA_N40                                                 | 00ffda96 |       |       |
| SA_TRIGGER_DELAY                                       | 00ffda97 |       |       |
| DKBA_TI                                                | 00ffdaa6 |       |       |
| DKBA_TI_ROH                                            | 00ffdaa8 |       |       |
| DKBA_TMOT                                              | 00ffdaaa |       |       |
| DKBA_AQ_SCHWELLE                                       | 00ffdaac |       |       |
| BA_REGEL_COUNT                                         | 00ffdab7 |       |       |
| BA_REGEL_COUNT_RED                                     | 00ffdab8 |       |       |
| BA_REGEL_COUNT_DECAY                                   | 00ffdab9 |       |       |
| BA_BERECH                                              | 00ffdaba |       |       |
| BA_FAKT_TIME                                           | 00ffdabc |       |       |
| BA_TEMP                                                | 00ffdabe |       |       |
| BA_RED_TMOT                                            | 00ffdac0 |       |       |
| BA_AQ_DELTA_NEG                                        | 00ffdac2 |       |       |
| BA_AQ_DELTA_POS                                        | 00ffdac4 |       |       |
| BA_DAM_POS_SCHWELLE                                    | 00ffdac6 |       |       |
| BA_DAM_NEG_SCHWELLE                                    | 00ffdac8 |       |       |
| DAT_00ffdb11_(SMGCAN_VARIOUS_STATES)                   | 00ffdb11 |       |       |
| DAT_00ffdb12_(SMGCAN_PROGRAMMINFO)                     | 00ffdb12 |       |       |
| DAT_00ffdb13_(SMGCAN_GANGANZIEGE)                      | 00ffdb13 |       |       |
| DAT_00ffdb14_(SMGCAN_ISTGANG)                          | 00ffdb14 |       |       |
| DAT_00ffdb15_(SMGCAN_GEWUENSCHTER_GANG)                | 00ffdb15 |       |       |
| DAT_00ffdb16_(SMGCAN_Power_at_clutch)                  | 00ffdb16 |       |       |
| DAT_00ffdb1a_(SMGCAN_M_KUPPL_max_transmittable_torque) | 00ffdb1a |       |       |
| DAT_00ffdb1c_(SMGCAN_FAHRZUSTAND)                      | 00ffdb1c |       |       |
| DAT_00ffdb1d_(SMGCAN_WAEHLHEBELANZEIGE)                | 00ffdb1d |       |       |
| AR.MD_ROH                                              | 00ffdc80 |       |       |
| AR.GRAD1                                               | 00ffdc82 |       |       |
| AR.GRAD2                                               | 00ffdc84 |       |       |
| AR.T_AKTIV                                             | 00ffdc86 |       |       |
| AR.T_TRIGGER                                           | 00ffdc88 |       |       |
| AR.TRIGGER_COUNT                                       | 00ffdc8a |       |       |
| AR.ZUSTAND                                             | 00ffdc8b |       |       |
| MD_AR_OFFSET                                           | 00ffdc8c |       |       |
| AUSS_PHASE                                             | 00ffdd00 |       |       |
| AUSS_ZYL                                               | 00ffdd01 |       |       |
| AUSS_ABG_ZYL                                           | 00ffdd02 |       |       |
| AUSS_KS_ZYL                                            | 00ffdd03 |       |       |
| AUSS_WICHT_KS                                          | 00ffdd04 |       |       |
| AUSS_SUM_KS[1OF8]                                      | 00ffdd06 |       |       |
| AUSS_SUM_ABG[1OF8]                                     | 00ffdd16 |       |       |
| AUSS_SUM_DC[1OF8]                                      | 00ffdd26 |       |       |
| AUSS_SUM_ADAP[1OF8]                                    | 00ffdd36 |       |       |
| AUSS_KS_ED_ZYL[1OF8]                                   | 00ffdd56 |       |       |
| AUSS_KS_ED_ZYL[2OF8]                                   | 00ffdd57 |       |       |
| AUSS_KS_ED_ZYL[3OF8]                                   | 00ffdd58 |       |       |
| AUSS_KS_ED_ZYL[4OF8]                                   | 00ffdd59 |       |       |
| AUSS_KS_ED_ZYL[5OF8]                                   | 00ffdd5a |       |       |
| AUSS_KS_ED_ZYL[6OF8]                                   | 00ffdd5b |       |       |
| AUSS_KS_ED_ZYL[7OF8]                                   | 00ffdd5c |       |       |
| AUSS_KS_ED_ZYL[8OF8]                                   | 00ffdd5d |       |       |
| AUSS_KS_ED_MULT                                        | 00ffdd5e |       |       |
| AUSS_ABG_ED_ZYL[1OF8]                                  | 00ffdd60 |       |       |
| AUSS_ABG_ED_ZYL[2OF8]                                  | 00ffdd61 |       |       |
| AUSS_ABG_ED_ZYL[3OF8]                                  | 00ffdd62 |       |       |
| AUSS_ABG_ED_ZYL[4OF8]                                  | 00ffdd63 |       |       |
| AUSS_ABG_ED_ZYL[5OF8]                                  | 00ffdd64 |       |       |
| AUSS_ABG_ED_ZYL[6OF8]                                  | 00ffdd65 |       |       |
| AUSS_ABG_ED_ZYL[7OF8]                                  | 00ffdd66 |       |       |
| AUSS_ABG_ED_ZYL[8OF8]                                  | 00ffdd67 |       |       |
| AUSS_ABG_ED_MULT                                       | 00ffdd68 |       |       |
| AUSS_KS_DREH_CNT                                       | 00ffdd6a |       |       |
| AUSS_ABG_DREH_CNT                                      | 00ffdd6c |       |       |
| AUSS_ABG_UEBERSCHR                                     | 00ffdd6e |       |       |
| AUSS_ZYL_OFF                                           | 00ffdd6f |       |       |
| AUSS_SA_CNT                                            | 00ffdd70 |       |       |
| AUSS_SA_TIME                                           | 00ffdd71 |       |       |
| LDP_ST                                                 | 00ffdd72 |       |       |
| LDP_ST_NV                                              | 00ffdd73 |       |       |
| B_LDP_DECKEL_GEPRUEFT                                  | 00ffdd74 |       |       |
| B_LDP_VENTIL_FEHLER                                    | 00ffdd75 |       |       |
| B_LDP_START_DECKEL                                     | 00ffdd76 |       |       |
| LDP_ANZ_FAHRTEN                                        | 00ffdd77 |       |       |
| LDP_GROB_OHNE_FEIN                                     | 00ffdd78 |       |       |
| LDP_ANZ_DECKEL                                         | 00ffdd79 |       |       |
| LDP_ANZ_DECKEL_LECK                                    | 00ffdd7a |       |       |
| LDP_ABBR_FEIN                                          | 00ffdd7b |       |       |
| LDP_ABBR_FEUCHT                                        | 00ffdd7c |       |       |
| LDP_ABBR_FEUCHT_MIL                                    | 00ffdd7e |       |       |
| B_LDP_DECKEL_DICHT                                     | 00ffdd7f |       |       |
| LDP_I_ROH                                              | 00ffdd80 |       |       |
| LDP_I                                                  | 00ffdd82 |       |       |
| LDP_I_FILT                                             | 00ffdd84 |       |       |
| LDP_I_DT                                               | 00ffdd88 |       |       |
| LDP_I_DT2                                              | 00ffdd8c |       |       |
| LDP_I_DT2_FILT                                         | 00ffdd8e |       |       |
| LDP_I_FILT_TANK                                        | 00ffdd90 |       |       |
| LDP_I_REF                                              | 00ffdd92 |       |       |
| LDP_I_REF2                                             | 00ffdd94 |       |       |
| LDP_I_REF_KORR                                         | 00ffdd96 |       |       |
| LDP_I_DECKEL                                           | 00ffdd98 |       |       |
| LDP_I_GROB                                             | 00ffdd9a |       |       |
| LDP_I_STABIL                                           | 00ffdd9c |       |       |
| LDP_I_MIN                                              | 00ffdd9e |       |       |
| LDP_I_MAX                                              | 00ffdda0 |       |       |
| LDP_UB_REF                                             | 00ffdda2 |       |       |
| LDP_UB_FILT                                            | 00ffdda4 |       |       |
| LDP_T_START_DLY                                        | 00ffdda8 |       |       |
| LDP_T_FEUCHT_DLY                                       | 00ffddaa |       |       |
| LDP_T_MESS                                             | 00ffddac |       |       |
| LDP_T_REF                                              | 00ffddae |       |       |
| LDP_T_STABIL                                           | 00ffddb0 |       |       |
| LDP_T_STABIL_MAX                                       | 00ffddb2 |       |       |
| LDP_T_ABSTELL                                          | 00ffddb4 |       |       |
| LDP_T_KS                                               | 00ffddb6 |       |       |
| LDP_ASC_AY                                             | 00ffddb7 |       |       |
| LDP_T_GROB                                             | 00ffddb8 |       |       |
| LDP_T_DECKEL                                           | 00ffddba |       |       |
| LDP_T_FEIN_MIN                                         | 00ffddbc |       |       |
| LDP_T_I_FILT_BEG                                       | 00ffddbe |       |       |
| LDP_FST_MAX                                            | 00ffddbf |       |       |
| LDP_T_CC_DAUER                                         | 00ffddc0 |       |       |
| LDP_KORR_FAKT                                          | 00ffddc2 |       |       |
| LDP_I_FAKT_FEIN                                        | 00ffddc4 |       |       |
| LDP_ED_TANK                                            | 00ffddc5 |       |       |
| LDP_ED_PUMPE                                           | 00ffddc6 |       |       |
| LDP_ED_FEUCHT                                          | 00ffddc7 |       |       |
| LDP_ED_VENTIL                                          | 00ffddc8 |       |       |
| SYS_TIMERTICS_COUNTER                                  | 00ffe500 |       |       |
| SYS_SEC_COUNTER                                        | 00ffe504 |       |       |
| CFG_RAM.SG_TYP                                         | 00ffe50c |       |       |
| CFG_RAM.SG_MODE                                        | 00ffe50d |       |       |
| QADC_ERR_COUNT                                         | 00ffe5cd |       |       |
| PSYNC_ST                                               | 00ffe5ce |       |       |
| PCNTRL_ZUSTAND                                         | 00ffe5da |       |       |
| KL50_OK                                                | 00ffe5db |       |       |
| N_S                                                    | 00ffe5dc |       |       |
| VERS_ST_S                                              | 00ffe628 |       |       |
| ELU_DIAG_OP_FLAG                                       | 00ffe6a3 |       |       |
| ELU_ST                                                 | 00ffe6a4 |       |       |
| ELU_DREH                                               | 00ffe6a5 |       |       |
| ELU_MIN_HYS                                            | 00ffe6a6 |       |       |
| ELU_DREH_SCH                                           | 00ffe6a7 |       |       |
| ELU_PWM_BER                                            | 00ffe6a8 |       |       |
| ELU_PWM                                                | 00ffe6aa |       |       |
| ELU_DIAG_OP                                            | 00ffe6ac |       |       |
| ELU_DIAG_FENSTER                                       | 00ffe6ae |       |       |
| ELU_DIAG_V_TIME                                        | 00ffe6b0 |       |       |
| SK_HW_PWG1_AD_MODE                                     | 00ffe6c0 |       |       |
| SK_HW_PWG1S_AD                                         | 00ffe6c2 |       |       |
| SK_HW_PWG1M_AD_ALT                                     | 00ffe6c4 |       |       |
| SK_HW_PWG1S_AD_ALT                                     | 00ffe6c6 |       |       |
| SK_HW_ED                                               | 00ffe6c8 |       |       |
| SK_HW_PWG1M_AD_ZAEHLER                                 | 00ffe6c9 |       |       |
| SK_HW_PWG1S_AD_ZAEHLER                                 | 00ffe6ca |       |       |
| SK_HW_PWG1_AD_ED_ZAEHLER                               | 00ffe6cb |       |       |
| TI_DKBA1                                               | 00ffe6f6 |       |       |
| TI_ISR_COUNT                                           | 00ffe6f8 |       |       |
| TI_ST_START                                            | 00ffe6fa |       |       |
| TI_ENDE_TAU_HELP                                       | 00ffe6fb |       |       |
| TI_ENDE_TAU_OFFSET                                     | 00ffe6fc |       |       |
| TI_OFF_TIME                                            | 00ffe6fe |       |       |
| TI_ZYL_OFF                                             | 00ffe702 |       |       |
| TI_F_GA                                                | 00ffe704 |       |       |
| TI_F_N_KS                                              | 00ffe705 |       |       |
| TI_F_START                                             | 00ffe706 |       |       |
| TI_F_TAN_HS                                            | 00ffe708 |       |       |
| TI_F_TMOT_KS                                           | 00ffe70a |       |       |
| TI_F_NO_ZAEHLER                                        | 00ffe70c |       |       |
| TI_F_STAT                                              | 00ffe70e |       |       |
| TI_KATS_ST                                             | 00ffe70f |       |       |
| TI_TZ_OFFSET_KATS                                      | 00ffe710 |       |       |
| TI_F_KATS1                                             | 00ffe712 |       |       |
| TI_F_KATS_STEUER1                                      | 00ffe714 |       |       |
| TI_F_KATS_STEUER2                                      | 00ffe716 |       |       |
| TI_F_KATS_REGLER                                       | 00ffe718 |       |       |
| TI_F_NAS_WORD                                          | 00ffe71a |       |       |
| TI_F_NAS                                               | 00ffe71c |       |       |
| TI_TAU_NAS                                             | 00ffe71e |       |       |
| TI_F_WL                                                | 00ffe720 |       |       |
| TI_F_WL_LONG                                           | 00ffe722 |       |       |
| TI_F_SKS                                               | 00ffe726 |       |       |
| TI_F_ZYL1                                              | 00ffe727 |       |       |
| TI_F_ZYL2                                              | 00ffe728 |       |       |
| TI_F_ZYL3                                              | 00ffe729 |       |       |
| TI_F_ZYL4                                              | 00ffe72a |       |       |
| TI_F_ZYL5                                              | 00ffe72b |       |       |
| TI_F_ZYL6                                              | 00ffe72c |       |       |
| TI_F_ZYL7                                              | 00ffe72d |       |       |
| TI_F_ZYL8                                              | 00ffe72e |       |       |
| TI_F_TMOT_VSP                                          | 00ffe730 |       |       |
| TI_F_NO_ZAEHLER_VSP                                    | 00ffe732 |       |       |
| TI_F_WE                                                | 00ffe734 |       |       |
| TI_WE_IGN                                              | 00ffe735 |       |       |
| TI_F_PT_KORR                                           | 00ffe736 |       |       |
| TI_LL_Z1                                               | 00ffe738 |       |       |
| TI_LL_Z2                                               | 00ffe73a |       |       |
| TI_LL_Z3                                               | 00ffe73c |       |       |
| TI_LL_Z4                                               | 00ffe73e |       |       |
| TI_LL_Z5                                               | 00ffe740 |       |       |
| TI_LL_Z6                                               | 00ffe742 |       |       |
| TI_LL_Z7                                               | 00ffe744 |       |       |
| TI_LL_Z8                                               | 00ffe746 |       |       |
| TI_SYNC1                                               | 00ffe748 |       |       |
| TI_SYNC2                                               | 00ffe74a |       |       |
| TI_SYNC3                                               | 00ffe74c |       |       |
| TI_SYNC4                                               | 00ffe74e |       |       |
| TI_SYNC5                                               | 00ffe750 |       |       |
| TI_SYNC6                                               | 00ffe752 |       |       |
| TI_SYNC7                                               | 00ffe754 |       |       |
| TI_SYNC8                                               | 00ffe756 |       |       |
| TI_VORST                                               | 00ffe758 |       |       |
| TI1                                                    | 00ffe75a |       |       |
| TI2                                                    | 00ffe75c |       |       |
| TI3                                                    | 00ffe75e |       |       |
| TI4                                                    | 00ffe760 |       |       |
| TI5                                                    | 00ffe762 |       |       |
| TI6                                                    | 00ffe764 |       |       |
| TI7                                                    | 00ffe766 |       |       |
| TI8                                                    | 00ffe768 |       |       |
| TI_UB                                                  | 00ffe76a |       |       |
| TI_TPU[1OF8]                                           | 00ffe76c |       |       |
| TI_TPU[2OF8]                                           | 00ffe76e |       |       |
| TI_TPU[3OF8]                                           | 00ffe770 |       |       |
| TI_TPU[4OF8]                                           | 00ffe772 |       |       |
| TI_TPU[5OF8]                                           | 00ffe774 |       |       |
| TI_TPU[6OF8]                                           | 00ffe776 |       |       |
| TI_TPU[7OF8]                                           | 00ffe778 |       |       |
| TI_TPU[8OF8]                                           | 00ffe77a |       |       |
| TI_VSP                                                 | 00ffe77c |       |       |
| TI_VSP_ACCU                                            | 00ffe780 |       |       |
| TI_ENDE                                                | 00ffe786 |       |       |
| TI_ENDE_TMOT_HYS                                       | 00ffe798 |       |       |
| TI_ENDE_TAU                                            | 00ffe79a |       |       |
| TI_ENDE_NSP                                            | 00ffe79c |       |       |
| TI_ED_EV1                                              | 00ffe79e |       |       |
| TI_ED_EV2                                              | 00ffe79f |       |       |
| TI_ED_EV3                                              | 00ffe7a0 |       |       |
| TI_ED_EV4                                              | 00ffe7a1 |       |       |
| TI_ED_EV5                                              | 00ffe7a2 |       |       |
| TI_ED_EV6                                              | 00ffe7a3 |       |       |
| TI_ED_EV7                                              | 00ffe7a4 |       |       |
| TI_ED_EV8                                              | 00ffe7a5 |       |       |
| TI_ED_TR1                                              | 00ffe7a6 |       |       |
| TI_ED_TR2                                              | 00ffe7a7 |       |       |
| TI_AUSS_ZYL                                            | 00ffe7a8 |       |       |
| TI_AUSS_NO_COUNT                                       | 00ffe7aa |       |       |
| TI_AUSS_COUNT                                          | 00ffe7ac |       |       |
| TI_EV_DS2                                              | 00ffe7b0 |       |       |
| TI_ED_ROH                                              | 00ffe7b1 |       |       |
| TI_ST_SOLL                                             | 00ffe7b2 |       |       |
| TI_ST_DONE                                             | 00ffe7b3 |       |       |
| START_ST                                               | 00ffe7b4 |       |       |
| N_BEGRENZER_TI                                         | 00ffe7b6 |       |       |
| KVA_T_MEMORY                                           | 00ffe7b8 |       |       |
| EKP_ST                                                 | 00ffe7c2 |       |       |
| B_EKP_TAKT_1_MESS                                      | 00ffe7c3 |       |       |
| EKP_CFG_VERBAUT                                        | 00ffe7c4 |       |       |
| EKP_CRASH_ST                                           | 00ffe7c5 |       |       |
| EKP_CRASH_ZAEHLER                                      | 00ffe7c6 |       |       |
| EKP_OPEN_ED                                            | 00ffe7c7 |       |       |
| EKP_STATISCH_ED                                        | 00ffe7c8 |       |       |
| EKP_GETAKTET_ED                                        | 00ffe7c9 |       |       |
| EKP_STATISCH_ZAEHLER                                   | 00ffe7ca |       |       |
| EKP_GETAKTET_ZAEHLER                                   | 00ffe7cb |       |       |
| EKP_T_ON                                               | 00ffe7cc |       |       |
| EKP_T_NACHLAUF                                         | 00ffe7d0 |       |       |
| EKP_ED                                                 | 00ffe7d4 |       |       |
| EKP_CRASH_ED                                           | 00ffe7d5 |       |       |
| EKP_TV                                                 | 00ffe7d6 |       |       |
| EKP_U_PIN                                              | 00ffe7d8 |       |       |
| EKP_U_FLANKE                                           | 00ffe7d9 |       |       |
| TEA_REGLER1                                            | 00ffe7e8 |       |       |
| TEA_REGLER1_DELTA                                      | 00ffe7ea |       |       |
| TEA_REGLER2                                            | 00ffe7ec |       |       |
| TEA_REGLER2_DELTA                                      | 00ffe7ee |       |       |
| TE_TR_ED                                               | 00ffe7f0 |       |       |
| TE_ST                                                  | 00ffe7f1 |       |       |
| TE_SONDER_ST                                           | 00ffe7f2 |       |       |
| TE_T_SPUEL                                             | 00ffe7f4 |       |       |
| TE_T_SPUEL_SOLL                                        | 00ffe7f6 |       |       |
| TE_T_LERN                                              | 00ffe7f8 |       |       |
| TE_F_VENTIL                                            | 00ffe7fa |       |       |
| TE_F_VENTIL_START                                      | 00ffe7fc |       |       |
| TEA_F_VERGESSEN                                        | 00ffe7fe |       |       |
| TEA_F_VIRTUELL                                         | 00ffe800 |       |       |
| TETV_FUNC                                              | 00ffe802 |       |       |
| TEA1_F                                                 | 00ffe804 |       |       |
| TEA2_F                                                 | 00ffe806 |       |       |
| TEA_FMIN                                               | 00ffe808 |       |       |
| TEA_FMIN_GRENZW                                        | 00ffe80a |       |       |
| TEA1_F_START                                           | 00ffe80c |       |       |
| TEA2_F_START                                           | 00ffe80e |       |       |
| TEA_F_SETZ                                             | 00ffe810 |       |       |
| TEA1_F_KORR                                            | 00ffe812 |       |       |
| TEA2_F_KORR                                            | 00ffe814 |       |       |
| TE_VERL_COUNT                                          | 00ffe816 |       |       |
| TETV_OFFEN_T                                           | 00ffe818 |       |       |
| TEA_TI_FMIN_GRENZ                                      | 00ffe81a |       |       |
| TE_TI_MIN1                                             | 00ffe81c |       |       |
| TE_TI_MIN2                                             | 00ffe81e |       |       |
| TE_TI_MIN                                              | 00ffe820 |       |       |
| TE_TI_DIF                                              | 00ffe822 |       |       |
| TE_TI_I                                                | 00ffe824 |       |       |
| UB_ROH                                                 | 00ffe832 |       |       |
| S_GANG_MERKER                                          | 00ffe83d |       |       |
| S_GANG_OLD                                             | 00ffe83e |       |       |
| S_GANG_SA_WECHSEL                                      | 00ffe83f |       |       |
| FDYNLED_ED                                             | 00ffe840 |       |       |
| FDYNLED_ST                                             | 00ffe841 |       |       |
| TOGLAMP_ED                                             | 00ffe842 |       |       |
| TOGLAMP_ST                                             | 00ffe843 |       |       |
| N                                                      | 00ffe844 |       |       |
| N40                                                    | 00ffe846 |       |       |
| TL                                                     | 00ffe848 |       |       |
| ML                                                     | 00ffe84a |       |       |
| RF                                                     | 00ffe84c |       |       |
| RF5                                                    | 00ffe84e |       |       |
| TAN                                                    | 00ffe84f |       |       |
| TMOT                                                   | 00ffe850 |       |       |
| TKATM                                                  | 00ffe852 |       |       |
| TKA                                                    | 00ffe854 |       |       |
| TOEL                                                   | 00ffe855 |       |       |
| SCHALT_M_ST                                            | 00ffe856 |       |       |
| SCHALT_S_ST                                            | 00ffe857 |       |       |
| UB                                                     | 00ffe858 |       |       |
| ASC_ST                                                 | 00ffe859 |       |       |
| CAN_FST                                                | 00ffe85a |       |       |
| LDP_ED_DECKEL                                          | 00ffe85b |       |       |
| TPU_ST_S                                               | 00ffe8d0 |       |       |
| TPU_ZOT_ZYL_S                                          | 00ffe8d1 |       |       |
| TPU_MD                                                 | 00ffe8d2 |       |       |
| TPU_SEGM_INDEX                                         | 00ffe8d3 |       |       |
| TPU_PMMX_IRQ_S                                         | 00ffe8d4 |       |       |
| TPU_IRQ_ZAHN_S                                         | 00ffe8d5 |       |       |
| TPU_IRQ_COUNT_S                                        | 00ffe8d6 |       |       |
| TPU_NW_POS_S                                           | 00ffe8d7 |       |       |
| TPU_KW_ED                                              | 00ffe8da |       |       |
| KW_ST                                                  | 00ffe8db |       |       |
| NO_ZAEHLER_S                                           | 00ffe8de |       |       |
| NO_ZAEHLER_VSP_S                                       | 00ffe8e2 |       |       |
| NW_ST_S                                                | 00ffe8e4 |       |       |
| NW_ED_S                                                | 00ffe8e5 |       |       |
| ZUSTAND_MOTOR                                          | 00ffe8ec |       |       |
| NFF_ZYL_ENABLE                                         | 00ffe902 |       |       |
| LA_AUSR_ML_KAT[1OF2]                                   | 00ffe950 |       |       |
| LA_AUSR_ML_KAT[2OF2]                                   | 00ffe952 |       |       |
| LA_KAT_AUSR_ST[1OF2]                                   | 00ffe954 |       |       |
| LA_KAT_AUSR_ST[2OF2]                                   | 00ffe955 |       |       |
| LA_KA_TV1                                              | 00ffe956 |       |       |
| LA_KA_TV2                                              | 00ffe957 |       |       |
| LA_ALTER_ST                                            | 00ffe958 |       |       |
| LA_ALT_TV_MAX[1OF2]                                    | 00ffe95a |       |       |
| LA_ALT_TV_MAX[2OF2]                                    | 00ffe95b |       |       |
| LA_ALT_TV_MIN[1OF2]                                    | 00ffe95c |       |       |
| LA_ALT_TV_MIN[2OF2]                                    | 00ffe95d |       |       |
| LA_ALT_P_ST                                            | 00ffe95e |       |       |
| LA_ALT_MESS_ST                                         | 00ffe95f |       |       |
| LA_P_TV1                                               | 00ffe960 |       |       |
| LA_P_TV2                                               | 00ffe962 |       |       |
| LA_VKAT1_TV_ED                                         | 00ffe964 |       |       |
| LA_VKAT2_TV_ED                                         | 00ffe965 |       |       |
| LA_VKAT1_P_ED                                          | 00ffe966 |       |       |
| LA_VKAT2_P_ED                                          | 00ffe967 |       |       |
| LA_P_MESS_ST[1OF2]                                     | 00ffe968 |       |       |
| LA_P_MESS_ST[2OF2]                                     | 00ffe969 |       |       |
| LA_ALT_P_MESS_OF[1OF2]                                 | 00ffe96a |       |       |
| LA_ALT_P_MESS_OF[2OF2]                                 | 00ffe96c |       |       |
| LA_ALT_P_MESS[1OF2]                                    | 00ffe96e |       |       |
| LA_ALT_P_MESS[2OF2]                                    | 00ffe970 |       |       |
| LA_ALT_P_ANZ_SPR[1OF2]                                 | 00ffe972 |       |       |
| LA_ALT_P_ANZ_SPR[2OF2]                                 | 00ffe973 |       |       |
| LA_ALT_P_ANZ_DIAG[1OF2]                                | 00ffe974 |       |       |
| LA_ALT_P_ANZ_DIAG[2OF2]                                | 00ffe975 |       |       |
| LA_ALT_NKAT_ST                                         | 00ffe978 |       |       |
| LA_ALTER_S_TV1                                         | 00ffe979 |       |       |
| LA_ALTER_S_TV2                                         | 00ffe97a |       |       |
| LA_ALT_S_ML                                            | 00ffe97c |       |       |
| LA_ALT_S_WE_ML                                         | 00ffe97e |       |       |
| LA_ALT_S_SA_WE                                         | 00ffe980 |       |       |
| LA_ALT_S_SA_WE_TV                                      | 00ffe984 |       |       |
| LA_ALT_S_SA_TIME                                       | 00ffe988 |       |       |
| LA_ALTER_S_COUNT1                                      | 00ffe98c |       |       |
| LA_ALTER_S_COUNT2                                      | 00ffe98d |       |       |
| LA_ALT_S_COUNT_AUSW                                    | 00ffe98e |       |       |
| LA_NKAT1_S_ED                                          | 00ffe98f |       |       |
| LA_NKAT2_S_ED                                          | 00ffe990 |       |       |
| LA_KONV_ST                                             | 00ffe991 |       |       |
| LA_KONV_V_ERR                                          | 00ffe992 |       |       |
| LA_KONV1_ED                                            | 00ffe993 |       |       |
| LA_KONV2_ED                                            | 00ffe994 |       |       |
| LA_KONV_QUOT_GRENZ_OF                                  | 00ffe995 |       |       |
| LA_KONV_QUOT_GR_KO[1OF2]                               | 00ffe996 |       |       |
| LA_KONV_QUOT_GR_KO[2OF2]                               | 00ffe998 |       |       |
| LA_KONV_QUOT_GRENZ[1OF2]                               | 00ffe99a |       |       |
| LA_KONV_QUOT_GRENZ[2OF2]                               | 00ffe99c |       |       |
| LA_KONV_DIAG_TIME[1OF2]                                | 00ffe99e |       |       |
| LA_KONV_DIAG_TIME[2OF2]                                | 00ffe9a0 |       |       |
| LA_KONV_DIAG_T_AUSW                                    | 00ffe9a2 |       |       |
| USV_W[1OF2]                                            | 00ffe9a4 |       |       |
| USV_W[2OF2]                                            | 00ffe9a6 |       |       |
| USN_W[1OF2]                                            | 00ffe9a8 |       |       |
| USN_W[2OF2]                                            | 00ffe9aa |       |       |
| USV_WB_FT[1OF2]                                        | 00ffe9ac |       |       |
| USV_WB_FT[2OF2]                                        | 00ffe9ae |       |       |
| USN_WB_FT[1OF2]                                        | 00ffe9b0 |       |       |
| USN_WB_FT[2OF2]                                        | 00ffe9b2 |       |       |
| LA_KONV_QUOT[1OF2]                                     | 00ffe9b4 |       |       |
| LA_KONV_QUOT[2OF2]                                     | 00ffe9b6 |       |       |
| LA_KONV_QUOT_DIF[1OF2]                                 | 00ffe9b8 |       |       |
| LA_KONV_QUOT_DIF[2OF2]                                 | 00ffe9ba |       |       |
| LA_KONV_ANZ_GRENZ[1OF2]                                | 00ffe9bc |       |       |
| LA_KONV_ANZ_GRENZ[2OF2]                                | 00ffe9bd |       |       |
| LA_KONV_INDEX_X                                        | 00ffe9be |       |       |
| LA_KONV_INDEX_Y                                        | 00ffe9bf |       |       |
| LA_VKAT1_SPR_ED                                        | 00ffe9c0 |       |       |
| LA_VKAT2_SPR_ED                                        | 00ffe9c1 |       |       |
| LA_ALT_SPR_ST                                          | 00ffe9c2 |       |       |
| USV_SPR_TIME_FETT[1OF2]                                | 00ffe9c4 |       |       |
| USV_SPR_TIME_FETT[2OF2]                                | 00ffe9c5 |       |       |
| USV_SPR_TIME_MAGER[1OF2]                               | 00ffe9c6 |       |       |
| USV_SPR_TIME_MAGER[2OF2]                               | 00ffe9c7 |       |       |
| USV_SPR_MAX_REF[1OF2]                                  | 00ffe9c8 |       |       |
| USV_SPR_MAX_REF[2OF2]                                  | 00ffe9ca |       |       |
| USV_SPR_MIN_REF[1OF2]                                  | 00ffe9cc |       |       |
| USV_SPR_MIN_REF[2OF2]                                  | 00ffe9ce |       |       |
| LA_ALT_SPR_ANZ_M[1OF2]                                 | 00ffe9d4 |       |       |
| LA_ALT_SPR_ANZ_M[2OF2]                                 | 00ffe9d5 |       |       |
| LA_ALT_SPR_ANZ_F[1OF2]                                 | 00ffe9d6 |       |       |
| LA_ALT_SPR_ANZ_F[2OF2]                                 | 00ffe9d7 |       |       |
| LA_ALT_SPR_M_GRENZ[1OF2]                               | 00ffe9d8 |       |       |
| LA_ALT_SPR_M_GRENZ[2OF2]                               | 00ffe9d9 |       |       |
| LA_ALT_SPR_F_GRENZ[1OF2]                               | 00ffe9da |       |       |
| LA_ALT_SPR_F_GRENZ[2OF2]                               | 00ffe9db |       |       |
| USV_SPR_M_QUOT[1OF2]                                   | 00ffe9dc |       |       |
| USV_SPR_M_QUOT[2OF2]                                   | 00ffe9de |       |       |
| USV_SPR_F_QUOT[1OF2]                                   | 00ffe9e0 |       |       |
| USV_SPR_F_QUOT[2OF2]                                   | 00ffe9e2 |       |       |
| USV_SPR_M_QUOT_SUM[1OF2]                               | 00ffe9e4 |       |       |
| USV_SPR_M_QUOT_SUM[2OF2]                               | 00ffe9e8 |       |       |
| USV_SPR_F_QUOT_SUM[1OF2]                               | 00ffe9ec |       |       |
| USV_SPR_F_QUOT_SUM[2OF2]                               | 00ffe9f0 |       |       |
| USV_SPR_MAGER_GEM[1OF2]                                | 00ffe9f4 |       |       |
| USV_SPR_MAGER_GEM[2OF2]                                | 00ffe9f6 |       |       |
| USV_SPR_FETT_GEM[1OF2]                                 | 00ffe9f8 |       |       |
| USV_SPR_FETT_GEM[2OF2]                                 | 00ffe9fa |       |       |
| USN_SOLL                                               | 00ffea14 |       |       |
| USN1_FILT                                              | 00ffea16 |       |       |
| USN2_FILT                                              | 00ffea18 |       |       |
| USN_DIF[1OF2]                                          | 00ffea1a |       |       |
| USN_DIF[2OF2]                                          | 00ffea1c |       |       |
| LANK_ST_EIN1                                           | 00ffea1e |       |       |
| LANK_ST_EIN2                                           | 00ffea1f |       |       |
| LANK_ST_AUS                                            | 00ffea20 |       |       |
| LANK_P[1OF2]                                           | 00ffea22 |       |       |
| LANK_P[2OF2]                                           | 00ffea24 |       |       |
| LANK_I[1OF2]                                           | 00ffea26 |       |       |
| LANK_I[2OF2]                                           | 00ffea28 |       |       |
| LANK_P_TV[1OF2]                                        | 00ffea2a |       |       |
| LANK_P_TV[2OF2]                                        | 00ffea2c |       |       |
| LANK_I_TV[1OF2]                                        | 00ffea2e |       |       |
| LANK_I_TV[2OF2]                                        | 00ffea30 |       |       |
| LANK_I_TV_GEM[1OF2]                                    | 00ffea32 |       |       |
| LANK_I_TV_GEM[2OF2]                                    | 00ffea34 |       |       |
| LANK_I_AD[1OF2]                                        | 00ffea36 |       |       |
| LANK_I_AD[2OF2]                                        | 00ffea38 |       |       |
| LANK_P_ML_FAK[1OF2]                                    | 00ffea3a |       |       |
| LANK_P_ML_FAK[2OF2]                                    | 00ffea3b |       |       |
| LANK_I_ML_FAK[1OF2]                                    | 00ffea3c |       |       |
| LANK_I_ML_FAK[2OF2]                                    | 00ffea3d |       |       |
| LANK_P_KAT_KONV[1OF2]                                  | 00ffea3e |       |       |
| LANK_P_KAT_KONV[2OF2]                                  | 00ffea3f |       |       |
| LANK_TV[1OF2]                                          | 00ffea40 |       |       |
| LANK_TV[2OF2]                                          | 00ffea42 |       |       |
| LANK_TV_LONG[1OF2]                                     | 00ffea44 |       |       |
| LANK_TV_LONG[2OF2]                                     | 00ffea48 |       |       |
| LA_SUM_TV1                                             | 00ffea4c |       |       |
| LA_SUM_TV2                                             | 00ffea4e |       |       |
| TZ_ED[1OF8]                                            | 00ffea50 |       |       |
| TZ_ED[2OF8]                                            | 00ffea51 |       |       |
| TZ_ED[3OF8]                                            | 00ffea52 |       |       |
| TZ_ED[4OF8]                                            | 00ffea53 |       |       |
| TZ_ED[5OF8]                                            | 00ffea54 |       |       |
| TZ_ED[6OF8]                                            | 00ffea55 |       |       |
| TZ_ED[7OF8]                                            | 00ffea56 |       |       |
| TZ_ED[8OF8]                                            | 00ffea57 |       |       |
| TZ_ZKUE_INFO                                           | 00ffea58 |       |       |
| TZ_ZKUE_ERROR                                          | 00ffea5a |       |       |
| TZ_ZKUE_SPERR                                          | 00ffea5b |       |       |
| TZ_ZKUE_DIAG                                           | 00ffea5c |       |       |
| LU_ST                                                  | 00ffea62 |       |       |
| LU_IDLE_TRIGGER                                        | 00ffea63 |       |       |
| LU_AUS_ZYL                                             | 00ffea64 |       |       |
| LU_SCHWELLE                                            | 00ffea66 |       |       |
| LU[1OF8]                                               | 00ffea68 |       |       |
| LU[8OF8]                                               | 00ffea76 |       |       |
| LU_STA                                                 | 00ffea78 |       |       |
| LU_DYN                                                 | 00ffea7a |       |       |
| LU_KRU                                                 | 00ffea7c |       |       |
| LU_KRU_TP                                              | 00ffea7e |       |       |
| LU_TS                                                  | 00ffea80 |       |       |
| LU_PR                                                  | 00ffea82 |       |       |
| LU_ZYL                                                 | 00ffea83 |       |       |
| LU_ZYL_IND                                             | 00ffea84 |       |       |
| LU_TS_ROH[1OF8]                                        | 00ffea86 |       |       |
| LU_TS_ROH[8OF8]                                        | 00ffea94 |       |       |
| LU_TS_FIFO[1OF8]                                       | 00ffea96 |       |       |
| LU_ADAP_DTS0                                           | 00ffeaa6 |       |       |
| LU_ADAP[1OF8]                                          | 00ffeaa8 |       |       |
| LU_ADAP[2OF8]                                          | 00ffeaaa |       |       |
| LU_OFFS[1OF8]                                          | 00ffeab8 |       |       |
| LU_OFFS[2OF8]                                          | 00ffeab9 |       |       |
| LU_OFFS[3OF8]                                          | 00ffeaba |       |       |
| LU_OFFS[4OF8]                                          | 00ffeabb |       |       |
| LU_OFFS[5OF8]                                          | 00ffeabc |       |       |
| LU_OFFS[6OF8]                                          | 00ffeabd |       |       |
| LU_OFFS[8OF8]                                          | 00ffeabf |       |       |
| LU_FAKT[1OF8]                                          | 00ffeac0 |       |       |
| LU_FAKT[2OF8]                                          | 00ffeac1 |       |       |
| LU_FAKT[3OF8]                                          | 00ffeac2 |       |       |
| LU_FAKT[4OF8]                                          | 00ffeac3 |       |       |
| LU_FAKT[5OF8]                                          | 00ffeac4 |       |       |
| LU_FAKT[6OF8]                                          | 00ffeac5 |       |       |
| LU_FAKT[8OF8]                                          | 00ffeac7 |       |       |
| LU_FAKT_KRU                                            | 00ffeac8 |       |       |
| LU_FILT_KRU                                            | 00ffeac9 |       |       |
| LU_RF_MIN                                              | 00ffeaca |       |       |
| LU_MD_DELTA_POS                                        | 00ffeacc |       |       |
| LU_MD_DELTA_NEG                                        | 00ffeace |       |       |
| LU_KRAFTSCHLUSS_OLD                                    | 00ffead0 |       |       |
| LU_MD_OLD                                              | 00ffead2 |       |       |
| LU_TZ_OLD                                              | 00ffead4 |       |       |
| LU_TI_ST_SOLL_OLD                                      | 00ffead6 |       |       |
| LU_IDLE_DELAY                                          | 00ffead7 |       |       |
| LU_KUPPL_DELAY                                         | 00ffead8 |       |       |
| LU_ADAP_DELAY                                          | 00ffead9 |       |       |
| LU_SEGM_AUSBLEND                                       | 00ffeada |       |       |
| LU_MERK_TI_DONE                                        | 00ffeadb |       |       |
| LU_T_LAST_SEG                                          | 00ffeadc |       |       |
| LU_T_LAST_TIM                                          | 00ffeade |       |       |
| LU_ADAP_CNT                                            | 00ffeae0 |       |       |
| LU_ADAP_FILT                                           | 00ffeae2 |       |       |
| LU_ADAP_SCHW                                           | 00ffeae4 |       |       |
| LU_NO_ACTIVE_CNT                                       | 00ffeae6 |       |       |
| LU_NO_CNT                                              | 00ffeaea |       |       |
| TEFC_TEA_ST                                            | 00ffeaf0 |       |       |
| TEFC_FLAGS                                             | 00ffeaf1 |       |       |
| TETV_FC                                                | 00ffeaf2 |       |       |
| TEFC_T_TEA_DLY                                         | 00ffeaf4 |       |       |
| TEFC_T_LL_DLY                                          | 00ffeaf5 |       |       |
| TEFC_LL_KKOS_AUS                                       | 00ffeaf6 |       |       |
| TEFC_LL_KKOS_EIN                                       | 00ffeaf8 |       |       |
| TEFC_LL_MESS                                           | 00ffeafa |       |       |
| TEFC_TEA_CNT                                           | 00ffeafb |       |       |
| TEFC_TEA_OK                                            | 00ffeafc |       |       |
| TEFC_LL_CNT                                            | 00ffeafd |       |       |
| TEFC_LL_OK                                             | 00ffeafe |       |       |
| TEFC_LWS_LRW_START                                     | 00ffeb00 |       |       |
| TEFC_UB_START                                          | 00ffeb02 |       |       |
| TEFC_LL_N_ALT                                          | 00ffeb04 |       |       |
| TEFC_LL_ML_ALT                                         | 00ffeb06 |       |       |
| TEFC_LL_DELTA                                          | 00ffeb08 |       |       |
| TEFC_ED                                                | 00ffeb0a |       |       |
| LL_BANK                                                | 00ffeb10 |       |       |
| LL_ADA_ANZ                                             | 00ffeb11 |       |       |
| LL_CASE                                                | 00ffeb12 |       |       |
| LL_T_Z[1OF8]                                           | 00ffeb14 |       |       |
| LLSYNC_ST                                              | 00ffeb34 |       |       |
| LLSYNC_AKTIV                                           | 00ffeb35 |       |       |
| LL_T_MITTEL                                            | 00ffeb36 |       |       |
| LL_NZYL_ANZ                                            | 00ffeb3a |       |       |
| LL_N_ANZ                                               | 00ffeb3c |       |       |
| LL_ABW[1OF8]                                           | 00ffeb3e |       |       |
| EVAN1_IMPULS                                           | 00ffeb52 |       |       |
| EVAN1_ZAHN_CNT                                         | 00ffeb54 |       |       |
| EVAN1_T_DRUCK                                          | 00ffeb56 |       |       |
| EVAN1_LAST_SYS_TIME                                    | 00ffeb5a |       |       |
| EVAN1_IST_POS[1OF6]                                    | 00ffeb5c |       |       |
| EVAN1_IST_POS[2OF6]                                    | 00ffeb5e |       |       |
| EVAN1_IST_POS[3OF6]                                    | 00ffeb60 |       |       |
| EVAN1_IST_POS[4OF6]                                    | 00ffeb62 |       |       |
| EVAN1_IST_POS[5OF6]                                    | 00ffeb64 |       |       |
| EVAN1_IST_POS[6OF6]                                    | 00ffeb66 |       |       |
| EVAN1_GPOS                                             | 00ffeb68 |       |       |
| EVAN1_FPOS                                             | 00ffeb6a |       |       |
| EVAN1_IST_FILT                                         | 00ffeb6c |       |       |
| EVAN1_SOLL                                             | 00ffeb6e |       |       |
| EVAN1_XD                                               | 00ffeb70 |       |       |
| EVAN1_XD_FILT                                          | 00ffeb72 |       |       |
| EVAN1_F                                                | 00ffeb74 |       |       |
| EVAN1_S                                                | 00ffeb76 |       |       |
| EVAN1_SOLL_DS2                                         | 00ffeb78 |       |       |
| EVAN1_ED_HALL                                          | 00ffeb79 |       |       |
| EVAN1_ED_FRUEH                                         | 00ffeb7a |       |       |
| EVAN1_ED_SPAET                                         | 00ffeb7b |       |       |
| EVAN1_ED_REGLER                                        | 00ffeb7c |       |       |
| EVAN1_ED_ADAP                                          | 00ffeb7d |       |       |
| EVAN1_ST_VERST                                         | 00ffeb7e |       |       |
| EVAN1_ST_DICHT                                         | 00ffeb7f |       |       |
| EVAN1_VERST_FRUEH                                      | 00ffeb80 |       |       |
| EVAN1_VERST_SPAET                                      | 00ffeb82 |       |       |
| EVAN_SOLL_DMAX                                         | 00ffeb84 |       |       |
| EVAN_KATH_FAKTOR                                       | 00ffeb86 |       |       |
| EVAN_BEGR_FAKTOR                                       | 00ffeb88 |       |       |
| EVAN_BEGR_DAUER                                        | 00ffeb8a |       |       |
| VAN_KATH_DAUER                                         | 00ffeb8c |       |       |
| EVAN1_ADAP_DAUER                                       | 00ffeb8e |       |       |
| EVAN1_ADAP_T_START                                     | 00ffeb90 |       |       |
| EVAN1_ADAP                                             | 00ffeb92 |       |       |
| EVAN1_ADAP_TIME                                        | 00ffeb93 |       |       |
| EVAN1_ANSCHL                                           | 00ffeb94 |       |       |
| EVAN1_SMG_ST                                           | 00ffeb96 |       |       |
| EVAN1_SMG_DAUER                                        | 00ffeb97 |       |       |
| AVAN1_IMPULS                                           | 00ffeb98 |       |       |
| AVAN1_IMP_COUNTER                                      | 00ffeb9a |       |       |
| AVAN1_IST_POS[1OF7]                                    | 00ffeb9c |       |       |
| AVAN1_IST_POS[2OF7]                                    | 00ffeb9e |       |       |
| AVAN1_IST_POS[3OF7]                                    | 00ffeba0 |       |       |
| AVAN1_IST_POS[4OF7]                                    | 00ffeba2 |       |       |
| AVAN1_IST_POS[5OF7]                                    | 00ffeba4 |       |       |
| AVAN1_IST_POS[6OF7]                                    | 00ffeba6 |       |       |
| AVAN1_IST_POS[7OF7]                                    | 00ffeba8 |       |       |
| AVAN1_GPOS                                             | 00ffebaa |       |       |
| AVAN1_FPOS                                             | 00ffebac |       |       |
| AVAN1_IST_FILT                                         | 00ffebae |       |       |
| AVAN1_SOLL                                             | 00ffebb0 |       |       |
| AVAN1_XD                                               | 00ffebb2 |       |       |
| AVAN1_XD_FILT                                          | 00ffebb4 |       |       |
| AVAN1_F                                                | 00ffebb6 |       |       |
| AVAN1_S                                                | 00ffebb8 |       |       |
| AVAN1_SOLL_DS2                                         | 00ffebba |       |       |
| AVAN1_KH_START                                         | 00ffebbb |       |       |
| AVAN_SOLL_DMAX                                         | 00ffebbc |       |       |
| AVAN1_ED_HALL                                          | 00ffebbe |       |       |
| AVAN1_ED_FRUEH                                         | 00ffebbf |       |       |
| AVAN1_ED_SPAET                                         | 00ffebc0 |       |       |
| AVAN1_ED_REGLER                                        | 00ffebc1 |       |       |
| AVAN1_ED_ADAP                                          | 00ffebc2 |       |       |
| AVAN1_ST_VERST                                         | 00ffebc3 |       |       |
| AVAN1_ST_DICHT                                         | 00ffebc4 |       |       |
| AVAN1_VERST_FRUEH                                      | 00ffebc6 |       |       |
| AVAN1_VERST_SPAET                                      | 00ffebc8 |       |       |
| AVAN1_ADAP_DAUER                                       | 00ffebca |       |       |
| AVAN1_ADAP_T_START                                     | 00ffebcc |       |       |
| AVAN1_ADAP                                             | 00ffebce |       |       |
| AVAN1_ADAP_TIME                                        | 00ffebcf |       |       |
| AVAN1_ANSCHL                                           | 00ffebd0 |       |       |
| CAN_ERROR_FLAGS_S                                      | 00ffebe2 |       |       |
| CAN_ERRORCOUNT_S                                       | 00ffebe4 |       |       |
| CAN_ISR_COUNT_S                                        | 00ffebe6 |       |       |
| CAN_ED_TSPERR_S                                        | 00ffebe8 |       |       |
| CAN_ED_S                                               | 00ffebe9 |       |       |
| CAN_SMG_ST                                             | 00ffebea |       |       |
| CAN_SMG_EMPF                                           | 00ffebeb |       |       |
| DB_TBGND                                               | 00ffefd0 |       |       |
| DB_TBGND_AV                                            | 00ffefd2 |       |       |
| DB_TBGND_MAX                                           | 00ffefd4 |       |       |
| EXC_PC                                                 | 00ffefd8 |       |       |
| EXC_VEKTOR                                             | 00ffefdc |       |       |
| EXC_COUNTER                                            | 00ffefde |       |       |
| EXC_ADR                                                | 00ffefe0 |       |       |
| EXC_SSW                                                | 00ffefe4 |       |       |
| PCNTRL_RESET_COUNT                                     | 00ffefe6 |       |       |
| PCNTRL_RESET_ZUSTAND                                   | 00ffefe7 |       |       |
| PWG_MODE                                               | 00ffefe9 |       |       |
| WDK_MODE                                               | 00ffefea |       |       |
| SYSERRORCODE                                           | 00ffefec |       |       |
| SYSERRORCOUNT                                          | 00ffefee |       |       |
| SYSERRORTN                                             | 00ffefef |       |       |
| POR_MUSTER                                             | 00ffeff8 |       |       |
| POR                                                    | 00ffeffc |       |       |
| AVAN1_VENTIL_F                                         | 00fff428 |       |       |
| AVAN1_VENTIL_S                                         | 00fff430 |       |       |
| EVAN1_VENTIL_F                                         | 00fff438 |       |       |
| EVAN1_VENTIL_S                                         | 00fff440 |       |       |
| RESET_STATUS                                           | 00fffa07 |       |       |
| EKP_HIGHTIME                                           | 00ffff04 |       |       |
| EKP_PERIOD                                             | 00ffff06 |       |       |
| TPU_SEGM_PERIOD                                        | 00ffff10 |       |       |
| TPU_PMMX_STATUS                                        | 00ffff14 |       |       |
| TPU_STARTPERIOD                                        | 00ffff16 |       |       |
| PSP1_HIGH_TIME                                         | 00ffff22 |       |       |
| PSP1_END_ANGLE                                         | 00ffff24 |       |       |
| PSP2_HIGH_TIME                                         | 00ffff32 |       |       |
| PSP2_END_ANGLE                                         | 00ffff34 |       |       |
| PSP3_HIGH_TIME                                         | 00ffff42 |       |       |
| PSP3_END_ANGLE                                         | 00ffff44 |       |       |
| PSP4_HIGH_TIME                                         | 00ffff52 |       |       |
| PSP4_END_ANGLE                                         | 00ffff54 |       |       |
| PSP5_HIGH_TIME                                         | 00ffff62 |       |       |
| PSP5_END_ANGLE                                         | 00ffff64 |       |       |
| PSP6_HIGH_TIME                                         | 00ffff72 |       |       |
| PSP6_END_ANGLE                                         | 00ffff74 |       |       |
| PSP7_END_ANGLE                                         | 00ffff84 |       |       |
| PSP8_END_ANGLE                                         | 00ffff94 |       |       |
| TPU_TOOTH_PERIOD                                       | 00fffffc |       |       |