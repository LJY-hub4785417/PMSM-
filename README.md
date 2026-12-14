# PMSM 控制仿真与算法实验库 / PMSM Control Simulation Lab

基于 MATLAB/Simulink 的 PMSM 控制模型与仿真验证。

MATLAB/Simulink models and simulation studies for PMSM control.

## 主要内容 / Main topics

### 1. PMSM 建模与 FOC

- SPMSM 与 IPMSM 数学模型
- Clarke/Park 坐标变换
- SVPWM 与逆变器模型
- PI 电流环和速度环
- 位置—速度—电流三环控制
- 逆变器死区及补偿

Implemented topics include SPMSM/IPMSM modeling, coordinate transformations, SVPWM, cascaded current-speed-position control, and inverter dead-time compensation.

### 2. 预测控制 / Predictive control

- DPCC 无差拍预测电流控制
- IDPCC 增量式无差拍预测电流控制
- LESO-DPCC 观测器增强预测电流控制
- FCS-MPCC 预测电流控制
- FCS-MPTC 预测转矩控制
- FCS-MPSC 预测速度控制
- MPCC、MPTC 与 MPSC 同工况对比

The repository includes deadbeat and finite-control-set predictive controllers for current, torque, and speed regulation.

### 3. 转速调节与扰动抑制 / Disturbance rejection

- TD-LADRC
- 一阶积分型滑模速度控制
- 固定频率 PIR 控制
- 重复控制 RC
- ARC 自适应谐振控制
- RARC：ARC 与 LESO 复合控制

These models address non-periodic, periodic, and compound load disturbances.

### 4. 运动规划与轨迹跟踪 / Motion control

- 单惯量位置三环
- 梯形速度轨迹
- S 曲线轨迹
- 速度与加速度前馈
- ZPETC 零相位误差轨迹预补偿
- PRBS/OE 闭环模型辨识

This section covers reference generation, cascaded position control, closed-loop model identification, and feedforward tracking compensation.

### 5. 柔性机械系统与振动抑制 / Vibration suppression

- 双惯量机械模型
- 共振与反共振模态分析
- 双惯量位置三环
- 固定频率陷波滤波器
- ZV/ZVD 输入整形
- 自适应陷波与主动阻尼扩展接口

This section contains dual-inertia modeling, modal analysis, notch filtering, and command input shaping.

### 6. 柔顺与交互控制 / Compliant interaction control

- 力、速度和位置基础控制
- 单惯量 PD 型关节直接阻抗控制
- 单自由度转动导纳控制
- 力位混合控制模型入口

This section studies force-motion relationships through impedance, admittance, and hybrid force-position control structures.

### 7. IPMSM 特性控制 / IPMSM-specific control

- `id = 0` 基础 FOC
- MTPA 电流分配
- 弱磁控制模型入口
- SPMSM/IPMSM 适用区间对比入口

This section focuses on reluctance-torque utilization, current allocation, and operation above base speed.

---

## 当前进度 / Current progress

| 分支 / Area | 状态 / Status |
|---|---|
| SPMSM/IPMSM 基础 FOC | 基础仿真已完成 / Baseline completed |
| 预测电流、转矩与速度控制 | 指定工况验证完成 / Documented cases completed |
| 周期与非周期扰动抑制 | 主要模型已完成 / Main models completed |
| 轨迹规划与跟踪前馈 | 基础验证已完成 / Baseline completed |
| 双惯量建模、陷波及 ZV/ZVD | 基础验证已完成 / Baseline completed |
| 阻抗控制 | 基础仿真完成，扩展工况待做 / Baseline completed |
| 导纳控制 | 基础仿真完成，扩展工况待做 / Baseline completed |
| 力位混合控制 | 待进一步验证 / Pending |
| 自适应陷波 ANF | 待做 / Planned |
| DOB-RRC 主动阻尼 | 待做 / Planned |
| 基础弱磁控制 | 待做 / Planned |

---

## 原创学习资料 / Original learning document

本项目配套的《PMSM问题清单》由仓库作者独立整理和编写，内容包括：

- PMSM 与 FOC 基础概念
- 电流、速度和位置控制结构
- 预测、鲁棒及扰动抑制算法
- 轨迹跟踪与前馈补偿
- 双惯量机械系统与振动抑制
- 阻抗、导纳及力位交互控制
- 各阶段模型的验证结论与适用边界

最新版 PDF 可从本仓库的 [Releases](../../releases) 页面下载。

The accompanying *PMSM Problem Checklist* is an original document written and maintained by the repository author. It summarizes PMSM control concepts, algorithm relationships, modeling procedures, simulation results, and validation boundaries.

The latest PDF is available on the repository [Releases](../../releases) page.

> 本仓库和 Release 不提供第三方教材全文。参考教材的著作权归原作者及出版机构所有。
>
> Third-party textbooks are not distributed in this repository or its Releases. Their copyrights remain with the respective authors and publishers.

---

## 使用方法 / Usage

### 1. 获取仓库 / Clone the repository

```bash
git clone <repository-url>
cd <repository-name>
```

也可以通过 GitHub 的 `Code → Download ZIP` 下载。

You may also download the repository through `Code → Download ZIP`.

### 2. 运行模型 / Run a model

1. 启动 MATLAB。
2. 将仓库加入 MATLAB 路径。
3. 进入目标模型所在文件夹。
4. 检查同目录中的初始化脚本、说明文件及模型参数。
5. 打开对应的 `.slx` 文件并运行仿真。

Steps:

1. Start MATLAB.
2. Add the repository to the MATLAB path.
3. Open the directory of the target model.
4. Check its initialization scripts, notes, and model parameters.
5. Open the corresponding `.slx` file and run the simulation.

可以在 MATLAB 中执行：

```matlab
repoRoot = pwd;
addpath(genpath(repoRoot));
```

不同模型的电机参数、采样周期、信号单位、控制结构和限幅条件可能不同，不应未经核对直接组合。

Motor parameters, sampling periods, signal units, controller structures, and saturation limits may differ between models. Check them before combining different models.

---

## 结果与适用边界 / Validation boundaries

本仓库中的仿真主要用于检查：

- 控制结构和信号方向是否正确
- 算法能否在指定模型与工况下稳定运行
- 对照算法之间是否出现预期的性能差异
- 电流、速度、位置及机械变量是否保持有界

The simulations are mainly used to verify model structure, signal direction, closed-loop operation, same-condition comparisons, and bounded system variables.

仿真结果不能直接证明：

- 算法在所有参数和工况下稳定
- 仿真性能能够原样迁移到真实电机
- 某个控制器在所有条件下优于其他控制器
- 当前参数可以不经重新整定直接用于硬件

The results do not prove stability over all parameter ranges, direct transferability to hardware, universal superiority of any controller, or hardware readiness without retuning.

---

## 版权与引用 / Copyright and citation

《PMSM问题清单》及仓库内明确标注为原创的模型和文档，其著作权归仓库作者所有。

The *PMSM Problem Checklist* and repository materials explicitly identified as original are copyrighted by the repository author.

若仓库尚未提供独立的 `LICENSE` 文件，则默认保留所有权利。未经许可，不得将本仓库内容直接用于商业再发布。

If no separate `LICENSE` file is provided, all rights are reserved. The repository contents may not be commercially redistributed without permission.

引用本项目时，请注明：

```text
PMSM Control Simulation and Algorithm Library,
GitHub repository, accessed on YYYY-MM-DD.
```

引用具体实验结果时，还应注明所使用的模型、版本、参数和测试工况。

When citing a specific result, include the model name, version, parameters, and evaluated operating condition.

---

## 免责声明 / Disclaimer

本仓库用于控制算法学习、MATLAB/Simulink 建模和仿真研究，不是经过功能安全认证的工业控制软件。

将模型用于实物电机前，应重新检查电机参数、功率等级、采样与执行时序、电流和电压限制、故障保护及机械安全边界。

This repository is intended for control-system study, MATLAB/Simulink modeling, and simulation research. It is not functionally certified industrial control software.

Hardware deployment requires independent verification of machine parameters, power ratings, timing, electrical limits, fault protection, and mechanical safety.
