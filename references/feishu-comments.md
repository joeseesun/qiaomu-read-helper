# 飞书评论与重点处理

## 权限

如果 `lark-cli` 未安装或未初始化，先按 `references/lark-cli-setup.md` 完成安装、配置和登录。

常用权限：

- `docs:document.content:read`
- `docx:document:readonly`
- `docs:document.comment:read`
- `docs:document.comment:create`
- `docs:document.comment:update`
- `docs:document.comment:write_only`

如果用户希望减少打断，可用：

```bash
lark-cli auth login --domain all --no-wait --json
```

展示 `verification_url` 时必须原样输出，不要改写。

## 读取评论

默认读取未解决评论：

```bash
lark-cli drive file.comments list \
  --params '{"file_token":"DOC_TOKEN","file_type":"docx","is_solved":false}' \
  --page-all
```

返回的每个 item 是一张评论卡片。正文通常在：

```text
item.reply_list.replies[0].content.elements[].text_run.text
```

原文锚点优先读取：

```text
item.quote
```

若 `quote` 为空，再看 `anchor`、`block_id` 或用评论顺序和正文重点辅助定位。

## 回复评论线程

显式评论要回复原线程：

```bash
lark-cli drive file.comment.replys create \
  --params '{"file_token":"DOC_TOKEN","comment_id":"COMMENT_ID","file_type":"docx"}' \
  --data '{"content":{"elements":[{"type":"text_run","text_run":{"text":"回复内容"}}]}}'
```

回复要求：

- 1-4 句。
- 先回应用户的观察，再补充一层上下文或可迁移洞见。
- 不要每条都写“你说得对”；变化句式。
- 不要自动 resolve 评论。

## 读取加粗

读取完整 XML：

```bash
lark-cli docs +fetch --api-version v2 \
  --doc DOC_TOKEN \
  --doc-format xml \
  --detail full \
  --scope full \
  -q '.data.document.content'
```

抽取 `<b>` 所在段落，并读取前后 block 做上下文。

注意：

- 飞书导出的 XML 可能不暴露 underline 样式。
- 如果未检测到 `<u>`、`underline`、`text-decoration`，要说明“CLI 未暴露下划线样式”，并建议用户对下划线处加评论以便定位。

## 给加粗块新增评论

加粗/划线是“无声批注”。处理方式是在对应 block 新增本地评论：

```bash
lark-cli drive +add-comment \
  --doc DOC_TOKEN \
  --type docx \
  --block-id BLOCK_ID \
  --content '[{"type":"text","text":"点评内容"}]'
```

点评角度：

- 这句话在本节论证中承担什么功能
- 它为何值得被标记
- 它能迁移到什么更大的问题
- 它与用户已有评论是否形成呼应

## 质量检查

写完后复查：

```bash
lark-cli drive file.comments list \
  --params '{"file_token":"DOC_TOKEN","file_type":"docx","is_solved":false}' \
  --page-all
```

确认：

- 显式评论线程都有 AI 回复。
- 加粗块对应新增评论数量符合预期。
- 没有因为分页只读第一页而漏掉评论。
