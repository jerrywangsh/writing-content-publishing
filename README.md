# 写作与内容发布 · Writing Content Publishing

一个可移植的中文 Agent Skill，将主题、文字、链接或图片素材整理成朋友圈文案与微信公众号文章。覆盖文风适配、事实核实、局部修改和确认稿归档，适合创业者、内容创作者与小团队。

[下载 v1.0.0](https://github.com/jerrywangsh/writing-content-publishing/releases/tag/v1.0.0) · [技能入口](writing-content-publishing/SKILL.md) · [使用许可](LICENSE.md) · [反馈问题](https://github.com/jerrywangsh/writing-content-publishing/issues)

## 能做什么

- **主题写作**：根据读者、目的和素材，分别产出朋友圈与公众号版本。
- **文风适配**：从使用者提供的样本提取表达习惯，使用其真实身份与业务资料。
- **事实核实**：区分事实、观点和推测；资料不足、图片模糊或链接不可访问时如实处理。
- **修改迭代**：按指定段落调整，保留其他内容，检查修改后的事实与逻辑。
- **可选归档**：使用当前环境已授权的工具写入用户确认的成稿，查重并回读验证。

## 安装

### 支持 Agent Skills 的工具

下载 [writing-content-publishing.zip](https://github.com/jerrywangsh/writing-content-publishing/releases/latest/download/writing-content-publishing.zip)，保留 `writing-content-publishing/` 文件夹与内部相对路径，按使用软件的技能安装方式导入。

- **Codex**：将整个技能文件夹放入 `~/.agents/skills/`，或项目的 `.agents/skills/`，使用 `$writing-content-publishing` 调用。
- **Claude**：通过账户中可用的自定义 Skills 上传入口导入 ZIP，功能入口与权限以当前客户端为准。
- **其他兼容工具**：使用它们各自的 Skill 目录或导入界面。

### 项目指令、知识库与普通聊天

支持项目指令或知识库的软件，可导入 `SKILL.md` 及需要的参考资料。普通聊天可粘贴 `SKILL.md` 正文，在相关任务中补充参考文件内容。

纯文本写作无需 Python、Node.js 或本地服务。网页检索、图片读取与文档归档取决于宿主软件及其授权。各家软件的安装兼容性尚未逐一验收。

## 快速开始

**同一素材，两个版本**

> 使用 writing-content-publishing。根据以下素材，写一篇 200 字内朋友圈和一篇 800 字左右公众号文章，读者是创业者。只使用提供的事实，先给预览稿。素材：……

**参考自己的文风**

> 参考这两段本人认可的文风样本，改写下面的文章。保留事实，减少重复，不补写个人经历。样本：…… 原稿：……

**只修改指定部分**

> 只修改第三段，让建议更具体，其他段落保持原文。缺少具体事实时指出缺口。

**确认后归档**

> 我确认这个版本，请写入指定归档文档，并回读核对。目标：……

## 默认行为与可调整项

| 项目 | 默认方式 |
| --- | --- |
| 朋友圈 | 不超过 400 个中文字符 |
| 公众号 | 不少于 500 字 |
| 初稿 | 提交完整预览稿 |
| 身份与文风 | 优先使用用户提供的资料；无样本时采用直接、具体的表达 |
| 外部事实 | 有检索能力时核实；无法核实时说明限制 |
| 归档 | 明确确认成稿和目标后，使用已授权的工具执行 |

用户明确指定的长度、语气和交付形式优先于默认值。正式发布到公众平台需要用户的具体指令和相应权限。

## 文件结构

```text
writing-content-publishing/
├── SKILL.md
├── LICENSE.md
├── references/
│   ├── author-context.md
│   ├── news-writing.md
│   └── archiving.md
├── examples/
│   └── writing-examples.md
└── evals/
    ├── README.md
    └── cases.json
```

示例是虚构练习材料。包内包含 10 条回归测试题，用于核对事实不足、局部修改、图片读取和归档失败等情形。

## 验证与已知限制

已完成元数据、文件引用、示例长度、隐私模式和 ZIP 完整性检查，并进行了同模型独立实例的三组写作对照与匿名评审。

试测尚未证明本 Skill 相对于旧版或不加载 Skill 有稳定优势。自动触发准确率、长期采纳率、跨模型效果与各客户端安装兼容性尚未验证。局部具体化和默认归档提示仍有改进空间，评估时请结合自己的真实任务。

## 问题反馈

请在 Issues 中提供所用软件与模型、输入要求、预期结果和实际输出。发布前删去姓名、联系方式、商业机密、访问令牌及私人文档链接。

维护者：[@jerrywangsh](https://github.com/jerrywangsh)。欢迎提交问题与改进建议，涉及改编和再分发的使用请先核对许可。

## 使用许可

版权所有 © 2026 汪金晖（GitHub @jerrywangsh）。允许免费下载、安装和非商业使用。再分发、公开发布修改版或商业使用须事先取得书面许可。具体范围见 [LICENSE.md](LICENSE.md)。
