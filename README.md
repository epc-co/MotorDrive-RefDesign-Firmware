# EPC Reference Designs Firmware

Repository for EPC's application reference designs firmware.

Here you can find both the projects **source code** and the **compiled executables** (binaries) if you want to start right away.

## Motor Drive Setup

Motor Drive Section is intended for motor drive reference designs.\
Each reference design is composed of 4 pieces:

- Controller (MCU) board
- EPC adapter board
- EPC power board (inverter)
- Motor

![Boards Setup](assets/board_setup.png)

**Setup example**:

- STM32 Nucleo G431RB +  EPC9147C + EPC9176 + Teknic Motor M-3411P-LN-08D

> There are several combinations, follow the instruction on the [Cross-Reference Table](#cross-reference-table) or on the [Excel sheet ](/FindYourFirmwarePackage.xlsx) to download proper package.

## Supported Motors

We currently support and provide optimized firmware for the following motor types. Each motor configuration has been thoroughly tested across our supported power boards and microcontroller families.

| Motor Image | Model | Description | Useful Links |
| :---: | :--- | :--- | :--- |
| ![Motor Teknic M-3411P-LN-08D](https://teknic.com/images/hudson_341.png) | ***Teknic M-3411P-LN-08D*** | General-purpose high-efficiency brushless motor suitable for industrial automation and general drive applications. Supports both sensorless and sensored (optical encoder/hall) feedback. | • [Motor Website](https://teknic.com/hudson-model/M-3411P-LN-08D/) |
| <img src="assets/Motor Unitree A1.png" width="150" alt="Unitree A1 Motor"> | ***Unitree A1*** | BLDC motor with high gear-ratio reducer for robotic applications. Shaft-mounted magnet for position sensing. | • [Motor Website](https://www.unitree.com/a1/motor) |
| <img src="assets/Motor MG8008E-i9.png" width="150" alt="MG8008E-i9 Motor"> | ***MG8008E-i9*** | BLDC motor with high gear-ratio reducer for robotic applications. Shaft-mounted magnet for position sensing. |  |

> 💡 **Note:** related JSON files for *ST Motor Control Workbench 6* are available below


## Cross-Reference Table

Use this table to find the firmware package that match you **inverter** and your **microcontroller**.

### Boards w/ integrated MCU

|      | Teknic Motor (*DummyNema*)<br>[STMCWB6 Desc (JSON)](./STMCW6%20Boards%20and%20Motors/epc_dummy_nema_motor.json) | Unitree A1 Motor<br>[STMCWB6 Desc (JSON)](./STMCW6%20Boards%20and%20Motors/unitree_a1.json) | MG8008E-i9 Motor<br>[STMCWB6 Desc (JSON)](./STMCW6%20Boards%20and%20Motors/MG8008E-i9.json) |
|  ---:|:-:|:-:|:-:|
|**[EPC91118][epc91118]**<br>[STMCWB6 Desc (JSON)](./STMCW6%20Boards%20and%20Motors/EPC91118.json)|*Sensorless*<br>**[Executables][out_stm32_epc91118_dummynema]**<br>[Source Code][src_stm32_epc91118_dummynema]|*Sensored*<br>**[Executables][out_stm32_epc91118_unitree]**<br>[Source Code][src_stm32_epc91118_unitree]| |
|**[EPC91120][epc91120]**<br>[STMCWB6 Desc (JSON)](./STMCW6%20Boards%20and%20Motors/EPC91120.json)|*Sensorless*<br>**[Executables][out_stm32_epc91120_dummynema]**<br>[Source Code][src_stm32_epc91120_dummynema]|*Sensored*<br>**[Executables][out_stm32_epc91120_unitree]**<br>[Source Code][src_stm32_epc91120_unitree]| |
|**[EPC91122][epc91122]**<br>[STMCWB6 Desc (JSON)](./STMCW6%20Boards%20and%20Motors/EPC91122.json)|*Sensorless*<br>**[Executables][out_stm32_epc91122_dummynema]**<br>[Source Code][src_stm32_epc91122_dummynema]|*Sensored*<br>**[Executables][out_stm32_epc91122_unitree]**<br>[Source Code][src_stm32_epc91122_unitree]| |
|**[EPC91132][epc91132]**<br>[STMCWB6 Desc (JSON)](./STMCW6%20Boards%20and%20Motors/EPC91132.json)|*Sensorless*<br>**[Executables][out_stm32_epc91132_dummynema]**<br>[Source Code][src_stm32_epc91132_dummynema]|                                                                                                        |*Sensored*<br>**[Executables][out_stm32_epc91132_mg8008_i9]**<br>[Source Code][src_stm32_epc91132_mg8008_i9]|

### Boards w/ MCU interface connector

|      | ![](assets/Microchip_Logo%20(Custom).png)<br>Microchip<br>*MA330031-2 PIM*<br></br>| ![](assets/ST_Logo%20(Custom).png)<br>STM32 WB5<br>*Nucleo G431RB*<br></br>| ![](assets/ST_Logo%20(Custom).png)<br>STM32 WB6<br>*Nucleo G431RB*<br>[Motor JSON](./STMCW6%20Boards%20and%20Motors/epc_dummy_nema_motor.json)| ![](assets/Renesas_Logo%20(Custom).png)<br>Renesas<br>*RA6T2*<br></br> | ![](assets/TI_Logo%20(Custom).png)<br>TI<br>*LaunchXL-F28069M*<br></br>|
|  ---:|:-:|:-:|:-:|:-:|:-:|
|**Adapter Board →**|**[EPC9147A][epc9147a]**|**[EPC9147C][epc9147c]**|**[EPC9147C][epc9147c]**|**[EPC9147D][epc9147d]**|**[EPC9147B][epc9147b]**|
|**[EPC91124][epc91124]**|-|-|**[Executables][out_stm32_epc91124]**<br>[Source Code][src_stm32_epc91124]<br>[Board JSON](./STMCW6%20Boards%20and%20Motors/EPC91124.json)|-|-|
|**[EPC91125][epc91125]**|-|-|**[Executables][out_stm32_epc91125]**<br>[Source Code][src_stm32_epc91125]<br>[Board JSON](./STMCW6%20Boards%20and%20Motors/EPC91125.json)|-|-|
|**[EPC91126][epc91126]**|-|-|**[Executables][out_stm32_epc91126]**<br>[Source Code][src_stm32_epc91126]<br>[Board JSON](./STMCW6%20Boards%20and%20Motors/EPC91126.json)|-|-|
|**[EPC91121][epc91121]**|-|-|**[Executables][out_stm32_epc91121]**<br>[Source Code][src_stm32_epc91121]<br>[Board JSON](./STMCW6%20Boards%20and%20Motors/EPC91121.json)|-|-|
|**[EPC91202][epc91202]**|-|-|**[Executables][out_stm32_epc91202]**<br>[Source Code][src_stm32_epc91202]<br>[Board JSON](./STMCW6%20Boards%20and%20Motors/EPC91202.json)|-|-|
|**[EPC91200][epc91200]**|-|-|**[Executables][out_stm32_epc91200]**<br>[Source Code][src_stm32_epc91200]<br>[Board JSON](./STMCW6%20Boards%20and%20Motors/EPC91200.json)|-|-|
|**[EPC9196][epc9196]**|-|-|**[Executables][out_stm32_epc9196]**<br>[Source Code][src_stm32_epc9196]<br>[Board JSON](./STMCW6%20Boards%20and%20Motors/EPC9196.json)|-|-|
|**[EPC9176][epc9176]**|**[Executables][out_mchp_epc9176]**<br>[Source Code][src_mchp_epc9176]|**[Executables][out_stm32_epc9176]**<br>[Source Code][src_stm32_epc9176]|-|-|**[Executables][out_ti]**<br>[Source Code][src_ti]|
|**[EPC91104][epc91104]**|-|-|**[Executables][out_stm32_epc91104]**<br>[Source Code][src_stm32_epc91104]<br>[Board JSON](./STMCW6%20Boards%20and%20Motors/EPC91104.json)|-|-|
|**[EPC9193][epc9193]**|**[Executables][out_mchp_epc9194]**<br>[Source Code][src_mchp_epc9194]|**[Executables][out_stm32_epc9194]**<br>[Source Code][src_stm32_epc9194]|-|-|-|
|**[EPC9193HC][epc9193]**|**[Executables][out_mchp_epc9194]**<br>[Source Code][src_mchp_epc9194]|**[Executables][out_stm32_epc9194]**<br>[Source Code][src_stm32_epc9194]|-|-|-|
|**[EPC9194][epc9194]**|**[Executables][out_mchp_epc9194]**<br>[Source Code][src_mchp_epc9194]|**[Executables][out_stm32_epc9194]**<br>[Source Code][src_stm32_epc9194]|-|**[Executables][out_renesas_epc9194]**<br>[Source Code][src_renesas_epc9194]|-|
|**[EPC9173][epc9173]**|**[Executables][out_mchp_epc9194]**<br>[Source Code][src_mchp_epc9194]|**[Executables][out_stm32_epc9194]**<br>[Source Code][src_stm32_epc9194]|-|-|**[Executables][out_ti]**<br>[Source Code][src_ti]|
|**[EPC9186][epc9186]**|-|**[Executables][out_stm32_epc9186]**<br>[Source Code][src_stm32_epc9186]|-|-|-|
|[⚠️EPC9145][epc9145]|**[Executables][out_mchp_epc9145]**<br>[Source Code][src_mchp_epc9145]|**[Executables][out_stm32_epc9145]**<br>[Source Code][src_stm32_epc9145]|-|-|**[Executables][out_ti]**<br>[Source Code][src_ti]|
|[⚠️EPC9146][epc9146]|**[Executables][out_mchp_epc9146]**<br>[Source Code][src_mchp_epc9146]|**[Executables][out_stm32_epc9146]**<br>[Source Code][src_stm32_epc9146]|-|-|**[Executables][out_ti]**<br>[Source Code][src_ti]|
|[⚠️EPC9167][epc9167]|**[Executables][out_mchp_epc9145]**<br>[Source Code][src_mchp_epc9145]|**[Executables][out_stm32_epc9145]**<br>[Source Code][src_stm32_epc9145]|-|-|**[Executables][out_ti]**<br>[Source Code][src_ti]|
|[⚠️EPC9167HC][epc9167]|**[Executables][out_mchp_epc9145]**<br>[Source Code][src_mchp_epc9145]|**[Executables][out_stm32_epc9145]**<br>[Source Code][src_stm32_epc9145]|-|-|**[Executables][out_ti]**<br>[Source Code][src_ti]|

> :warning: **Warning:** obsolete board

> :memo: **Note:** missing packages for a specific reference design can be easily derived starting from a project for a different inverter but with the same microcontroller

<!-- ## Instructions

- Open the `FindYourFirmwarePackage.xlsx` file
- Use the filter combo box to select which .zip directory to download
- Download proper zip file
- Unzip the file in your hard disk preservign the directory structure
- Use specific vendor IDE tools to download executable to the flash and/or to compile the source code -->


<!-- --- CROSS-REF TABLE LINKS --- -->

<!-- Adapter Boards -->
[epc9147a]: https://epc-co.com/epc/products/evaluation-boards/epc9147a
[epc9147b]: https://epc-co.com/epc/products/evaluation-boards/epc9147b
[epc9147c]: https://epc-co.com/epc/products/evaluation-boards/epc9147c
[epc9147d]: https://epc-co.com/epc/products/evaluation-boards/epc9147d

<!-- Inverter Boards -->
[epc91124]: https://epc-co.com/epc/products/evaluation-boards/epc91124
[epc91125]: https://epc-co.com/epc/products/evaluation-boards/epc91125
[epc91126]: https://epc-co.com/epc/products/evaluation-boards/epc91126
[epc91121]: https://epc-co.com/epc/products/evaluation-boards/epc91121
[epc91202]: https://epc-co.com/epc/products/evaluation-boards/epc91202
[epc91200]: https://epc-co.com/epc/products/evaluation-boards/epc91200
[epc91104]: https://epc-co.com/epc/products/evaluation-boards/epc91104
[epc9196]: https://epc-co.com/epc/products/evaluation-boards/epc9196
[epc91118]: https://epc-co.com/epc/products/evaluation-boards/epc91118
[epc91120]: https://epc-co.com/epc/products/evaluation-boards/epc91120
[epc91122]: https://epc-co.com/epc/products/evaluation-boards/epc91122
[epc91132]: https://epc-co.com/epc/products/evaluation-boards/epc91132
[epc9176]: https://epc-co.com/epc/products/evaluation-boards/EPC9176
[epc9193]: https://epc-co.com/epc/products/demo-boards/EPC9193.aspx
[epc9194]: https://epc-co.com/epc/products/evaluation-boards/EPC9194
[epc9173]: https://epc-co.com/epc/products/evaluation-boards/EPC9173
[epc9186]: https://epc-co.com/epc/products/evaluation-boards/EPC9186
[epc9145]: https://epc-co.com/epc/products/evaluation-boards/EPC9145
[epc9146]: https://epc-co.com/epc/products/evaluation-boards/EPC9146
[epc9167]: https://epc-co.com/epc/products/evaluation-boards/EPC9167

<!-- Firmware Source & Packages -->
<!-- STM32 -->
[out_stm32_epc91124]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC91124_1_0-DummyNema34_50k_50n.zip
[out_stm32_epc91125]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC91125_1_0-DummyNema34_50k_50n.zip
[out_stm32_epc91126]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC91126_1_0-DummyNema34_50k_50n.zip
[out_stm32_epc91121]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC91121_1_0-DummyNema34_50k_50n.zip
[out_stm32_epc91202]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC91202_1_0-DummyNema34_50k_50n.zip
[out_stm32_epc91200]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC91200_1_0-DummyNema34_50k_50n.zip
[out_stm32_epc91104]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC91104_1_0-DummyNema34_50k_50n.zip
[out_stm32_epc9196]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC9196_1_0-DummyNema34_50k_50n.zip
[out_stm32_epc91118_dummynema]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/EPC91118_DummyNema_50kHz_50ns_sensorless.zip
[out_stm32_epc91118_unitree]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/EPC91118_Unitree_100kHz_50ns_sensored.zip
[out_stm32_epc91120_dummynema]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/EPC91120_DummyNema_50kHz_50ns_sensorless.zip
[out_stm32_epc91120_unitree]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/EPC91120_Unitree_100kHz_50ns_sensored.zip
[out_stm32_epc91122_dummynema]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/EPC91122_DummyNema_50kHz_50ns_sensorless.zip
[out_stm32_epc91122_unitree]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/EPC91122_Unitree_100kHz_50ns_sensored.zip
[out_stm32_epc91132_dummynema]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/EPC91132_DummyNema_100kHz_20ns_sensorless.zip
[out_stm32_epc91132_mg8008_i9]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/EPC91132_MG8008E-i9_100kHz_50ns_sensored.zip
[out_stm32_epc9145]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC9145-DummyNema34_50k_100n_output.zip
[out_stm32_epc9146]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC9146_2_1-DummyNema34_50k_100n_output.zip
[out_stm32_epc9176]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC9176_1_0-DummyNema34_50k_100n_output.zip
[out_stm32_epc9186]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC9186-DummyNema34_50k_100n_output.zip
[out_stm32_epc9194]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/G431-EPC9194-DummyNema34_50k_100n_output.zip

[src_stm32_epc91124]: /firmware/G431-EPC91124_1_0-DummyNema34_50k_50n/G431-EPC91124_1_0-DummyNema34_50k_50n.zip
[src_stm32_epc91125]: /firmware/G431-EPC91125_1_0-DummyNema34_50k_50n/G431-EPC91125_1_0-DummyNema34_50k_50n.zip
[src_stm32_epc91126]: /firmware/G431-EPC91126_1_0-DummyNema34_50k_50n/G431-EPC91126_1_0-DummyNema34_50k_50n.zip
[src_stm32_epc91121]: /firmware/G431-EPC91121_1_0-DummyNema34_50k_50n/G431-EPC91121_1_0-DummyNema34_50k_50n.zip
[src_stm32_epc91202]: /firmware/G431-EPC91202_1_0-DummyNema34_50k_50n/G431-EPC91202_1_0-DummyNema34_50k_50n.zip
[src_stm32_epc91200]: /firmware/G431-EPC91200_1_0-DummyNema34_50k_50n/G431-EPC91200_1_0-DummyNema34_50k_50n.zip
[src_stm32_epc91104]: /firmware/G431-EPC91104_1_0-DummyNema34_50k_50n/G431-EPC91104_1_0-DummyNema34_50k_50n.zip
[src_stm32_epc9196]: /firmware/G431-EPC9196_1_0-DummyNema34_50k_50n/G431-EPC9196_1_0-DummyNema34_50k_50n.zip
[src_stm32_epc91118_dummynema]: /firmware/EPC91118_DummyNema_50kHz_50ns_sensorless/EPC91118_DummyNema_50kHz_50ns_sensorless.zip
[src_stm32_epc91118_unitree]: /firmware/EPC91118_Unitree_100kHz_50ns_sensored/EPC91118_Unitree_100kHz_50ns_sensored.zip
[src_stm32_epc91120_dummynema]: /firmware/EPC91120_DummyNema_50kHz_50ns_sensorless/EPC91120_DummyNema_50kHz_50ns_sensorless.zip
[src_stm32_epc91120_unitree]: /firmware/EPC91120_Unitree_100kHz_50ns_sensored/EPC91120_Unitree_100kHz_50ns_sensored.zip
[src_stm32_epc91122_dummynema]: /firmware/EPC91122_DummyNema_50kHz_50ns_sensorless/EPC91122_DummyNema_50kHz_50ns_sensorless.zip
[src_stm32_epc91122_unitree]: /firmware/EPC91122_Unitree_100kHz_50ns_sensored/EPC91122_Unitree_100kHz_50ns_sensored.zip
[src_stm32_epc91132_dummynema]: /firmware/EPC91132_DummyNema_100kHz_20ns_sensorless/EPC91132_DummyNema_100kHz_20ns_sensorless.zip
[src_stm32_epc91132_mg8008_i9]: /firmware/EPC91132_MG8008E-i9_100kHz_50ns_sensored/EPC91132_MG8008E-i9_100kHz_50ns_sensored.zip
[src_stm32_epc9145]: /firmware/G431-EPC9145-DummyNema34_50k_100n/G431-EPC9145-DummyNema34_50k_100n.zip
[src_stm32_epc9146]: /firmware/G431-EPC9146_2_1-DummyNema34_50k_100n/G431-EPC9146_2_1-DummyNema34_50k_100n.zip
[src_stm32_epc9176]: /firmware/G431-EPC9176_1_0-DummyNema34_50k_100n/G431-EPC9176_1_0-DummyNema34_50k_100n.zip
[src_stm32_epc9186]: /firmware/G431-EPC9186-DummyNema34_50k_100n/G431-EPC9186_1_0-DummyNema34_50k_100n.zip
[src_stm32_epc9194]: /firmware/G431-EPC9194-DummyNema34_50k_100n/G431-EPC9194-DummyNema34_50k_100n.zip

<!-- TI -->
[out_ti]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/InstaSPIN_F2806xM_UNIVERSAL_output.zip

[src_ti]: /firmware/InstaSPIN_F2806xM_UNIVERSAL/InstaSPIN_F2806xM_UNIVERSAL.zip

<!-- Renesas -->
[out_renesas_epc9194]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/RA6T2-EPC9194-DummyNema34-20k-2000n_output.zip

[src_renesas_epc9194]: /firmware/RA6T2-EPC9194-DummyNema34-20k-2000n/r01an6206xx0101-motor.zip

<!-- Microchip -->
[out_mchp_epc9146]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/sample-mb-33ep-epc9146_2_0_DummyNema34_14A_3_5A_1_5mohm_1_3krpm_100kHz_21ns_210412_output.zip
[out_mchp_epc9145]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/sample-mb-33ep256mc506-mclv2.X-Dummy_9145_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_210806_output.zip
[out_mchp_epc9176]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/sample-mb-33ep256mc506-mclv2.X-Dummy_9176_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_230125_output.zip
[out_mchp_epc9194]: https://github.com/epc-co/MotorDrive-RefDesign-Firmware/releases/latest/download/sample-mb-33ep256mc506-mclv2.X-Dummy_9194_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_240625_output.zip

[src_mchp_epc9146]: /firmware/sample-mb-33ep-epc9146_2_0_DummyNema34_14A_3_5A_1_5mohm_1_3krpm_100kHz_21ns_210412/sample-mb-33ep-epc9146_2_0_DummyNema34_14A_3_5A_1_5mohm_1_3krpm_100kHz_21ns_210412.zip
[src_mchp_epc9145]: /firmware/sample-mb-33ep256mc506-mclv2.X-Dummy_9145_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_210806/sample-mb-33ep256mc506-mclv2.X-Dummy_9145_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_210806.zip
[src_mchp_epc9176]: /firmware/sample-mb-33ep256mc506-mclv2.X-Dummy_9176_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_230125/sample-mb-33ep256mc506-mclv2.X-Dummy_9176_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_230125.zip
[src_mchp_epc9194]: /firmware/sample-mb-33ep256mc506-mclv2.X-Dummy_9194_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_240625/sample-mb-33ep256mc506-mclv2.X-Dummy_9194_14A_3A_1_0mohm_1_3krpm_100kHz_50ns_240625.zip
