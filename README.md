# Simulink 仿真说明

本目录存放 48 V / 24 V、600 W 三相交错并联双向 Buck/Boost 变换器的 Simulink 仿真模型、控制环路整定脚本及验证结果。

> 运行 `verify_3ph_dcdc.m` 时会自动创建 `sim/cache/` 隔离 Simulink 缓存与生成文件。

## 核心参数与控制结构

- **功率级参数**：`Vdc = 48 V`，`Vbat = 24 V`，额定功率 `600 W`（`Imax = 28 A`），`L = 47 uH`（`RL = 5 mΩ`），`Cbat = Cdc = 940 uF`（`Resr = 5 mΩ`），`Ron = 10 mΩ`
- **开关与采样**：`Fsw = 100 kHz`，离散控制周期 `Ts_ctrl = 10 us`，仿真步长 `Ts_sim = 1 / (Fsw * 120)`（约 `83.33 ns`）
- **控制架构**：前向欧拉（Forward Euler）离散 PI，包含 **电压外环 -> 单总电流内环 (`d_base`) + 3 路平均均流环 (`Δd_k`)**

## 快速使用
   直接打开 [x_3ph_dcdc.slx](models/x_3ph_dcdc.slx)，通过顶层模块 `control_mode 1:boost 0:buck` 切换工作模式（`0` 为 Buck，`1` 为 Boost）。
