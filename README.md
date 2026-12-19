# Novel Forge 5.1.0 · 中文小说工具组

创作、编辑、长篇记忆和市场分析可以独立使用。写正文不必先评分或填写细纲。

## 安装到 Operit

[下载源码 ZIP](https://github.com/hzyr0703-cmd/novel-forge/archive/refs/heads/main.zip)，解压后打开 `novel-forge-main`。

1. 将 `companions/` 中的 `novel-editor`、`novel-continuity`、`novel-market` 三个目录移到 Operit 的 `skills/` 下。
2. 将剩下的 `novel-forge-main` 目录改名为 `novel-forge`，也放到 `skills/` 下。四个目录应当同级，各有自己的 `SKILL.md`。
3. 升级时先备份个人改动，再替换对应技能目录，刷新技能列表或新开对话。

| 想做什么 | 技能 |
|---|---|
| 构思人物、写大纲、试写与续写 | [novel-forge](SKILL.md) |
| 审稿、润色、比较两版 | [novel-editor](companions/novel-editor/SKILL.md) |
| 查伏笔、核对时间线与角色认知 | [novel-continuity](companions/novel-continuity/SKILL.md) |
| 书名、简介、平台适配与数据分析 | [novel-market](companions/novel-market/SKILL.md) |

[小说工作间](references/fiction-studio.md) 收录人物声音、对话、谋篇、节奏等原创例子，按需查阅。

## 可选本地工具

日常写作、改稿和查阅文字无需安装运行时。原版 references/、scripts/、templates/、examples/ 保留在这里供四个入口共用。旧文档中的流水线、指标及历史路径不覆盖新版入口。工具仍按旧规格执行，检查失败不等于作品不好。脚本只在需要时从本目录运行，先看对应 --help。Python 3.10+，涉及 JS 检查时另需 Node 18+。不自动启用外部评审和向量服务。

- 结构化追踪：references/continuity.md、templates/README.md；旧书接入见 scripts/import_manuscript.py --help。
- 检查：python3 scripts/forge.py truth --book <书目录>；专项规格见 references/optional-spec.md 和 references/gates-and-spec.md。要完整旧版检查才使用 gate。
- 导出：普通稿件按作者指定格式另存。旧工程从 正文/final/ 读取，运行 python3 scripts/export.py --help 查看参数，先在副本导出并检查正文与注释是否分离。
- 资料索引：references/index.md。
