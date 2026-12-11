# PCB skills

用于 Antigravity / Claude Code / Codex / Cursor 等 AI Agent 的 PCB 走线规范与布线审查 Skill，提炼画 PCB 走线八大铁律、常用 DRC 安全参数与工程边界。

## Install / 安装方式

使用 CLI 安装：

```bash
npx skills add dennishuang85/PCB-skills
```

或直接将本仓库的 `SKILL.md` 复制到你的 Agent skills 目录（例如 `~/.agents/skills/pcb-skills/SKILL.md`）。

## 核心原则

- **禁止随意更改默认规则**：AI 严禁在未经授权的情况下改动默认铁律、基准参数或用户 EDA 工程既有的默认布线规则与 DRC 约束。确需调整时，必须先向用户说明变更原因、前后对比与潜在影响，经确认后方可修改。

## 包含内容

1. **画 PCB 走线八大铁律**（含工程边界与例外）：
   - 禁止直角走线（改用 45° 倒角或圆弧）
   - 杜绝多余弯绕
   - 走线尽量横平竖直，过孔处允许上下 90°（允许而非强制）
   - 严禁残留多余导线（清理 Stub 与无意义局部小环）
   - 有空间时拉开线距（优先满足 3W 原则）
   - 过孔不建议打在焊盘上（避免普通工艺盘中孔漏锡与额外塞孔费；EPAD 与明确 POFV 工艺除外）
   - 电源走线保持一致宽度（避免局部缩颈成为载流瓶颈）
   - 走线不要太靠近板框（规避铣边/V-Cut 损伤与装配应力）
2. **2/4 层消费级打样 DRC 基准参数**：提供常规信号线宽、电源载流线宽、安全间距、板边距与过孔扇出参考值。
3. **双场景执行工作流**：支持 PCB 走线截图/工程文件分级审查，以及 KiCad / 立创EDA / Altium Designer DRC 规则输出。

## License

MIT
