# SWAP 翻译记录

| 项目 | 内容 |
| --- | --- |
| 原文 | *SWAP: Test-Time Steerable Humanoid Whole-Body Collision Avoidance* |
| 中文题名 | SWAP：测试时可引导的人形机器人全身避障 |
| 版本 | arXiv:2610.25711v1，2026 年 10 月 19 日 |
| 翻译日期 | 2026 年 11 月 28 日 |
| 原始材料 | [版本页](https://arxiv.org/abs/2610.25711v1) · [英文 PDF](https://arxiv.org/pdf/2610.25711v1) · [LaTeX 源码](https://arxiv.org/src/2610.25711v1) |
| 授权 | 原文与本译文采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。译文首页注明作者、原文链接及翻译与重新排版。 |
| 翻译方式 | Agent 直接阅读原文及 LaTeX 源码，逐段翻译、校对。未调用外接翻译服务。 |

## 交付文件

以下是本案例的本地归档路径，均相对于 `papers/locomotion/`。

| 路径 | 内容 |
| --- | --- |
| `SWAP-2610.25711v1-RAW.pdf` | arXiv v1 英文原版，共 20 页。 |
| `SWAP/rawtext/` | 完整的原始 LaTeX 文件树，包括 34 个文件。与下载的源码包逐文件比对。 |
| `SWAP-2610.25711v1-ZH.pdf` | 简体中文全文，共 16 页。包含摘要、正文、图注、表格文字及附录 A、B。保留原图内部标签和英文参考文献条目。 |
| `SWAP-2610.25711v1-translation-notes.md` | 本记录。 |

## 关键术语校对

| 原词 | 统一译法 | 语境与依据 |
| --- | --- | --- |
| hindsight labeling | 事后标注 | §3.2 先执行并记录轨迹，再依据实际经过的空间补充障碍和感知标注。结合 [HER](https://arxiv.org/abs/1707.01495) 和 [RT-Trajectory](https://arxiv.org/abs/2311.01977) 的事后重标记用法核对。 |
| swept volume | 扫掠体积 | §3.2 式 (3.4) 及附录 A 指运动期间身体各时刻占据区域的并集。参考 [ARMOR](https://arxiv.org/abs/2412.00396) 的避碰语境。 |
| test-time steering | 测试时引导 | §3.5、§4.4 进行推理时按目标函数从采样结果中选出候选。涉及航向、速度与姿态。 |
| Monte Carlo steering | 蒙特卡洛引导 | §3.5 对多条候选轨迹评分后选取最高分。与梯度引导和无分类器引导分开核对。 |
| classifier-free guidance | 无分类器引导（CFG） | §3.5 式 (3.12) 保留有条件与无条件预测的组合。参考 [Classifier-Free Diffusion Guidance](https://arxiv.org/abs/2207.12598)。 |
| base / command waypoint | 基座 / 指令路点 | §3、§3.1 按变量区分基座、上半身指令与低层完整关节位置目标。结合附录 A 和 [BeyondMimic](https://arxiv.org/abs/2508.08241) 的跟踪语境核对。 |
| executed rollout / action chunk | 实际执行的轨迹展开 / 动作片段 | §3.2 的数据来自仿真执行轨迹。§4.4 及附录 B 的动作片段是高层规划器一次输出的多个步长。 |
| proprioception | 本体感知 | §3.1、§3.3 与附录 A 中指关节与 IMU 等机器人自身观测，和激光雷达外部感知对应。 |
| success rate / collision rate | 成功率 / 碰撞率 | §4.1、表 2 分别以回合及障碍方块为统计单位。成功回合要求到达目标且无跌倒、无碰撞。 |

联网检索集中在 `hindsight labeling RT-Trajectory`、`swept volume robot motion planning`、`test-time steering Monte Carlo`，以及 CFG 和人形轨迹跟踪的原始论文。按本文定义落定译法，并在标题、摘要、各章节、图注、表格和附录中复查。

## 内容与排版检查

- 对照原文核对第 1–5 节、附录 A–B、11 幅原图与图注、4 张表和 36 条参考文献。12 条编号公式及 §4.4 的 1 条无编号公式沿用原始 LaTeX。
- 核对 §3.2 的 2,356 次执行与 78,900 组数据配对，摘要的目标奖励平均提升 34%，§4.2.1 的平均成功率 88.3% 及 9–14 个百分点的碰撞率降幅。核对 10 Hz 激光雷达、约 20 Hz 高层策略、50 Hz 低层控制和附录 B 的候选数与延时。
- 核对 §4.1 和 §4.2.2。静态障碍物用激光雷达感知，动态障碍实验通过动作捕捉获得障碍状态，并使用单独训练的高层策略。
- 采用 XeLaTeX、BibTeX 编译为 A4 中文单栏。逐页渲染检查标题、分页、公式、图表、字体及页眉页脚。将引导效果图移至相应小节，符号表与附录 A 同页。最终编译未出现缺字、溢出或未解析引用。
