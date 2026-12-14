# Jiahao EEG Workflow

[**下载 v4.3.0（ZIP，约 22 MB）**](./Jiahao_EEG_workflow_v4.3.0.zip?raw=true) · [图文手册（PDF，24 页）](./docs/manual-v4.3.pdf) · [快速开始](#快速开始) · [计算资源](#计算资源) · [等时长分析示例](#等时长分析示例) · [验证记录](#验证记录)

这是我为**静息态脑电研究**整理的一套 MATLAB / EEGLAB 图形化工作流。可以从原始记录开始，批量预处理，逐人复核 ICA 成分和睁闭眼片段，再计算功率谱、功能连接与微状态。已有清理并分段的 EEGLAB `.set` 文件，也可以直接从指标计算开始。

<p align="center">
  <a href="./docs/v421-alpha.png"><img src="./docs/v421-alpha.png" width="31%" alt="64 导闭眼脑电的 8–13 Hz 频带积分功率头皮图"></a>
  <a href="./docs/v421-wpli.png"><img src="./docs/v421-wpli.png" width="33.5%" alt="同一记录的 α 频段去偏平方 wPLI 矩阵，灰色表示自身或不可用连接"></a>
  <a href="./docs/v421-transition.png"><img src="./docs/v421-transition.png" width="33%" alt="同一记录的 2–20 Hz 微状态转移概率矩阵"></a>
</p>

从左到右依次是 **α 频带功率、去偏平方 wPLI、微状态转移概率**。三张图都来自 [OpenNeuro ds003775](https://openneuro.org/datasets/ds003775/versions/1.2.1) 中 SRM003 的 64 导闭眼记录，由 v4.2.1 绘制。点击图片可查看原图。

**v4.3.0 新增计算资源管理。** 现在可以先评估电脑性能，再让工作流分配 CPU 进程、检查 GPU 兼容性。PLV 改用双精度矩阵运算，每对电极仍按共同有效的采样点数计算。每项指标都能查到实际使用的设备及回退原因。

## 快速开始

1. 下载并完整解压上方的 `Jiahao_EEG_workflow_v4.3.0.zip`。在桌面 MATLAB 中，把“当前文件夹”切换到能直接看到 `Jiahao_EEG_start.m` 的目录。一次只加载一个版本。
2. 在命令窗口运行以下命令。

   ```matlab
   Jiahao_EEG_start
   ```

3. 在“开始前的环境检查”中选择任务，指定直接包含 `eeglab.m` 的 EEGLAB 目录。点击缺失项查看安装方法，补齐后点“重新检查”，再进入分析首页。

| 手头的数据 | 首页入口 | 先核对什么 |
| --- | --- | --- |
| EDF、BDF、连续 SET、BrainVision VHDR、Neuroscan CNT | **新建批次** | 导联角色、参考、导入区间和滤波设置 |
| 已清理且分段的 SET | **从预处理 SET 开始计算指标** | 单位、眼状态、电极坐标和分段条件 |
| 尚未完成的批次 | **继续已保存的批次** | 选择含 `configuration.json` 的批次目录，接续复核进度 |
| 已完成复核的批次 | **选择下一步计算指标** | 状态筛选、分析频段、有效时长和计算资源 |
| 已算出的结果 | **结果绘图** | 选择历史计算、被试、频段和电极，导出 PNG、PDF 或 FIG |

直接导入的**预处理分段 SET** 需为 **500 Hz、每段 2 秒（1000 点）**。如果采样数据单独保存在 `.fdt` 中，请保留与 `.set` 的配对关系。缺少可验证时间索引时，各段独立处理，不把相邻的两个 2 秒片段直接当成一个连续 4 秒窗。

<details>
<summary>运行环境、安装与演示</summary>

- 实测环境为 Windows、MATLAB R2024a 和 EEGLAB 2023.1。其他平台及更早版本未完成同等验证。正式分析无需 Python。
- 常规指标计算需要 Signal Processing Toolbox。完整预处理还需要 Statistics and Machine Learning Toolbox、Image Processing Toolbox 和环境页列出的插件。微状态与其他指标在“脑电指标计算”中一并检查。
- Parallel Computing Toolbox 用于本地多进程和 GPU 计算。没有该工具箱或独立显卡也可使用 CPU 串行分析。
- 仅将当前版本主目录设为 MATLAB 当前文件夹。由工作流载入所需插件，避免将整个 EEGLAB 插件目录递归加入路径。
- 运行 `Jiahao_EEG_demo` 可使用合成数据练习复核。若选择 GitHub 的“Download ZIP”，解压仓库后还需解压其中的 v4.3.0 工作流压缩包。

</details>

## 计算资源

在环境检查的“电脑配置”页点 **评估电脑性能**。也可直接运行 `Jiahao_EEG_resources`，用合成信号测试本机。勾选指标后，打开 **计算资源 · 绘图**，点 **评估电脑性能与并行数**，即可看到针对本批次的建议。

<p align="center">
  <a href="./docs/v430-resources.png"><img src="./docs/v430-resources.png" width="735" alt="v4.3.0 计算资源与绘图页，显示 CPU、内存、工具箱、显卡兼容性、实测耗时和建议并行数"></a>
</p>

**为什么上限是 2，建议却是 1？** 上图的输入文件只有 37.7 MiB。在这台电脑上，同时提交 PLV、wPLI、PSD 和 Welch，关闭绘图，串行耗时中位数为 29.68 秒，每次新建并关闭双进程池为 51.43 秒。小批次直接串行可以省下启动时间。

| 计算模式 | 适用情形 | 工作流如何处理 |
| --- | --- | --- |
| **自动选择（推荐）** | 日常分析、换电脑或改变批次大小 | 按任务数、文件大小、内存和现有进程池分配资源。GPU 还须通过兼容性、精度与耗时测试 |
| **仅使用 CPU** | 复现结果或统一多台电脑的计算设置 | 保留 CPU 双精度计算，可在同一页手动固定并行上限 |
| **CPU + GPU 混合计算** | 在原生支持的显卡上试算 | 主会话负责 GPU，独立 CPU 任务可并行执行。设备或数值检查失败时自动回到 CPU |

新批次自动安排最多同时处理 2 个独立任务。没有现成进程池、且能确认指标输入总量不超过 64 MiB 时，优先串行。这个大小只影响调度。取消“自动安排并行数”可填写上限，已有手动设置继续生效。

<details>
<summary>哪些计算可用 GPU？如何检查准确性？</summary>

- PSD 和 Welch 可使用 GPU 批量计算频谱。wPLI 可使用 GPU 计算交叉谱及相应的逐频估计。PLV、预处理、ICA、微状态和网络分析继续使用 CPU。
- 每个 GPU 候选块都与完整的 CPU 双精度结果对照。PSD、Welch 逐频点相对误差上限为 10⁻¹⁰，并检查零值和窗内能量。wPLI 逐频点绝对误差上限为 10⁻¹²，同时核对符号和缺失值位置。失败时采用 CPU 结果，并停止本批后续 GPU 计算。
- 自动模式要求计入数据传输及 CPU 复核后的实测耗时低于 CPU 的 90%。手动选择混合模式也必须通过设备和数值检查。
- 示例电脑上的 RTX 5070 Ti Laptop GPU 未获 MATLAB R2024a 原生支持，所以真实 EEG 验证使用 CPU。工作流不会自动开启 CUDA 前向兼容。详情见 [MathWorks 说明](https://www.mathworks.com/help/parallel-computing/parallel.gpu.enablecudaforwardcompatibility.html)。

</details>

## 从原始记录到人工复核

**核对导联和参考。** 工作流按实际电极布局列出头皮 EEG、参考候选和附加通道。核对自动识别结果，选择保留采集参考、平均参考或指定参考电极，确认后再开始预处理。

**决定去掉哪些成分。** 查看 ICLabel 分类概率和自动建议，对照成分地形图、频谱、时程及清理前后的波形。研究者可以取消建议去除的成分，也可以补选，最终按“本次去除”名单保存。

<p align="center">
  <a href="./docs/04-layout.png"><img src="./docs/04-layout.png" width="44%" alt="导联与分析参考窗口，42 个通道按头皮 EEG、参考候选和附加通道分组"></a>
  <a href="./docs/06-ica.png"><img src="./docs/06-ica.png" width="54%" alt="ICA 成分复核页，自动建议与本次去除分列"></a>
</p>

**逐窗确认睁眼（EO）和闭眼（EC）。** 对照原始事件、眼电和连续波形，分别记录眼状态、清醒度、采集情境和判断依据。无法判断的片段可以留为未知。只有一种状态有合格数据时，可保留单条件结果。

## 等时长分析示例

**睁眼保留了 84 秒，闭眼保留了 162 秒，怎么比较两种状态的 α 功率？** 下面沿用 v4.1 的验收示例，同时保留全时长结果和等时长抽样结果，检查结论是否受选窗影响。

| 眼状态 | 全部有效数据 | 匹配到 84 秒后 |
| --- | --- | --- |
| 睁眼 EO | 42 窗，共 84 秒 | 保留全部 42 窗，计算一次 |
| 闭眼 EC | 81 窗，共 162 秒 | 每轮无放回抽取 42 窗，重复 50 次 |

1. 在指标页打开 **状态筛选与等时长分析**，按研究问题选择已核实静息（REST）、清醒（ALERT）和独立眼状态证据。
2. 勾选“同时输出等时长敏感性分析”。目标秒数留空时，PSD 按纳入记录中最短的有效时长匹配。
3. 保存后点“查看指标可算性”，核对各状态、频段及导联的有效数据，再点“开始计算选中指标”。

<p align="center">
  <a href="./docs/v410_state_sampling.png"><img src="./docs/v410_state_sampling.png" width="550" alt="v4.1 状态筛选与等时长分析窗口，显示抽样次数和目标时长"></a>
</p>

比较同一电极、同一频段在两套结果中的睁闭眼差异。重复抽样反映同一份记录内的波动，组间统计仍以被试为单位。研究 α 功率时，建议尽量用独立证据确定眼状态，避免用 α 活动本身划分条件。

## 指标与结果

可选择 15 个模块，涵盖 PSD、Welch、周期峰与非周期谱、IRASA、PLV、wPLI、AEC、虚部相干与生成树、微状态、振荡爆发、相位–幅值耦合、排列熵、Lempel–Ziv 复杂度、样本熵及多尺度熵、包络 DFA。

<details>
<summary>为什么同样有 162 秒数据，能算功率谱却不能算微状态？</summary>

下图是另一组合成数据，包含 81 个互不连续的 2 秒片段。PSD 可以逐窗计算。微状态分析还要在连续片段两端去除滤波边缘，这组数据的最长连续段只有 2 秒，无法满足要求。

![指标可算性预览列出可计算、待核对及不可计算的原因](./docs/10-availability.png)

</details>

批次目录 `Preprocessed_EEGDatas_日期` 保存预处理、复核和质控记录。最新结果集中放在工作目录下的 `Results/`。

| 想核对什么 | 打开哪里 |
| --- | --- |
| 全时长和等时长 PSD | `Results/PSD/` 下的 `频段指标汇总.csv` 和 `band_metrics_equal_duration.csv` |
| 全时长和等时长 PLV | `Results/FC/` 下的 `FC_summary.csv` 和 `PLV_equal_duration_summary.csv` |
| 纳入某个窗的依据 | `Results/PSD/来源与质控/state_selection.csv` |
| 哪些电极有修复记录 | 各指标目录中的 `repaired_only.csv` 和完整的 `electrode_repairs.csv` |
| 请求和实际使用的设备 | 各指标“来源与质控”中的 `execution_plan.json` 和 `resource_execution.json` |
| 重绘与历史结果 | `Results/Plots/` 和 `Results/_History/` |

## 验证记录

在 Windows、MATLAB R2024a 和 EEGLAB 2023.1 下，v4.3.0 通过 29 组快速检查、33 组完整检查。我用同一批已复核的 19 导睁闭眼和公开 64 导闭眼 SET，在 v4.2.1 和 v4.3.0 中分别以 CPU 串行运行 15 个模块，比较两版输出。此次对照从已清理数据开始，没有重新判读原始记录。

| 验证内容 | 结果 |
| --- | --- |
| 641 张 CSV 结果表 | 531 张逐字节一致，87 张只变更工作目录，23 张存在浮点末位差异，均属于 FC |
| 26 个未舍入的 MAT 文件 | PSD、wPLI 和网络数值一致。PLV 最大绝对差为 2.44 × 10⁻¹⁵ |
| PLV 逐对计算与矩阵计算 | 23 个合成场景、86,201 次电极对比较，覆盖 2 至 256 导，共同有效点数和缺失位置一致 |

PLV 对每对电极分别计算共同有效点数。先把所有有效相位差的单位向量相加，再取模并除以共同有效点数。解压后打开 `docs/4.3计算资源与PLV验证.html`，可以勾选样点观察分母变化怎样影响 PLV，也可查看各模块的计时方法和测试范围。

[完整验证摘要（JSON）](./docs/v430-validation.json) · [压缩包 SHA-256](./Jiahao_EEG_workflow_v4.3.0.zip.sha256) · [旧版 v4.1.0（ZIP）](./Jiahao_EEG_workflow_v4.1.0.zip?raw=true)

<details>
<summary>本地复测、版本迁移和第三方组件</summary>

- 在独立 MATLAB 会话运行 `Jiahao_EEG_selftest('quick')` 或 `Jiahao_EEG_selftest('full')`。自测使用合成数据，并更新安装目录里的验证记录。请先校验下载包。
- 旧批次保留已保存的计算结果。涉及断点、参考污染或随时间变化的插值时，建议用相同版本和参数重算同一比较中的记录。新版完整界面见 [v4.3 图文手册](./docs/manual-v4.3.pdf)，导联、ICA 和可算性示意图沿用 [v3.9 手册](./docs/manual-v3.9.pdf)。
- 开头三张结果图的分析参数、有效窗与色标见包内 `docs/4.2公开数据图例.html`。去偏平方 wPLI 可出现负估计值，不能解释为负耦合。
- [Microstate EEGlab toolbox](https://github.com/atpoulsen/Microstate-EEGlab-toolbox) 与 RELAX 适配代码保留各自的来源和许可说明，详见包内 `third_party/README.md`、`third_party/MST1.0/COPYING.txt` 和 `code/relax_adapter/LICENSE`。

</details>
