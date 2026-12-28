<p align="center">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cannycat-still.webp">
  <img src="assets/cannycat.svg" width="100%" alt="CanNyCat · Robotics · Edge AI · Embedded Linux">
</picture>
</p>

**机器人软件 · 端侧 AI · 嵌入式 Linux**<br>
**重庆邮电大学 · 2028届本科生**｜<sub>集成电路设计与集成系统</sub><br>
RDK 开发者生态与机器人开源项目开发

<details>
<summary><strong>技术栈</strong>　C/C++ · Python · Linux · ROS&nbsp;2 · STM32</summary>

<p><img src="assets/skill-system.svg" width="23" align="absmiddle" alt=""> &nbsp;<strong>系统与开发</strong>　C/C++ · Python · Linux · Git · Web 调参</p>
<p><img src="assets/skill-edge.svg" width="23" align="absmiddle" alt=""> &nbsp;<strong>端侧 AI 部署</strong>　PyTorch · ONNX · OpenCV · RDK CPU/BPU · 模型部署与数值校验</p>
<p><img src="assets/skill-robot.svg" width="23" align="absmiddle" alt=""> &nbsp;<strong>机器人软件</strong>　ROS 2 · Nav2 · SLAM · MuJoCo · Jetson 视觉与多机协同</p>
<p><img src="assets/skill-board.svg" width="23" align="absmiddle" alt=""> &nbsp;<strong>嵌入式控制</strong>　STM32/GD32 · FreeRTOS/LVGL · UART/I²C/SPI/CAN · 舵机与 IMU 联调</p>

</details>

## 代表作品

<table>
<tr>
<th width="50%" align="left"><a href="https://github.com/CanNyCat17/rdk-x5-microduck">RDK X5 Duck</a> <a href="https://github.com/CanNyCat17/rdk-x5-microduck/stargazers"><img src="https://img.shields.io/github/stars/CanNyCat17/rdk-x5-microduck?style=flat&amp;label=%E2%98%85&amp;color=1264cc&amp;labelColor=155289" height="18" alt="GitHub Stars"></a></th>
<th width="50%" align="left"><a href="assets/s600-projects.svg">RDK S600</a></th>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/CanNyCat17/rdk-x5-microduck"><img src="assets/duck-motion.svg" width="100%" alt="RDK X5 Duck 单电池样机实拍"></a></td>
<td width="50%" valign="top"><a href="assets/s600-projects.svg"><img src="assets/s600-cover.svg" width="100%" alt="RDK S600 · 策略推理与多模态感知"></a></td>
</tr>
<tr>
<td valign="top"><strong>15 轴联调</strong><br>2S 航模电池<br><a href="https://github.com/CanNyCat17/rdk-x5-microduck/tree/main/hardware">X5 HAT</a> 设计中</td>
<td valign="top"><strong>策略与感知部署</strong><br>H-Bot · π0.5<br>分割约 19.2 FPS</td>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/CanNyCat17/rdk-x5-microduck">仓库</a> · <a href="https://github.com/CanNyCat17/rdk-x5-microduck/blob/main/docs/FULL_SOLUTION.md">手册</a> · <a href="https://forum.d-robotics.cc/t/topic/35728/1">教程</a>
</td>
<td valign="top">
<a href="https://github.com/CanNyCat17/hbot-s600-deployment">策略</a> · <a href="https://github.com/CanNyCat17/roboto-origin-rdk-s600">感知</a> · <a href="https://github.com/CanNyCat17/roboto-origin-rdk-s600/blob/main/docs/S600_COPROCESSOR_DEMO.md">报告</a>
</td>
</tr>
</table>

<details>
<summary><strong>RDK X5 Duck</strong>　<strong>15 轴</strong>整机集成 · <strong>24 章</strong>复刻手册</summary>
<p><strong>整机集成与复刻</strong> · CanNyCat × OpenAI&nbsp;Codex</p>
<p><strong>CanNyCat</strong> 主导整机装配与 Linux/Python 控制程序开发，负责舵机总线与 IMU 联调、实机测试和开源维护。</p>
<p><strong>OpenAI&nbsp;Codex</strong> 协助编写控制代码和测试用例，核对测试结果，整理复刻手册。</p>
<p><a href="https://github.com/CanNyCat17/rdk-x5-microduck/tree/main/software">控制源码</a> · <a href="https://github.com/CanNyCat17/rdk-x5-microduck/blob/main/docs/CURRENT_PROTOTYPE.md">实机记录</a></p>
<p>基于 <a href="https://github.com/pollen-robotics/microduck">Pollen Robotics MicroDuck</a> 与<a href="https://github.com/fanhao375/microduck-replica-cad">社区飞特结构</a>。</p>
<p><strong>组织 Fork</strong>　<a href="https://github.com/D-Robotics/rdk-x5-microduck">D-&#8288;Robotics</a> · <a href="https://github.com/DevSucceed/rdk-x5-microduck">DevSucceed</a><br>
<strong>社区收录</strong>　<a href="https://thefaceduck.com/projects/rdk-x5-duck">Faceduck</a> · <a href="https://github.com/joeynyc/awesome-microduck#replicas-and-builds">Awesome Microduck</a></p>
</details>

<details>
<summary><strong>RDK S600</strong>　<strong>π0.5</strong> 离线推理 · 相机分割约 <strong>19.2&nbsp;FPS</strong></summary>
<p><strong>策略与感知部署</strong></p>
<p>负责算法适配与板端推理验证，<br>
完成相机、雷达与麦克风联调。</p>
<p><strong>H-Bot</strong>　单帧离线推理输出 <strong>50 步 × 8 维</strong>动作序列<br>
<strong>Roboto Origin</strong>　相机分割实测 120 秒，约 <strong>19.2&nbsp;FPS</strong></p>
<a href="assets/s600-projects.svg"><img src="assets/s600-projects.svg" width="100%" alt="RDK S600 · H-Bot 策略推理与 Roboto Origin 多模态感知流程"></a>

<img src="assets/hbot-s600-showcase.svg" width="100%" alt="H-Bot 固定观测与动作序列推理">
<p><strong>H-Bot</strong> · 通过板端 SDK 对固定观测执行 LeRobot π0.5 推理。公开去噪速度场采集工具，以及用合成动作块检查前缀选择、逐步确认和历史隔离的辅助代码。</p>
<img src="assets/s600-showcase.svg" width="100%" alt="Roboto Origin 多模态感知部署流程">
<p><strong>Roboto Origin</strong> · 负责算法适配与板端部署，联调相机、雷达与麦克风，完成 ONNX 数值校验、S600 BPU 推理及 X5/S100 离线适配。YOLO 相机分割持续运行 120 秒，实测约 19.2 FPS，Qwen3-VL 图片问答与 Whisper 转写依次处理。<a href="https://github.com/CanNyCat17/roboto-origin-rdk-s600/tree/main/apps/s600_coprocessor">感知部署源码</a></p>
</details>

## 实践与研究

<details>
<summary><strong>开发者生态贡献</strong> · 10 条双语实板课程及开发者技术支持</summary>

![实板课程与社区支持](assets/rdk-ecosystem-showcase.svg)

**双语实板课程**

<p>交付 RDK X5 / S100 中英文教学视频 <strong>10 条</strong>及配套课件与实板样例。</p>
<p>S100 的 GPIO/PWM、UART/I²C、SPI 三课共 6 条，X5 与 S100 的 CAN 课程共 4 条。</p>
<a href="https://github.com/D-Robotics/rdk-course-demos">课程</a> · <a href="https://github.com/D-Robotics/rdk-course-demos/commit/0ec329d0f9a62970726ef4c7bfd7cce48921ecdc">SPI 样例</a>

**开发者技术支持**

<p>在地瓜社区复现 SDK、相机与系统问题，结合日志给出排查建议。</p>
<p>根据启动日志区分烧录与冷启动阶段，核对 NVMe 镜像配置。针对多相机同步，核对触发信号、引脚映射和传感器配置。</p>
<a href="https://forum.d-robotics.cc/t/topic/35837/3">启动</a> · <a href="https://forum.d-robotics.cc/t/topic/35836/2">多相机</a>

</details>

<details>
<summary><strong>竞赛与项目</strong> · 集创国一、嵌赛国二、西门子杯国二、UPC 金奖、美赛 M 奖等</summary>

<table>
<thead><tr><th width="57%" align="left">赛事</th><th width="30%" align="left">奖项</th><th width="13%">角&#8288;色</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/CanNyCat17/memory-ate-pat-platform">2026 全国大学生集成电路创新创业大赛</a></td><td>🥇 <strong>全国一等奖</strong></td><td align="center">成&#8288;员</td></tr>
<tr><td><a href="https://github.com/CanNyCat17/dual-rdk-x5-materials-ai-robot-lab">2026 全国大学生嵌入式芯片与系统设计竞赛</a></td><td>🥈 <strong>全国二等奖</strong></td><td align="center"><strong>队&#8288;长</strong></td></tr>
<tr><td><a href="https://github.com/CanNyCat17/Lab-Sentinel-CIMC2026">2026 CIMC“西门子杯”中国智能制造挑战赛</a></td><td>🥈 <strong>全国二等奖</strong></td><td align="center"><strong>队&#8288;长</strong></td></tr>
<tr><td><a href="https://github.com/CanNyCat17/intelligent-vision-logistics-crane-2026">2026 中国大学生机械工程创新创意大赛物流技术创意赛</a></td><td>🥉 <strong>全国三等奖</strong></td><td align="center"><strong>队&#8288;长</strong></td></tr>
<tr><td><a href="https://github.com/CanNyCat17/RootScope-AdventureX2026">2026 AdventureX 黑客松</a></td><td>🥈 <strong>地瓜机器人赛道二等奖</strong></td><td align="center"><strong>队&#8288;长</strong></td></tr>
<tr><td><a href="https://github.com/CanNyCat17/bionic-butterfly-stm32">2026 全国大学生机械创新设计大赛</a></td><td>🥈 <strong>重庆赛区二等奖</strong></td><td align="center">成&#8288;员</td></tr>
<tr><td><a href="https://github.com/CanNyCat17/mcm-2026-b-lunar-logistics">2026 Mathe<wbr>matical Contest in Modeling</a></td><td>🥇 <strong>Merito<wbr>rious Winner</strong></td><td align="center"><strong>队&#8288;长</strong></td></tr>
<tr><td><a href="https://github.com/CanNyCat17/sasando-digital-resonator">2025 University Physics Competition</a></td><td>🥇 <strong>Gold Medal</strong></td><td align="center"><strong>队&#8288;长</strong></td></tr>
</tbody>
</table>

**项目职责与成果**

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
  担任**队长**，围绕 B 题比较太空电梯与火箭运输方案，开展多目标优化和蒙特卡洛可靠性分析。[完整论文](https://github.com/CanNyCat17/mcm-2026-b-lunar-logistics/blob/main/paper/2600039.pdf) · [MATLAB 源码](https://github.com/CanNyCat17/mcm-2026-b-lunar-logistics/tree/main/matlab)

- **[Sasando 数字谐振器](https://github.com/CanNyCat17/sasando-digital-resonator)**<br>
  Team 112 **队长** · Problem A。[官方金奖论文](https://www.uphysicsc.com/2025-GM-A-112.pdf) · [项目源码](https://github.com/CanNyCat17/sasando-digital-resonator) · [论文备份](https://github.com/CanNyCat17/sasando-digital-resonator/blob/main/docs/paper.pdf)

<sub>目录依据：嵌入式芯片与系统设计竞赛、“西门子杯”、集创赛、中国大学生机械工程创新创意大赛及机械创新设计大赛均列入《<a href="https://statics.scnu.edu.cn/pics/xsb/2025/0103/1735893141731811.pdf">2024 全国普通高校大学生竞赛分析报告</a>》竞赛目录；物流技术创意赛为机械工程创新创意大赛的<a href="https://www.cmes.org/notice/010c5f85554e440e99d702008b58a26f.html">专项赛</a>。项目标题可点击查看源码与成果。</sub>

</details>

<details>
<summary><strong>科研成果</strong> · SCI 论文共同作者 × 2、市级大创第一负责人</summary>

**2026 重庆市级大学生创新训练项目** · 第&#8288;一&#8288;负&#8288;责&#8288;人

**SCI/SCIE Publications (2)** · Co-author<br>
[Ceramics International](https://doi.org/10.1016/j.ceramint.2025.10.342) **Q1** · [Journal of Luminescence](https://doi.org/10.1016/j.jlumin.2025.121192) **Q2** <sub>（JCR 2024）</sub>

**论文题名与科研职责**

1. [Enhanced luminescence performance of near-infrared phosphor Y₂CaAl₄SiO₁₂: Fe³⁺, Yb³⁺ through energy transfer for anti-counterfeiting applications](https://doi.org/10.1016/j.ceramint.2025.10.342). *Ceramics International*, **51** (2025), 61520–61530.
2. [Exploring the luminescence mechanism and enabling tunable emission in Sr₃YGa₂O₇.₅: Bi³⁺, Eu³⁺ phosphors for advanced UV-converted white LEDs](https://doi.org/10.1016/j.jlumin.2025.121192). *Journal of Luminescence*, **281** (2025), 121192.

- **重庆市级大学生创新训练项目｜高效 Cr³⁺掺杂宽带近红外光源的设计及应用研究**（2026 年）：第一负责人，负责项目统筹与材料高通量筛选；研究结构限域、邻位调控与能量传递，面向近红外荧光粉及 LED 器件应用。

</details>
