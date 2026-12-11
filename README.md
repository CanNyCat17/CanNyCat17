# 周苓萱 · CanNyCat

**机器人软件 · 端侧 AI · 嵌入式 Linux**

**重庆邮电大学 · 2028 届本科**｜集成电路设计与集成系统  
**地瓜机器人 · RDK 生态开发实习生**｜开发者生态部 · 2026.08–至今

关注机器人实机集成、端侧部署与开源交付。

[代表作品](#代表作品) · [竞赛与项目](#竞赛与项目) · [科研成果](#科研成果) · [技术能力](#技术能力)

## 代表作品

以下为在地瓜机器人开发者生态部完成的实习交付。

<table>
<tr>
<th width="50%" align="left"><a href="https://github.com/CanNyCat17/rdk-x5-microduck">RDK X5 Duck</a> · <a href="https://github.com/CanNyCat17/rdk-x5-microduck/stargazers">★ 59</a><br>机器人集成与开源复刻</th>
<th width="50%" align="left">RDK S600<br>机器人策略与多模态感知部署</th>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/CanNyCat17/rdk-x5-microduck/blob/main/docs/CURRENT_PROTOTYPE.md"><img src="assets/duck-hero-20261106.png" width="100%" alt="RDK X5 Duck 实机与最新进度"></a></td>
<td width="50%" valign="top"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/s600-projects-still.webp"><img src="assets/s600-projects.webp" width="100%" alt="S600 部署示意，H-Bot 输出 50 步 × 8 维动作序列，Roboto Origin 相机分割约 19.2 FPS"></picture></td>
</tr>
<tr>
<td width="50%" valign="top">
<p><strong>职责</strong> · Duck 项目主要负责人</p>
<p><strong>成果</strong> · 实现双电池全机载短距离前进、单电池站立，发布 <strong>24 章复刻手册</strong>。</p>
<p><a href="https://github.com/CanNyCat17/rdk-x5-microduck/tree/main/software">源码</a> · <a href="https://github.com/CanNyCat17/rdk-x5-microduck/blob/main/docs/FULL_SOLUTION.md">手册</a> · <a href="https://github.com/CanNyCat17/rdk-x5-microduck/blob/main/media/20261023/onboard-short-walk.mp4">视频</a></p>
<details>
<summary>贡献与验证详情</summary>
<p><strong>双电池行走：</strong>完成 15 轴整机集成及舵机总线、IMU 联调。将 RDK X5、驱动板和双电池装到机身上，通过关节目标序列与分阶段颈部控制实现短距离前进。</p>
<p><strong>单电池站立：</strong>完成单电池样机上电、启动与站立测试，并验证航模电池与 5 V UBEC 供电方案。<a href="https://github.com/CanNyCat17/rdk-x5-microduck/blob/main/docs/CURRENT_PROTOTYPE.md">实机照片与验证记录</a></p>
<p><strong>控制工具：</strong>开发 Linux/Python 控制程序、Web 调参面板与安全复位功能。</p>
<p><strong>复刻支持：</strong>机械资料与 MuJoCo 教学仿真，配套<a href="https://forum.d-robotics.cc/t/topic/35728/1">地瓜社区教程</a>。</p>
<p><strong>项目来源：</strong>基于 <a href="https://github.com/pollen-robotics/microduck">Pollen Robotics MicroDuck</a> 与<a href="https://github.com/fanhao375/microduck-replica-cad">社区飞特结构</a>。</p>
</details>
</td>
<td width="50%" valign="top">
<p><strong>H-Bot</strong> · 完成 π0.5 单帧离线推理，输出 <strong>50 步 × 8 维</strong>动作序列。</p>
<p><strong>Roboto Origin</strong> · YOLO 相机分割实测 120 秒，约 <strong>19.2 FPS</strong>；部署图片问答与语音转写。</p>
<p><a href="https://github.com/CanNyCat17/hbot-s600-deployment">策略部署代码</a> · <a href="https://github.com/CanNyCat17/roboto-origin-rdk-s600/blob/main/docs/S600_COPROCESSOR_DEMO.md">感知验证报告</a></p>
<details>
<summary>贡献与验证详情</summary>
<img src="assets/hbot-s600-showcase.svg" width="100%" alt="H-Bot 固定观测与动作序列推理">
<p><strong>H-Bot</strong> · 通过板端 SDK 对固定观测执行 LeRobot π0.5 推理。公开去噪速度场采集工具，以及用合成动作块检查前缀选择、逐步确认和历史隔离的辅助代码。</p>
<img src="assets/s600-showcase.svg" width="100%" alt="Roboto Origin 多模态感知部署流程">
<p><strong>Roboto Origin</strong> · 负责算法适配与板端部署，联调相机、雷达与麦克风，完成 ONNX 数值校验、S600 BPU 推理及 X5/S100 离线适配。相机分割持续运行，Qwen3-VL 图片问答与 Whisper 转写依次处理。<a href="https://github.com/CanNyCat17/roboto-origin-rdk-s600/tree/main/apps/s600_coprocessor">感知部署源码</a></p>
</details>
</td>
</tr>
<tr>
<th width="50%" align="left">RDK X5 / S100<br>双语课程与实板样例</th>
<th width="50%" align="left">开发者技术支持<br>板端问题诊断</th>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/rdk-course-card-still.webp"><img src="assets/rdk-course-card.webp" width="100%" alt="双语课程示意，场记板和开发板对应 10 条中英文实板教学成片"></picture>
<p>交付 <strong>10 条中英文实板教学成片</strong>及配套课件与样例。S100 的 GPIO/PWM、UART/I²C、SPI 三课共 6 条，X5 与 S100 的 CAN 课程共 4 条。</p>
<p><a href="https://github.com/D-Robotics/rdk-course-demos/commit/0ec329d0f9a62970726ef4c7bfd7cce48921ecdc">官方仓库 · SPI 课程贡献</a></p>
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/rdk-support-card-still.webp"><img src="assets/rdk-support-card.webp" width="100%" alt="板端诊断示意，通过 NVMe 启动日志和多相机同步配置排查问题"></picture>
<p>在地瓜社区持续跟进 SDK、相机与系统问题，结合开发者提供的日志和配置给出排查步骤。</p>
<p><a href="https://forum.d-robotics.cc/t/topic/35837/3">S600 启动日志分析</a> · 区分烧录与冷启动阶段，核对 NVMe 镜像配置。<br><a href="https://forum.d-robotics.cc/t/topic/35836/2">多相机同步配置排查</a> · 核对触发信号、引脚映射与传感器配置。</p>
</td>
</tr>
</table>

<table>
<thead>
<tr>
<th width="70%" align="left"><h2>竞赛与项目</h2></th>
<th width="30%" align="left"><h2>科研成果</h2></th>
</tr>
</thead>
<tbody>
<tr>
<td width="70%" valign="top">

<p><a href="https://github.com/CanNyCat17/memory-ate-pat-platform">2026 全国大学生集成电路创新创业大赛</a> · <strong>全国一等奖</strong>｜成员</p>
<p><a href="https://github.com/CanNyCat17/dual-rdk-x5-materials-ai-robot-lab">2026 全国大学生嵌入式芯片与系统设计竞赛</a> · <strong>全国二等奖</strong>｜队长</p>
<p><a href="https://github.com/CanNyCat17/Lab-Sentinel-CIMC2026">2026 CIMC“西门子杯”中国智能制造挑战赛</a> · <strong>全国二等奖</strong>｜队长</p>
<p><a href="https://github.com/CanNyCat17/intelligent-vision-logistics-crane-2026">2026 中国大学生机械工程创新创意大赛物流技术创意赛</a> · <strong>全国三等奖</strong>｜队长</p>
<p><a href="https://github.com/CanNyCat17/RootScope-AdventureX2026">2026 AdventureX 黑客松</a> · <strong>地瓜机器人赛道二等奖</strong>｜队长</p>
<p><a href="https://github.com/CanNyCat17/bionic-butterfly-stm32">2026 全国大学生机械创新设计大赛</a> · <strong>重庆赛区二等奖</strong>｜成员</p>
<p><a href="https://github.com/CanNyCat17/mcm-2026-b-lunar-logistics">2026 Mathematical Contest in Modeling</a> · <strong>Meritorious Winner</strong></p>
<p><a href="https://github.com/CanNyCat17/sasando-digital-resonator">2025 University Physics Competition</a> · <strong>Gold Medal</strong></p>

<details>
<summary>项目职责与成果</summary>

- **[存储芯片 ATE/PAT 生成与验证平台](https://github.com/CanNyCat17/memory-ate-pat-platform)**<br>
  担任软件与 PAT 算法负责人，开发 I²C/SPI 测试向量算法与 Electron 流式生成平台。23LC1024 全容量回归生成 **563 万余行测试向量**。

- **[双 RDK X5 材料 AI 与具身实验助理机器人](https://github.com/CanNyCat17/dual-rdk-x5-materials-ai-robot-lab)**<br>
  担任端侧 AI 与机器人软件负责人，开发 XRD/PL 材料分析链。针对内存约束采用 CPU/BPU 分层与按需换模，完成 INT8 真板推理及 ROS 2 多机双臂联调。

- **[Lab-Sentinel｜烧结安全哨兵](https://github.com/CanNyCat17/Lab-Sentinel-CIMC2026)**  
  负责 GD32H759 上的 FreeRTOS/LVGL 软件开发与 MCU 端推理优化。

- **[自主散料搬运机器人](https://github.com/CanNyCat17/intelligent-vision-logistics-crane-2026)**  
  负责 Jetson 上位机视觉、ROS 2 导航及串口联调。

- **[RootScope｜根区灌溉舱](https://github.com/CanNyCat17/RootScope-AdventureX2026)**  
  负责视觉模型，联调 X5 与 STM32 控制的探针和水泵。地瓜机器人赛道第 2 名，另获 superun.ai 赛道三等奖。

- **[仿生蝴蝶｜四电机协同控制](https://github.com/CanNyCat17/bionic-butterfly-stm32)**<br>
  开源 STM32G031 + DRV8837 四电机 PWM 驱动、镜像极性修正与协同动作代码。当前代码用于电机调试，扑翅与飞行仍待验证。

- **[月球殖民地运输规划](https://github.com/CanNyCat17/mcm-2026-b-lunar-logistics)**<br>
  B 题，比较太空电梯与火箭的运输方案，进行多目标优化和蒙特卡洛可靠性分析。[完整论文](https://github.com/CanNyCat17/mcm-2026-b-lunar-logistics/blob/main/paper/2600039.pdf) · [MATLAB 源码](https://github.com/CanNyCat17/mcm-2026-b-lunar-logistics/tree/main/matlab)

- **[Sasando 数字谐振器](https://github.com/CanNyCat17/sasando-digital-resonator)**<br>
  项目负责人，Team 112 / Problem A。[官方金奖论文](https://www.uphysicsc.com/2025-GM-A-112.pdf) · [项目源码](https://github.com/CanNyCat17/sasando-digital-resonator)

<sub>目录依据：嵌入式芯片与系统设计竞赛、“西门子杯”、集创赛、中国大学生机械工程创新创意大赛及机械创新设计大赛均列入《<a href="https://statics.scnu.edu.cn/pics/xsb/2025/0103/1735893141731811.pdf">2024 全国普通高校大学生竞赛分析报告</a>》竞赛目录；物流技术创意赛为机械工程创新创意大赛的<a href="https://www.cmes.org/notice/010c5f85554e440e99d702008b58a26f.html">专项赛</a>。项目标题可点击查看源码与成果。</sub>

</details>

</td>
<td width="30%" valign="top">

<p><strong>2026 重庆市级大学生创新训练项目</strong>｜第一负责人</p>
<p><strong>SCI/SCIE Publications (2) · Co-author</strong><br>
<a href="https://doi.org/10.1016/j.ceramint.2025.10.342">Ceramics International</a>&nbsp;<strong>Q1</strong><br>
<a href="https://doi.org/10.1016/j.jlumin.2025.121192">Journal of Luminescence</a>&nbsp;<strong>Q2</strong><br>
<sub>JCR 2024</sub></p>

<details>
<summary>论文题名与科研职责</summary>

1. Yunlong Li, Dan Zhang, Taifang Zhang, **Lingxuan Zhou**, Peng Wang, Vesna Đorđević, Valery F. Gremenok, Miroslav D. Dramićanin, Chonggeng Ma. [Enhanced luminescence performance of near-infrared phosphor Y₂CaAl₄SiO₁₂: Fe³⁺, Yb³⁺ through energy transfer for anti-counterfeiting applications](https://doi.org/10.1016/j.ceramint.2025.10.342). *Ceramics International*, **51** (2025), 61520–61530.
2. Taifang Zhang, Dan Zhang, Peng Wang, **Lingxuan Zhou**, Mikhail G. Brik, Chonggeng Ma. [Exploring the luminescence mechanism and enabling tunable emission in Sr₃YGa₂O₇.₅: Bi³⁺, Eu³⁺ phosphors for advanced UV-converted white LEDs](https://doi.org/10.1016/j.jlumin.2025.121192). *Journal of Luminescence*, **281** (2025), 121192.

- **重庆市级大学生创新训练项目｜高效 Cr³⁺掺杂宽带近红外光源的设计及应用研究**（2026 年）：第一负责人，负责项目统筹与材料高通量筛选；研究结构限域、邻位调控与能量传递，面向近红外荧光粉及 LED 器件应用。

</details>

</td>
</tr>
</tbody>
</table>

## 技术能力

**机器人集成**　Linux/Python · 舵机总线与 IMU 联调 · Web 调参与复位 · MuJoCo 仿真  
**端侧部署**　PyTorch/ONNX · 数值校验 · RDK CPU/BPU · 视觉、图文与语音模型  
**嵌入开发**　C/C++ · STM32/GD32 · FreeRTOS/LVGL · UART/I²C/SPI/CAN  
**机器人应用**　ROS 2 · Jetson 视觉与导航联调 · 多机协同
