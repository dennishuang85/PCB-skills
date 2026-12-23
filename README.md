[English](#english) | [中文版](#中文版)

---

<a id="english"></a>
# PCB skills

An AI Agent skill for **Antigravity / Claude Code / Codex / Cursor** covering **30 core engineering rules**, default DRC safety baselines, and practical boundaries across schematic capture, PCB placement, copper pours, grounding, general routing, and high-speed design.

## Install

Install via CLI:

```bash
npx skills add dennishuang85/PCB-skills
```

Or copy `SKILL.md` directly into your agent's skills directory (for example, `~/.agents/skills/pcb-skills/SKILL.md`).

## Mandatory Redline

- **Never Arbitrarily Change Default Rules**: The AI must not alter default rules, baseline parameters, or existing EDA project DRC/routing constraints without explicit authorization. Any necessary adjustment must be explained upfront (affected rule, before/after comparison, rationale, and impact) and confirmed by the user first.

## What's Inside (30 Core Rules)

1. **Schematic Design Rules (`S1-S6`)**:
   - IC-centric schematic layout
   - Functional grouping (with modular boundary boxes & labels)
   - Signal-flow-oriented layout (left-to-right signals, top-to-bottom power/GND)
   - Connectivity-driven placement (decoupling caps/crystals tight against target IC pins)
   - Direct wire connections preferred for clear topology
   - Minimal use of net labels (reserved for cross-sheet/buses/global rails to prevent net typos & opens)
2. **PCB Placement & Package Selection Rules (`L1-L8`)**:
   - Follow signal flow and place decoupling capacitors tightly next to IC power pins
   - Function first with `>= 5 mm` debug/rework clearance around trimmers and test points
   - Symmetrical & modular placement (`>= 20 mil` spacing; electrical/impedance priority over visual symmetry)
   - Uniform component orientation for SMT pick-and-place & AOI (DFM)
   - Triple isolation: analog/digital zoning, thermal separation (`>= 5 mm`), and HV/LV separation (`>= 20 mil` at `>= 10 V` delta)
   - Continuous reference planes (no split-plane crossings)
   - Balanced component density and center of mass
   - Prefer **`0805` or larger packages** and unify package size across the board when space permits
3. **Power, Copper Pour, Magnetic Shielding & Grounding Rules (`P1-P4`)**:
   - **No copper beneath inductors**: Keepout/cutout under power/switching inductors (datasheet-mandated exceptions require confirmation)
   - **Separate PGND / DGND / AGND with single-point return**: Distinct net names (`AGND`, etc.) to prevent automatic pour shorting, converging at the main power input ground via a **`0-ohm` resistor** (or bead/net-tie); route cross-domain signals directly over the bridge
   - **No critical signal crossing plane splits**
   - **Disciplined copper pouring (2/4-layer strategy)**: Do not force fragmented outer-layer copper between IC pins on 4+ layer boards; on 2-layer boards, pour large GND areas while keeping out of fine-pitch IC gaps and adding dense stitching vias. Remove dead copper and narrow copper peninsulas, avoid `< 90-degree` acute corners, clear all 4 keepout zones (RF antenna, inductor bottom, crystal surface, HV/fine-pitch), keep `>= 0.25-0.30 mm` pour clearance, and balance top/bottom copper
4. **General PCB Routing Rules (`R1-R10`)**:
   - No 90-degree corners (use 45-degree bends or arcs)
   - Eliminate unnecessary jogs/detours
   - Keep traces orthogonal; 90-degree transitions allowed at vias (permitted, not mandatory)
   - Remove redundant traces, dead stubs, and small loops
   - Maximize trace clearance where space permits (3W rule)
   - Avoid via-in-pad and keep vias away from pads (`>= 0.20 mm`, `>= 0.25-0.30 mm` recommended for intact solder mask dams against wicking & bridging)
   - Consistent power trace width (`VBUS`/`VBAT` ampacity & multi-via transitions)
   - Safe clearance from board outline (`>= 0.30 mm`, `0.50 mm` rec, `0.80-1.00 mm` V-Cut)
   - Match trace width & thermal relief on both sides of components (anti-tombstoning & series current parity)
   - Route adjacent same-net IC pins out separately before joining externally (no direct pad-to-pad bridging)
5. **High-Speed Routing Rules (`H1-H2`)**:
   - **Diff-pair crossover priority**: Same-layer route-around + local length match > symmetric dual-via transition + GND stitching vias > forbid single-trace via crossovers
   - **Serpentine length matching**: Mandatory for DDR/VRAM/HDMI/USB 3.0/Type-C (incl. package delay, `>= 3W` bend spacing, no bodge wires); forbidden on slow signals (buttons/LEDs/audio/UART/low-speed I2C)
6. **DRC Baselines & 5-Stage Workflow**: `1 oz` outer/inner power trace width & via ampacity tables (`VBUS`/`VBAT`), supporting 30-item design reviews and KiCad / EasyEDA / Altium Designer DRC rule generation.

## Companion Skill

- **Product & Enclosure Mechanical Design (MD / CAD / DFM)**: Need consumer-electronics enclosure modeling, PCB-to-housing stack-up, LiPo bay safety, or injection-molding / 3D-printing DFM reviews? Jump to [dennishuang85/product-design-skills](https://github.com/dennishuang85/product-design-skills) (install with `npx skills add dennishuang85/product-design-skills`).

## License

MIT

---

<a id="中文版"></a>
## 中文版

面向 **Antigravity / Claude Code / Codex / Cursor** 等 AI Agent 的原理图绘制、PCB 布局、铺铜与接地回流、常规走线及高速差分/等长审查 Skill，涵盖 **30 条核心铁律**、常用 DRC 基准参数与工程边界。

### 安装方式

使用 CLI 安装：

```bash
npx skills add dennishuang85/PCB-skills
```

或直接将本仓库的 `SKILL.md` 复制到你的 Agent skills 目录（例如 `~/.agents/skills/pcb-skills/SKILL.md`）。

### 核心原则

- **禁止随意更改默认规则**：AI 严禁在未经授权的情况下改动默认铁律、基准参数或用户 EDA 工程既有的默认布线规则与 DRC 约束。确需调整时，必须先向用户说明变更原因、前后对比与潜在影响，经确认后方可修改。

### 包含内容（30 条核心铁律）

1. **原理图绘制六大铁律（`S1–S6`）**：
   - 以核心芯片为中心布局（IC-centric schematic layout）
   - 按功能分组（Functional grouping，模块化分区加框与标题）
   - 按信号流向布局（Signal-flow-oriented layout，左输入右输出、上电源下接地）
   - 根据连接关系摆放元器件（Connectivity-driven placement，去耦电容/晶振紧贴对应引脚）
   - 优先直接导线连接（Direct wire connections，保持拓扑直观完整）
   - 尽量减少网络标签（Minimal use of net labels，仅在跨页/长距/全局电源地时使用，防拼写漏连）
2. **PCB 布局与封装选型铁律（`L1–L8`）**：
   - 按信号流向布局，走线少绕路（去耦电容紧贴 IC 电源脚）
   - 功能优先，兼顾调试与维修（可调/待测元件预留 `>= 5 mm` 空间）
   - 对称布局，模块化设计（模块间距 `>= 20 mil`；注：阻抗与性能优先于纯视觉对称）
   - 同类型元件“同向对齐”（DFM 贴片与视觉检测友好）
   - 隔离、隔离、再隔离（模/数分区隔离、热源距温敏器件 `>= 5 mm`、强弱电/高低压 `>= 20 mil`）
   - 减少信号回流干扰，避免跨分割
   - 布局均衡，版面美观（平衡热应力与机械重心）
   - 封装优先 `0805` 及以上并尽量统一尺寸（空间充足时默认选用 `0805` 及以上封装，减少 BOM 种类与手焊/SMT 难度）
3. **电源、铺铜、磁屏蔽与分地回流铁律（`P1–P4`）**：
   - **电感下方严禁铺铜片**：功率/开关电源电感正下方挖空禁铜（仅 Datasheet 明确全屏蔽特殊要求且经用户确认时例外）
   - **电源地 / 数字地 / 信号地独立分开，最终单点回流至总电源地**：使用 `AGND` 等独立地网络名防止铺铜误短接，在总电源供电入口电源地处通过 `0Ω` 电阻（或磁珠/净地桥）实现一点接地；跨区信号从汇接桥上方走过
   - **禁止关键信号跨参考平面分割**：避免回流路径中断
   - **科学铺铜（2/4 层分策与清死铜）**：4 层板表层芯片周围不强塞碎铜，2 层板大面积铺地配密集缝合过孔；必删孤岛死铜与细长铜半岛，清空天线/电感/晶振表层/高压四大禁铺区，铺铜间距 `>= 0.25–0.30 mm` 且正反残铜率均衡
4. **PCB 常规走线十大铁律（`R1–R10`）**：
   - 禁止直角走线（改用 45° 倒角或圆弧）
   - 杜绝多余弯绕（非等长普通信号禁止无意义拐折）
   - 走线尽量横平竖直，过孔处允许上下 90°（允许而非强制）
   - 严禁残留多余导线（清理 Stub 与无意义局部小环）
   - 有空间时拉开线距（优先满足 3W 原则）
   - 过孔不建议打在焊盘上，也不要靠焊盘太近（留足 `>= 0.20 mm` 阻焊桥防漏锡与连锡；EPAD 与明确 POFV 工艺除外）
   - 电源走线保持一致宽度（避免局部缩颈成为载流瓶颈）
   - 走线不要太靠近板框（规避铣边/V-Cut 损伤与装配应力）
   - 元器件前后走线宽度尽量一致或相近（热均衡防立碑；一端接大铜皮的小贴片件用十字花热焊盘或同宽短颈过渡）
   - 芯片相邻同网络引脚须先引出再相连（严禁在焊盘上直接短接，避免破坏阻焊桥引发连锡）
5. **高速信号铁律（`H1–H2`）**：
   - **多层板差分对交叉三级优先级**：首选同层绕行零过孔 + 就近等长补偿；备选双端对称同时换层 + 紧邻地回流过孔；严禁单端打孔交叉
   - **蛇形等长走线判据**：DDR / 显存 / HDMI / USB 3.0 等高速通道必须就近做等长（极高速须计入封装长度，且禁随意飞线维修）；按键/音频/UART/低速 I2C 等慢信号禁止盲目绕蛇形线
6. **DRC 基准参数与五阶段审图/画板工作流**：提供 2/4 层消费级打样常用规则（含 `VBUS`/`VBAT` 1 oz 外层/内层电源线宽速查与换层过孔载流规范），支持五阶段共 30 项核查与 KiCad / 立创EDA / Altium Designer 规则输出。

### 配套结构设计 Skill

- **产品结构建模与 DFM 评审**：如需进行电子消费品外壳结构设计（MD）、PCB 外壳堆叠配合、锂电池仓安全及注塑 / 3D 打印 / CNC DFM 评审，欢迎跳转使用配套仓库 [dennishuang85/product-design-skills](https://github.com/dennishuang85/product-design-skills)（支持一键安装：`npx skills add dennishuang85/product-design-skills`）。

### License

MIT
