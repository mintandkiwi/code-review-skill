# code-review — 流程驱动的 Claude Code 审查 Skill

一个为 [Claude Code](https://claude.com/claude-code) 设计的代码审查 Skill。与常见"人设卡"式审查 prompt 不同，它定义了一条**可复现的执行流水线**：先读项目文档理解意图，再深读代码，按技术栈清单审查，逐条自我验证过滤误报，最后输出分级报告。

## 为什么是"流程"而不是"人设"

大多数 code review prompt 的问题是：通篇描述审查员"应该是什么性格"，却不告诉模型**具体怎么执行一次审查**——审什么范围、先读什么、如何验证发现、按什么格式输出。结果是每次审查的深度和覆盖面都不稳定，误报多、漏报也多。

这个 Skill 把审查拆成 6 个确定性步骤：

1. **定范围** —— 未提交改动 / commit 区间 / 全项目三种模式，范围不明先问，先输出文件清单再动手
2. **读文档（必读）** —— CLAUDE.md、README、开发日志、项目产出的 Markdown 与 HTML 全部通读。文档承载作者意图，不知道"应该做什么"就无法判断"做对了没有"；文档与代码不一致（文档漂移）本身也算缺陷
3. **深读代码** —— 不只看 diff，读改动点的调用方和上下文（固件 ↔ 上位机协议要两边对看）
4. **清单审查** —— 通用清单 + 项目编码准则 + 按技术栈加载专项清单（渐进式披露，只读相关的）
5. **自我验证** —— 每条发现先当反对者：构造不出触发路径就降级或丢弃，能跑测试就跑。3 条确认的问题比 10 条疑似的有价值
6. **结构化报告** —— 固定模板：结论 → 肯定 → 🔴/🟡/💭（带 `file:line` + 触发场景）→ 文档审查 → 待确认项

## 技术栈专项清单

| 文件 | 覆盖 |
|------|------|
| `references/embedded.md` | ESP32 / STM32 固件：ISR 安全、竞态与 volatile、缓冲区与栈、SPI/I2C/UART/ADC 时序、整数溢出 |
| `references/python-desktop.md` | PyQt6 上位机：UI 线程阻塞、信号槽生命周期、静默异常、pyqtgraph 高频刷新、资源释放 |
| `references/web.md` | Web 前后端：注入 / XSS / 越权、异步竞态、N+1、三态 UI |

按你的栈增删 `references/` 下的文件即可扩展到其他领域。

## 安装

```bash
cp -r code-review ~/.claude/skills/
```

之后对 Claude Code 说"review 一下""提交前检查""全项目审查"即会自动触发。

## 自定义

- `SKILL.md` 第 2 步的文档清单和第 4 步的编码准则目前包含作者个人项目的约定（Karpathy 式简洁原则），使用前请改成你自己项目的规范
- 报告模板中的分级体系（🔴 阻塞 / 🟡 建议 / 💭 小改进）可直接沿用

## 致谢

- Skill 编写规范：[anthropics/skills](https://github.com/anthropics/skills) 的 `skill-creator`
- 流程设计参考：[obra/superpowers](https://github.com/obra/superpowers) 的 `requesting-code-review`（范围锁定、只读纪律、严重性校准）

## License

MIT
