# Revo Hand Firmware & Tools

Revo 系列灵巧手固件及上位机工具下载汇总。

> 🌐 [English Version](README.md)

支持的通信协议：Modbus / Protobuf / RS-485 / CAN FD / EtherCAT

> 📖 通信协议文档请参考：[Revo Hand Protocol Documentation](https://www.brainco-hz.com/docs/revolimb-hand/revo2/parameters.html)

---

## 上位机

### Revo 1

#### 基础版

| 平台 | 版本 | 下载链接 |
|------|------|---------|
| Windows | V1.1.7 | [BrainCo_Hand_Test_Tool_win_v1.1.7](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo1/tools/basic/v1.1.7/BrainCo_Hand_Test_Tool_win_2132_v1.1.7_20250512.7z) |
| Ubuntu | V1.1.7 | [BrainCo_Hand_Test_Tool_linux_v1.1.7](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo1/tools/basic/v1.1.7/BrainCo_Hand_Test_Tool_linux_2132_v1.1.7_20250512.7z) |

#### 触觉版

| 平台 | 版本 | 下载链接 |
|------|------|---------|
| Windows | V0.0.11 | [BrainCo_Touch_Hand_Test_Tool_win_v0.0.11](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo1/tools/touch/v0.0.11/BrainCo_Touch_Hand_Test_Tool_win_41dd_v0.0.11_20250512.7z) |
| Ubuntu | V0.0.11 | [BrainCo_Touch_Hand_Test_Tool_linux_v0.0.11](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo1/tools/touch/v0.0.11/BrainCo_Touch_Hand_Test_Tool_linux_41dd_v0.0.11_20250512.7z) |

### Revo 2

| 平台 | 版本 | 下载链接 |
|------|------|---------|
| Windows | V0.0.19 | [BrainCo_RevoII_Hand_Tool_win_v0.0.19](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/tools/v0.0.19/BrainCo_RevoII_Hand_Tool_win_0635_v0.0.19_20251218.7z) |

### Revo 3 桌面工具

| 平台 | 版本 | 下载链接 |
| --- | --- | --- |
| Windows x64 | v2.3.1 | [下载 ZIP](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo3/tools/v2.3.1/BC_Revo3_Tool_win_v2.3.1_f30f.zip) |
| Windows x64 | v2.2.0 | [下载 7z](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo3/tools/v2.2.0/Revo3_Tool_d949cb5_v2.2.0_20261111.7z) |

---

## 固件

### Revo 1（一代）

> [!CAUTION]
> **基础版与触觉版固件不可互刷！** 使用错误的固件升级会导致设备变砖。请务必确认设备型号后再进行固件升级。

#### 基础版

| 通信协议 | 固件版本 | 下载链接 |
|---------|---------|---------|
| Modbus | V0.1.7 | [FW_MotorController_Release_SecureOTA_modbus_0.1.7.ota](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo1/firmware/basic/modbus/v0.1.7/FW_MotorController_Release_SecureOTA_modbus_0.1.7.ota) |

#### 触觉版

| 通信协议 | 固件版本 | 下载链接 |
|---------|---------|---------|
| Modbus | V1.8.32.F | [FW_MotorController_Release_SecureOTA_V1.8.32.F.ota](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo1/firmware/touch/modbus/v1.8.32.F/FW_MotorController_Release_SecureOTA_V1.8.32.F.ota) |

#### 宽压版

| 通信协议 | 固件版本 | 下载链接 |
|---------|---------|---------|
| RS-485 / CAN / CAN FD | TBD | 待更新 |

### Revo 2（二代）

#### 官网下载版本

升级前请核对设备型号、板卡和当前固件版本。V0.0.14 及更早版本的基础版设备升级至 V1.0.22U 前，请联系技术支持。

| 适用范围 | 通信协议 | 版本 | 下载 | SHA-256 |
| --- | --- | --- | --- | --- |
| 基础版 / 进阶版 / 触觉版 | RS-485 / CAN FD | V1.0.22U | [Revo2_V1.0.22.U_2604021026.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.22.U/Revo2_V1.0.22.U_2604021026.bin) | `2be1c08679b1201deec702eecba8d7233d55ce85addbd837cbab0fb11127d60f` |
| 进阶版手腕板 | EtherCAT / CAN FD | V1.0.0.P | [Revo2EC_1.0.0.P_2511101543.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.0.P/Revo2EC_1.0.0.P_2511101543.bin) | `15439cce5d844f78da1de942845986bf272153c00c453cb87991702f87c48fde` |
| 触觉版手腕板 | EtherCAT / CAN FD | V1.0.0.F.1 | [Revo2EC_1.0.0.F.1_2511081425.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.0.F.1/Revo2EC_1.0.0.F.1_2511081425.bin) | `39e93003405ec1972decbe19d446923c5d14e8151d50ab13d43e09303a008db9` |
| 进阶版 / 触觉版控制板 | EtherCAT / CAN FD | V1.0.22F | [Revo2_V1.0.22.F_2604021028.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.22.F/Revo2_V1.0.22.F_2604021028.bin) | `579c209df04ab3e16493d9e996fc8095bec27e894b2b4f70865311fd72303d53` |
| 经典 CAN 2.0 兼容固件，适用型号请向技术支持确认 | CAN 2.0 | V1.0.6.C | [Revo2_V1.0.6.C_2512292019_can.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.6.C/Revo2_V1.0.6.C_2512292019_can.bin) | `701e5a52b4fe640b13792f16b0e29a62edf519a9f819dc74c5401298e3120146` |

#### 基础版历史版本

| 通信协议 | 固件版本 | 下载链接 |
|---------|---------|---------|
| RS-485 / CAN FD | V1.0.20U | [Revo2_V1.0.20.U_2601091030.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.20.U/Revo2_V1.0.20.U_2601091030.bin) |

> [!WARNING]
> **注意事项一**：Revo 2 基础版通过手腕下方拨码开关实现 CAN FD 和 485 通信接口切换。
>
> **注意事项二**：V0.0.14 及之前版本固件不能直接升级到此版本，升级方式请务必联系 BrainCo 技术人员或者通过网页右上角"帮助"入口提交工单。

#### 进阶版历史版本

| 通信协议 | 板卡类型 | 固件版本 | 下载链接 |
|---------|---------|---------|---------|
| RS-485 / CAN FD | 通用 | V1.0.20U | [Revo2_V1.0.20.U_2601091030.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.20.U/Revo2_V1.0.20.U_2601091030.bin) |
| EtherCAT / CAN FD | 手腕板 | V0.0.6 | [Revo2Pro_V0.0.6_2508301541_ec.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v0.0.6/Revo2Pro_V0.0.6_2508301541_ec.bin) |
| EtherCAT / CAN FD | 控制板 | V1.0.10.F.1 | [Revo2_V1.0.10.F.1_2510091755.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.10.F.1/Revo2_V1.0.10.F.1_2510091755.bin) |

#### 触觉版历史版本

| 通信协议 | 板卡类型 | 固件版本 | 下载链接 |
|---------|---------|---------|---------|
| RS-485 / CAN FD | 通用 | V1.0.20U | [Revo2_V1.0.20.U_2601091030.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.20.U/Revo2_V1.0.20.U_2601091030.bin) |
| EtherCAT / CAN FD | 手腕板 | V0.0.8 | [Revo2EC_0.0.8_2510211419.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v0.0.8/Revo2EC_0.0.8_2510211419.bin) |
| EtherCAT / CAN FD | 控制板 | V1.0.10.F.1 | [Revo2_V1.0.10.F.1_2510091755.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo2/firmware/v1.0.10.F.1/Revo2_V1.0.10.F.1_2510091755.bin) |

---

### Revo 3（三代）

Revo3 主控固件通过 SDK 的 OTA/DFU 接口升级，支持 Modbus RTU 和 CAN FD。升级前请核对设备产品代号、当前固件版本和通信协议；升级过程中必须保持设备供电和通信连接。

| 通信协议 | 固件版本 | 构建时间 (UTC+8) | 下载 | SHA-256 |
|---------|---------|---------|---------|---------|
| Modbus RTU / CAN FD | V0.1.2 | 2026-09-28 20:36 | [revo23-fw-V0.1.2-2609282036.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo3/firmware/v0.1.2/revo23-fw-V0.1.2-2609282036.bin) | `2a423832de5ccd8f0eed6c46d383d1037e46c30af8ba6138d0cabdf62a89c82a` |
| Modbus RTU / CAN FD | V0.1.3 | 2026-10-12 09:34 | [revo23-fw-V0.1.3-2610120934.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo3/firmware/v0.1.3/revo23-fw-V0.1.3-2610120934.bin) | `72fe4770b30da3f0b08d167e3308c9deca4dff9641e4d58704460ff6f86e37bb` |
| Modbus RTU / CAN FD | V0.2.1 | 2026-12-09 16:36 | [BC_Revo3_fw_21_V0.2.1.bin](https://focus-resource.oss-cn-beijing.aliyuncs.com/revo3/firmware/v0.2.1/BC_Revo3_fw_21_V0.2.1.bin) | `947937c3a232b0246b5843b130775ebf374d7356036d5fc8e1df25ae639f502f` |

> [!WARNING]
> 这些文件是 Revo3 主控固件，不适用于 Revo 1 或 Revo 2。一次升级只选择一个文件；升级完成后重新连接设备并读取固件版本确认结果。是否允许从 V0.1.3 回退到 V0.1.2，须以固件发布说明为准。

## 固件文件速查表

下表列出所有独立固件文件及其适用产品范围，方便快速查找：

| 固件文件 | 适用产品 |
|---------|---------|
| `FW_..._modbus_0.1.7.ota` | Revo 1 基础版 |
| `FW_..._V1.8.32.F.ota` | Revo 1 触觉版 |
| `Revo2_V1.0.20.U_2601091030.bin` | Revo 2 Basic / Advanced / Tactile |
| `Revo2Pro_V0.0.6_2508301541_ec.bin` | Revo 2 Advanced (手腕板) |
| `Revo2EC_0.0.8_2510211419.bin` | Revo 2 Tactile (手腕板) |
| `Revo2_V1.0.10.F.1_2510091755.bin` | Revo 2 Advanced / Tactile (控制板) |
| `Revo2_V1.0.22.U_2604021026.bin` | Revo 2 基础版 / 进阶版 / 触觉版 |
| `Revo2EC_1.0.0.P_2511101543.bin` | Revo 2 进阶版手腕板 |
| `Revo2EC_1.0.0.F.1_2511081425.bin` | Revo 2 触觉版手腕板 |
| `Revo2_V1.0.22.F_2604021028.bin` | Revo 2 进阶版 / 触觉版控制板 |
| `Revo2_V1.0.6.C_2512292019_can.bin` | Revo 2 经典 CAN 2.0 兼容固件，适用型号请向技术支持确认 |
| `revo23-fw-V0.1.2-2609282036.bin` | Revo 3 主控固件 |
| `revo23-fw-V0.1.3-2610120934.bin` | Revo 3 主控固件 |
| `BC_Revo3_fw_21_V0.2.1.bin` | Revo 3 主控固件 |

---

## Support

如需技术支持，请通过以下方式联系我们：

- 📋 提交工单：[https://web.static.brainco.cn/work-order](https://web.static.brainco.cn/work-order)
- 🐙 GitHub：[https://github.com/BrainCoTech](https://github.com/BrainCoTech)
