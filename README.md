# qiaomu-read-helper

> 把一本书读成一场持续对话：按章节创建飞书文档，让用户批注、加粗和提问，再由 AI 结合原文上下文逐条回应，并沉淀成乔木风格读书笔记。

`qiaomu-read-helper` 适合深读一本书，而不是快速扫一份摘要。它把“章节文本 -> 飞书批注 -> AI 点评 -> 个人读书笔记”变成一套可重复流程，让每一章都留下可追问、可复盘、可继续生长的阅读痕迹。

## 为什么值得用

普通读书助手常常停在“总结这一章”。但真正有价值的阅读，发生在你停顿、划线、反对、惊讶和追问的地方。

这个 skill 会把你的飞书评论、加粗重点和原文 `quote` 放在一起读。它不会只看一句“有意思”就泛泛回应，而是回到上下文里判断：这句话在章节论证里起什么作用，为什么值得标记，它能迁移到什么更大的问题。

最后，它还会基于你的真实批注，写一篇站在你视角的读书笔记。不是书摘，不是客观摘要，而是“我读完这一章后，世界图景被怎样移动了一点”。

## 一行安装

```bash
npx skills add joeseesun/qiaomu-read-helper
```

本地验证：

```bash
ls ~/.agents/skills/qiaomu-read-helper
```

## 你可以这样说

- “用 qiaomu-read-helper 带我读《河山》第一章”
- “把这本书第二章提取出来，写到飞书文档”
- “我读完了，读取我的评论和加粗，逐条回复”
- “也点评我加粗的重点”
- “根据我的批注和加粗，写一篇这一章的读书笔记”
- “继续下一章”

## 它会做什么

```mermaid
flowchart LR
  A["本地图书 EPUB/PDF"] --> B["定位自然章节"]
  B --> C["清理正文并创建飞书章节文档"]
  C --> D["用户阅读：评论、加粗、划线"]
  D --> E["AI 读取 quote、上下文和样式标记"]
  E --> F["回复评论线程，点评重点块"]
  F --> G["写用户视角的乔木风格读书笔记"]
```

具体能力：

1. 从本地 EPUB/PDF 或已下载图书中定位自然章节。
2. 避免把 PDF 转 EPUB 的 `index_split_003.html` 误当作“第 003 章”。
3. 轻度清理页眉页码和断行，保留作者原文。
4. 创建飞书章节文档，提醒用户可批注、加粗、划线。
5. 读取飞书评论里的 `quote`，结合原文上下文短回复。
6. 读取 XML 中的 `<b>` 加粗块，在对应 block 新增点评评论。
7. 汇总用户显式评论、无声标记和 AI 回复，写成读书笔记。

## 前置条件

- [ ] 已安装 Agent Skills 运行环境。
- [ ] 已安装飞书官方 CLI：`lark-cli --help`
- [ ] 已完成飞书配置：`lark-cli config show`
- [ ] 已完成飞书授权：`lark-cli auth status`
- [ ] 本地已有图书文件，或可使用 `qiaomu-ebook-downloader` 下载。
- [ ] 可选：安装 `qiaomu-writer`，用于更稳定的乔木写作风格。

## 安装飞书 CLI

本 skill 依赖飞书官方 CLI：[larksuite/cli](https://github.com/larksuite/cli)。

如果你还没有安装：

```bash
npx @larksuite/cli@latest install
lark-cli config init --new
lark-cli auth login --recommend
lark-cli auth status
```

如果希望减少后续权限打断，可以在明确知情后授权常用文档域或全域权限：

```bash
lark-cli auth login --scope "docs:document.content:read docs:document.comment:read docs:document.comment:create docs:document.comment:update docs:document.comment:write_only docx:document:readonly"
```

或者：

```bash
lark-cli auth login --domain all --no-wait --json
```

AI Agent 使用设备授权时，必须把 CLI 返回的 `verification_url` 原样交给用户，不要改写、编码或包装成别的链接。

## 输出示例

```text
Created chapter doc:
https://your-domain.feishu.cn/docx/...

Read comments:
27 comment threads with quote context

Added highlight comments:
25 bold blocks annotated

Drafted reading note:
《读〈河山〉第一章：尺度、过渡带与人的意义》
```

## 推荐共读方式

1. 让 AI 创建本章飞书文档。
2. 你读正文，在飞书里：
   - 对困惑处评论
   - 对被击中的句子加粗
   - 对想展开的段落划线或加评论
3. 读完告诉 AI：“我读完了，读评论和加粗，回复我。”
4. AI 逐条回复评论，并给加粗重点新增点评。
5. 你继续追问，或让 AI 写整体读书笔记。
6. 进入下一章。

## 配置

| 项目 | 必需 | 说明 |
|---|---:|---|
| `lark-cli` profile | 是 | 用于创建、读取、评论飞书文档 |
| 飞书 OAuth scopes | 是 | 文档内容、评论读取、评论创建 |
| 本地图书路径 | 否 | 用户可直接提供，也可先下载 |
| `qiaomu-ebook-downloader` | 否 | 未下载图书时使用 |
| `qiaomu-writer` | 否 | 写读书笔记时增强乔木风格 |

## Troubleshooting

| 问题 | 原因 | 解决 |
|---|---|---|
| `command not found: lark-cli` | 未安装飞书 CLI 或 PATH 未生效 | 运行 `npx @larksuite/cli@latest install`，重开终端后再试 |
| `config not found` | 尚未初始化飞书应用配置 | 运行 `lark-cli config init --new` |
| 读不到评论 | 缺少 `docs:document.comment:read` | 运行 `lark-cli auth login --scope "docs:document.comment:read"` |
| 能读评论但不能回复 | 缺少 `docs:document.comment:create` | 授权评论创建权限，或在明确同意后用 `--domain all` |
| 加粗能读到，下划线读不到 | 飞书 XML 导出未暴露 underline 样式 | 对下划线处加一个短评论，让 AI 通过 `quote` 精确定位 |
| 章节切错 | PDF 转 EPUB 分片被误当章节 | 搜索自然章节标题和下一章标题重新切分 |
| `@file` 路径无效 | `lark-cli` 要求相对路径 | `cd` 到文件目录后用 `@./chapter.md` |

## 风险与边界

- 会创建或更新飞书文档、评论。
- 默认不删除文档、不解决评论、不公开分享、不转移 owner。
- 章节正文默认用于用户个人阅读批注，不建议公开传播整章原文。
- 回复必须结合评论 `quote` 或 block 上下文，不应只按评论短句猜。
- 如果 CLI 无法暴露某种样式标记，应该说明限制，而不是假装读到了。

## 仓库结构

```text
.
├── SKILL.md
├── README.md
├── agents/
│   └── interface.yaml
└── references/
    ├── feishu-comments.md
    ├── lark-cli-setup.md
    ├── reading-note.md
    └── workflow.md
```

## 致谢

这个 skill 沉淀自一次《河山》章节共读流程。它依赖飞书官方 [larksuite/cli](https://github.com/larksuite/cli)，并可与 `qiaomu-ebook-downloader`、`qiaomu-writer` 等本地技能协同。

## License

MIT
