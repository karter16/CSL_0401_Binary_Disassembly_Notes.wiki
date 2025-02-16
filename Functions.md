## Master Functions

Note: Function names in all caps are known (from documentation, etc.) to be the exact function name. Function names in lowercase or mixed case are best-guesses.

| Function Name | Address  | Notes                                                                                           |
|---------------|----------|-------------------------------------------------------------------------------------------------|
|               |0x000003e8|Sets up the SIM (System Integration Module)                                                      |
|               |0x00011472|Appears to read/write variables from/to the shared memory space between Master and slave         |
|task_10ms      |0x00012e14|The 10ms task                                                                                    |
|               |0x0001a8a4|Seems to be a function that validates that the CSL MAP sensor value is within bounds             |
|               |0x0001a9d2|Seems to be the function that determines the current AlphaN value                                |
|               |0x0001dd56|Determines which variable speed segments on the dash to illuminate based on oil temp             |
|               |0x0001ddfc|Seems to be a variation on 0x0001dd56. Unsure yet why there are two different functions          |
|egas_soll_berech|0x00022934|Final calculation of egas_soll                                                                  |
|egas_soll_bestimm|0x00022cd4|Determines in what way the target egas value should be calculated                              |
|               |0x0002abde|tz (ignition) related, retrieves the current map value based on operating mode                   |              
|               |0x0002acd6|Seems to be the Lambda sensor aging function (pg. 250 of the funktionsrahmen)                    |
|               |0x0002c1e2|It seems that this function re-evaluates the current Operating Mode. Timed loop?                 |
|               |0x0002d2e8|Appears to be the function that calculates oil level etc. for the CSL                            |
|               |0x0002f78a|Function possibly evaluates conditions to set MIL Malfunction Indicator Light/Check Engine Light |
|               |0x00035526|Looks like it iterates through 128 DTCs and does something                                       |
|               |0x000355b2|Loads key values into an array defined by the function parameter                                 |
|               |0x00040974|One of the curve lookup functions. Need to ID which one this is                                  |
|               |0x00040ad6|One of the table lookup functions. Need to ID which one this is                                  |

