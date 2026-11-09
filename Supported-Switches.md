Supported Switches
==================

Switches that have been tested with RTLPlayground and have a board definition in the tree. The list follows [doc/supported_devices.md](https://github.com/logicog/RTLPlayground/blob/main/doc/supported_devices.md) on `main`, which stays the reference; this page adds the build target and chip for each device.

Build for your device with `make MACHINE=<target>`. Several brands sell the same PCB, so they share a target. Always check the PCB in your unit against the PCB column before flashing.

- Ports: RJ45 + SFP
- Managed: whether the stock firmware is managed (web update possible) or unmanaged (flash programmer only)
- Flash: size of the SPI flash, `?` where nobody has reported it yet

| Brand | Model | Chip | Ports | Managed | Flash | `MACHINE=` | PCB |
|-------|-------|------|-------|---------|-------|------------|-----|
| Ampcom | WAM902-SWTG018AS | RTL8373 | 8 + 1 | No | 0.5M | `AMPCOM_WAM902_SWTG018AS` | [PCB-SWTG018AS-A V2.0.1_19649](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG018AS-A-V2.0.1_19649.md) |
| Binardat | 2G06-04210GSM | RTL8372 | 4 + 2 | No | 0.5M | `ONT_S207CW_62TS_SE` | [PCB-SWTG024AS-A-2.0.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/NONAME-20240111.md) |
| Davuaz | Da-K6501W | RTL8372 | 5 + 1 | No | ? | `DAVUAZ_DA_K6501W` | [PCB-K0501W-V2.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0501W-V2.0.md) |
| DOTX | DX-1009N | RTL8373 | 8 + 1 | No | 0.5M | `DOTX_DX_1009N` | [PCB-SWTG118AS-V1.0-11430](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG118AS-V1.0-11430.md) |
| FOXNEO | FNS-1200P | RTL8372 | 4 + 2 | No | 2M | `FOXNEO_FNS_1200P` | [PCB-K0402W-U13-V2.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0402W-U13-V2.0.md) |
| Goalake | IG108 | RTL8373 | 8 + 1 | No | 4M | `GOALAKE_IG108` | [PB-2132](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PB-2132.md) |
| GoodTop | GT-ST018M | RTL8373 | 8 + 1 | Yes | 2M | `GOODTOP_GT_ST018M` | [PCB-SWTG018AS-A V2.0.1_19649](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG018AS-A-V2.0.1_19649.md) |
| GoodTop | GT-ST024M | RTL8372 | 4 + 2 | Yes | 2M | `GOODTOP_GT_ST024M` | [PCB-SWTG024AS-A V2.0.1_19650](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-A-V2.0.1_19650.md) |
| Guangnianwei | 7018-2.5G | RTL8373 | 8 + 1 | No | 8M | `GUANGNIANWEI_7018_2_5G` | [F7008-2.5GPOE-V1.2](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/F7008-2.5GPOE-V1.2.md) |
| Hasivo | S1100P-8GT-1SX-S | RTL8373 | 8 + 1 | No | 2M | `HASIVO_S1100P_8GT_1SX_S` | [S1100P-8GT-1SX-73N-S-V1.01](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/S1100P-8GT-1SX-73N-S-V1.01.md) |
| Hasivo | S1100WP_8GT_1SX_SE | RTL8373 | 8 + 1 | Yes | 2M | `HASIVO_S1100WP_8GT_1SX_SE` | [S1100W-8GT-1SX_SE-V1.05](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/S1100W-8GT-1SX_SE_V1.05.md) |
| Hisource | Hi-K0402WS | RTL8372 | 4 + 2 | No | 2M | `HISOURCE_HI_K0402WS_PCB_K0402W_V2_0` | [PCB-K0402W-V2.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0402W-V2.0.md) |
| Hisource | Hi-K0402WS | RTL8372 | 4 + 2 | No | ? | `HISOURCE_HI_K0402WS_PCB_K0402W_V3_0` | [PCB-K0402W-V3.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0402W-V3.0.md) |
| Hisource | Hi-K0801WS | RTL8373 | 8 + 1 | No | ? | `HISOURCE_HI_K0801WS` | [PCB-K0801W-V2.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0801W-V2.0.md) |
| hongyavision | HYWS-SGT0204S | RTL8372 | 4 + 2 | No | 0.5M | `HONGYAVISION_HYWS_SGT0204S` | [2G5F4_10G2_V1.01](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2G5F4_10G2_V1.01.md) |
| hongyavision | LG-SG5T1 | RTL8372 | 5 + 1 | No | 0.5M | `SWTG024AS_V2_0` | [PCB-SWTG024AS-V2.0_16895](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-V2.0_16895.md) |
| Horaco | HC-SWTG124AS | RTL8372 | 4 + 2 | Yes | 2M | `HORACO_HC_SWTG124AS` | [PCB-SWTG024AS-A-V2.0.1_19650](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-A-V2.0.1_19650.md) |
| Horaco | HC-SWTGW215AS | RTL8372 | 5 + 1 | Yes | 2M | `SWTG024AS_A_V2_0_1_5C_1SFP` | [SWTG024AS-A-V2.0.1_19650_5C_1SFP](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-A-V2.0.1_19650.md) |
| Horaco | HC-SWTGW218AS | RTL8373 | 8 + 1 | Yes | ? | `SWTG018AS_A_V_2_0` | [PCB-SWTG018AS-A V2.0.1_19649](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG018AS-A-V2.0.1_19649.md) |
| Horaco | HC-SWTG218AS | RTL8373 | 8 + 1 | Yes | 2M | `HORACO_HC_SWTG218AS` | [PCB-SWTG018AS-A V2.0.1_19649](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG018AS-A-V2.0.1_19649.md) |
| Horaco | HC-SWTGW218AS | RTL8373 | 8 + 1 | Yes | 2M | `MOKERLINK_ZX_SWTGW218AS` | [SWTG118AS-V2.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG118AS-V2.0-16029.md) |
| Horaco | ZX310S-4T2XH | RTL8372 | 5 + 1 | Yes | 2M | `HORACO_ZX310S_4T2XH` | [PCB-SL310S-4T1T1X-V1.0.1-24107](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SL310S-4T1T1X-V1.0.1-24107.md) |
| Horaco | ZX310S-4T2XT | RTL8372 | 6 | Yes | 2M | `HORACO_ZX310S_4T2XT` | [PCB-310S-4T2XT-V1.0.0_22273](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-310S-4T2XT-V1.0.0_22273.md) |
| Horaco | ZX-SG4T2 | RTL8372 | 4 + 2 | No | 0.5M | `HORACO_ZX_SG4T2` | [SWTG024AS-A-V2.0.1_19650_4C_2SFP](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-A-V2.0.1_19650.md) |
| Horaco | ZX-SWTG124AS | RTL8372 | 4 + 2 | Yes | ? | `SWGT024_V2_0_MANAGED` | [PCB-SWTG024AS-V2.0-17452](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-V2.0-17452.md) |
| keepLINK | KP-9000-6XH-X2 | RTL8372 | 4 + 2 | No/Yes | ? | `KEEPLINK_KP_9000_6XH_X2` | [2M-PCB43-V1.2 / V2.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB43-V2.1.md) |
| keepLINK | KP-9000-6XHML-X2 | RTL8372 | 4 + 2 | No/Yes | ? | `KEEPLINK_KP_9000_6XHML_X2` | [2M-PCB43-V1.2 / V2.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB43-V2.1.md) |
| keepLINK | KP-9000-9XHML-X | RTL8373 | 8 + 1 | Yes | 2M | `KEEPLINK_KP_9000_9XHML_X_V2_2` | [2M-PCB23-V2.2](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB23-V2.2.md) |
| keepLINK | KP-9000-9XHML-X | RTL8373 | 8 + 1 | Yes | 2M | `KEEPLINK_KP_9000_9XHML_X_V3_1` | [2M-PCB23-V3.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB23-V3.1.md) |
| keepLINK | KP-9000-9XHML-X | RTL8373 | 8 + 1 | Yes | 2M | `KEEPLINK_KP_9000_9XHML_X_V3_2` | [2M-PCB23-V3.2](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB23-V3.2.md) |
| keepLINK | KP-9000-9XHP-X | ? | 8 + 1 | No | 4M | - | [2M-PCB51-ML-V1.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB51-ML-V1.1.md) |
| keepLINK | KP-9000-9XHPML-X | RTL8373 | 8 + 1 | Yes | 2M | `KEEPLINK_KP_9000_9XHPML_V1_2` | [2M-PCB51-ML-V1.2](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB51-ML-V1.2.md) |
| LIANGUO | HYWS-SGT0108S | RTL8373 | 8 + 1 | No | 0.5M | `LIANGUO_HYWS_SGT0108S` | [2G5F_20G_V1.01](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2G5F_20G_V1.01.md) |
| LIANGUO | SWTG024AS | RTL8372 | 4 + 2 | No | 0.5M | `SWGT024_V2_0_UNMANAGED` | [PCB-SWTG024AS-V2.0-17452](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-V2.0-17452.md) |
| LIANGUO | ZX-SWTGW215AS | RTL8372 | 5 + 1 | Yes | 2M | `LIANGUO_ZX_SWTGW215AS` | [PCB-SWTG115AS-V2.0 / PCB-SWTG115AS-V2.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG115AS-V2.0-16030.md) |
| MokerLink | 2G040210GSM | RTL8372 | 4 + 2 | Yes | ? | `MOKERLINK_2G040210GSM` | [2M-PCB43-V1.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB43-V1.1.md) |
| MokerLink | POE-2G080110GS | RTL8373 | 8 + 1 | No | 4M | `MOKERLINK_POE_2G080110GS` | [2M-PCB51-ML-V1.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/2M-PCB51-ML-V1.1.md) |
| MokerLink | ZX_SWTGW218AS | RTL8373 | 8 + 1 | Yes | 2M | `MOKERLINK_ZX_SWTGW218AS` | [PCB-SWTG118AS-V2.0-16029](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG118AS-V2.0-16029.md) |
| MokerLink | 2G08110GSN | RTL8373 | 8 + 1 | No | 0.5M | `MOKERLINK_2G08110GSN` | [PCB-SWTG018AS-A V2.0.1_19649](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG018AS-A-V2.0.1_19649.md) |
| Netcore | GS9 | RTL8373 | 8 + 1 | No | 4M | `GOALAKE_IG108` | [PB-2132](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PB-2132.md) |
| ONT | ONT-S207CW-62TS-SE | RTL8372 | 4 + 2 | No | 0.5M | `ONT_S207CW_62TS_SE` | [PCB-SWTG024AS-A-2.0.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/NONAME-20240111.md) |
| RealHD | PSW8-25MG | RTL8373 | 8 + 1 | Yes | 2M | `REALHD_PSW8_25MG` | [PCB-AFGW SWTG218ANS V2.0.2](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-AFGW-SWTG218ANS_V2.0.2_23308.md) |
| Ruiying | RY-4GT-2SX | RTL8372 | 4 + 2 | No | 4M | `RUIYING_RY_4GT_2SX` | [FG-4GT-2SX_V2.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/FG-4GT-2SX_V2.0.md) |
| Ruiying | RY-8GT-1SX | RTL8373 | 8 + 1 | No | 1M | `RUIYING_RY_8GT_1SX` | [FG-8GT-1SX](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/FG-8GT-1SX.md) |
| SICSOLINK | SL-G0402F | RTL8372 | 4 + 2 | No | ? | `HISOURCE_HI_K0402WS_PCB_K0402W_V3_0` | [PCB-K0402W-V3.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0402W-V3.0.md) |
| Sirivision | SR-S25G2109F | RTL8373 | 8 + 1 | Yes | 2M | `SIRIVISION_SR_S25G2109F` | [S25G1109FP V1.3](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/S25G1109FP_V1.3.md) |
| Sodola | SL-SWTG124AS-D | RTL8372 | 4 + 2 | Yes | 2M | `SWGT024_V2_0_MANAGED` | [PCB-SWTG024AS-V2.0-17452](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-V2.0-17452.md) |
| Sodola | SL-SWTGW215AS-D | RTL8372 | 5 + 1 | Yes | 2M | `SODOLA_SL_SWTGW215AS_D` | [SWTG115AS-V2.1-17443](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG115AS-V2.1-17443.md) |
| Sodola | SL902-SWTG024AS | RTL8372 | 4 + 2 | Yes | 2M | `PCB_SWTG024AS_V2_1_0` | [PCB-SWTG024AS-V2.1.0_19023](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-V2.1.0_19023.md) |
| Sodola | SL902-SWTGW215AS | RTL8372 | 5 + 1 | Yes | 2M | `SODOLA_SL902_SWTGW215AS` | [PCB-SWTG024AS-V2.1.0_19023](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-V2.1.0_19023.md) |
| Steamemo | IG204-V1 | RTL8372 | 4 + 2 | No | ? | `STEAMEMO_IG204_V1` | [PB-2131](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PB-2131.md) |
| TRENDnet | TEG-S562 | RTL8372 | 4 + 2 | No | 2M | `TRENDNET_TEG_S562` | [270-NB1-MS206B004A1_REV.A1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/270-NB1-MS206B004A1_REV.A1.md) |
| XikeStor | SKS3200M-4GPY2XF | RTL8372 | 4 + 2 | Yes | ? | `SWGT024_V2_0_MANAGED` | [PCB-SWTG024AS-V2.0-17452](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-V2.0-17452.md) |
| XikeStor | SKS3200-8E1X | RTL8373 | 8 + 1 | Yes | 2M | `XIKESTOR_SKS3200_8E1X` | [PCB-SWTG018AS-V2.1.0_19030](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG018AS-V2.1.0_19030.md) |
| XikeStor | SKS3200M-8GPY1XF | RTL8373 | 8 + 1 | Yes | 2M | `XIKESTOR_SKS3200M_8GPY1XF` | [SWTG118AS-V2.1-17462](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG118AS-V2.1-17462.md) |
| XikeStor | SKS3200-4E2X | RTL8372 | 4 + 2 | Yes | 2M | `PCB_SWTG024AS_V2_1_0` | [PCB-SWTG024AS-V2.1.0_19023](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-SWTG024AS-V2.1.0_19023.md) |
| YuanLey | YS25-0402 | RTL8372 | 4 + 2 | No | 2M | `YUANLEY_YS25_0402_PCB_K0402W_V1_0` | [PCB-K0402W-V1.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0402W-V1.0.md) |
| YuanLey | YS25-0402 | RTL8372 | 4 + 2 | No | 2M | `HISOURCE_HI_K0402WS_PCB_K0402W_V3_0` | [PCB-K0402W-V3.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0402W-V3.0.md) |
| YuanLey | YS25-0402M | RTL8372 | 4 + 2 | Yes | 2M | `YUANLEY_YS25_0402M` | [SIRIVISION_S25G2206FP_V1_1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/S25G2206FP_V1.1.md) |
| Ztyuav | Z-QWYT0402 | RTL8372 | 4 + 2 | No | ? | `HISOURCE_HI_K0402WS_PCB_K0402W_V3_0` | [PCB-K0402W-V3.0](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/PCB-K0402W-V3.0.md) |
| ZoeRax | HG0402XG | RTL8372 | 4 + 2 | No | 1M | `ZOERAX_HG0402XG_V1_1` | [HG0402XG_V1.1](https://github.com/logicog/RTLPlayground/blob/main/doc/devices/HG0402XG_V1.1.md) |

keepLINK KP-9000-6XH-X2 / KP-9000-6XHML-X2 and MokerLink 2G040210GSM: the label does not tell the wiring, pick the target by the PCB revision printed on the board:

| PCB | KP-9000-6XH | KP-9000-6XHML |
|-----|-------------|---------------|
| 2M-PCB43-V1.1 | `KEEPLINK_KP_9000_6XH_V1_1` | `KEEPLINK_KP_9000_6XHML_V1_1` |
| 2M-PCB43-V1.2 | `KEEPLINK_KP_9000_6XH_V1_2` | `KEEPLINK_KP_9000_6XHML_V1_2` |
| 2M-PCB43-V2.1 | `KEEPLINK_KP_9000_6XH_X2_V2_1` | `KEEPLINK_KP_9000_6XHML_V2_1` |

Board definitions without a tested device in the list above:

| `MACHINE=` | Model string | Chip | PCB file |
|------------|--------------|------|----------|
| `DEFAULT_8C_1SFP` | 8+1 SFP Port Switch | RTL8373 | `NONAME_KP_9000_9XH_X_EU` |
| `KEEPLINK_KP_9000_9XH_X_EU` | keepLink KP-9000-9XH-X-EU | RTL8373 | `NONAME_KP_9000_9XH_X_EU` |
| `KEEPLINK_KP_9000_6XH_X` | keepLink KP-9000-6XH-X | RTL8372 | `NONAME_KP_9000_6XH_X` |
| `HASIVO_S600W_4GT_2XGT_SE` | Hasivo S600W-4GT-2XGT-SE | RTL8372 | `NONAME_S600W_4GT_2XGT_SE` |
| `PCB_SWTG018AS_V2_1_0` | SWTGW218AS (SWTG018AS-V2.1.0) | RTL8373 | `PCB_SWTG018AS_V2_1_0` |
| `PCB_SWTG024AS_A_2_0_1` | PCB-SWTG024AS-A-2.0.1 | RTL8372 | `PCB_SWTG024AS_A_V2_0_1_19650` |

PoE variants of these switches usually work as well, but PoE itself is not configurable.

Your switch is not listed? See [Adding a new device](https://github.com/logicog/RTLPlayground/blob/main/doc/adding-a-device.md). Once it works, please add it to `doc/supported_devices.md` with a PR.
